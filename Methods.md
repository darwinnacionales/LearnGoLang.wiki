Methods are functions that are tagged to a struct. The struct will have access to this function by the use of the dot operator. See the example below:

```go
package main

import "fmt"

type person struct {
	name string
	age  int
}

func (p person) displayAgeAfterNYears(n int) {
	fmt.Printf("%v is %d years old after %d years.", p.name, p.age+n, n)
}

func main() {
	p1 := person{name: "Omar", age: 17}
	p1.displayAgeAfterNYears(23)
}
```
Result:
```
Omar is 40 years old after 23 years.
```

[GoLang PlayGround Link](https://play.golang.org/p/sHglUgErjfs)

Code Repository Directory: `0019-methods`