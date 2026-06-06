# Goroutines: Concurrency That Doesn't Make You Cry

* **The Goal:** Understand Go's concurrency model — goroutines and channels — and see why it's fundamentally different (and simpler) than Node.js's event loop and async/await.

* **The Node.js Translation:** Node.js handles concurrency with a **single-threaded event loop** — one thing at a time, but non-blocking I/O via callbacks/promises/async-await. Go uses **goroutines** — thousands of lightweight "green threads" that can run truly in parallel on multiple CPU cores. In Node, you work around blocking code. In Go, you embrace concurrency directly. Go's mantra: *"Don't communicate by sharing memory; share memory by communicating."*

---

## The Concept & Code

### Goroutines: The `go` Keyword

A goroutine is a function that runs **concurrently** with other goroutines. Starting one costs almost nothing — goroutines start with ~2KB of stack space (vs. ~2MB for OS threads). You can spawn hundreds of thousands of them:

```go
package main

import (
    "fmt"
    "time"
)

func greet(name string) {
    for i := 0; i < 3; i++ {
        fmt.Printf("Hello, %s! (iteration %d)\n", name, i)
        time.Sleep(100 * time.Millisecond) // simulate some work
    }
}

func main() {
    // Normal function call — blocks until greet() returns
    // greet("Alice")

    // Goroutine — fires off greet() concurrently, returns immediately
    go greet("Alice") // <-- the magic keyword
    go greet("Bob")

    // Problem: main() exits before goroutines finish!
    // We need to wait for them. (Better solutions below — this is just for demo)
    time.Sleep(500 * time.Millisecond)
    fmt.Println("main done")
}
```

The output of `go greet("Alice")` and `go greet("Bob")` will be **interleaved** — the exact order is non-deterministic. That's real concurrency.

### sync.WaitGroup: Waiting for Goroutines

`time.Sleep` is a hack. The proper way to wait for goroutines is `sync.WaitGroup`:

```go
package main

import (
    "fmt"
    "sync"
)

func fetchData(id int, wg *sync.WaitGroup) {
    defer wg.Done() // signal "I'm done" when this function returns
    // Simulate network call
    fmt.Printf("Fetching data for ID %d...\n", id)
    // In real code: result, err := http.Get(url)
    fmt.Printf("Done fetching ID %d\n", id)
}

func main() {
    var wg sync.WaitGroup

    ids := []int{1, 2, 3, 4, 5}

    for _, id := range ids {
        wg.Add(1)           // tell the WaitGroup to expect one more goroutine
        go fetchData(id, &wg) // launch the goroutine
    }

    wg.Wait() // BLOCK here until all goroutines call wg.Done()
    fmt.Println("All fetches complete!")
}
```

This is the Go equivalent of `Promise.all()` — launch N things concurrently, wait for all of them. But without promises, callbacks, or async/await.

### Channels: Goroutines Talking to Each Other

Channels are typed communication pipes between goroutines. You send a value into one end, another goroutine receives it from the other end:

```go
package main

import "fmt"

func sum(nums []int, result chan int) {
    total := 0
    for _, n := range nums {
        total += n
    }
    result <- total // send total into the channel (blocks until someone receives)
}

func main() {
    nums := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
    mid := len(nums) / 2

    // make(chan Type) creates an unbuffered channel
    ch := make(chan int)

    // Compute two halves concurrently
    go sum(nums[:mid], ch) // sum first half
    go sum(nums[mid:], ch) // sum second half

    // Receive both results from the channel (blocks until each send completes)
    x := <-ch // receive first result
    y := <-ch // receive second result

    fmt.Println("Total:", x+y) // 55
}
```

### Buffered Channels

An unbuffered channel blocks the sender until someone receives. A buffered channel has a queue:

```go
package main

import "fmt"

func main() {
    // Buffered channel — can hold up to 3 values before blocking
    ch := make(chan string, 3)

    // These don't block because the buffer isn't full yet
    ch <- "first"
    ch <- "second"
    ch <- "third"
    // ch <- "fourth" // would BLOCK — buffer is full, no receiver

    // Receive them out
    fmt.Println(<-ch) // first
    fmt.Println(<-ch) // second
    fmt.Println(<-ch) // third

    // Range over a channel — reads until it's closed
    jobs := make(chan int, 5)
    for i := 1; i <= 5; i++ {
        jobs <- i
    }
    close(jobs) // signal that no more values will be sent

    for j := range jobs {
        fmt.Println("Processing job:", j)
    }
}
```

