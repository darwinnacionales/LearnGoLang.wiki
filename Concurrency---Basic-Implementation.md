To run a function on a separate thread, we just use the `go` command. See the example below:

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

var wg sync.WaitGroup

func main() {
	fmt.Println("OS\t\t\t", runtime.GOOS)
	fmt.Println("Arch\t\t\t", runtime.GOARCH)
	fmt.Println("CPUs\t\t\t", runtime.NumCPU())
	fmt.Println("Goroutines\t\t", runtime.NumGoroutine())

	wg.Add(2)
	go foo()
	go bar()

	fmt.Println("CPUs\t\t\t", runtime.NumCPU())
	fmt.Println("Goroutines\t\t", runtime.NumGoroutine())
	wg.Wait()
}

func foo() {
	for i := 0; i < 10; i++ {
		fmt.Println("foo:", i)
		time.Sleep(1000)
	}
	wg.Done()
}

func bar() {
	for i := 0; i < 10; i++ {
		fmt.Println("bar:", i)
		time.Sleep(1000)
	}
	wg.Done()
}
```
Result:
```
OS                       windows
Arch                     amd64
CPUs                     8
Goroutines               1
CPUs                     8
Goroutines               3
bar: 0
foo: 0
foo: 1
bar: 1
foo: 2
foo: 3
bar: 2
bar: 3
foo: 4
foo: 5
bar: 4
bar: 5
foo: 6
bar: 6
bar: 7
foo: 7
foo: 8
bar: 8
bar: 9
foo: 9
```

# runtime package
Using the runtime package, we can see details about the machine we are currently using to run the program. It also shows the number of go routines running by issuing the command `runtime.NumGoRoutine()`

# go keyword
If we use the `go` keyword, it will run the statement that we call on a separate thread.

# WaitGroup
In GoLang, if the main function ends, the other routines that are currently running will be killed as well. In this case, we use the WaitGroup. WaitGroup has `Add()` function that will let the WaitGroup know how many `Done()` should it expect before the `Wait()` stops.

[GoLang Playground Link](https://play.golang.org/p/1WfbCZ-bZ1k)

Code Repository Directory: `0028-concurrency`