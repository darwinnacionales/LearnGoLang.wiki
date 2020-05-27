The concept of loops in GoLang is pretty similar to other programming languages. GoLang has also introduced few things to simplify coding. Below is an example:

```go
package main

import "fmt"

func main() {
	fmt.Println("-------- Basic For Loop --------------")

	// For Loop
	for i := 0; i < 5; i++ {
		fmt.Println(i)
	}

	fmt.Println("-------- Break and Continue --------------")

	// Break and continue
	for i := 0; i < 10; i++ {
		if i <= 3 {
			continue
		}

		if i >= 7 {
			break
		}
		fmt.Println(i)
	}

	fmt.Println("-------- While Loop in GoLang --------------")

	// while equivalent
	x := 2
	for x < 10 {
		fmt.Println(x)
		x *= 2
	}

	fmt.Println("---------- Infinite Loop ------------")

	// Inifinite loop
	y := 1
	for {
		if y > 10 {
			break
		}
		fmt.Println(y)
		y *= 2
	}
}
```

[GoLang Playground Link](https://play.golang.org/p/c0U4DqKwvtD)

Code Repository Directory: `0009-forloop`

Let's break down the above codes by parts.

# Basic For Loop
If you notice from the code above, the for loop has almost similar syntax to other languages. It has the initialization, the condition, the increments:

```go
        for i := 0; i < 5; i++ {
		fmt.Println(i)
	}
```
**Result:**
```
0
1
2
3
4
```

# Break and Continue
`break` and `continue` behave the same way as in other programming languages as well. `break` will leave or break the loop. While `continue` will stop processing the next lines in the loop and proceed on the next iteration

```go
        for i := 0; i < 10; i++ {
		if i <= 3 {
			continue
		}

		if i >= 7 {
			break
		}
		fmt.Println(i)
	}
```
**Result:**
```
4
5
6
```

# While Loop
Apparently, there is no while loop in GoLang. But we have an equivalent of it by using the syntax below:

```go
        x := 2
	for x < 10 {
		fmt.Println(x)
		x *= 2
	}
```
**Result:**
```
2
4
8
```

# Infinite Loop
It's not really an infinite loop but more like a loop with no initialization or conditions. It will run forever unless any condition inside the loop breaks it.

```go
        y := 1
	for {
		if y > 10 {
			break
		}
		fmt.Println(y)
		y *= 2
	}
```
**Result:**
```
1
2
4
8
```