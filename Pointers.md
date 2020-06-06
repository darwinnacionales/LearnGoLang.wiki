In GoLang, we have established that everything is pass-by-value. So what if we want to pass-by-reference? Then we can use Pointers for that. See the example below:

```go
package main

import "fmt"

func main() {
	a := 42
	b := &a
	fmt.Println(a, "with address", b)

	fmt.Println("Original value is", *b)

	*b = 900
	fmt.Println("a is now updated to", a)

	fmt.Println("--------------------------")

	x := 0
	fmt.Println("Value of x is:", x)
	updateValue(&x)
	fmt.Println("New value of x is:", x)
}

func updateValue(y *int) {
	*y = 35
}
```
Result:
```
42 with address 0xc00002c008
Original value is 42
a is now updated to 900
--------------------------
Value of x is: 0
New value of x is: 35
```

[GoLang Playground Link](https://play.golang.org/p/E55a-owYfOO)

Code Repository Directory: `0023-pointers`

### Explanation
The `&` symbol is used to get the address of a variable. The `*` symbol is used to convert the address to its reference. So from the example above, `*b` is saying that we are going to assign `900` to the address `0xc00002c008`. The variable in that address is `a`. So in effect, we are assigning `900` to `a`.
