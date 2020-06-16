```go
package main

import (
	"fmt"
	"net/http"
)

type sampleHandler int

func (m sampleHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintln(w, "Test code inside this function")
}

func main() {
	var sh sampleHandler
	http.ListenAndServe(":8080", sh)
}
```

With this simple code, we are able to write a message when we access `http://localhost:8080`. Here is an example:

![](https://user-images.githubusercontent.com/7297625/84750406-cd9dc400-afed-11ea-9829-68688d9bc144.png)