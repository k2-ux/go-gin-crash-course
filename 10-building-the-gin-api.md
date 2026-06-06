# The Full Stack: Building a Structured, Concurrent Gin API

* **The Goal:** Combine everything from lessons 1-9 into a properly structured, production-flavored REST API — with separation of concerns, an in-memory thread-safe store, full CRUD, middleware, and goroutine-powered async operations.

* **The Node.js Translation:** Think of this as building an Express app with: `routes/`, `controllers/`, `models/`, `middleware/` folders — but in Go, with the compiler keeping everything honest. The key upgrade: our data store uses `sync.RWMutex` for thread-safe concurrent access, something that would require careful `async` coordination in Node but is explicit and straightforward in Go.

---

## The Concept & Code

We're building a **Books API**. Full CRUD, pagination, search, auth middleware, request logging, and a background goroutine that logs stats every 30 seconds.

### Project Structure

```
gin-api/
├── go.mod
├── go.sum
├── main.go
├── models/
│   └── book.go
├── store/
│   └── book_store.go
├── handlers/
│   └── book_handler.go
├── middleware/
│   └── auth.go
│   └── logger.go
└── router/
    └── router.go
```

Create the project:

```bash
mkdir -p gin-api/{models,store,handlers,middleware,router}
cd gin-api
go mod init gin-api
go get github.com/gin-gonic/gin
go get github.com/google/uuid  # for generating IDs
```

### Step 1: The Model (`models/book.go`)

```go
// models/book.go
package models

import "time"

// Book is our core domain model
type Book struct {
    ID          string    `json:"id"`
    Title       string    `json:"title"`
    Author      string    `json:"author"`
    ISBN        string    `json:"isbn"`
    PublishedAt int       `json:"published_at"` // year
    CreatedAt   time.Time `json:"created_at"`
    UpdatedAt   time.Time `json:"updated_at"`
}

// CreateBookRequest is what the client sends when creating a book
// Validation rules live right here — no separate validator config
type CreateBookRequest struct {
    Title       string `json:"title" binding:"required,min=1,max=255"`
    Author      string `json:"author" binding:"required,min=1,max=255"`
    ISBN        string `json:"isbn" binding:"required,len=13"`
    PublishedAt int    `json:"published_at" binding:"required,gte=1000,lte=2100"`
}

// UpdateBookRequest — all fields optional for PATCH semantics
type UpdateBookRequest struct {
    Title       string `json:"title" binding:"omitempty,min=1,max=255"`
    Author      string `json:"author" binding:"omitempty,min=1,max=255"`
    ISBN        string `json:"isbn" binding:"omitempty,len=13"`
    PublishedAt int    `json:"published_at" binding:"omitempty,gte=1000,lte=2100"`
}

// ListBooksQuery — query parameters for listing books
type ListBooksQuery struct {
    Page   int    `form:"page" binding:"omitempty,gte=1"`
    Limit  int    `form:"limit" binding:"omitempty,gte=1,lte=100"`
    Search string `form:"search"`
    Author string `form:"author"`
}
```

### Step 2: The Thread-Safe Store (`store/book_store.go`)

