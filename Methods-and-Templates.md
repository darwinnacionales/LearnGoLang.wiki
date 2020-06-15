Here is how we can call methods from templates:

```go
package main

import (
	"log"
	"os"
	"text/template"
	"time"
)

var tpl *template.Template

type person struct {
	Name        string
	YearOfBirth int
}

func (p person) GetCurrentAge() int {
	currentTime := time.Now()
	return currentTime.Year() - p.YearOfBirth
}

func (p person) TakesArgs(x int) int {
	return 5 + x
}

func init() {
	tpl = template.Must(template.ParseFiles("tpl.gohtml"))
}

func main() {
	p := person{
		"Darwin", 1995,
	}

	err := tpl.ExecuteTemplate(os.Stdout, "tpl.gohtml", p)

	if err != nil {
		log.Fatalln(err)
	}
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
</head>
<body>
    <h1>Hey, {{.Name}}</h1>
    Your current age is: {{.GetCurrentAge}}
    Adding 5 to Year of Birth: {{.YearOfBirth | .TakesArgs}}
</body>
</html>
```

Code Repository Directory: `1009-methods-and-templates`