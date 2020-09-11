To declare an interface, we do it similar to the sample below:

```go
type human interface {
	speak()
}
```

With the above example, any struct that have the `speak()` method is of type `human`. Below is a complete example:

```go
package main

import (
	"fmt"
)

type person struct {
	first string
	last string
}

type secretAgent struct {
	person
	ltk bool
}

func (s secretAgent) speak() {
	fmt.Println("Secret Agent Speaking: ", s.person.first)
}

func (p person) speak() {
	fmt.Println("Person Speaking: ", p.first)
}

type human interface {
	speak()
}

func bar(h human) {
	fmt.Println(h, " is inside bar")
	h.speak()
}

func main() {
	sa1 := secretAgent {
		person: person {
			"James", 
			"Bond",
		},
		ltk: true,
	}
	
	p1 := person {
		first: "Mark",
		last: "Darwin",
	}
	
	bar(sa1)
	bar(p1)
}
```

Result:
```
{{James Bond} true}  is inside bar
Secret Agent Speaking:  James
{Mark Darwin}  is inside bar
Person Speaking:  Mark
```

As can be seen from above, we managed to pass both types to `bar()` that expects `human` type. 

[GoLang Playground Link](https://play.golang.org/p/WttnkRuRyQq)