# Meet Gin: Express.js's Fast Go Cousin

* **The Goal:** Set up Gin, understand its core concepts, and build your first HTTP routes — mapping everything back to familiar Express patterns.

* **The Node.js Translation:** Gin is to Go what Express is to Node.js. `gin.Default()` ≈ `express()`. `r.GET("/path", handler)` ≈ `app.get('/path', handler)`. `c.JSON(200, data)` ≈ `res.json(data)`. `c.Param("id")` ≈ `req.params.id`. `c.Query("search")` ≈ `req.query.search`. The mental model is nearly identical — the syntax is just Go.

---

## The Concept & Code

### Setting Up Your Gin Project

```bash
mkdir gin-api && cd gin-api
go mod init gin-api

# Install Gin — like `npm install express`
go get github.com/gin-gonic/gin
```

This creates `go.sum` (the lockfile equivalent of `package-lock.json`) and updates `go.mod`:

```
module gin-api

go 1.22

require github.com/gin-gonic/gin v1.10.0
```

### Your First Gin Server

```go
// main.go
package main

import (
    "net/http"

    "github.com/gin-gonic/gin"
)

func main() {
    // gin.Default() creates a router with Logger and Recovery middleware pre-attached
    // Like: const app = express(); app.use(morgan('dev')); app.use(errorHandler);
    r := gin.Default()

    // r.GET(path, handler) — like app.get() in Express
    // The handler receives a *gin.Context — the equivalent of (req, res) combined into one object
    r.GET("/hello", func(c *gin.Context) {
        // c.JSON(statusCode, data) — like res.status(200).json({...})
        c.JSON(http.StatusOK, gin.H{
            "message": "Hello, Gopher!",
        })
    })

    // gin.H is just map[string]any — a convenient shorthand for JSON responses
    // Like writing: res.json({ key: value })

    // r.Run() starts the HTTP server on the given address
    // Like: app.listen(8080, () => console.log('Server running'))
    r.Run(":8080") // listen on port 8080
}
```

Run it:

```bash
go run main.go
# [GIN-debug] GET    /hello      --> main.main.func1 (3 handlers)
# [GIN-debug] Listening and serving HTTP on :8080
```

```bash
curl http://localhost:8080/hello
# {"message":"Hello, Gopher!"}
```

### Response Methods: `c.JSON`, `c.String`, `c.XML`, `c.Status`

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()

    // JSON response — most common for REST APIs
    r.GET("/json", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{
            "status": "ok",
            "data":   []string{"go", "gin", "api"},
        })
    })

    // Plain text response
    r.GET("/text", func(c *gin.Context) {
        c.String(http.StatusOK, "Hello from Go and Gin!")
    })

    // Just set a status code (no body)
    r.DELETE("/resource", func(c *gin.Context) {
        c.Status(http.StatusNoContent) // 204 — like res.sendStatus(204)
    })

    // Sending a struct directly as JSON
    r.GET("/user", func(c *gin.Context) {
        type User struct {
            ID    int    `json:"id"`
            Name  string `json:"name"`
            Email string `json:"email"`
        }
        user := User{ID: 1, Name: "Alice", Email: "alice@example.com"}
        c.JSON(http.StatusOK, user) // struct is automatically marshaled to JSON
    })

    r.Run(":8080")
}
```

Notice the **struct tags**: `` `json:"id"` `` — these control how the struct fields are named in JSON output. Without them, Go uses the field name as-is (`ID`, `Name`). With tags, you get the clean lowercase API responses your frontend expects.

### Path Parameters: `c.Param()`

```go
package main

import (
    "fmt"
    "net/http"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()

    // :id is a named parameter — like Express's app.get('/users/:id')
    r.GET("/users/:id", func(c *gin.Context) {
        id := c.Param("id") // like req.params.id — always a string
        c.JSON(http.StatusOK, gin.H{
            "userId":  id,
            "message": fmt.Sprintf("Fetching user %s", id),
        })
    })

    // Multiple path params
    r.GET("/orgs/:orgId/users/:userId", func(c *gin.Context) {
        orgID := c.Param("orgId")
        userID := c.Param("userId")
        c.JSON(http.StatusOK, gin.H{
            "org":  orgID,
            "user": userID,
        })
    })

    // Wildcard param — matches everything after /files/
    // Like Express's app.get('/files/*filepath')
    r.GET("/files/*filepath", func(c *gin.Context) {
        path := c.Param("filepath") // includes the leading /
        c.String(http.StatusOK, "Serving file: %s", path)
    })

    r.Run(":8080")
}
```

```bash
curl http://localhost:8080/users/42
# {"message":"Fetching user 42","userId":"42"}

