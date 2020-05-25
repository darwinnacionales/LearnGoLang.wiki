[GoLang Playground Link](https://play.golang.org/p/0nLKKq_1NMG)

We can declare variables in Go without having to explicitly mention its variable type. We'll explore later the variable types in later sections. You can refer to this `0002-shorthand-declaration` directory in our repository for the source code.

As the codes are also quite short, I have pasted it below as well for easy reference:

```go
package main

import "fmt"

func main() {
	// Shorthand Declaration
	x := 5
	y := 3
	fmt.Println("Value of x is: ", x)

	z := x + y
	fmt.Println("Value of z is: ", z)

	name := "Darwin"
	fmt.Println("Value of name is: ", name)

	// Assigning a new value
	z = 5
	fmt.Println("New value of z is: ", z)

	name = "Pogi"
	fmt.Println("New value of name is: ", name)

	// Multiple variables of the same type
	multi1, multi2, multi3 := 100, 200, 300
	fmt.Println("Multi Same Types: ", multi1, multi2, multi3)

	// Multiple variables of different types
	multi4, multi5, multi6 := 400, "five hundred", 600
	fmt.Println("Multi Different Types: ", multi4, multi5, multi6)
}
```

# Single Declaration
We can use the syntax below to declare a variable. Its type is automatically decided by the compiler.
```go
x := 5
y := 3
z := x + y
name := "Darwin"
```

In the code above, we are assigning `5` to `x`, `3` to `y`, the sum of `x` and `y` to `z`, and `Darwin` to `name`.

# Multiple Declarations
We can also declare and initialize multiple variables in one line using the syntax below:

`multi1, multi2, multi3 := 100, 200, 300`

`100` will be assigned to `multi1`, `200` to `multi2`, and `300` to `multi3`.


Different types can be done as well in one line:

`multi4, multi5, multi6 := 400, "five hundred", 600`

# Assigning a New Value
To assign a new value to an already existing variable, we should only use `=` and not `:=`. Otherwise, it will be a compilation error.

Valid:
```go
x := 5
x = 2
```

Invalid:
```go
x := 5
x := 2
```

## Important Points
* A variable that is declared must be used. Otherwise, it will be a compilation error.
* Go is a strongly typed language. If a variable is initially defined as an `int`, we cannot assign a `string` value to it.

Invalid:
```go
x := 5
x = "Darwin"
```