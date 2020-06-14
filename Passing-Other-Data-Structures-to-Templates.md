# Slices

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
	arr := []string{"Mark", "Darwin", "Chester", "Sam"}

	err := tpl.ExecuteTemplate(os.Stdout, "tpl1.gohtml", arr)
	if err != nil {
		log.Fatalln(err)
	}

	fmt.Printf("\n\n------------------\n\n")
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
    <h1>Here is one way</h1>
    <ul>
        {{ range . }}
            <li>{{ . }}</li>
        {{ end }}
    </ul>

    <h1>Here is another way</h1>
    <ul>
        {{ range $index, $element := . }}
            <li>{{$index}} - {{$element}}</li>
        {{ end }}
    </ul>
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
    <h1>Here is one way</h1>
    <ul>
        
            <li>Mark</li>
        
            <li>Darwin</li>
        
            <li>Chester</li>
        
            <li>Sam</li>
        
    </ul>

    <h1>Here is another way</h1>
    <ul>
        
            <li>0 - Mark</li>
        
            <li>1 - Darwin</li>
        
            <li>2 - Chester</li>
        
            <li>3 - Sam</li>
        
    </ul>
</body>
</html>

------------------
```

Code Repository Directory: `1003-slices-and-templates`

# Maps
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
	m := map[string]string{
		"1": "one",
		"2": "two",
		"3": "three",
		"4": "four",
	}

	err := tpl.ExecuteTemplate(os.Stdout, "tpl1.gohtml", m)
	if err != nil {
		log.Fatalln(err)
	}

	fmt.Printf("\n\n------------------\n\n")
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
    <h1>Here is one way</h1>
    <ul>
        {{ range . }}
            <li>{{ . }}</li>
        {{ end }}
    </ul>

    <h1>Here is another way</h1>
    <ul>
        {{ range $key, $value := . }}
            <li>{{$key}} - {{$value}}</li>
        {{ end }}
    </ul>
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
    <h1>Here is one way</h1>
    <ul>
        
            <li>one</li>
        
            <li>two</li>
        
            <li>three</li>
        
            <li>four</li>
        
    </ul>

    <h1>Here is another way</h1>
    <ul>
        
            <li>1 - one</li>
        
            <li>2 - two</li>
        
            <li>3 - three</li>
        
            <li>4 - four</li>
        
    </ul>
</body>
</html>

------------------
```

Code Repository Directory: `1004-maps-and-templates`

# Structs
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

type product struct {
	ProductName string
	Price       int
}

func main() {
	p := product{
		ProductName: "Galaxy Note 20",
		Price:       1599,
	}

	err := tpl.ExecuteTemplate(os.Stdout, "tpl1.gohtml", p)
	if err != nil {
		log.Fatalln(err)
	}

	fmt.Printf("\n\n------------------\n\n")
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
   Galaxy Note 20 - 1599
</body>
</html>

------------------
```

Code Repository Directory: `1005-structs-and-templates`