### Worker Pool Pattern: Goroutines in Practice

This is one of the most common Go patterns. A fixed number of worker goroutines process a stream of jobs:

```go
package main

import (
    "fmt"
    "sync"
)

func worker(id int, jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
    defer wg.Done()
    for job := range jobs { // reads until jobs channel is closed
        // Simulate processing
        result := job * job // square the number
        fmt.Printf("Worker %d processed job %d → %d\n", id, job, result)
        results <- result
    }
}

func main() {
    const numWorkers = 3
    const numJobs = 9

    jobs := make(chan int, numJobs)
    results := make(chan int, numJobs)
    var wg sync.WaitGroup

    // Start workers
    for i := 1; i <= numWorkers; i++ {
        wg.Add(1)
        go worker(i, jobs, results, &wg)
    }

    // Send all jobs
    for j := 1; j <= numJobs; j++ {
        jobs <- j
    }
    close(jobs) // signal workers that there are no more jobs

    // Wait for workers to finish, then close results
    go func() {
        wg.Wait()
        close(results)
    }()

    // Collect all results
    total := 0
    for r := range results {
        total += r
    }
    fmt.Println("Sum of squares:", total) // 1+4+9+16+25+36+49+64+81 = 285
}
```

### The `select` Statement: Non-blocking Channel Ops

`select` is like a `switch` for channels — it waits for whichever channel is ready first:

```go
package main

import (
    "fmt"
    "time"
)

func slowOperation(ch chan string) {
    time.Sleep(2 * time.Second)
    ch <- "slow result"
}

func main() {
    resultCh := make(chan string, 1)
    timeout := time.After(1 * time.Second) // returns a channel that fires after 1s

    go slowOperation(resultCh)

    // select waits for whichever case is ready first
    select {
    case result := <-resultCh:
        fmt.Println("Got result:", result)
    case <-timeout:
        fmt.Println("Timed out after 1 second!") // this prints — operation is too slow
    }
}
```

### sync.Mutex: Protecting Shared State

When multiple goroutines need to read/write the same data, you need a mutex to prevent race conditions:

```go
package main

import (
    "fmt"
    "sync"
)

type SafeCounter struct {
    mu    sync.Mutex // the mutex
    count int
}

func (c *SafeCounter) Increment() {
    c.mu.Lock()   // acquire the lock — other goroutines block here
    c.count++     // safe to modify now
    c.mu.Unlock() // release the lock
}

func (c *SafeCounter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock() // defer ensures unlock even if we panic
    return c.count
}

func main() {
    counter := &SafeCounter{}
    var wg sync.WaitGroup

    // 1000 goroutines all incrementing the same counter
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            counter.Increment()
        }()
    }

    wg.Wait()
    fmt.Println("Final count:", counter.Value()) // Always 1000 — race-free
}
```

Without the mutex, this would be a **data race** — multiple goroutines reading and writing `count` simultaneously, producing unpredictable results. Run `go run -race main.go` to detect races automatically!

---

## The "Go Superpower"

**True parallelism, built into the language, with zero library dependencies.** In Node.js, to get parallel CPU-bound execution, you need Worker Threads (complex), child processes (heavy), or `cluster` module (only for servers). It's bolted on.

In Go, concurrency is *native*. The `go` keyword, channels, and `sync` are part of the standard library. The Go runtime automatically distributes goroutines across all available CPU cores (`GOMAXPROCS` defaults to the number of cores).

The comparison:

```javascript
// Node.js — you fight the event loop for true parallelism
const { Worker } = require('worker_threads');
// ... complicated setup ...
```

```go
// Go — parallel execution in one line
go doSomething() // that's it
```

And Go has a built-in **race detector**: `go test -race` or `go run -race` automatically detects concurrent memory access issues — something you'd need expensive tools for in other languages.

---

## Quick Challenge

1. Write a function `fetch(url string, ch chan<- string)` that simulates fetching a URL (use `time.Sleep` + a hardcoded result). Launch 5 "fetches" concurrently and collect all results using a channel. Print the results as they arrive.

2. Create a `SafeCache` struct that wraps a `map[string]string` with a `sync.RWMutex` (use `RLock`/`RUnlock` for reads, `Lock`/`Unlock` for writes). Add `Get(key string) (string, bool)` and `Set(key, value string)` methods.

3. Use `select` with a `time.After(500 * time.Millisecond)` timeout to implement a function that either returns a value from a channel or a timeout error — whichever comes first.

---
