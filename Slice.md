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

# Appending and Deleting
Appends are very simple in GoLang. However, deletion is not as straightforward. You need to use append in order to delete. You can see from the code below. 

```go
package main

import "fmt"

func main() {
	// original array
	x := []int{1, 2, 3}
	y := []int{7, 8, 9}
	fmt.Println("x: ", x)

	// Appending values
	x = append(x, 4, 5, 6)
	fmt.Println("x: ", x)

	// Appending a slice
	x = append(x, y...)
	fmt.Println("x: ", x)

	// Deletion
	x = append(x[:2], x[4:]...)
	fmt.Println("x: ", x)
}
```
Result:
```
x:  [1 2 3]
x:  [1 2 3 4 5 6]
x:  [1 2 3 4 5 6 7 8 9]
x:  [1 2 5 6 7 8 9]
```

To append, you just need to use the `append` keyword and pass the parameters. Take note that it should be of the same type. If you want to append another slice or array, you need to use the `...` similar to the code below:
```go
x = append(x, y...)
```

Deletion on the other hand requires us to specify the range we want to keep in order to delete the range we want to delete:
In order to delete values from index 2 to 3, we do it as follows:
```go
x = append(x[:2], x[4:]...)
```
[GoLang Playground Link](https://play.golang.org/p/MWn1lMI-DLP)

Code Repository Directory: `0013-slice`

# Dynamic Arrays
In other programming languages, like Java, we have ArrayList. When we declare an ArrayList, Java will automatically assign a capacity for it. Once the length reaches that capacity, it will double the size. In Go, we use the `make` function to create a dynamic array. See example below:

```go
package main

import "fmt"

func main() {
	x := make([]int, 2, 3)
	fmt.Printf("Contents: %v | Length: %d | Capacity: %d\n", x, len(x), cap(x))

	x = append(x, 1)
	fmt.Printf("Contents: %v | Length: %d | Capacity: %d\n", x, len(x), cap(x))

	x = append(x, 2)
	fmt.Printf("Contents: %v | Length: %d | Capacity: %d\n", x, len(x), cap(x))

	x = append(x, 3, 4)
	fmt.Printf("Contents: %v | Length: %d | Capacity: %d\n", x, len(x), cap(x))

	x = append(x, 5)
	fmt.Printf("Contents: %v | Length: %d | Capacity: %d\n", x, len(x), cap(x))
}
```
Result:
```
Contents: [0 0] | Length: 2 | Capacity: 3
Contents: [0 0 1] | Length: 3 | Capacity: 3
Contents: [0 0 1 2] | Length: 4 | Capacity: 6
Contents: [0 0 1 2 3 4] | Length: 6 | Capacity: 6
Contents: [0 0 1 2 3 4 5] | Length: 7 | Capacity: 12
```

In the example above, we have used a small number for the capacity in order to demonstrate how capacity is automatically adjusted. Ideally, you would set a capacity with the size that you are expecting your array to grow to. This will make it more efficient. Remember that resizing an array requires copying all of the contents.