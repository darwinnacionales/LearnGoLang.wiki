`encoding/json` allows us to transform our data into JSON format or vice versa. See the codes below:

```go
package main

import (
	"encoding/json"
	"fmt"
)

type person struct {
	First string `json:"firstName"`
	Last  string `json:"lastName"`
	Age   int    `json:"age"`
}

func main() {
	p1 := person{
		First: "Mark",
		Last:  "Darwin",
		Age:   12,
	}

	p2 := person{
		First: "Woohooo",
		Last:  "Hehe",
		Age:   33,
	}

	people := []person{p1, p2}

	fmt.Println("Original:", people)

	bs, err := json.Marshal(people)
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println("JSON Format:", string(bs))

	var convertedPeople []person

	err = json.Unmarshal(bs, &convertedPeople)

	if err == nil {
		fmt.Println("Back to Original: ", convertedPeople)
	}
}
```
Result:
```
Original: [{Mark Darwin 12} {Woohooo Hehe 33}]
JSON Format: [{"firstName":"Mark","lastName":"Darwin","age":12},{"firstName":"Woohooo","lastName":"Hehe","age":33}]
Back to Original:  [{Mark Darwin 12} {Woohooo Hehe 33}]
```

[GoLang Playground Link](https://play.golang.org/p/Y4-uXuIOscn)

Code Repository Directory: `0024-jsonmarshal`

> **Take note:** it is important that the first letter of each field is in uppercase. This implies that the fields are `public` and will make it available to be used in `json.Marshal` and `json.Unmarshal`.

> The additional text `json:"firstName"` specifies the field name that will be displayed for the resulting JSON.