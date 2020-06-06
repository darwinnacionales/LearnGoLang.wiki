`bcrypt` package is used to encrypt and compare passwords with hash. Below is an example:

```go
package main

import (
	"fmt"

	"golang.org/x/crypto/bcrypt"
)

func main() {
	s := `pass123word`

	bs, err := bcrypt.GenerateFromPassword([]byte(s), bcrypt.MinCost)
	if err != nil {
		fmt.Println(err)
	}

	fmt.Println(s)
	fmt.Println(string(bs))

	err = bcrypt.CompareHashAndPassword(bs, []byte("pass123word"))

	if err != nil {
		fmt.Println("Incorrect password")
	} else {
		fmt.Println("Correct Password")
	}
}
```
Result:
```
pass123word
$2a$04$sD3In3WUWrBWOJYpJSH7e.0wWswAcXrphAgI7ASlz4beuA5qWFyXS
Correct Password
```

Code Repository Link: `0027-bcrypt`

Unfortunately, we cannot have this example in GoLang Playground as it does not support bcrypt. Furthermore, if `bcrypt` is not available for you, you need to execute command below to download it:

`go get golang.org/x/crypto/bcrypt`