```go
// store/book_store.go
package store

import (
    "errors"
    "strings"
    "sync"
    "time"

    "gin-api/models"

    "github.com/google/uuid"
)

// Sentinel errors — callers use errors.Is() to check these
var (
    ErrNotFound     = errors.New("book not found")
    ErrDuplicateISBN = errors.New("a book with this ISBN already exists")
)

// BookStore is a thread-safe in-memory store
// In a real app, this would be a database client (PostgreSQL, MongoDB, etc.)
type BookStore struct {
    mu    sync.RWMutex    // RWMutex: multiple concurrent readers, exclusive writer
    books map[string]*models.Book
}

// NewBookStore initializes a store with some seed data
func NewBookStore() *BookStore {
    s := &BookStore{
        books: make(map[string]*models.Book),
    }
    // Seed with some books
    s.seed()
    return s
}

func (s *BookStore) seed() {
    seedBooks := []models.CreateBookRequest{
        {Title: "The Go Programming Language", Author: "Alan Donovan", ISBN: "9780134190440", PublishedAt: 2015},
        {Title: "Clean Code", Author: "Robert Martin", ISBN: "9780132350884", PublishedAt: 2008},
        {Title: "Designing Data-Intensive Applications", Author: "Martin Kleppmann", ISBN: "9781449373320", PublishedAt: 2017},
    }
    for _, req := range seedBooks {
        s.Create(req) // error is ignored for seed data
    }
}

// Create adds a new book — returns the created book or an error
func (s *BookStore) Create(req models.CreateBookRequest) (*models.Book, error) {
    s.mu.Lock()         // exclusive write lock
    defer s.mu.Unlock() // always release, even on panic

    // Check for duplicate ISBN
    for _, b := range s.books {
        if b.ISBN == req.ISBN {
            return nil, ErrDuplicateISBN
        }
    }

    now := time.Now()
    book := &models.Book{
        ID:          uuid.New().String(),
        Title:       req.Title,
        Author:      req.Author,
        ISBN:        req.ISBN,
        PublishedAt: req.PublishedAt,
        CreatedAt:   now,
        UpdatedAt:   now,
    }

    s.books[book.ID] = book
    return book, nil
}

// GetByID returns a single book or ErrNotFound
func (s *BookStore) GetByID(id string) (*models.Book, error) {
    s.mu.RLock()         // read lock — multiple goroutines can read concurrently
    defer s.mu.RUnlock()

    book, ok := s.books[id]
    if !ok {
        return nil, ErrNotFound
    }

    // Return a copy so callers can't mutate the store's data
    bookCopy := *book
    return &bookCopy, nil
}

// List returns paginated, optionally filtered books
func (s *BookStore) List(query models.ListBooksQuery) ([]*models.Book, int) {
    s.mu.RLock()
    defer s.mu.RUnlock()

    // Set defaults
    if query.Page == 0 {
        query.Page = 1
    }
    if query.Limit == 0 {
        query.Limit = 20
    }

    // Filter
    var filtered []*models.Book
    for _, b := range s.books {
        if query.Search != "" {
            searchLower := strings.ToLower(query.Search)
            if !strings.Contains(strings.ToLower(b.Title), searchLower) &&
                !strings.Contains(strings.ToLower(b.Author), searchLower) {
                continue
            }
        }
        if query.Author != "" && !strings.EqualFold(b.Author, query.Author) {
            continue
        }
        // Return a copy
        bookCopy := *b
        filtered = append(filtered, &bookCopy)
    }

    total := len(filtered)

    // Paginate
    start := (query.Page - 1) * query.Limit
    if start >= total {
        return []*models.Book{}, total
    }
    end := start + query.Limit
    if end > total {
        end = total
    }

    return filtered[start:end], total
}

// Update modifies an existing book — returns updated book or error
func (s *BookStore) Update(id string, req models.UpdateBookRequest) (*models.Book, error) {
    s.mu.Lock()
    defer s.mu.Unlock()

    book, ok := s.books[id]
    if !ok {
        return nil, ErrNotFound
    }

    // Only update fields that were provided (PATCH semantics)
    if req.Title != "" {
        book.Title = req.Title
    }
    if req.Author != "" {
        book.Author = req.Author
    }
    if req.ISBN != "" {
        book.ISBN = req.ISBN
    }
    if req.PublishedAt != 0 {
        book.PublishedAt = req.PublishedAt
    }
    book.UpdatedAt = time.Now()

    bookCopy := *book
    return &bookCopy, nil
}

// Delete removes a book — returns ErrNotFound if it doesn't exist
func (s *BookStore) Delete(id string) error {
    s.mu.Lock()
    defer s.mu.Unlock()

    if _, ok := s.books[id]; !ok {
        return ErrNotFound
    }

    delete(s.books, id)
    return nil
}

// Stats returns aggregate information about the store
func (s *BookStore) Stats() map[string]int {
    s.mu.RLock()
    defer s.mu.RUnlock()

    authorCount := make(map[string]int)
    for _, b := range s.books {
        authorCount[b.Author]++
    }

    return map[string]int{
        "total_books":   len(s.books),
        "unique_authors": len(authorCount),
    }
}
```

