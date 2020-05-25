Constants in Go are pretty much similar to constants in other programming languages. Constants are variables that have constant value. Meaning that once initialized, the values cannot be replaced any longer.

Below are ways to create constants:

```go
package main

import "fmt"

func main() {
	const num1 int = 1
	const num2 = 2
	
	const (
		num3 = 3
		num4 = 4
	)
	
	fmt.Println(num1, num2, num3, num4)
}

```

[GoLang Playground Link](https://play.golang.org/p/9KHsz9oyQg2)

Code Repository Directory: `0008-constants`