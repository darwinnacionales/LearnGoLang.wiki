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

