# Collections: Slices, Maps, and the Power of `range`

* **The Goal:** Master Go's three main collection types — arrays (rare), slices (your bread and butter), and maps (Go's hash tables) — plus the `range` keyword that makes iterating over them elegant.

* **The Node.js Translation:** Go slices ≈ JavaScript arrays (dynamic, ordered). Go maps ≈ JavaScript objects or `Map` (key-value). The important differences: Go collections are **typed** (a `[]string` can only contain strings), and **maps require existence checks** — accessing a missing key doesn't give you `undefined`, it gives you the zero value. That's both safer and potentially confusing if you don't know about it.

---

## The Concept & Code

### Arrays: Fixed-Size, Rarely Used Directly

```go
package main

import "fmt"

func main() {
    // Arrays have a FIXED size that's part of the type
    // [3]int is a different type from [4]int — they are NOT interchangeable
    var primes [5]int
    primes[0] = 2
    primes[1] = 3
    primes[2] = 5
    primes[3] = 7
    primes[4] = 11

    fmt.Println(primes)      // [2 3 5 7 11]
    fmt.Println(len(primes)) // 5

    // Array literal — initialize with values
    weekdays := [7]string{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"}
    fmt.Println(weekdays[0]) // Mon

    // Let the compiler count the size with ...
    squares := [...]int{1, 4, 9, 16, 25}
    fmt.Println(squares) // [1 4 9 16 25]

    // Arrays are VALUE types — copied on assignment
    a := [3]int{1, 2, 3}
    b := a // b is a complete copy of a
    b[0] = 99
    fmt.Println(a[0]) // 1 — unchanged!
    fmt.Println(b[0]) // 99
}
```

In practice, you'll rarely use arrays directly. They're mostly useful as the backing store for... slices.

### Slices: The Real Workhorse

A slice is like a **view** into an underlying array. It's dynamic — it grows automatically when you `append` to it:

```go
package main

import "fmt"

func main() {
    // Slice literal — no size in the brackets
    fruits := []string{"apple", "banana", "cherry"}
    fmt.Println(fruits)       // [apple banana cherry]
    fmt.Println(len(fruits))  // 3 — current number of elements
    fmt.Println(cap(fruits))  // 3 — current capacity of underlying array

    // append — returns a NEW slice (the original might or might not change)
    // IMPORTANT: always reassign — `fruits = append(fruits, ...)`
    fruits = append(fruits, "date")
    fruits = append(fruits, "elderberry", "fig") // append multiple at once
    fmt.Println(fruits) // [apple banana cherry date elderberry fig]
    fmt.Println(len(fruits), cap(fruits)) // len=6, cap=6 (or more — Go doubles capacity)

    // Zero value of a slice is nil (not an empty slice)
    var names []string            // nil slice — len=0, cap=0
    fmt.Println(names == nil)     // true
    names = append(names, "Go")   // append works on nil slices!
    fmt.Println(names)            // [Go]

    // make() — create a slice with a specific length and capacity
    // make([]Type, length, capacity)
    scores := make([]int, 5)       // [0 0 0 0 0] — length 5, cap 5
    scores[0] = 100
    scores[4] = 99
    fmt.Println(scores)            // [100 0 0 0 99]

    // make with separate capacity — useful when you know approximate final size
    buffer := make([]byte, 0, 1024) // len=0, cap=1024 — pre-allocated but empty
    buffer = append(buffer, 'H', 'i')
    fmt.Println(string(buffer)) // Hi
}
```

### Slicing Slices: Powerful Windowing

```go
package main

import "fmt"

func main() {
    nums := []int{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}

    // slice[low:high] — like JS's array.slice(low, high)
    fmt.Println(nums[2:5])  // [2 3 4] — indices 2, 3, 4
    fmt.Println(nums[:3])   // [0 1 2] — from start to index 3 (exclusive)
    fmt.Println(nums[7:])   // [7 8 9] — from index 7 to end
    fmt.Println(nums[:])    // [0 1 2 3 4 5 6 7 8 9] — full slice

    // WARNING: sub-slices SHARE the underlying array
    // Modifying one affects the other
    sub := nums[2:5]  // sub shares memory with nums
    sub[0] = 99
    fmt.Println(nums) // [0 1 99 3 4 5 6 7 8 9] — nums[2] changed!

    // To get an independent copy, use copy()
    original := []int{1, 2, 3, 4, 5}
    copied := make([]int, len(original))
    copy(copied, original)
    copied[0] = 999
    fmt.Println(original[0]) // 1 — unchanged
    fmt.Println(copied[0])   // 999

    // Append slices together with ...
    a := []int{1, 2, 3}
    b := []int{4, 5, 6}
    c := append(a, b...) // ... unpacks b — like JS spread: [...a, ...b]
    fmt.Println(c)        // [1 2 3 4 5 6]
}
```