curl http://localhost:8080/files/images/photo.jpg
# Serving file: /images/photo.jpg
```

### Query Parameters: `c.Query()` and `c.DefaultQuery()`

```go
package main

import (
    "net/http"
    "strconv"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()

    // /search?q=golang&limit=10&page=2
    r.GET("/search", func(c *gin.Context) {
        // c.Query() — like req.query.q — returns "" if missing
        query := c.Query("q")

        // c.DefaultQuery() — like req.query.limit ?? "20"
        limitStr := c.DefaultQuery("limit", "20")
        pageStr := c.DefaultQuery("page", "1")

        // Query params are always strings — convert as needed
        limit, _ := strconv.Atoi(limitStr)
        page, _ := strconv.Atoi(pageStr)

        if query == "" {
            c.JSON(http.StatusBadRequest, gin.H{"error": "query parameter 'q' is required"})
            return // IMPORTANT: return after sending a response
        }

        c.JSON(http.StatusOK, gin.H{
            "query": query,
            "limit": limit,
            "page":  page,
        })
    })

    // Multiple values for the same key: /tags?tag=go&tag=gin&tag=api
    r.GET("/tags", func(c *gin.Context) {
        tags := c.QueryArray("tag") // []string{"go", "gin", "api"}
        c.JSON(http.StatusOK, gin.H{"tags": tags})
    })

    r.Run(":8080")
}
```

```bash
curl "http://localhost:8080/search?q=golang&limit=5"
# {"limit":5,"page":1,"query":"golang"}

curl "http://localhost:8080/tags?tag=go&tag=gin"
# {"tags":["go","gin"]}
```

### HTTP Methods: GET, POST, PUT, DELETE, PATCH

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()

    r.GET("/items", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"items": []string{"a", "b", "c"}})
    })

    r.POST("/items", func(c *gin.Context) {
        c.JSON(http.StatusCreated, gin.H{"message": "item created"})
    })

    r.PUT("/items/:id", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"message": "item " + c.Param("id") + " updated"})
    })

    r.PATCH("/items/:id", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"message": "item " + c.Param("id") + " patched"})
    })

    r.DELETE("/items/:id", func(c *gin.Context) {
        c.Status(http.StatusNoContent)
    })

    // Handle all methods at once — useful for proxies or debugging
    r.Any("/catch-all", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"method": c.Request.Method})
    })

    r.Run(":8080")
}
```

### Reading Request Headers

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()

    r.GET("/protected", func(c *gin.Context) {
        // Read a header — like req.headers['authorization'] in Express
        authHeader := c.GetHeader("Authorization")

        if authHeader == "" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "missing Authorization header"})
            return
        }

        // Also available via c.Request.Header.Get()
        contentType := c.Request.Header.Get("Content-Type")

        c.JSON(http.StatusOK, gin.H{
            "auth":        authHeader,
            "contentType": contentType,
        })
    })

    r.Run(":8080")
}
```

---

## The "Go Superpower"

**Gin is genuinely fast — not "fast for a scripted language" fast.** Gin uses `httprouter` under the hood, a radix-tree router that's O(log n) in the number of routes. It's consistently one of the fastest Go web frameworks in benchmarks, handling hundreds of thousands of requests per second on modest hardware.

But more importantly for you: Gin's API is **typed at compile time**. When you write `c.Param("id")`, you know you're getting a string. When you call `c.JSON(code, data)`, the `data` must be serializable — the compiler validates the types involved. There's no equivalent of a Node.js runtime error where you accidentally passed `undefined` to `res.json()`.

Also, notice `gin.Default()` gives you panic recovery for free. If a handler panics (crashes), Gin catches it, returns a 500, logs the stack trace, and keeps serving other requests. In raw Node/Express, an unhandled exception crashes the whole process.

---

## Quick Challenge

1. Create a Gin server with a `GET /ping` endpoint that returns `{"status": "ok", "version": "1.0"}`.
2. Add a `GET /users/:id` endpoint. If the `id` is `"42"`, return a fake user object. Otherwise, return a 404 with `{"error": "user not found"}`.
3. Add a `GET /search` endpoint that takes `q` (required) and `page` (default `"1"`) query params. Return an error if `q` is missing.
4. Test all three endpoints with `curl`.

---
