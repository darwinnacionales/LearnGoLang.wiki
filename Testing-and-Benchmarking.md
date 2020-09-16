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

## Testing Table
It is also possible to have a list of test scenarios and range through them. See the example below:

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

	type test struct {
		data   []int
		answer int
	}

	tests := []test{
		{[]int{21, 21}, 42},
		{[]int{1, 21}, 22},
		{[]int{3, 5}, 8},
		{[]int{9, 2}, 11},
		{[]int{4, 6, -1}, 9},
		{[]int{4, 6}, 10},
	}

	for _, v := range tests {
		x := mySum(v.data...)
		if x != v.answer {
			t.Error("Expected: ", v.answer, "Got", x)
		}
	}
}
```

Result:
```
ok  	github.com/darwinnacionales/LearnGoLang/0032-testing-table	0.409s
```

## Benchmarking

To run benchmarking, execute the command:
`go test -bench .`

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

	type test struct {
		data   []int
		answer int
	}

	tests := []test{
		{[]int{21, 21}, 42},
		{[]int{1, 21}, 22},
		{[]int{3, 5}, 8},
		{[]int{9, 2}, 11},
		{[]int{4, 6, -1}, 9},
		{[]int{4, 6}, 10},
	}

	for _, v := range tests {
		x := mySum(v.data...)
		if x != v.answer {
			t.Error("Expected: ", v.answer, "Got", x)
		}
	}
}

func BenchmarkMySum(b *testing.B) {
	for i := 0; i < b.N; i++ {
		mySum(1, 2, 3)
	}
}
```

Result:
```
0034-benchmarking % go test -bench .
goos: darwin
goarch: amd64
pkg: github.com/darwinnacionales/LearnGoLang/0034-benchmarking
BenchmarkMySum-8        349592246                3.46 ns/op
PASS
ok      github.com/darwinnacionales/LearnGoLang/0034-benchmarking       1.643s
```