### Step 3: The Handlers (`handlers/book_handler.go`)

```go
// handlers/book_handler.go
package handlers

import (
    "errors"
    "net/http"

    "gin-api/models"
    "gin-api/store"

    "github.com/gin-gonic/gin"
)

// BookHandler holds the store dependency — injected at startup
// This is Go's idiomatic dependency injection — no DI framework needed
type BookHandler struct {
    store *store.BookStore
}

// NewBookHandler constructor — like a class constructor
func NewBookHandler(s *store.BookStore) *BookHandler {
    return &BookHandler{store: s}
}

// ListBooks handles GET /books
func (h *BookHandler) ListBooks(c *gin.Context) {
    var query models.ListBooksQuery
    if err := c.ShouldBindQuery(&query); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }

    books, total := h.store.List(query)

    // Return empty array (not null) when there are no results
    if books == nil {
        books = []*models.Book{}
    }

    c.JSON(http.StatusOK, gin.H{
        "data":  books,
        "total": total,
        "page":  query.Page,
        "limit": query.Limit,
    })
}

// GetBook handles GET /books/:id
func (h *BookHandler) GetBook(c *gin.Context) {
    id := c.Param("id")

    book, err := h.store.GetByID(id)
    if err != nil {
        if errors.Is(err, store.ErrNotFound) {
            c.JSON(http.StatusNotFound, gin.H{"error": "book not found"})
            return
        }
        c.JSON(http.StatusInternalServerError, gin.H{"error": "internal server error"})
        return
    }

    c.JSON(http.StatusOK, gin.H{"data": book})
}

// CreateBook handles POST /books
func (h *BookHandler) CreateBook(c *gin.Context) {
    var req models.CreateBookRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{
            "error":   "validation failed",
            "details": err.Error(),
        })
        return
    }

    book, err := h.store.Create(req)
    if err != nil {
        if errors.Is(err, store.ErrDuplicateISBN) {
            c.JSON(http.StatusConflict, gin.H{"error": "a book with this ISBN already exists"})
            return
        }
        c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to create book"})
        return
    }

    c.JSON(http.StatusCreated, gin.H{"data": book})
}

// UpdateBook handles PATCH /books/:id
func (h *BookHandler) UpdateBook(c *gin.Context) {
    id := c.Param("id")

    var req models.UpdateBookRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }

    book, err := h.store.Update(id, req)
    if err != nil {
        if errors.Is(err, store.ErrNotFound) {
            c.JSON(http.StatusNotFound, gin.H{"error": "book not found"})
            return
        }
        c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to update book"})
        return
    }

    c.JSON(http.StatusOK, gin.H{"data": book})
}

// DeleteBook handles DELETE /books/:id
func (h *BookHandler) DeleteBook(c *gin.Context) {
    id := c.Param("id")

    if err := h.store.Delete(id); err != nil {
        if errors.Is(err, store.ErrNotFound) {
            c.JSON(http.StatusNotFound, gin.H{"error": "book not found"})
            return
        }
        c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to delete book"})
        return
    }

    c.Status(http.StatusNoContent) // 204 — success with no body
}
```

### Step 4: Middleware (`middleware/auth.go` and `middleware/logger.go`)

```go
// middleware/auth.go
package middleware

import (
    "net/http"
    "strings"

    "github.com/gin-gonic/gin"
)

const validAPIKey = "super-secret-api-key" // in real apps: from environment variable

// APIKeyAuth middleware — verifies X-API-Key header
func APIKeyAuth() gin.HandlerFunc {
    return func(c *gin.Context) {
        key := c.GetHeader("X-API-Key")

        // Strip "Bearer " prefix if present (flexible auth)
        key = strings.TrimPrefix(key, "Bearer ")

        if key != validAPIKey {
            c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{
                "error": "invalid or missing API key",
            })
            return
        }

        c.Next()
    }
}
```