### The `range` Keyword: Iteration Made Simple

`range` iterates over slices, arrays, maps, strings, and channels. It's like `forEach` + `entries()` in one:

```go
package main

import "fmt"

func main() {
    fruits := []string{"apple", "banana", "cherry"}

    // range over a slice — gives index AND value
    for i, fruit := range fruits {
        fmt.Printf("Index %d: %s\n", i, fruit)
    }
    // Index 0: apple
    // Index 1: banana
    // Index 2: cherry

    // Ignore the index with _
    for _, fruit := range fruits {
        fmt.Println(fruit)
    }

    // Only want the index? Ignore the value
    for i := range fruits {
        fmt.Println("Position:", i)
    }

    // range over a string — iterates over RUNES (Unicode code points)
    for i, ch := range "Hello, 🐹" {
        fmt.Printf("%d: %c\n", i, ch)
    }
    // Note: byte index, not character index — emoji takes 4 bytes

    // range over an integer (Go 1.22+)
    for i := range 5 {
        fmt.Print(i, " ") // 0 1 2 3 4
    }
    fmt.Println()
}
```

### Maps: Go's Hash Tables

```go
package main

import "fmt"

func main() {
    // Map literal — map[KeyType]ValueType
    scores := map[string]int{
        "Alice": 95,
        "Bob":   82,
        "Carol": 91,
    }

    // Read a value
    fmt.Println(scores["Alice"]) // 95
    fmt.Println(scores["Dave"])  // 0 — zero value, NOT an error! This is the gotcha.

    // The two-value form — always use this when unsure if key exists
    score, ok := scores["Dave"]
    if !ok {
        fmt.Println("Dave not found") // this prints
    } else {
        fmt.Println("Dave's score:", score)
    }

    // Add / update
    scores["Dave"] = 78  // add new key
    scores["Alice"] = 98 // update existing key

    // Delete
    delete(scores, "Bob")

    // Check if key exists (comma-ok idiom)
    if _, exists := scores["Bob"]; !exists {
        fmt.Println("Bob was deleted")
    }

    // Iterate over a map — ORDER IS NOT GUARANTEED
    // (Unlike JS objects which are insertion-ordered in modern engines)
    for name, score := range scores {
        fmt.Printf("%s: %d\n", name, score)
    }

    // make() for maps
    lookup := make(map[string][]string) // map of string → slice of strings
    lookup["fruits"] = []string{"apple", "banana"}
    lookup["veggies"] = append(lookup["veggies"], "carrot") // append works on nil slice values
    fmt.Println(lookup)
}
```

### Practical Patterns: Grouping with Maps

```go
package main

import (
    "fmt"
    "sort"
)

type Product struct {
    Name     string
    Category string
    Price    float64
}

func main() {
    products := []Product{
        {"MacBook", "electronics", 1299.99},
        {"Keyboard", "electronics", 89.99},
        {"Desk", "furniture", 450.00},
        {"Chair", "furniture", 299.99},
        {"Go Book", "books", 39.99},
    }

    // Group products by category — common pattern
    byCategory := make(map[string][]Product)
    for _, p := range products {
        byCategory[p.Category] = append(byCategory[p.Category], p)
    }

    // Get sorted category names for deterministic output
    categories := make([]string, 0, len(byCategory))
    for cat := range byCategory {
        categories = append(categories, cat)
    }
    sort.Strings(categories)

    for _, cat := range categories {
        fmt.Printf("\n%s:\n", cat)
        for _, p := range byCategory[cat] {
            fmt.Printf("  - %s ($%.2f)\n", p.Name, p.Price)
        }
    }
}
```

---

## The "Go Superpower"

**Type safety across collections, always.** In JavaScript, nothing stops you from doing:

```javascript
const arr = [1, "two", true, null, {x: 5}]; // totally valid, absolutely chaotic
```

In Go, a `[]int` is *only* integers. Forever. The compiler enforces it. This means:
- No accidental type mixing
- No runtime `typeof` checks before using values
- No "why is this string when I expected a number?" bugs

Also, Go's `append` handling is worth appreciating. You never get an "array index out of bounds" exception when adding elements — you just `append` and Go handles the memory reallocation automatically. The slice grows, the old array is garbage collected, and you move on with your life.

---

## Quick Challenge

1. Write a function `wordCount(s string) map[string]int` that counts how many times each word appears in a string. Use `strings.Fields(s)` to split by whitespace. Test it with `"go is go and go is great"`.
2. Create a slice of integers, then write a function `filter(nums []int, fn func(int) bool) []int` that returns only the numbers for which `fn` returns true. Use it to get all even numbers.
3. Write a function that takes `[]string` and returns a new `[]string` with duplicates removed, preserving order. Use a `map[string]bool` as a "seen" set.

---
