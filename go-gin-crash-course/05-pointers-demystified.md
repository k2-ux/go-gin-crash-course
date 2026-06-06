# Pointers: The Scary Thing That Isn't Scary

* **The Goal:** Understand what pointers are, how `&` and `*` work in Go, and when to use pointers vs. values — without the complexity of C pointer arithmetic.

* **The Node.js Translation:** JavaScript handles this automatically — objects and arrays are always passed "by reference" (technically, by reference-to-a-reference), while primitives are copied. You've never had to think about it. In Go, **everything is passed by value by default** — including structs. Pointers are how you opt in to reference semantics. The good news: Go pointers are much simpler than C pointers. No manual memory management, no pointer arithmetic — just addresses.

---

## The Concept & Code

### What Is a Pointer?

A pointer is simply a variable that stores a **memory address** — the address of where another variable lives. That's it.

```go
package main

import "fmt"

func main() {
    // A regular variable
    x := 42

    // A pointer to x — & means "give me the address of x"
    p := &x

    fmt.Println("Value of x:", x)           // 42
    fmt.Println("Address of x:", p)         // 0xc000018070 (some memory address)
    fmt.Println("Value at address p:", *p)  // 42 — * means "dereference: give me the value AT this address"

    // Modifying x through the pointer
    *p = 100 // "set the value at address p to 100"
    fmt.Println("x after *p = 100:", x) // 100 — x changed!
}
```

Two operators. That's the whole system:
- `&variable` — "give me the **address** of this variable" (creates a pointer)
- `*pointer` — "give me the **value at** this address" (dereferences a pointer)

### Pass by Value vs. Pass by Pointer

This is the real reason pointers exist in Go. By default, functions get **copies** of their arguments:

```go
package main

import "fmt"

// Gets a COPY of x — modifying it doesn't affect the caller
func doubleByValue(x int) {
    x = x * 2
    fmt.Println("Inside doubleByValue, x:", x) // 20
}

// Gets a POINTER to x — modifying *p modifies the original
func doubleByPointer(p *int) {
    *p = *p * 2
    fmt.Println("Inside doubleByPointer, *p:", *p) // 20
}

func main() {
    a := 10
    doubleByValue(a)
    fmt.Println("After doubleByValue, a:", a) // 10 — unchanged!

    b := 10
    doubleByPointer(&b) // pass the address of b
    fmt.Println("After doubleByPointer, b:", b) // 20 — changed!
}
```

This is exactly why you saw pointer receivers (`*Rectangle`) in the structs lesson. If a method needs to modify its receiver, it needs a pointer receiver.

### Structs and Pointers

```go
package main

import "fmt"

type User struct {
    Name  string
    Score int
}

// Takes a value — works on a copy, caller's struct is unchanged
func awardPointsByValue(u User, points int) {
    u.Score += points
}

// Takes a pointer — modifies the actual struct
func awardPointsByPointer(u *User, points int) {
    u.Score += points // Go automatically dereferences: (*u).Score += points
}

func main() {
    alice := User{Name: "Alice", Score: 100}

    awardPointsByValue(alice, 50)
    fmt.Println("After value:", alice.Score) // 100 — unchanged

    awardPointsByPointer(&alice, 50)
    fmt.Println("After pointer:", alice.Score) // 150 — changed!

    // Pointer to struct
    bob := &User{Name: "Bob", Score: 200} // bob is *User from the start
    bob.Score += 50 // Go allows dot notation on pointers — no need for (*bob).Score
    fmt.Println("Bob's score:", bob.Score) // 250
}
```

Notice: `bob.Score += 50` works even though `bob` is a `*User`. Go automatically dereferences struct pointers when you use dot notation. You almost never need to write `(*bob).Score` explicitly.

### The `new` Function

`new(T)` allocates memory for a value of type `T`, initializes it to its zero value, and returns a pointer:

```go
package main

import "fmt"

func main() {
    // new() — allocate a zeroed value and return its pointer
    p := new(int)      // *int, pointing to 0
    fmt.Println(*p)    // 0
    *p = 42
    fmt.Println(*p)    // 42

    // More commonly used for structs
    u := new(User) // *User — all fields zeroed
    u.Name = "Charlie"
    u.Score = 50
    fmt.Println(*u) // {Charlie 50}

    // In practice, you'll more often use &StructLiteral{} directly
    u2 := &User{Name: "Dave", Score: 75} // same result as new(), but with initial values
    fmt.Println(u2)  // &{Dave 75}
    fmt.Println(*u2) // {Dave 75}
}

type User struct {
    Name  string
    Score int
}
```

### nil Pointers: The Safe Null

In Go, the zero value of any pointer type is `nil`. You can check for it:

```go
package main

import "fmt"

type Config struct {
    Debug bool
    Port  int
}

func getConfig(useCustom bool) *Config {
    if useCustom {
        return &Config{Debug: true, Port: 9090}
    }
    return nil // no config provided
}

func main() {
    cfg := getConfig(false)

    // Always check for nil before dereferencing!
    if cfg == nil {
        fmt.Println("Using default config")
        // cfg.Debug would PANIC here — nil pointer dereference
    } else {
        fmt.Println("Debug:", cfg.Debug)
    }

    cfg2 := getConfig(true)
    if cfg2 != nil {
        fmt.Println("Custom port:", cfg2.Port) // Custom port: 9090
    }
}
```

A nil pointer dereference (`*nilPtr`) causes a runtime panic — Go's equivalent of a NullPointerException. Always check pointers for nil before using them if there's any chance they could be nil.

### When to Use Pointers: A Simple Decision Tree

```go
package main

import "fmt"

// Rule 1: Use pointers when you need to MODIFY the value in the caller
type Counter struct{ Count int }

func (c *Counter) Increment() { c.Count++ } // pointer — modifies the receiver
func (c Counter) Value() int  { return c.Count } // value — read only

// Rule 2: Use pointers for LARGE structs to avoid copying
// (Even if you don't modify them — copying a 10KB struct on every call is wasteful)
type LargeConfig struct {
    // ... many fields ...
    Name string
}

func processConfig(cfg *LargeConfig) {
    // Read-only, but pointer avoids copying the whole struct
    fmt.Println(cfg.Name)
}

// Rule 3: Use pointers to represent optional/nullable values
type SearchFilter struct {
    MinAge *int // nil means "no minimum age filter"
    MaxAge *int // nil means "no maximum age filter"
}

func main() {
    c := Counter{}
    c.Increment()
    c.Increment()
    fmt.Println(c.Value()) // 2

    minAge := 18
    filter := SearchFilter{
        MinAge: &minAge, // opt in to the filter
        MaxAge: nil,     // no max age filter
    }
    if filter.MinAge != nil {
        fmt.Println("Min age:", *filter.MinAge) // Min age: 18
    }
}
```

**Quick reference:**
- Mutate the value → use pointer
- Large struct (avoid copy) → use pointer  
- Optional value (can be nil) → use pointer
- Small value, no mutation → use value (simpler, safer)

---

## The "Go Superpower"

**Explicit control with garbage collection safety.** Go gives you pointer semantics when you need them, but the garbage collector handles memory deallocation — you never call `free()`. This means you get the performance benefits of pointer manipulation without the memory leak and segfault dangers of C/C++.

Also, Go has **no pointer arithmetic**. You can't do `p++` to move to the next memory location. This eliminates an entire category of security vulnerabilities (buffer overflows) that plague C programs, while keeping pointers useful for what they're good at: shared mutable state and avoiding expensive copies.

```go
package main

import "fmt"

func main() {
    x := 42
    p := &x

    // This is illegal in Go — no pointer arithmetic
    // p++ // compile error: invalid operation: p++

    // You can only dereference and compare pointers
    fmt.Println(*p)   // 42
    fmt.Println(p == &x) // true — same address
}
```

---

## Quick Challenge

1. Write a `swap(a, b *int)` function that swaps the values of two integers using pointers. Verify it works in `main`.
2. Create a `BankAccount` struct with a `Balance float64` field. Write a `Deposit(amount float64)` and `Withdraw(amount float64) error` method using pointer receivers. `Withdraw` should return an error if the balance would go negative.
3. Create a `SearchOptions` struct where `Limit` and `Offset` are `*int` (optional). Write a function that prints "using default limit" if `Limit` is nil, or "limit: X" if it's set.

---