```go
// middleware/logger.go
package middleware

import (
    "fmt"
    "time"

    "github.com/gin-gonic/gin"
)

// RequestLogger logs each request with method, path, status, and duration
func RequestLogger() gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now()
        path := c.Request.URL.Path
        method := c.Request.Method

        c.Next() // execute the handler

        duration := time.Since(start)
        status := c.Writer.Status()

        // Color-code by status range
        statusEmoji := "✓"
        if status >= 400 {
            statusEmoji = "✗"
        }
        if status >= 500 {
            statusEmoji = "!"
        }

        fmt.Printf("[%s] %s %s → %d (%v)\n", statusEmoji, method, path, status, duration)
    }
}
```

### Step 5: The Router (`router/router.go`)

```go
// router/router.go
package router

import (
    "gin-api/handlers"
    "gin-api/middleware"
    "gin-api/store"

    "github.com/gin-gonic/gin"
)

// Setup creates and configures the Gin router
// Dependencies are injected here — clean, testable, no global state
func Setup(bookStore *store.BookStore) *gin.Engine {
    // gin.New() gives us a blank router — we add only what we need
    r := gin.New()

    // Global middleware — applies to all routes
    r.Use(gin.Recovery())           // catch panics, return 500
    r.Use(middleware.RequestLogger()) // our custom logger

    // Health check — no auth required
    r.GET("/health", func(c *gin.Context) {
        stats := bookStore.Stats()
        c.JSON(200, gin.H{
            "status": "ok",
            "store":  stats,
        })
    })

    // Inject handler dependencies
    bookHandler := handlers.NewBookHandler(bookStore)

    // API v1 group — all routes require API key authentication
    v1 := r.Group("/api/v1")
    v1.Use(middleware.APIKeyAuth())
    {
        books := v1.Group("/books")
        {
            books.GET("", bookHandler.ListBooks)       // GET /api/v1/books
            books.POST("", bookHandler.CreateBook)     // POST /api/v1/books
            books.GET("/:id", bookHandler.GetBook)     // GET /api/v1/books/:id
            books.PATCH("/:id", bookHandler.UpdateBook) // PATCH /api/v1/books/:id
            books.DELETE("/:id", bookHandler.DeleteBook) // DELETE /api/v1/books/:id
        }
    }

    return r
}
```

### Step 6: Main Entry Point (`main.go`)

```go
// main.go
package main

import (
    "fmt"
    "log"
    "time"

    "gin-api/router"
    "gin-api/store"
)

func main() {
    // Initialize dependencies
    bookStore := store.NewBookStore()

    // Background goroutine — logs stats every 30 seconds
    // This is idiomatic Go: background tasks are just goroutines
    go func() {
        ticker := time.NewTicker(30 * time.Second)
        defer ticker.Stop()
        for range ticker.C {
            stats := bookStore.Stats()
            fmt.Printf("[STATS] Books: %d, Authors: %d\n",
                stats["total_books"], stats["unique_authors"])
        }
    }()

    // Set up the router with all dependencies injected
    r := router.Setup(bookStore)

    // Start the server
    log.Println("Server starting on :8080")
    if err := r.Run(":8080"); err != nil {
        log.Fatalf("Failed to start server: %v", err)
    }
}
```

### Running and Testing the API

```bash
go run main.go
```

