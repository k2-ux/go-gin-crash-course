# Middleware & Route Groups: Gin's Architecture Superpowers

* **The Goal:** Master Gin middleware, route groups, JSON body binding with validation, and request context — the building blocks of a well-structured API.

* **The Node.js Translation:** Gin middleware is Express's `app.use()` — a function that runs before (or after) your route handler. `gin.RouterGroup` is Express's `express.Router()`. `c.ShouldBindJSON(&struct)` is Express + `body-parser` + manual validation in one step. The key Go twist: middleware is just a function with a specific signature, and `c.Next()` passes control to the next handler (exactly like Express's `next()`).

---

## The Concept & Code

### Understanding Middleware in Gin

In Express, middleware looks like:
```javascript
app.use((req, res, next) => { /* do stuff */ next(); });
```

In Gin, middleware is a `gin.HandlerFunc` — a function that takes `*gin.Context`:

```go
package main

import (
    "fmt"
    "net/http"
    "time"

    "github.com/gin-gonic/gin"
)

// A Gin middleware function — takes *gin.Context, calls c.Next(), optionally does post-processing
func TimerMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now() // before request

        c.Next() // pass control to the next handler (like next() in Express)

        // This runs AFTER the handler completes
        duration := time.Since(start)
        fmt.Printf("[TIMER] %s %s took %v\n", c.Request.Method, c.Request.URL.Path, duration)
    }
}

func LoggerMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        fmt.Printf("[LOG] Incoming: %s %s\n", c.Request.Method, c.Request.URL.Path)
        c.Next()
        fmt.Printf("[LOG] Completed with status: %d\n", c.Writer.Status())
    }
}

func main() {
    // gin.New() — bare router with NO default middleware
    // gin.Default() — includes Logger + Recovery middleware
    r := gin.New()

    // Apply middleware globally — runs for EVERY request
    r.Use(gin.Recovery()) // prevents panic from crashing the server
    r.Use(TimerMiddleware())
    r.Use(LoggerMiddleware())

    r.GET("/hello", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"message": "hello"})
    })

    r.Run(":8080")
}
```

The order matters: middleware runs in the order it's registered. `c.Next()` is the dividing line between "before" and "after" logic.

### Aborting Middleware: Stop the Chain

Sometimes middleware needs to short-circuit the request (like auth failing):

```go
package main

import (
    "net/http"
    "strings"

    "github.com/gin-gonic/gin"
)

func AuthMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")

        if !strings.HasPrefix(token, "Bearer ") {
            // c.AbortWithStatusJSON sends a response AND stops the middleware chain
            // Without Abort, c.Next() would still call downstream handlers
            c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{
                "error": "missing or invalid Authorization header",
            })
            return // return to exit THIS middleware function
        }

        // Extract token value (strip "Bearer " prefix)
        tokenValue := strings.TrimPrefix(token, "Bearer ")

        // Store data in context — accessible by downstream handlers
        // Like req.user = {...} in Express
        c.Set("userToken", tokenValue)
        c.Set("userId", "user-123") // in real code, decode the JWT here

        c.Next() // continue to the handler
    }
}

func main() {
    r := gin.Default()

    // Public routes — no auth required
    r.GET("/public", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"message": "anyone can see this"})
    })

    // Protected routes — apply AuthMiddleware only to this group
    protected := r.Group("/api")
    protected.Use(AuthMiddleware())
    {
        protected.GET("/profile", func(c *gin.Context) {
            // Retrieve values set in middleware — like req.user.id in Express
            userId, _ := c.Get("userId")
            c.JSON(http.StatusOK, gin.H{
                "userId":  userId,
                "message": "your private profile",
            })
        })

        protected.GET("/settings", func(c *gin.Context) {
            token, _ := c.Get("userToken")
            c.JSON(http.StatusOK, gin.H{"token": token})
        })
    }

    r.Run(":8080")
}
```

```bash
curl http://localhost:8080/public
# {"message":"anyone can see this"}

curl http://localhost:8080/api/profile
# {"error":"missing or invalid Authorization header"}

curl -H "Authorization: Bearer my-secret-token" http://localhost:8080/api/profile
# {"message":"your private profile","userId":"user-123"}
```

### Route Groups: Express's `Router` in Go

`RouterGroup` lets you organize routes under a common prefix with shared middleware:

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

func versionMiddleware(version string) gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("API-Version", version)
        c.Next()
    }
}

