[GoLang Playground Link](https://play.golang.org/p/UpAhcGQ1EEv)

The `var` keyword is also used to declare variables. You may check the `0003-var-keyword` directory for the source code.

```go
package main

import "fmt"

// Global variable
var z = 40
var w int = 30

func main() {
	// Local Variable
	var x = 15
	var y int = 20

	fmt.Println(w, x, y, z)

	// Reassigning value to z
	z = 90

	// Local variable is given preference over global variable
	w := 70

	fmt.Println(w, x, y, z)

	displayGlobalVariables()
}

func displayGlobalVariables() {
	fmt.Println(w, z)
}
```

# Declaration and Initialization
Similar to shorthand operators, we can declare and initialize variables using the `var` keyword.

Shorthand: 

`x := 15`

Using var keyword: 

`var x = 15`

We can also explicitly specify the type:

`var y int = 20`

# Global Variables
Using `var` keyword, we can declare global variables. This means that the variable is available for all functions inside the package. We'll discuss further about scope in later sections.

In order for a variable to be a global variable, it has to be declared outside a function. From the code above `z` and `w` are global variables. Therefore we can use it inside the `main` function and `displayGlobalVariables` function. If we try to access `x` and `y` in `displayGlobalVariables` function, it will be a compilation error.

## Important Notes
* Shorthand declaration cannot be used to declare a global variable
* We can declare a variable without initializing its value. The variable will have a default value which is called `zero value` in Go. If we declare:

`var y int`

the value of `y` will be `0` by default. You may refer to this [link](https://golang.org/ref/spec#The_zero_value) for the default values for different types.

From the [documentation](https://golang.org/ref/spec#The_zero_value):
> Each element of such a variable or value is set to the zero value for its type: false for booleans, 0 for numeric types, "" for strings, and nil for pointers, functions, interfaces, slices, channels, and maps.