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

# Numbers

* Discuss the use of backticks for String
* Check the data type by the use of `fmt.Printf("%T\n, variable)`