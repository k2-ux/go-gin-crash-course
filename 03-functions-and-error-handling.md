# Functions That Tell the Truth: Go's Honest Error Handling

* **The Goal:** Master Go functions — including the killer feature of multiple return values — and understand why Go's explicit error handling pattern beats `try/catch` for building reliable systems.

* **The Node.js Translation:** `function foo() {}` → `func foo() {}`. `async/await` + `try/catch` → returning `(value, error)` pairs. The paradigm shift: instead of *throwing* errors and *catching* them somewhere up the call stack (often forgetting to), Go functions *return* errors and force you to *decide* what to do with them right there.

---

## The Concept & Code

### Function Basics

```go
package main

import "fmt"

// Basic function — func name(params) returnType
func greet(name string) string {
    return "Hello, " + name + "!"
}

// Multiple parameters of the same type can be grouped
func add(a, b int) int {
    return a + b
}

// No return value (void in JS terms) — just omit the return type
func logMessage(message string) {
    fmt.Println("[LOG]", message)
}

// Function as a variable (first-class functions, like in JS)
var multiply = func(a, b int) int {
    return a * b
}

func main() {
    fmt.Println(greet("Gopher"))          // Hello, Gopher!
    fmt.Println(add(3, 4))                // 7
    logMessage("Server started")          // [LOG] Server started
    fmt.Println(multiply(6, 7))           // 42
}
```

### Multiple Return Values: The Feature That Changes Everything

This is where Go starts to feel different. Functions can return **more than one value**. And by convention, the *last* return value is usually an `error`:

```go
package main

import (
    "errors"
    "fmt"
)

// divide returns a result AND an error
// In JS, you'd throw an error or return { result, error } — ugly object hack
// In Go, multiple returns are a first-class feature
func divide(a, b float64) (float64, error) {
    if b == 0 {
        // errors.New() creates a simple error value
        return 0, errors.New("cannot divide by zero")
    }
    return a / b, nil // nil means "no error" — like null but type-safe
}

func main() {
    // You MUST handle both return values (or explicitly ignore them)
    result, err := divide(10, 2)
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    fmt.Println("10 / 2 =", result) // 10 / 2 = 5

    // Now with a bad input
    result2, err := divide(10, 0)
    if err != nil {
        fmt.Println("Error:", err) // Error: cannot divide by zero
        return
    }
    fmt.Println(result2) // never reaches here
}
```

The `if err != nil` pattern is Go's equivalent of `try/catch`. It seems verbose at first, but it's *explicit*. You can't accidentally ignore an error — the compiler makes you decide what to do with it (even if you decide to ignore it with `_`).

### The Blank Identifier: Intentional Ignoring

```go
package main

import "fmt"

func getUserAndRole() (string, string) {
    return "alice", "admin"
}

func main() {
    // Use both return values
    user, role := getUserAndRole()
    fmt.Println(user, role)

    // Only want the first return value? Discard the second with _
    user2, _ := getUserAndRole()
    fmt.Println(user2)

    // _ means "I know there's a value here, I'm intentionally ignoring it"
    // It's NOT the same as not checking — it's an explicit decision
    _, role2 := getUserAndRole()
    fmt.Println(role2)
}
```

Using `_` is a signal to other developers: *"I saw this return value. I chose not to use it."* It's honest code.

### Named Return Values

Go allows you to name your return values, which can improve readability for complex functions:

```go
package main

import "fmt"

// Named returns — the return variables are pre-declared
func minMax(nums []int) (min, max int) {
    min = nums[0] // no := needed, already declared in the signature
    max = nums[0]
    for _, n := range nums {
        if n < min {
            min = n
        }
        if n > max {
            max = n
        }
    }
    return // "naked return" — returns min and max automatically
}

func main() {
    smallest, largest := minMax([]int{3, 1, 4, 1, 5, 9, 2, 6})
    fmt.Println("Min:", smallest, "Max:", largest) // Min: 1 Max: 9
}
```

Use named returns sparingly — they're great for small functions where the intent is clear, but can hurt readability in longer functions.

### Building Better Errors with `fmt.Errorf`

`errors.New()` creates a static error message. `fmt.Errorf()` lets you embed dynamic context — and since Go 1.13, you can *wrap* errors for later unwrapping:

