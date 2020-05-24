# Hello World
Why break the tradition, right? So here's the Hello World for Go Lang.

[Go Playground URL](https://play.golang.org/p/HmnNoBf0p1z)

1. Create a directory.
> In my case, I named it `0001-hello-world` so it will be in sequence and we can easily refer to it in our code repository.
2. Inside this directory, create a file named `helloworld.go`
3. Type in the following codes. We'll get to discuss all of these codes later on.

```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println("Hello, World!")
}
```

4. In your command line (make sure it's in the same directory as your go file), execute the following command:
`go run helloworld.go`

![](https://user-images.githubusercontent.com/7297625/82752053-1f3ba000-9dee-11ea-893f-a9579f4513d4.png)

### Running on the Playground
In case you just want to run the code in Go Playground, you can also do so.
Just visit this [link](https://play.golang.org/).