Array behavior in GoLang is the same as in other languages. Only the syntax differs. See example below:

```go
package main

import "fmt"

func main() {
	var x [6]int
	y := [5]int{1, 2, 3, 4, 5}

	// Display contents of array
	fmt.Println("x:", x)
	fmt.Println("y:", y)

	// Update by index
	x[3] = 42
	fmt.Println("Updated x:", x)

	// Display length
	fmt.Println("Length of x:", len(x))
}
```
Result:
```
x: [0 0 0 0 0 0]
y: [1 2 3 4 5]
Updated x: [0 0 0 42 0 0]
Length of x: 6
```

[GoLang Playground Link](https://play.golang.org/p/TaGbMocHxc2)

Code Repository Directory: `0012-array`

# Declaration and Initialization
```go
var x [6]int
y := [5]int{1, 2, 3, 4, 5}
```

# Update 
```go
x[3] = 42
```

# Get Length
```go
len(x)
```