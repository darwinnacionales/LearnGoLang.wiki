# Basic Sorting

```go
package main

import (
	"fmt"
	"sort"
)

func main() {
	xi := []int{5, 9, 1, 0, 4, 2, 8, 3, 6}
	xs := []string{"cranberry", "pineapple", "apple", "blueberry", "orange", "lemon", "grapes"}

	fmt.Println("Unsorted")
	fmt.Println(xi)
	fmt.Println(xs)

	fmt.Println("Sorted")
	sort.Ints(xi)
	sort.Strings(xs)

	fmt.Println(xi)
	fmt.Println(xs)
}
```
Result:
```
Unsorted
[5 9 1 0 4 2 8 3 6]
[cranberry pineapple apple blueberry orange lemon grapes]
Sorted
[0 1 2 3 4 5 6 8 9]
[apple blueberry cranberry grapes lemon orange pineapple]
```

[GoLang Playground Link](https://play.golang.org/p/Ml1oCP1NCyw)

`Code Repository Directory`: `0025-sorting`

In the above example, it is quite simple for native types like int and strings. In the example below, we can see how we can implement a custom sorting.

# Custom Sorting
```go
package main

import (
	"fmt"
	"sort"
)

type person struct {
	first string
	age   int
}

type byAge []person

func (a byAge) Len() int           { return len(a) }
func (a byAge) Swap(i, j int)      { a[i], a[j] = a[j], a[i] }
func (a byAge) Less(i, j int) bool { return a[i].age < a[j].age }

type byName []person

func (a byName) Len() int           { return len(a) }
func (a byName) Swap(i, j int)      { a[i], a[j] = a[j], a[i] }
func (a byName) Less(i, j int) bool { return a[i].first < a[j].first }

func main() {
	p1 := person{"Mark", 14}
	p2 := person{"Darwin", 25}
	p3 := person{"Jacoco", 7}
	p4 := person{"Pikachu", 18}
	p5 := person{"Ola", 2}

	people := []person{p1, p2, p3, p4, p5}

	fmt.Println("Original:", people)

	sort.Sort(byAge(people))

	fmt.Println("By Age Sorting: ", people)

	sort.Sort(byName(people))
	fmt.Println("By Name Sorting: ", people)
}
```
Result:
```
Original: [{Mark 14} {Darwin 25} {Jacoco 7} {Pikachu 18} {Ola 2}]
By Age Sorting:  [{Ola 2} {Jacoco 7} {Mark 14} {Pikachu 18} {Darwin 25}]
By Name Sorting:  [{Darwin 25} {Jacoco 7} {Mark 14} {Ola 2} {Pikachu 18}]
```

[GoLang Playground Link](https://play.golang.org/p/9UNGjzYjh0n)

`Code Repository Directory`: `0026-customsorting`

The `Sort` function in package `sort`, accepts an interface. See this [link](https://golang.org/pkg/sort/#Sort). In this case, we need to make sure that `byAge` and `byName` implements `sort.Sort`. And to that, we implement the functions `Len()`, `Swap()`, and `Less()`. We also add our logic in these functions.