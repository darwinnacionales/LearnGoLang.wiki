As per the documentation:
Package atomic provides low-level atomic memory primitives useful for implementing synchronization algorithms.

This is another way in handling race conditions for primitive types. See example below:

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"sync/atomic"
)

func main() {
	fmt.Println("CPUs: ", runtime.NumCPU())
	fmt.Println("GoRoutines: ", runtime.NumGoroutine())
	
	var counter int64
	
	const gs = 10
	
	var wg sync.WaitGroup
	wg.Add(gs)

	
	for i := 0; i < gs; i++ {
		go func() {
			atomic.AddInt64(&counter, 1)
			runtime.Gosched()
			fmt.Println("Counter:", atomic.LoadInt64(&counter))
			
			wg.Done()
		}()
		fmt.Println("Goroutines:", runtime.NumGoroutine())
	}
	
	wg.Wait()
	
	fmt.Println(counter)
	fmt.Println("GoRoutines: ", runtime.NumGoroutine())
}
```
Result:
```
CPUs:  8
GoRoutines:  1
Goroutines: 2
Goroutines: 3
Goroutines: 4
Goroutines: 5
Goroutines: 6
Goroutines: 7
Goroutines: 8
Goroutines: 9
Goroutines: 10
Goroutines: 11
Counter: 5
Counter: 1
Counter: 6
Counter: 4
Counter: 8
Counter: 2
Counter: 9
Counter: 3
Counter: 10
Counter: 7
10
GoRoutines:  1
```

[GoLang Playground Link](https://play.golang.org/p/Th9fi_KMutw)