main.go

```go
package main

import (
	"fmt"
	"net/http"
)

type hotdog int

func (m hotdog) ServeHTTP(rw http.ResponseWriter, r *http.Request) {
	rw.Header().Set("Darwin-Key", "This is from Darwin")
	rw.Header().Set("Content-Type", "text/html; charset=utf-8")

	fmt.Fprintln(rw, "<h1>Any code you want in this func</h1>")
}

func main() {
	var d hotdog
	http.ListenAndServe(":8080", d)
}
```

Result:

![image](https://user-images.githubusercontent.com/7297625/93560062-c6eb6800-f9b3-11ea-80a2-65cf00a5bb5a.png)
