index.gohtml

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Input Type Submit</title>
</head>

<body>
{{ if . }}
<main>
    <p><strong>variable names</strong> (identifiers) and <em>values</em>:</p>
    {{ range $key, $value := . }}
        <p><strong>{{$key}}</strong></p>
        <ul>
            {{range $value}}
            <li><em>{{.}}</em></li>
            {{end}}
        </ul>
    {{end}}
</main>
{{end}}

<form action="/" method="GET">
    <input type="text" name="fname" placeholder="First name" />
    <input type="submit" name="submit-btn" value="Submit" />
</form>
</body>
</html>
```

main.go
```
package main

import (
	"fmt"
	"html/template"
	"log"
	"net/http"
)

type hotdog int

var tpl *template.Template

func (m hotdog) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	err := r.ParseForm()

	if err != nil {
		log.Fatalln(err)
	}

	fmt.Println(r.Form)

	tpl.ExecuteTemplate(w, "index.gohtml", r.Form)
}

func init() {
	tpl = template.Must(template.ParseFiles("./013-Retrieving_Form_Values/index.gohtml"))
}

func main() {
	var d hotdog
	http.ListenAndServe(":8080", d)
}
```

Result:

![image](https://user-images.githubusercontent.com/7297625/93558764-c2718000-f9b0-11ea-80b0-aecdb95b4493.png)
