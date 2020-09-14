In order to prevent race conditions, we can use Mutex. This will assure that only one process will have access to a resource at a time. See the example below:

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func main() {
	fmt.Println("CPUs: ", runtime.NumCPU())
	fmt.Println("GoRoutines: ", runtime.NumGoroutine())
	counter := 0
	const gs = 10
	
	var wg sync.WaitGroup
	wg.Add(gs)
	
	var mu sync.Mutex
	
	for i := 0; i < gs; i++ {
		go func(i int) {
			mu.Lock()
			v := counter
			
			time.Sleep(time.Second)
			runtime.Gosched()
			v++
			counter = v
			mu.Unlock()
			wg.Done()
			fmt.Println("Done:", i)
		}(i)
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
Done: 9
Done: 4
Done: 0
Done: 1
Done: 2
Done: 3
Done: 7
Done: 8
Done: 5
Done: 6
10
GoRoutines:  1
```

[GoLang Playground Link](https://play.golang.org/p/hReuI6JuOqn)