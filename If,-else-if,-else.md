For some reason, we have discussed loops first before conditional statements. But anyway, here's an example of an if else condition:

```go
package main

import "fmt"

func main() {
	for i := 0; i <= 10; i++ {
		if i == 0 || i == 1 {
			fmt.Print("zero or one")
		} else if i == 2 {
			fmt.Print("two")
		} else if i == 3 {
			fmt.Print("three")
		} else if i <= 6 {
			fmt.Print(i)
		} else {
			fmt.Print("More than 6")
		}

		fmt.Print(" ")

		if i%2 == 0 {
			fmt.Println(" even")
		} else {
			fmt.Println(" odd")
		}
	}
}
```
Result:
```
zero or one  even
zero or one  odd
two  even
three  odd
4  even
5  odd
6  even
More than 6  odd
More than 6  even
More than 6  odd
More than 6  even
```

[GoLang Playground Link](https://play.golang.org/p/7M1icFwBzfQ)

Code Repository Directory: `0010-ifelse`

# If-Else-If-Else

From the code above, we can see that the behavior is similar to other programming languages. We can use `||` and `&&` as well. I don't think any further explanation is needed. 😝 