Tests must
* be in a file that ends with `_test.go`
* be in the same package as the one being tested
* be in a func with a signature `func TestXxx(*testing.T)`

## Basics

main.go
```go
package main

import "fmt"

func main() {
	fmt.Println("2 + 3 = ", mySum(2, 3))
	fmt.Println("4 + 7 = ", mySum(4, 7))
	fmt.Println("5 + 9 = ", mySum(5, 9))
}

func mySum(xi ...int) int {
	sum := 0

	for _, v := range xi {
		sum += v
	}

	return sum
}
```

main_test.go
```go
package main

import "testing"

func TestMySum(t *testing.T) {
	x := mySum(2, 3)
	if x != 5 {
		t.Error("Expected", 5, "Got", x)
	}

	x = mySum(4, 7)
	if x != 11 {
		t.Error("Expected", 11, "Got", x)
	}
}
```

Result:
```
ok  	github.com/darwinnacionales/LearnGoLang/0032-testing	0.335s
```