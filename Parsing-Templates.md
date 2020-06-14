# Basic Parsing
In order to parse templates, we use the package `text/template`. For html templates, we standard file extension is `.gohtml` but other extensions will work as well.

Here is our folder structure:

![Directory Structure](https://user-images.githubusercontent.com/7297625/84587107-fa67a500-ae4e-11ea-94ae-61f79560a1fb.png)

```go
package main

import (
	"fmt"
	"log"
	"os"
	"text/template"
)

func main() {
	tpl, err := template.ParseFiles("tpl.gohtml")
	if err != nil {
		log.Fatalln(err)
	}

	err = tpl.Execute(os.Stdout, nil)
	if err != nil {
		log.Fatalln(err)
	}
	fmt.Printf("\n---------------------------\n\n")

	templates, err := template.ParseFiles("tpl.gohtml", "one.gohtml")
	if err != nil {
		log.Fatalln(err)
	}

	err = templates.ExecuteTemplate(os.Stdout, "one.gohtml", nil)
	if err != nil {
		log.Fatalln(err)
	}
	fmt.Printf("\n---------------------------\n\n")
}
```

Code Repository Directory: `1000-basictemplate`

## `template.ParseFiles`
This function lets us parse or read files. We can pass one or more templates to it. 

## `tpl.Execute`
If we pass only one template, this function is used and it will load the file specified and output it to our specified writer. From the example above, it is the `os.Stdout`.

## `templates.ExecuteTemplate`
This is similar to `tpl.Execute`. Only difference is that we specify which template to execute.

# Loading Templates in `init`
`init` function is executed upon the launch of the program. We may want to load our templates upon launch so we can just use them later on during the execution of the program.

Here is our folder structure:

![Directory Structure](https://user-images.githubusercontent.com/7297625/84587247-191a6b80-ae50-11ea-84c1-779895688cc0.png)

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
	err := tpl.Execute(os.Stdout, nil)
	if err != nil {
		log.Fatalln(err)
	}

	err = tpl.ExecuteTemplate(os.Stdout, "one.gohtml", nil)
	if err != nil {
		log.Fatalln(err)
	}
}
```

Code Repository Directory: `1001-inittemplate`