func main() {
    r := gin.Default()

    // v1 API group — like express.Router() mounted at /v1
    v1 := r.Group("/v1")
    v1.Use(versionMiddleware("1.0"))
    {
        v1.GET("/users", func(c *gin.Context) {
            c.JSON(http.StatusOK, gin.H{"version": "v1", "users": []string{"Alice", "Bob"}})
        })
        v1.POST("/users", func(c *gin.Context) {
            c.JSON(http.StatusCreated, gin.H{"version": "v1", "message": "created"})
        })
    }

    // v2 API group — different middleware, different behavior
    v2 := r.Group("/v2")
    v2.Use(versionMiddleware("2.0"))
    {
        v2.GET("/users", func(c *gin.Context) {
            c.JSON(http.StatusOK, gin.H{
                "version": "v2",
                "users": []gin.H{
                    {"id": 1, "name": "Alice"},
                    {"id": 2, "name": "Bob"},
                },
            })
        })
    }

    // Nested groups
    api := r.Group("/api")
    {
        admin := api.Group("/admin")
        admin.Use(AuthRequired()) // hypothetical auth middleware
        {
            admin.GET("/stats", StatsHandler)
            admin.DELETE("/cache", ClearCacheHandler)
        }

        user := api.Group("/user")
        {
            user.GET("/me", MeHandler)
            user.PUT("/me", UpdateMeHandler)
        }
    }

    r.Run(":8080")
}

// Placeholder handlers — we'll implement these properly in lesson 10
func AuthRequired() gin.HandlerFunc {
    return func(c *gin.Context) { c.Next() }
}
func StatsHandler(c *gin.Context)      { c.JSON(200, gin.H{"stats": "ok"}) }
func ClearCacheHandler(c *gin.Context) { c.Status(204) }
func MeHandler(c *gin.Context)         { c.JSON(200, gin.H{"user": "me"}) }
func UpdateMeHandler(c *gin.Context)   { c.JSON(200, gin.H{"updated": true}) }
```

### JSON Binding: The Superpower of `ShouldBindJSON`

In Express, you do:
```javascript
app.use(express.json()); // middleware to parse body
app.post('/users', (req, res) => {
  const { name, email } = req.body; // hope it's there...
});
```

In Gin, you define a struct with validation tags and bind directly — validation is automatic:

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

// Request struct — struct tags control JSON field names AND validation rules
type CreateUserRequest struct {
    Name     string `json:"name" binding:"required,min=2,max=100"`
    Email    string `json:"email" binding:"required,email"`
    Age      int    `json:"age" binding:"required,gte=18,lte=120"`
    Role     string `json:"role" binding:"omitempty,oneof=admin user guest"` // optional
}

type UpdateUserRequest struct {
    Name  string `json:"name" binding:"omitempty,min=2,max=100"` // all optional for PATCH
    Email string `json:"email" binding:"omitempty,email"`
}

func main() {
    r := gin.Default()

    r.POST("/users", func(c *gin.Context) {
        var req CreateUserRequest

        // ShouldBindJSON — like body-parser + express-validator in one step
        // Returns an error if:
        //   - Body is not valid JSON
        //   - Required fields are missing
        //   - Validation rules fail (min, max, email format, etc.)
        if err := c.ShouldBindJSON(&req); err != nil {
            c.JSON(http.StatusBadRequest, gin.H{
                "error":   "validation failed",
                "details": err.Error(),
            })
            return
        }

        // If we get here, req is valid — all fields are present and validated
        c.JSON(http.StatusCreated, gin.H{
            "message": "user created",
            "user": gin.H{
                "name":  req.Name,
                "email": req.Email,
                "age":   req.Age,
                "role":  req.Role,
            },
        })
    })

    r.PATCH("/users/:id", func(c *gin.Context) {
        id := c.Param("id")
        var req UpdateUserRequest

        if err := c.ShouldBindJSON(&req); err != nil {
            c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
            return
        }

        c.JSON(http.StatusOK, gin.H{
            "message": "user " + id + " updated",
            "changes": req,
        })
    })

    r.Run(":8080")
}
```

