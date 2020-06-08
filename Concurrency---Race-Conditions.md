Race conditions happen if to or more routines or threads updates the same variable. Let's see the example below:

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
)

var x = 0
var wg sync.WaitGroup

func main() {
	wg.Add(1000)

	for i := 0; i < 500; i++ {
		go add1()
		go add1()
	}

	wg.Wait()

	fmt.Println(x)
}

func add1() {
	y := x
	runtime.Gosched()
	y++
	x = y
	wg.Done()

}
```
Result (Run 1):
```
215
```
Result (Run 2):
```
155
```
Result (Run 3):
```
282
```

[GoLang Playground Link](https://play.golang.org/p/9XksmxRsLe-)

Code Repository Directory: `0029-raceconditions`

# Explanation
In a sequential behavior (wherein we don't execute functions in separate threads), we are expecting a result that would equal to 1000 because we just add one each time to `x`. 

However, in this scenario, there are multiple routines or threads updating `x` at the same time. As a result, it gives inconsistent result.

A new function above which we call `Gosched()` is executed to simulate other processes before finally updating x. `Gosched()` informs the scheduler to pause the execution of current routine and switch to another routine.

A simple workaround for this is to use `go run -race main.go` instead of `go run main.go` in running your program. But this is just a temporary solution. We'll cover the proper solution in the next topic.