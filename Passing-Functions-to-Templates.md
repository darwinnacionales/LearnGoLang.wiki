In order to pass functions to templates, we have to use `FuncMap`. It is map of functions that we want our template to have access to. See sample below:

```go
package main

import (
	"log"
	"os"
	"strings"
	"text/template"
)

var fm = template.FuncMap{
	"uc": strings.ToUpper,
	"ft": firstThree,
}

var tpl *template.Template

func init() {
	tpl = template.Must(template.New("").Funcs(fm).ParseFiles("templates/tpl1.gohtml"))
}

func firstThree(s string) string {
	s = strings.TrimSpace(s)
	s = s[:3]
	return s
}

type product struct {
	ProductName string
	Price       int
}

func main() {
	prod := product{
		ProductName: "iPhone 12",
		Price:       2500,
	}

	err := tpl.ExecuteTemplate(os.Stdout, "tpl1.gohtml", prod)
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
    <h1>Here is my item</h1>
   {{.ProductName}} - {{.Price}}
   {{uc .ProductName}}
   {{ft .ProductName}}
   {{uc (ft .ProductName)}}
</body>
</html>
```

Result:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
</head>
<body>
    <h1>Here is my item</h1>
   iPhone 12 - 2500
   IPHONE 12
   iPh
   IPH
</body>
</html>
```

As can be seen from above, we have set the functions in FuncMap. These functions will then be usable in the gohtml file by using the keys.

Code Repository Directory: `1006-functions-and-templates`