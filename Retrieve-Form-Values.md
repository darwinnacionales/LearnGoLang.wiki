## Basic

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

## More Info From Request

index.gohtml
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Input Type Submit</title>
</head>

<body>

    {{ if .Method }} <p>The request method: {{.Method}}</p> {{end}}
    {{ if .Host }} <p>The request host: {{.Host}}</p> {{end}}
    {{ if .ContentLength }} <p>The request ContentLength: {{.ContentLength}}</p> {{end}}

    {{if .URL}}<p>The request URL:</p>
        <ul>
            <li>Scheme: {{.URL.Scheme}}</li>
            <li>Opaque: {{.URL.Opaque}}</li>
            <li>Host: {{.URL.Host}}</li>
            <li>Path: {{.URL.Path}}</li>
            <li>RawPath: {{.URL.RawPath}}</li>
            <li>ForceQuery: {{.URL.ForceQuery}}</li>
            <li>RawQuery: {{.URL.RawQuery}}</li>
            <li>Fragment: {{.URL.Fragment}}</li>
        </ul>
    {{end}}

    {{ if .Header }}
        {{range $k, $v := .Header}}
            <p>{{$k}}</p>
                <ul>
                    {{range $v}}
                        <li>{{.}}</li>
                    {{end}}
                </ul>
        {{end}}
    {{end}}

    {{if .Submissions}} <p><strong>variable names</strong> (identifiers) and <em>values</em>:</p>
        {{ range $key, $value := . }}
            <p><strong>{{$key}}</strong></p>
            <ul>
                {{range $value}}
                    <li><em>{{.}}</em></li>
                {{end}}
            </ul>
        {{end}}
    {{end}}
<form action="/" method="POST">
    <input type="text" name="fname" placeholder="First name" />
    <input type="submit" name="submit-btn" value="Submit" />
</form>
</body>
</html>
```

main.go
```go
package main

import (
	"html/template"
	"log"
	"net/http"
	"net/url"
)

type hotdog int

var tpl *template.Template

func (m hotdog) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	err := r.ParseForm()

	if err != nil {
		log.Fatalln(err)
	}

	data := struct {
		Method string
		URL *url.URL
		Submissions map[string][]string
		Header http.Header
		Host string
		ContentLength int64
	}{
		r.Method,
		r.URL,
		r.Form,
		r.Header,
		r.Host,
		r.ContentLength,
	}

	tpl.ExecuteTemplate(w, "index.gohtml", data)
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

![image](https://user-images.githubusercontent.com/7297625/93559434-4e37dc00-f9b2-11ea-976f-1ba971f1d2c8.png)