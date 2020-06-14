We can pass values to templates using the function `ExecuteTemplate`. See the example below:

`main.go`
```go
package main

import (
	"fmt"
	"log"
	"os"
	"text/template"
)

var tpl *template.Template

func init() {
	tpl = template.Must(template.ParseGlob("templates/*.gohtml"))
}

func main() {
	err := tpl.ExecuteTemplate(os.Stdout, "tpl.gohtml", "Darwin")
	if err != nil {
		log.Fatalln(err)
	}

	fmt.Printf("\n\n------------------\n\n")

	err = tpl.ExecuteTemplate(os.Stdout, "tpl2.gohtml", "Mark")
	if err != nil {
		log.Fatalln(err)
	}

	fmt.Printf("\n\n------------------\n\n")
}
```

`tpl.gohtml`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
</head>
<body>
    <h1>Hello {{.}}</h1>
</body>
</html>
```

`tpl2.gohtml`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
</head>
<body>
    {{ $name := . }}
    <h1>Hello {{$name}}</h1>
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
    <h1>Hello Darwin</h1>
</body>
</html>

------------------

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
</head>
<body>
    
    <h1>Hello Mark</h1>
</body>
</html>

------------------
```

Take note that only one variable can be passed to the template.

Code Repository Directory: `1002-values-and-templates`