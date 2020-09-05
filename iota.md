`iota` helps in automatically initializing our constants with incrementing values. See it in action below:

```go
package main

import (
	"fmt"
)

const (
	a = iota
	b
	c
)

const (
	d = iota
	e
	f
)


const (
	g = iota + 1
	h
	i
)

func main() {
	fmt.Println(a, b, c)
	fmt.Println(d, e, f)
	fmt.Println(g, h, i)
}
```

Result:
```
0 1 2
0 1 2
1 2 3
```

[GoLang Playground Link](https://play.golang.org/p/pq7LYx_2XNf)