Slices are very interesting. It is a contiguous subset of an array and acts as a reference to the original array. If you're familiar with databases, you can also think of arrays as the database tables while slices are views.

Any updates on the slice also updates the original array. As mentioned, this is a reference to the original array. And as a reference, it does not store any additional data.

Let's look at some examples below:

# Basics
```go
package main

import "fmt"

func main() {
	// original array
	origArray := [10]int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}

	fmt.Println("origArray: ", origArray)

	sliceSample1 := origArray[3:7]
	fmt.Println("sliceSample1: ", sliceSample1)

	// Slice Defaults
	sliceSample2 := origArray[:3]
	fmt.Println("sliceSample2: ", sliceSample2)

	sliceSample3 := origArray[8:]
	fmt.Println("sliceSample3: ", sliceSample3)

	// Updates
	sliceSample1[0] = 100
	fmt.Println("Updated sliceSample1: ", sliceSample1)
	fmt.Println("Updated origArray: ", origArray)

	// Length and Capacity
	fmt.Println("Length of sliceSample1:", len(sliceSample1))
	fmt.Println("Capacity of sliceSample1:", cap(sliceSample1))
}
```
Result:
```
origArray:  [1 2 3 4 5 6 7 8 9 10]
sliceSample1:  [4 5 6 7]
sliceSample2:  [1 2 3]
sliceSample3:  [9 10]
Updated sliceSample1:  [100 5 6 7]
Updated origArray:  [1 2 3 100 5 6 7 8 9 10]
Length of sliceSample1: 4
Capacity of sliceSample1: 7
```

[GoLang Playground Link:](https://play.golang.org/p/HcPWNM1njRT)

Code Repository Directory: `0013-slice`

## Declaration and Initialization
To initialize a slice, we use the syntax below:
```go
sliceSample1 := origArray[3:7]
```
This gives a reference to these values `[4 5 6 7]`. Remember that the original array is: `[1 2 3 4 5 6 7 8 9 10]` and we start at index `0`.

We can also skip setting the start or end indices.
```go
        // Slice Defaults
	sliceSample2 := origArray[:3]
	fmt.Println("sliceSample2: ", sliceSample2)

	sliceSample3 := origArray[8:]
	fmt.Println("sliceSample3: ", sliceSample3)
```

## Updating an index
If we update an index of a slice, it will also update the original array.
```
Original Array Values: [1 2 3 4 5 6 7 8 9 10]
Original Slice Values: [4 5 6 7]
```
```go
sliceSample1[0] = 100
```
```
New Array Values: [1 2 3 100 5 6 7 8 9 10]
New Slice Values: [100 5 6 7]
```

## Length and Capacity
Length is the length of an array or slice.
Capacity of a slice is the number of elements in the underlying array, counting from the first element in the slice.

```go
        fmt.Println("Length of sliceSample1:", len(sliceSample1))
	fmt.Println("Capacity of sliceSample1:", cap(sliceSample1))
```

# Loop using For Range
```go
func main() {
	// original array
	origArray := [10]int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}

	for i := range origArray {
		fmt.Println(i, origArray[i])
	}

	fmt.Println("---------------------")

	for i, v := range origArray {
		fmt.Println(i, v)
	}
}
```

[GoLang Playground Link:](https://play.golang.org/p/ob7NVnHw9VX)

Code Repository Directory: `0013-slice`