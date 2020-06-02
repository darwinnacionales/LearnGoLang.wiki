# Basic Implementation
```go
package main

import "fmt"

func main() {
	displayName()
	displaySum(4, 5)
	
	x := multiply(10, 2)
	fmt.Println(x);
	
	name, age := getNameAge()
	fmt.Println(name, age)
}

func displayName() {
	fmt.Println("Darwin")
}

func displaySum(x int, y int) {
	fmt.Println(x + y)
}

func multiply(x int, y int) int {
	return x * y;
}

func getNameAge() (string, int) {
	name := "Brad"
	age := 54
	return name, age
}
```
Result:
```
Darwin
9
20
Brad 54
```

Functions behave similarly with methods or functions in other languages. Just take note that in GoLang, it is always pass-by-value. Also, we can return multiple values from a function. See the sample above.