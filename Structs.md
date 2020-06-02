Structs are collection of data fields with declared data types. So instead of classes, in GoLang we use structs. Below is an example of a struct:

```go
type person struct {
	firstName string
	lastName  string
	age       int
}
```

As you can see from above, we declared three fields and their data types. Below is a full example:

```go
package main

import "fmt"

type person struct {
	firstName string
	lastName  string
	age       int
}

func main() {
	p1 := person{firstName: "Mark", lastName: "Darwin"}
	fmt.Println(p1.firstName, p1.lastName, p1.age)

	p2 := person{"Conan", "O'brien", 43}
	fmt.Println(p2.firstName, p2.lastName, p2.age)

	p3 := new(person)
	p3.firstName = "Tony"
	p3.lastName = "Stark"
	fmt.Println(p3.firstName, p3.lastName, p3.age)
}
```
Result:
```
Mark Darwin 0
Conan O'brien 43
Tony Stark 0
```
[GoLang Playground Link](https://play.golang.org/p/JZ_MA_8Gai9)

Core Repository Directory: `0015-struct`

To initialize a struct, there are few options that we can do. We can specify the field names and the values, skip the field names but the values has to be in order, and lastly by the use of the new keyword.

## Embedded Structs
Embedded structs are structs inside another struct. Let's see the example below:

```go
package main

import "fmt"

type person struct {
	firstName string
	lastName  string
	age       int
}

type employee struct {
	person
	role string
}

func main() {
	p1 := person{firstName: "Mark", lastName: "Darwin"}
	emp1 := employee{p1, "CEO"}

	emp2 := employee{
		person: person{"Conan", "O'brien", 43},
		role:   "CTO"}

	fmt.Println(emp1)
	fmt.Println(emp2)

	fmt.Println(emp1.person.firstName, emp1.role)
}
```
Result:
```
{{Mark Darwin 0} CEO}
{{Conan O'brien 43} CTO}
Mark CEO
```

[GoLang Playground Link](https://play.golang.org/p/S3tsj6CkL2f)

Core Repository Directory: `0015-struct`

## Anonymous Structs

```go
package main

import "fmt"

func main() {
	p1 := struct {
		firstName string
		lastName  string
		age       int
	}{firstName: "Mark", lastName: "Darwin"}

	fmt.Println(p1.firstName, p1.lastName, p1.age)
}
```
Result:
```
Mark Darwin 0
```

[GoLang Playground Link](https://play.golang.org/p/p4mD1s5spZK)

Core Repository Directory: `0015-struct`