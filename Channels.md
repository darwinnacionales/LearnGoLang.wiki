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