```go
package main

import (
    "errors"
    "fmt"
)

// Sentinel error — a package-level error value you can compare against
var ErrNotFound = errors.New("record not found")

func findUser(id int) (string, error) {
    users := map[int]string{1: "Alice", 2: "Bob"}
    user, ok := users[id]
    if !ok {
        // fmt.Errorf with %w wraps the error — preserves the original for errors.Is()
        return "", fmt.Errorf("findUser(id=%d): %w", id, ErrNotFound)
    }
    return user, nil
}

func main() {
    user, err := findUser(1)
    if err != nil {
        fmt.Println("Error:", err)
    } else {
        fmt.Println("Found:", user) // Found: Alice
    }

    _, err = findUser(99)
    if err != nil {
        fmt.Println("Error:", err) // Error: findUser(id=99): record not found

        // errors.Is() checks if the error chain contains a specific error
        // Like checking instanceof in JS, but for errors
        if errors.Is(err, ErrNotFound) {
            fmt.Println("Hint: check the user ID") // This prints
        }
    }
}
```

### Defer: Cleanup That Actually Runs

`defer` schedules a function call to run *when the current function returns* — regardless of how it returns (normal, error, panic). Think of it as a finally block, but more elegant:

```go
package main

import "fmt"

func processFile(name string) error {
    fmt.Println("Opening", name)
    // defer runs when processFile() returns — even if we return early with an error
    defer fmt.Println("Closing", name) // registered immediately, runs last

    // ... do work ...
    fmt.Println("Processing", name)
    return nil
}

func countdown() {
    // Multiple defers execute in LIFO order (last in, first out)
    defer fmt.Println("3")
    defer fmt.Println("2")
    defer fmt.Println("1")
    fmt.Println("Go!")
}

func main() {
    processFile("data.json")
    // Output:
    // Opening data.json
    // Processing data.json
    // Closing data.json  <-- ran after function body

    countdown()
    // Output:
    // Go!
    // 1
    // 2
    // 3
}
```

`defer` is most commonly used to close files, release mutex locks, or close database connections — it guarantees cleanup even when errors occur.

### Panic and Recover: The Last Resort

Go has `panic` (like throwing an unrecoverable error) and `recover` (like catching it). But unlike JavaScript where `throw` is casual, in Go, `panic` means *"something is catastrophically wrong and the program should probably crash"*:

```go
package main

import "fmt"

func safeDiv(a, b int) (result int, err error) {
    // recover() must be called inside a deferred function
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered from panic: %v", r)
        }
    }()

    // panic() triggers the deferred recover above
    if b == 0 {
        panic("division by zero!") // like throwing an Error
    }
    return a / b, nil
}

func main() {
    result, err := safeDiv(10, 2)
    fmt.Println(result, err) // 5 <nil>

    result, err = safeDiv(10, 0)
    fmt.Println(result, err) // 0 recovered from panic: division by zero!
}
```

Rule of thumb: **use errors for expected failures, panic for bugs**. A user entering bad input? Return an error. An impossible invariant being violated? Panic. Gin (and most Go web frameworks) automatically recover from panics in request handlers so your server doesn't crash.

---

## The "Go Superpower"

**You cannot silently swallow errors.** In JavaScript, it's trivially easy to forget to handle a rejected promise or catch an exception. In Go, the compiler ensures that if a function returns an error, you have *at least* received it. Even if you discard it with `_`, you've made that choice consciously:

```go
// This is IMPOSSIBLE to do by accident in Go — you must type the _
result, _ := divide(10, 0) // I am explicitly choosing to ignore the error
fmt.Println(result)        // 0 — and I know it might be a zero value
```

This forces error handling discipline at the language level. The result: Go codebases handle errors explicitly throughout, which makes them more resilient and easier to debug than equivalent Node.js code.

---

## Quick Challenge

1. Write a function `parseAge(s string) (int, error)` that converts a string to an integer using `strconv.Atoi()`. Return an error if the string isn't a valid number. Call it with `"25"` and `"abc"`.
2. Write a function that opens a "database connection" (just print "DB connected"), uses `defer` to print "DB closed", then does some "work" (print "Querying..."), and returns.
3. Create a sentinel error `ErrUnauthorized` and a function `checkAdmin(role string) error` that returns it when the role isn't `"admin"`. Use `errors.Is()` to check for it in `main`.

---
