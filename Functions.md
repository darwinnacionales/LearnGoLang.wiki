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
[GoLang Playground Link](https://play.golang.org/p/xMNEbGGfYrU)

Code Repository Directory: `0016-basicfunctions`

Functions behave similarly with methods or functions in other languages. Just take note that in GoLang, it is always pass-by-value. Also, we can return multiple values from a function. See the sample above.

## Pass-by-Value

Just to emphasize that it is pass-by-value, see the example below:

```go
package main

import "fmt"

type person struct {
	name string
}

func main() {
	p1 := person { name: "Jacoco" }
	fmt.Println("Inside main:", p1)
	updateName(p1)
	fmt.Println("Inside main, After Update:", p1)
}

func updateName(p1 person) {
	p1.name = "Camilla"
	fmt.Println("After Update:", p1)
}
```
Result:
```
Inside main: {Jacoco}
After Update: {Camilla}
Inside main, After Update: {Jacoco}
```
[GoLang Playground Link](https://play.golang.org/p/LCJmH1KHkCT)

# Variadic Params
Dynamic number of parameters can also be done in GoLang

```go
package main

import "fmt"

func main() {
	displayNums(1, 2, 3, 4, 5)

        x := []int{10, 11, 12, 13, 14, 15}
	displayNums(x...)
}

func displayNums(x ...int) {
	fmt.Println(x)

	sum := 0
	for _, v := range x {
		sum += v
	}
	fmt.Println("The total is", sum)
}
```
Result:
```
[1 2 3 4 5]
The total is 15
[10 11 12 13 14 15]
The total is 75
```

[GoLang Playground Link](https://play.golang.org/p/cZyu7MVnT4F)

Code Repository Directory: `0017-variadicparams`

# Defer
Defer waits until the end of the calling function before executing the called function
```go
package main

import "fmt"

func main() {
	defer func1()
	func2()
        fmt.Println("End of main()")
}

func func1() {
	fmt.Println("This is from func1()")
}

func func2() {
	fmt.Println("This is from func2()")
}
```
Result:
```
This is from func2()
End of main()
This is from func1()
```

[GoLang Playground Link](https://play.golang.org/p/OK9uizMOLQ0)

Code Repository Directory: `0018-defer`

# Anonymous Function
```go
package main

import "fmt"

func main() {
	func() {
		fmt.Println("Inside anon func 1")
	}()

	func(x int) {
		fmt.Println("I received:", x)
	}(10)
}
```
Result:
```
Inside anon func 1
I received: 10
```

[GoLang Playground Link](https://play.golang.org/p/DH237T203HJ)

Code Repository Directory: `0020-anonfunc`

# Assign Function to Variable
```go
package main

import "fmt"

func main() {
	func1 := func() {
		fmt.Println("Inside func 1")
	}

	func1()

	func2 := func(x int) {
		fmt.Println("I received:", x)
	}

	func2(75)
}

}
```
Result:
```
Inside func 1
I received: 75
```

[GoLang Playground Link](https://play.golang.org/p/mFDVZrx8qmS)

Code Repository Directory: `0021-assignfunc`

# Returning a function

Result:
```go
package main

import "fmt"

func main() {
	funcRef := sample()
	y := funcRef()
	fmt.Println(y)

	addRef := add()
	x := addRef(5, 3)
	fmt.Println(x)
}

func sample() func() int {
	return func() int {
		return 28
	}
}

func add() func(a int, b int) int {
	return func(a int, b int) int {
		return a + b
	}
}
```
```
28
8
```

[GoLang Playground Link](https://play.golang.org/p/qXm3v0z67D6)

Code Repository Directory: `0022-returnfunc`