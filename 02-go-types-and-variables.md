# Taming the Type System: No More `undefined is not a function`

* **The Goal:** Understand Go's static type system, variable declaration styles, zero values, and why explicit types make your code dramatically more predictable than JavaScript.

* **The Node.js Translation:** JavaScript has `let`, `const`, and `var` — all dynamic. Go has `var` and `:=` — both static. The mental shift: in JS you ask "what type is this right now?". In Go, every variable has *exactly one type, forever*, and you know it at a glance.

---

## The Concept & Code

### Declaring Variables: Two Flavors

```go
package main

import "fmt"

func main() {
    // Style 1: var keyword — explicit type, like TypeScript
    var name string = "Gopher"
    var age int = 5
    var isAwesome bool = true

    // Style 2: Short declaration — := lets the compiler infer the type
    // This is what you'll use 90% of the time (only works inside functions)
    city := "San Francisco"
    score := 9.5 // inferred as float64
    active := false

    fmt.Println(name, age, isAwesome, city, score, active)

    // var without a value — uses the "zero value" (more on this below)
    var count int    // count = 0
    var message string // message = ""
    var flag bool    // flag = false
    fmt.Println(count, message, flag)

    // Declare multiple variables at once
    var (
        host string = "localhost"
        port int    = 8080
    )
    fmt.Printf("Server: %s:%d\n", host, port)
}
```

**The `:=` shorthand** is syntactic sugar — `x := 42` is identical to `var x int = 42`. Use `:=` inside functions (which is basically everywhere), use `var` at the package level.

### Go's Core Types

```go
package main

import "fmt"

func main() {
    // --- Integers ---
    var i int = 42       // platform-dependent size (64-bit on modern systems)
    var i8 int8 = 127    // -128 to 127
    var i32 int32 = 2147483647
    var i64 int64 = 9223372036854775807
    var u uint = 42      // unsigned (no negatives)

    // In practice you'll mostly use int
    count := 100 // inferred as int
    fmt.Println(i, i8, i32, i64, u, count)

    // --- Floats ---
    pi := 3.14159       // inferred as float64
    var f32 float32 = 3.14 // less precision, less common
    fmt.Println(pi, f32)

    // --- Strings ---
    greeting := "Hello, Gopher!"
    multiline := `This is a
    raw string literal
    like JS template literals but without ${}` // backtick = raw string
    fmt.Println(greeting)
    fmt.Println(multiline)

    // Strings are immutable byte slices under the hood
    fmt.Println("Length:", len(greeting)) // 14 bytes (ASCII chars = 1 byte each)

    // --- Booleans ---
    isReady := true
    isDone := false
    fmt.Println(isReady, isDone, isReady && !isDone)

    // --- byte and rune ---
    var b byte = 'A'    // byte = uint8, used for raw ASCII bytes
    var r rune = '🐹'   // rune = int32, used for Unicode code points
    fmt.Printf("byte: %c (%d), rune: %c (%d)\n", b, b, r, r)
}
```

### The Zero Value: Go's Hidden Safety Net

This is one of the most Go-specific concepts. In JavaScript:

```javascript
let count;
console.log(count); // undefined — a bug waiting to happen
```

In Go, **every type has a zero value** — a sensible default that's assigned automatically:

```go
package main

import "fmt"

func main() {
    var i int       // 0
    var f float64   // 0.0
    var b bool      // false
    var s string    // "" (empty string, NOT nil, NOT undefined)
    var p *int      // nil (pointer with no address)

    fmt.Printf("int: %d\n", i)
    fmt.Printf("float64: %f\n", f)
    fmt.Printf("bool: %t\n", b)
    fmt.Printf("string: %q\n", s) // %q shows quotes around string
    fmt.Printf("pointer: %v\n", p)
}
```

Zero values mean you can *always* safely use a variable right after declaring it. No more `Cannot read property 'x' of undefined`.

### Type Conversions: No Magic, No Coercion

JavaScript will quietly convert between types, often in horrifying ways (`"5" + 3 = "53"`). Go refuses to do this. All conversions are **explicit**:

```go
package main

import "fmt"

func main() {
    var i int = 42
    var f float64 = float64(i) // explicit conversion — no implicit casting
    var u uint = uint(f)

    fmt.Println(i, f, u)

    // String conversions need the strconv package
    // (not just string(42) — that gives you the Unicode character!)
    age := 25
    // ageStr := string(age)  // WRONG: gives you the rune at code point 25
    // Use fmt.Sprintf or strconv instead:
    ageStr := fmt.Sprintf("%d", age) // "25"
    fmt.Printf("Type of ageStr: %T, value: %s\n", ageStr, ageStr)

    // Parse string to int
    // (We'll cover error handling in lesson 3)
    import_strconv_example := "100"
    _ = import_strconv_example // we'll use strconv.Atoi() in lesson 3
}
```

> `%T` in `fmt.Printf` prints the type of a variable — super useful for debugging.

### Constants: Immutable at Compile Time

```go
package main

import "fmt"

// Package-level constants
const MaxConnections = 100
const AppName = "MyGinAPI"
const Pi = 3.14159265358979

// iota: Go's built-in constant enumerator
type Direction int

const (
    North Direction = iota // 0
    East                   // 1
    South                  // 2
    West                   // 3
)

type Status int

const (
    StatusPending Status = iota + 1 // 1
    StatusActive                    // 2
    StatusInactive                  // 3
)

func main() {
    fmt.Println(MaxConnections, AppName, Pi)
    fmt.Println("Directions:", North, East, South, West)
    fmt.Println("Statuses:", StatusPending, StatusActive, StatusInactive)

    // Constants are untyped until used — they adapt to context
    const BigNumber = 1000000000000 // fine as a constant
    var x int64 = BigNumber         // fits into int64
    fmt.Println(x)
}
```

`iota` is like an auto-incrementing enum counter. It resets to 0 in every new `const` block. No more `const NORTH = 0; const EAST = 1;` — just `iota`.

---

## The "Go Superpower"

**Compile-time type safety with zero runtime overhead.** Every type mismatch is caught before your program runs:

```go
package main

func main() {
    var name string = "Gopher"
    var count int = 5

    // This won't compile:
    // count = name // cannot use name (type string) as type int

    // This won't compile either:
    // result := count + name // mismatched types int and string

    // You must be explicit:
    _ = name  // suppress unused variable error for this demo
    _ = count
}
```

Compare this to TypeScript: TS types are erased at compile time and exist only as a development tool. Go's types exist at **runtime** and influence actual memory layout, performance, and code generation. They're not just hints — they're the language.

---

## Quick Challenge

1. Declare a `var` block with these package-level variables: `AppVersion string`, `MaxUsers int`, `DebugMode bool`. Give them values and print them in `main`.
2. Use `iota` to create an enum called `LogLevel` with values `DEBUG`, `INFO`, `WARN`, `ERROR`.
3. Try assigning a `float64` to an `int` variable without converting — watch the compiler refuse. Then fix it with an explicit conversion.

---
