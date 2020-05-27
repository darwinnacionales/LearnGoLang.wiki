Compared to other languages, `switch` behaves differently in GoLang.
Let's look at some examples below:

# Example One
```go
func exampleOne() {
	fmt.Println(" ----- Example One: -----")
	switch {
	case 1 == 1:
		fmt.Println("1 is equal to 1")
	case 2 == 2:
		fmt.Println("2 is equal to 2")
	case 3 == 3:
		fmt.Println("3 is equal to 3")
	case 2 == 3:
		fmt.Println("2 is not equal to 3")
	}
	fmt.Println()
}
```
Result:
```
 ----- Example One: -----
1 is equal to 1
```
Here as you can see, we didn't even need to define a variable for `switch` to evaluate. The first case statement that becomes true will executed.

> Interesting fact is that even if the next case is also `true`, it is not evaluated anymore. Here, it only evaluates the first `true` case. In other languages, we also need to have `break` for every case block (depending on the needs). In GoLang, we do not.

# Example Two
```go
func exampleTwo() {
	fmt.Println(" ----- Example Two: -----")
	switch {
	case 1 == 1:
		fmt.Println("1 is equal to 1")
		fallthrough
	case 2 == 2:
		fmt.Println("2 is equal to 2")
	case 3 == 3:
		fmt.Println("3 is equal to 3")
	case 2 == 3:
		fmt.Println("2 is not equal to 3")
	}
	fmt.Println()
}
```
Result:
```
 ----- Example Two: -----
1 is equal to 1
2 is equal to 2
```
In case we want the next case block to be executed as well, we need to add `fallthrough` keyword. 
> Another interesting fact is that even if the next case evaluates to `false` it will still be executed.

# Example Three
```go
func exampleThree() {
	fmt.Println(" ----- Example Three: -----")
	switch {
	case 1 == 1:
		fmt.Println("1 is equal to 1")
		fallthrough
	case 1 == 2:
		fmt.Println("1 is not equal to 2")
	case 3 == 3:
		fmt.Println("3 is equal to 3")
	case 2 == 3:
		fmt.Println("2 is not equal to 3")
	}
	fmt.Println()
}
```
Result:
```
 ----- Example Three: -----
1 is equal to 1
1 is not equal to 2
```
As mentioned in previous example, even if the next case evaluates to `false`, as long as the previous case is executed and has `fallthrough` keyword, it will still be executed.

# Example Four
```go
func exampleFour() {
	fmt.Println(" ----- Example Four: -----")
	switch {
	case 1 == 2:
		fmt.Println("1 is not equal to 2")
	default:
		fmt.Println("Reached default")
	}
	fmt.Println()
}
```
Result:
```
 ----- Example Four: -----
Reached default
```
`default` keyword works the same way as other programming languages. If none of the previous cases are `true`, `default` block will be executed.

# Example Five
```go
func exampleFive() {
	fmt.Println(" ----- Example Five: -----")

	name := "Darwin"

	switch name {
	case "Darwin":
		fmt.Println("Name is Darwin")
	case "Test":
		fmt.Println("Name is Test")
	default:
		fmt.Println("Reached default")
	}
	fmt.Println()
}
```
Result:
```
 ----- Example Five: -----
Name is Darwin
```
In this example we have a name to be evaluated in the `switch` line. This behaves similarly to other programming languages. It will only execute the case block that evaluates to `true`.

# Example Six
```go
func exampleSix() {
	fmt.Println(" ----- Example Six: -----")

	name := "Yehey"

	switch name {
	case "Darwin", "Mark", "Yehey":
		fmt.Println("Name is Darwin")
	case "Test":
		fmt.Println("Name is Test")
	default:
		fmt.Println("Reached default")
	}
	fmt.Println()
}
```
Result:
```
 ----- Example Six: -----
Name is Darwin
```
Our `case` can have multiple possible options. From what you can see above, if the `name` is equal to "Darwin", "Mark", or "Yehey", the case block will be executed.

***

[GoLang Playground Link](https://play.golang.org/p/2gHTT6UAW86)

Code Repository Directory: `0011-switch`

