# Code
In our previous [tutorial](https://github.com/darwinnacionales/LearnGoLang/wiki/Hello-World), we have created a Hello World example. You can also check out this [link](https://github.com/darwinnacionales/LearnGoLang/tree/master/0001-hello-world) for the source code.

As it is just a simple and short code, I'll have paste it below as well for easy reference:
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println("Hello, World!")
}
```

So let's dissect the codes:

## package main
In Go, we group codes by using packages. This allows code reusability. We will discuss more about packages in package section. For the mean time, we need to understand that for Go to know that this should be compiled as an executable program, we need to have a `main` package.

## import
As mentioned above, packages are group of codes with the goal of allowing code reusability. In order to reuse existing codes or packages, we can use the keyword import. From the code above, we have imported the package `fmt`. As per the documentation `fmt` is:
> Package fmt implements formatted I/O with functions analogous to C's printf and scanf.

From the example above, we used it to print "Hello, World" in our console.

The parenthesis allows us to import multiple packages. In case we want to import `math` package, we can do so as follows:

```go
import (
	"fmt"
	"math"
)
```

Another way to do this is to import individually:
```go
import "fmt"
import "math"
```

## func main
Similar to `package main`, which is a special package to let Go know that it is an executable program, we also have `func main`. `package main` should have a `func main`. `func main` is a special function that acts as the entry point of the executable program. This is automatically called when the program is executed so there is no need to explicitly mention it upon execution.

## fmt.Println("Hello, World!")
As mentioned previously, `fmt` is a package that we have imported and it has reusable codes. One of the codes that we can reuse in the package `fmt` is the `Println` function. `Println` function accepts one or more parameters and prints in the console the String representation of the parameters. In our example above, it will print "Hello, World!" in our console.

## One thing to take note
> There must be only one main package and one main function in an executable program.