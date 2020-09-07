We can reuse templates within another template by the use of simple commands:

```
{{define "templateName"}}
 ... some code here...
{{end}}
```

To integrate the above template to another template, we do it this way:

```
{{template "templateName"}}
```

To see this in action, look at the sample below. Here is the code structure:

![](https://user-images.githubusercontent.com/7297625/84626659-0f5c3b00-af18-11ea-9570-2fa3dd936d93.png)

main.go
```go
package main

import (
	"log"
	"os"
	"text/template"
)

var tpl *template.Template

func init() {
	tpl = template.Must(template.ParseGlob("templates/*"))
}

func main() {
	err := tpl.ExecuteTemplate(os.Stdout, "tpl1.gohtml", nil)

	if err != nil {
		log.Fatalln(err)
	}
}
```

header.gohtml
```html
{{define "header"}}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
</head>
<body>
{{end}}
```

tpl1.gohtml
```html
{{template "header"}}

<h1> Body here </h1>

{{template "footer"}}
```

footer.gohtml
```html
{{define "footer"}}
</body>
</html>
{{end}}
```

Code Repository Directory: `1008-nested-templates`

## Passing Data to Other Templates

To pass data from `tpl1.gohtml` to `header.gohtml`, we can do so by doing the following:

tpl1.gohtml
```
{{template "header" .}}

<h1> Body here </h1>

{{template "footer"}}
```

header.gohtml
```
{{define "header"}}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World! {{ . }}</title>
</head>
<body>
{{end}}
```