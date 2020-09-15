Channels are the pipes that connect concurrent goroutines. You can send values into channels from one goroutine and receive those values into another goroutine.

See a simple example below:

```go
package main

import "fmt"

func main() {
	c := make(chan int)

	go func() {
		c <- 42
	}()

	a := (<-c)

	fmt.Println(a)
}
```

Result:
```
42
```

[GoLang Playground Link](https://play.golang.org/p/4yj3uoQUInu)

## Unidirectional Channels
Channels can be unidirectional by doing the following:

```go
package main

import "fmt"

func main() {
	c := make(chan int)
	cr := make(<-chan int) // receive
	cs := make(chan<- int) // send

	fmt.Printf("c\t%T\n", c)
	fmt.Printf("cr\t%T\n", cr)
	fmt.Printf("cs\t%T\n", cs)

	// send
	go foo(c)

	// receive
	bar(c)

	fmt.Println("Will exit")
}

func foo(c chan<- int) {
	c <- 42
}

func bar(c <-chan int) {
	fmt.Println(<-c)
}
```

Result:
```
c	chan int
cr	<-chan int
cs	chan<- int
42
Will exit
```

[GoLang Playground Link](https://play.golang.org/p/EhRlo5iQqJU)

## Range
It is possible to range through all the values coming in to a channel until it is closed. See it in action below:

```go
package main

import "fmt"

func main() {
	c := make(chan int)
	// send
	go foo(c)

	// receive
	for v := range c {
		fmt.Println(v)
	}

	fmt.Println("Will exit")
}

func foo(c chan int) {
	for i := 0; i < 5; i++ {
		c <- i
	}
	
	close(c)
}
```

Result:
```
0
1
2
3
4
Will exit
```

[GoLang Playground Link](https://play.golang.org/p/jXGkvL3Hq1f)

## Select
We can use the `select` command in order to do certain actions depending on the channel we receive a message.

```go
package main

import (
	"fmt"
)

func main() {
	even := make(chan int)
	odd := make(chan int)
	quit := make(chan int)

	go send(even, odd, quit)

	receive(even, odd, quit)

	fmt.Println("About to Exit")
}

func receive(e, o, q <-chan int) {
	for {
		select {
		case v := <-e:
			fmt.Println("from the even channel: ", v)
		case v := <-o:
			fmt.Println("from the odd channel: ", v)
		case v := <-q:
			fmt.Println("from the quit channel: ", v)
			return
		}
	}
}

func send(e, o, q chan<- int) {
	for i := 0; i < 15; i++ {
		if i % 2 == 0 {
			e <- i
		} else {
			o <- i
		}
	}
	
	q <- 0
}
```

Result:
```
from the even channel:  0
from the odd channel:  1
from the even channel:  2
from the odd channel:  3
from the even channel:  4
from the odd channel:  5
from the even channel:  6
from the odd channel:  7
from the even channel:  8
from the odd channel:  9
from the even channel:  10
from the odd channel:  11
from the even channel:  12
from the odd channel:  13
from the even channel:  14
from the quit channel:  0
About to Exit
```

[GoLang Playground Link](https://play.golang.org/p/d2ZicQXadux)