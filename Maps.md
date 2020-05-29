Map just like any other programming languages is a key-value pair. This means that we have a key that we use to easily find our data in O(1) time complexity. So if we add (3, "three") in the map, we will search for this data with the use of the key which in this case is `3`. This is faster way than traversing a list just to find one data.

```go
package main

import "fmt"

func main() {
	// Key - type string
	// Value - type int
	m := map[string]int{
		"one": 1,
		"two": 2,
	}

	fmt.Println(m)

	// Accessing data
	fmt.Println("Result of looking for one", m["one"])
	fmt.Println("Result of looking for two", m["two"])
	fmt.Println("Result of looking for three", m["three"])

	// Checking if item exists
	val, isExisting := m["one"]
	fmt.Println(val, isExisting)

	if val, isExisting := m["two"]; isExisting {
		fmt.Printf("%d exists\n", val)
	}

	// Add item in map
	m["three"] = 3
	fmt.Println("Result of looking for three after adding it", m["three"], "\n\n")

	// Loop through map
	for k, v := range m {
		fmt.Println(k, v)
	}

	// Delete item from map
	delete(m, "three")
	fmt.Println(m)
}
```
Result:
```
map[one:1 two:2]
Result of looking for one 1
Result of looking for two 2
Result of looking for three 0
1 true
2 exists
Result of looking for three after adding it 3
one 1
two 2
three 3
map[one:1 two:2]
```

[GoLang Playground Link](https://play.golang.org/p/poZDWnDUfTn)

Code Repository Directory: `0014-map`

# Initialization and declaration
```go
        m := map[string]int{
		"one": 1,
		"two": 2,
	}
```

From the sample above, you can see that we can initialize the map with values already. Also, we have to declare the type of the key and value. The key type here is string while the value type is int.

# Accessing and Checking Existence of Data
```go
        // Accessing data
	fmt.Println("Result of looking for one", m["one"])
	fmt.Println("Result of looking for two", m["two"])
	fmt.Println("Result of looking for three", m["three"])

	// Checking if item exists
	val, isExisting := m["one"]
	fmt.Println(val, isExisting)

	if val, isExisting := m["two"]; isExisting {
		fmt.Printf("%d exists\n", val)
	}
```

Two access a data, you just need to provide the key. If the item is not existing, it will provide the zero value of the type of the value. In this case, `three` is not existing. As a result, the value that is returned is `0` because the type of the value is int.

Accessing a value also returns a boolean. The result is `true` if the item is found. Otherwise, the result is `false`. We can use this in order to check whether the returned value is actually existing or a zero value.

# Adding and Deleting Item in the Map
To add an item, we just need to use the syntax below:
```go
m["three"] = 3
```
where `three` is the key and `3` is the value.

To delete, we use the function `delete()` that accepts the map and the key.
```go
delete(m, "three")
```

# Iterating through all the items
We use the same `range` keyword as iterating in an array:
```go
        for k, v := range m {
		fmt.Println(k, v)
	}
```