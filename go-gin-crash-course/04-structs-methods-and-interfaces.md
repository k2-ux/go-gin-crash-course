# Structs: Classes Without the Drama

* **The Goal:** Learn how Go models data and behavior using structs, methods, and interfaces — without classes, inheritance, or `this` keyword confusion.

* **The Node.js Translation:** A Go `struct` is like a JavaScript `class` — but it only holds data. Methods are defined separately. There's no `extends`, no prototype chain, no `super()`. Instead of inheritance, Go uses **composition** (embedding) and **interfaces** (duck typing, but compile-time verified). If you've ever used TypeScript interfaces, Go interfaces will feel familiar — except they're *implicit*, meaning you never declare that a type "implements" an interface.

---

## The Concept & Code

### Defining Structs

```go
package main

import "fmt"

// A struct is a named collection of fields — like a class body without methods
type User struct {
    ID       int
    Name     string
    Email    string
    IsAdmin  bool
}

// Nested struct
type Address struct {
    Street  string
    City    string
    Country string
}

type Profile struct {
    User    User    // embedded by value
    Address Address // also by value
    Bio     string
}

func main() {
    // Struct literal — positional (fragile, avoid this style)
    u1 := User{1, "Alice", "alice@example.com", true}

    // Struct literal — named fields (preferred, readable, order-independent)
    u2 := User{
        ID:      2,
        Name:    "Bob",
        Email:   "bob@example.com",
        IsAdmin: false,
    }

    // Zero-value struct — unspecified fields get their zero values
    var u3 User // {0, "", "", false}

    fmt.Println(u1)
    fmt.Println(u2)
    fmt.Println(u3)

    // Access fields with dot notation — same as JS
    fmt.Println("User:", u2.Name, "| Admin:", u2.IsAdmin)

    // Modify fields
    u2.IsAdmin = true
    fmt.Println("Updated:", u2.IsAdmin)

    // Nested struct access
    p := Profile{
        User:    u1,
        Address: Address{Street: "123 Go Lane", City: "San Francisco", Country: "US"},
        Bio:     "Go enthusiast",
    }
    fmt.Println(p.User.Name, "lives in", p.Address.City)
}
```

### Methods: Behavior Attached to Structs

In JavaScript, methods live inside a `class`. In Go, methods are defined *outside* the struct — they're just functions with a special **receiver** parameter:

```go
package main

import "fmt"

type Rectangle struct {
    Width  float64
    Height float64
}

// Value receiver — gets a COPY of the Rectangle
// Use when: you don't need to modify the struct, struct is small
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

// Pointer receiver — gets a POINTER to the Rectangle (can modify it)
// Use when: you need to modify the struct, or the struct is large (avoid copying)
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

func (r Rectangle) String() string {
    return fmt.Sprintf("Rectangle(%.1f x %.1f)", r.Width, r.Height)
}

func main() {
    rect := Rectangle{Width: 10, Height: 5}

    fmt.Println("Area:", rect.Area())           // 50
    fmt.Println("Perimeter:", rect.Perimeter()) // 30
    fmt.Println(rect.String())                  // Rectangle(10.0 x 5.0)

    rect.Scale(2) // modifies rect in place — pointer receiver
    fmt.Println("After scaling:", rect.String()) // Rectangle(20.0 x 10.0)

    // Go automatically takes the address when calling a pointer receiver method
    // rect.Scale(2) is automatically (&rect).Scale(2) — no manual & needed
}
```

**Receiver naming convention:** Use a short, 1-2 letter abbreviation of the type name (`r` for Rectangle, `u` for User). Don't use `this` or `self` — that's not idiomatic Go.

### Struct Embedding: Composition Over Inheritance

Go has no inheritance. Instead, you embed one struct inside another to *compose* behavior:

```go
package main

import "fmt"

type Animal struct {
    Name string
}

// Method on Animal
func (a Animal) Speak() string {
    return a.Name + " makes a sound"
}

type Dog struct {
    Animal        // Embedded — not a field name, just the type
    Breed  string
}

// Dog can OVERRIDE Animal's Speak method
func (d Dog) Speak() string {
    return d.Name + " says: Woof!" // d.Name promoted from Animal
}

type ServiceDog struct {
    Dog       // Embed Dog (which already embeds Animal)
    Task string
}

func main() {
    d := Dog{
        Animal: Animal{Name: "Rex"},
        Breed:  "Labrador",
    }

    // Promoted fields — access Animal's Name directly on Dog
    fmt.Println(d.Name)   // Rex (promoted from Animal)
    fmt.Println(d.Breed)  // Labrador
    fmt.Println(d.Speak()) // Rex says: Woof!

    // Access the embedded struct explicitly if needed
    fmt.Println(d.Animal.Speak()) // Rex makes a sound (Animal's version)

    sd := ServiceDog{
        Dog:  d,
        Task: "Guide",
    }
    fmt.Println(sd.Name)   // Rex (promoted two levels up)
    fmt.Println(sd.Task)   // Guide
    fmt.Println(sd.Speak()) // Rex says: Woof! (from Dog)
}
```

### Interfaces: The Crown Jewel of Go's Type System

An interface defines a set of method signatures. Any type that implements those methods *automatically* satisfies the interface — no `implements` keyword needed. This is called **implicit interface satisfaction**:

```go
package main

import (
    "fmt"
    "math"
)

// Define an interface — any type with an Area() float64 method satisfies this
type Shape interface {
    Area() float64
    Perimeter() float64
}

type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

func (c Circle) Perimeter() float64 {
    return 2 * math.Pi * c.Radius
}

type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

// This function accepts ANY type that satisfies the Shape interface
// It doesn't care if it's a Circle, Rectangle, Triangle, or your custom type
func printShapeInfo(s Shape) {
    fmt.Printf("Area: %.2f, Perimeter: %.2f\n", s.Area(), s.Perimeter())
}

func main() {
    c := Circle{Radius: 5}
    r := Rectangle{Width: 4, Height: 6}

    // Both satisfy Shape — no declaration needed
    printShapeInfo(c) // Area: 78.54, Perimeter: 31.42
    printShapeInfo(r) // Area: 24.00, Perimeter: 20.00

    // You can store different types in a []Shape slice
    shapes := []Shape{c, r, Circle{Radius: 3}}
    for _, s := range shapes {
        printShapeInfo(s)
    }
}
```

### The Empty Interface and Type Assertions

`interface{}` (or `any` in modern Go) can hold any value — like `any` in TypeScript or just `*` in JavaScript:

```go
package main

import "fmt"

// Accepts literally anything — use sparingly
func describe(i interface{}) {
    // Type assertion — get the underlying type
    switch v := i.(type) {
    case int:
        fmt.Printf("int: %d\n", v)
    case string:
        fmt.Printf("string: %q\n", v)
    case bool:
        fmt.Printf("bool: %t\n", v)
    default:
        fmt.Printf("unknown type: %T\n", v)
    }
}

func main() {
    describe(42)
    describe("hello")
    describe(true)
    describe(3.14)

    // Direct type assertion (not a switch)
    var i interface{} = "hello"
    s, ok := i.(string) // ok = true if assertion succeeds
    if ok {
        fmt.Println("String value:", s)
    }
}
```

---

## The "Go Superpower"

**Interfaces without bureaucracy.** In Java or TypeScript, you write `class Dog implements Animal`. In Go, if your `Dog` struct has the right methods, it *is* an `Animal` — no ceremony. This means you can define interfaces *after* the types that implement them, even in different packages. You can retrofit an interface onto a third-party type without modifying it. This enables incredibly flexible, loosely-coupled code.

The `Stringer` interface from the `fmt` package is the perfect example:

```go
package main

import "fmt"

type User struct {
    Name  string
    Email string
}

// Implement the fmt.Stringer interface — just have a String() string method
// Now fmt.Println knows how to print a User nicely
func (u User) String() string {
    return fmt.Sprintf("User{%s <%s>}", u.Name, u.Email)
}

func main() {
    u := User{Name: "Alice", Email: "alice@example.com"}
    fmt.Println(u) // User{Alice <alice@example.com>}
    // Without String(), this would print: {Alice alice@example.com}
}
```

You never had to tell `fmt.Println` about `User`. It just *discovered* the `String()` method at compile time.

---

## Quick Challenge

1. Create a `Vehicle` interface with methods `Speed() float64` and `FuelType() string`.
2. Implement it with two structs: `Car` (returns `120.0` and `"gasoline"`) and `Bike` (returns `25.0` and `"none"`).
3. Write a `describe(v Vehicle)` function that prints both values, then call it with both types.
4. Add a `String() string` method to your `Car` struct and see how `fmt.Println` picks it up automatically.

---