```bash
# Health check (no auth needed)
curl http://localhost:8080/health

# List all books (requires API key)
curl -H "X-API-Key: super-secret-api-key" \
  http://localhost:8080/api/v1/books

# Search books
curl -H "X-API-Key: super-secret-api-key" \
  "http://localhost:8080/api/v1/books?search=go&limit=5"

# Create a book
curl -X POST http://localhost:8080/api/v1/books \
  -H "X-API-Key: super-secret-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Go in Action",
    "author": "William Kennedy",
    "isbn": "9781617291784",
    "published_at": 2015
  }'

# Get a specific book (use an ID from the list response)
curl -H "X-API-Key: super-secret-api-key" \
  http://localhost:8080/api/v1/books/BOOK_ID_HERE

# Update a book
curl -X PATCH http://localhost:8080/api/v1/books/BOOK_ID_HERE \
  -H "X-API-Key: super-secret-api-key" \
  -H "Content-Type: application/json" \
  -d '{"title": "Go in Action (2nd Edition)"}'

# Delete a book
curl -X DELETE -H "X-API-Key: super-secret-api-key" \
  http://localhost:8080/api/v1/books/BOOK_ID_HERE

# Try without auth — should get 401
curl http://localhost:8080/api/v1/books

# Validation error — ISBN must be 13 chars
curl -X POST http://localhost:8080/api/v1/books \
  -H "X-API-Key: super-secret-api-key" \
  -H "Content-Type: application/json" \
  -d '{"title": "Bad Book", "author": "Author", "isbn": "123", "published_at": 2020}'
```

---

## The "Go Superpower"

**Everything you've learned comes together here — and it scales.** Look at what this codebase gives you for free:

1. **Concurrency-safe by design**: `sync.RWMutex` means hundreds of simultaneous requests can read book data in parallel, while writes are safely serialized. In Node.js, you'd rely on the single-threaded event loop to avoid races — the moment you add worker threads, you're on your own.

2. **Zero-cost dependency injection**: `BookHandler` gets a `*BookStore` in its constructor. No DI framework, no decorators, no magic — just a struct field. Testing is trivial: pass in a mock store.

3. **Compile-time completeness**: If you add a field to `Book` and forget to handle it somewhere, the compiler will tell you. No runtime surprises where a field is `undefined` because you forgot to update an API response.

4. **One binary to rule them all**: `go build -o api .` produces a single ~10MB binary. No runtime installation, no `node_modules`, no Docker image bloat. Ship it anywhere.

5. **Built-in race detection**: Add `-race` to `go run` or `go test` and Go's runtime will tell you exactly if and where you have concurrent memory access bugs.

---

## What's Next: The Road to Advanced Go

You've now built a structured, concurrent REST API in Go. Here's where to go from here:

- **Databases**: Replace `BookStore` with a real DB using `database/sql` + `pgx` (PostgreSQL) or `gorm` (ORM). The interface stays identical — just swap the implementation.
- **Configuration**: Use `os.Getenv()` or the `viper` library to read config from environment variables (12-factor app style).
- **Testing**: Write table-driven tests with Go's built-in `testing` package. Use `httptest.NewRecorder()` to test Gin handlers without starting a real server.
- **JWT Auth**: Swap the API key middleware for real JWT validation using `golang-jwt/jwt`.
- **Structured Logging**: Replace `fmt.Printf` with `slog` (Go's built-in structured logger, added in Go 1.21) or `zerolog` for JSON logs.
- **Graceful Shutdown**: Implement `signal.NotifyContext` to handle SIGTERM — let in-flight requests finish before the server shuts down.
- **OpenAPI/Swagger**: Use `swaggo/swag` to auto-generate API documentation from code comments.

---

## Final Quick Challenge

1. Add a `GET /api/v1/books/stats` endpoint (protected) that returns the output of `bookStore.Stats()`.
2. Add a `year` query parameter to `GET /api/v1/books` that filters books by `PublishedAt` year.
3. Replace the hardcoded API key in `middleware/auth.go` with a value read from the `API_KEY` environment variable using `os.Getenv("API_KEY")`. If the env var is not set, `log.Fatal` at startup.
4. Add `go test -race ./...` and try to write a simple test for `BookStore.Create` and `BookStore.GetByID`.

Congratulations — you've gone from zero to a structured, concurrent Gin API. You're thinking in Go now.

---
