# Boolean
Boolean variable holds an information that can either be `true` or `false`.
```go
	s1 := "word1"
	s2 := "word1"
	s3 := "word2"
	result1 := s1 == s2
	result2 := s1 == s3
	sampleVar := true
	var explicitVar bool = false

	fmt.Println(result1, result2, sampleVar)
	fmt.Printf("%T\n", sampleVar)
	fmt.Println(explicitVar)
```
**Result:**
```
true false true
bool
```

[GoLang Playground Link](https://play.golang.org/p/1tSBB_XCguq)

Code Repo Directory: `0005-boolean`

# String
```go
package main

import "fmt"

func main() {
	// Shorthand
	str1 := "Hello"
	str2 := `
		This is
		a multiline

		string
	`

	// Explicit
	var str3 = "Hello"
	var str4 = `
		This is
		a multiline

		string
	`

	fmt.Println("Value of str1:", str1)
	fmt.Printf("Type of str1: %T\n\n", str1)

	fmt.Println("Value of str2:", str2)
	fmt.Printf("Type of str2: %T\n\n", str2)

	fmt.Println("Value of str3:", str3)
	fmt.Printf("Type of str3: %T\n\n", str3)

	fmt.Println("Value of str4:", str4)
	fmt.Printf("Type of str4: %T\n\n", str4)
}

```
**Result:**
```
Value of str1: Hello
Type of str1: string

Value of str2: 
		This is
		a multiline

		string
	
Type of str2: string

Value of str3: Hello
Type of str3: string

Value of str4: 
		This is
		a multiline

		string
	
Type of str4: string
```
As can be seen from above, we can declare a string with the use of double quotes or backticks. With backticks, it is possible to have special characters such as double quotes within the string and new lines.

[GoLang Playground Link](https://play.golang.org/p/HSf7CmT_9oj)

Code Repo Directory: `0007-string`

# Numbers
Two basic number types are int and float. Here is an example of how to declare and initialize numbers:

```go
package main

import "fmt"

func main() {
	// Shorthand
	num1 := 1
	num2 := 2.56

	// Explicit
	var num3 int = 3
	var num4 float64 = 4.6446

	fmt.Println("num1 value:", num1)
	fmt.Printf("num1 type: %T\n", num1)

	fmt.Println("num2 value:", num2)
	fmt.Printf("num2 type: %T\n", num2)

	fmt.Println("num3 value:", num3)
	fmt.Printf("num3 type: %T\n", num3)

	fmt.Println("num4 value:", num4)
	fmt.Printf("num4 type: %T\n", num4)
}
```
**Result:**
```
num1 value: 1
num1 type: int
num2 value: 2.56
num2 type: float64
num3 value: 3
num3 type: int
num4 value: 4.6446
num4 type: float64
```

There are a lot of other numeric types if you want to be more specific. Some of these are `uint`, `byte`, `complex64`, `int8`, `float32`, and much more. You can refer to this [link](https://golang.org/ref/spec#Numeric_types) for more details.

[GoLang Playground Link](https://play.golang.org/p/scnM4V5TJA-)

Code Repo Directory: `0006-numeric`