```bash
# Missing required field
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
# {"details":"Key: 'CreateUserRequest.Email' Error:Field validation for 'Email' failed on the 'required' tag","error":"validation failed"}

# Invalid email
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"not-an-email","age":25}'
# {"details":"...Field validation for 'Email' failed on the 'email' tag...","error":"validation failed"}

# Valid request
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com","age":25,"role":"admin"}'
# {"message":"user created","user":{"age":25,"email":"alice@example.com","name":"Alice","role":"admin"}}
```

### Binding Query Params and Path Params into Structs

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

// Can also bind query params using `form` tags
type ListUsersQuery struct {
    Page    int    `form:"page" binding:"omitempty,gte=1"`
    Limit   int    `form:"limit" binding:"omitempty,gte=1,lte=100"`
    Search  string `form:"search"`
    SortBy  string `form:"sort_by" binding:"omitempty,oneof=name email created_at"`
}

func main() {
    r := gin.Default()

    r.GET("/users", func(c *gin.Context) {
        var query ListUsersQuery

        // ShouldBindQuery binds URL query parameters (not JSON body)
        if err := c.ShouldBindQuery(&query); err != nil {
            c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
            return
        }

        // Set defaults if not provided
        if query.Page == 0 {
            query.Page = 1
        }
        if query.Limit == 0 {
            query.Limit = 20
        }

        c.JSON(http.StatusOK, gin.H{
            "page":   query.Page,
            "limit":  query.Limit,
            "search": query.Search,
            "sortBy": query.SortBy,
        })
    })

    r.Run(":8080")
}
```

### Setting Response Headers

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()

    r.GET("/data", func(c *gin.Context) {
        // Set custom response headers
        c.Header("X-Request-ID", "abc-123")
        c.Header("Cache-Control", "no-cache, no-store")

        c.JSON(http.StatusOK, gin.H{"data": "some response"})
    })

    r.Run(":8080")
}
```

---

## The "Go Superpower"

**Compile-time validation of your validation rules.** Binding tags like `binding:"required,email,min=2"` are strings, so they're not checked at compile time — but the benefit is that your validation logic lives *with your data model*, not scattered across middleware functions. When you add a field to `CreateUserRequest`, you add its validation rule right there. No hunting through `express-validator` chains spread across multiple files.

Also, `c.Set()` and `c.Get()` provide a **type-safe-ish request-scoped context** — similar to `req.user` in Express, but every `Get()` returns `(interface{}, bool)` forcing you to handle the case where the key doesn't exist. No accidental `undefined` errors from unchecked `req.user.id`.

---

## Quick Challenge

1. Create a `RateLimitMiddleware` that uses a simple `map[string]int` (protected by a mutex) to count how many times each IP has hit the API. Return a 429 if they exceed 5 requests. (Hint: use `c.ClientIP()`)
2. Create two route groups: `/public` with no auth and `/admin` that requires the header `X-Admin-Key: secret`. Use `c.AbortWithStatusJSON` for unauthorized access.
3. Create a `RegisterRequest` struct with `username` (required, min 3, max 20), `email` (required, email), `password` (required, min 8), and `confirmPassword` (required). Bind it in a `POST /register` handler and return all validated fields (except password) in the response.

---
