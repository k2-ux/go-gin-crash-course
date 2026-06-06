# Go Time! Setting Up Your New Favorite Language

* **The Goal:** Install Go, understand the module system, and write your first program — while discovering why the Go compiler is the strictest (and most helpful) teammate you've ever had.

* **The Node.js Translation:** `npm init` → `go mod init`. `node index.js` → `go run main.go`. `package.json` → `go.mod`. The game-changer? Go **compiles to a single static binary** — no runtime, no `node_modules` folder of doom, just one file you can ship anywhere.

---

## The Concept & Code

### Step 1: Install Go

Go to [https://go.dev/dl/](https://go.dev/dl/) and grab the installer for your OS. After installing, crack open your terminal:

```bash
go version
# go version go1.22.0 linux/amd64
```

You also get `go env` which shows your Go environment. The important one is `GOPATH` — where Go caches downloaded modules. Think of it as a global `node_modules` that every project on your machine shares. You rarely need to touch it.

### Step 2: Initialize a Module (aka `npm init`)

```bash
mkdir hello-go && cd hello-go
go mod init hello-go
```

This creates `go.mod` — Go's `package.json`:

```
module hello-go

go 1.22
```

That's it. No 50-field JSON config. Just your module name and Go version.

### Step 3: Your First Go Program

Create a file called `main.go`:

```go
package main // 1. Every executable Go file belongs to package "main"

import "fmt" // 2. Import the "fmt" (format) package for printing

// 3. func main() is THE entry point — the first thing Go runs
func main() {
    fmt.Println("Hello, Gopher!")
}
```

Three things to burn into your brain immediately:

**1. `package main`** — Every Go file starts with a package declaration. Packages are Go's module system. An executable program must be in `package main`.

**2. `import "fmt"`** — Imports are explicit and *used or bust*. If you import a package and don't use it, the compiler refuses to build. No warnings — a hard error. (We'll see why this is great in a moment.)

**3. `func main()`** — The entry point. No `module.exports`, no `app.listen()`. Just this.

### Step 4: Run and Build

```bash
# Like `node main.go` — compiles in memory and runs immediately
go run main.go
# Hello, Gopher!

# Like webpack/tsc — produces a real binary
go build -o hello .

# Ship it, run it, no Node runtime needed
./hello
# Hello, Gopher!
```

The binary `go build` produces is **completely self-contained**. Copy it to any Linux machine (or Windows, or Mac — cross-compiling is built in), and it runs. No `npm install`. No version conflicts. Just the binary.

### The Visibility System (Simpler Than You Think)

In JavaScript you have `export`, `module.exports`, `public`, `private`. Go has... capitalization:

```go
package mypackage

// Capital letter = exported (public) — accessible from other packages
func PublicFunction() string {
    return "anyone can call me"
}

// Lowercase = unexported (private) — only accessible within this package
func privateHelper() string {
    return "package-internal only"
}

// Same rule applies to types, variables, constants — everything
type PublicStruct struct {
    PublicField  string // accessible from outside
    privateField string // package-private
}
```

That's the *entire* visibility system. No keywords. Just case.

### Packages and Imports: The Standard Library is Rich

```go
package main

import (
    "fmt"
    "math/rand"
    "strings"
    "time"
)

func main() {
    // fmt.Println = console.log
    fmt.Println("Hello!")

    // fmt.Printf = template literal printing
    name := "Gopher"
    fmt.Printf("Hello, %s! You are awesome.\n", name)

    // Formatted string without printing (like template literals)
    msg := fmt.Sprintf("Today's lucky number: %d", rand.Intn(100))
    fmt.Println(msg)

    // strings package — like JS string methods, but as functions
    fmt.Println(strings.ToUpper("go is cool"))       // GO IS COOL
    fmt.Println(strings.Contains("hello world", "world")) // true
    fmt.Println(strings.Split("a,b,c", ","))          // [a b c]

    // time package
    fmt.Println("Current time:", time.Now().Format("2006-01-02 15:04:05"))
    // (Yes, Go's reference time is literally Jan 2, 2006 at 3:04:05 PM — quirky but memorable)
}
```

---

## The "Go Superpower"

The compiler is your **immune system**. In JavaScript, typos and type mismatches are runtime surprises — sometimes discovered in production at 3am. The Go compiler catches them *before a single line executes*.

Try this deliberately broken code:

```go
package main

import (
    "fmt"
    "strings" // imported but never used — COMPILE ERROR
)

func main() {
    unusedVar := 42 // declared but not used — COMPILE ERROR
    fmt.Println("Hello!")
}
```

```
./main.go:5:2: "strings" imported and not used
./main.go:9:2: unusedVar declared and not used
```

Not warnings. Hard errors. The compiler is basically saying: *"I refuse to let you ship sloppy code."*

This feels annoying for exactly 10 minutes. Then you realize you've been writing cleaner code without even trying.

---

## Quick Challenge

1. Write `main.go` that prints your name and today's date using `fmt.Sprintf` and `time.Now()`.
2. Import `"strings"` but don't use it — confirm the compiler yells at you.
3. Run `go build -o myapp .` and then `./myapp`. You just compiled a production-ready binary. How big is it? (`ls -lh myapp`)

---
