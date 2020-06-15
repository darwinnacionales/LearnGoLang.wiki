```go
package main

import (
	"fmt"
	"bufio"
	"strings"
)

func main() {
	lyrics := "Ladies and gents, this is the moment you've waited for\nBeen searchin' in the dark, your sweat soakin' through the floor\nAnd buried in your bones there's an ache that you can't ignore"

	scanner := bufio.NewScanner(strings.NewReader(lyrics))
	
	for scanner.Scan() {
		line := scanner.Text()
		fmt.Println(line)
	}
	
	fmt.Printf("\n-------------------------\n\n")
	
	scanner = bufio.NewScanner(strings.NewReader(lyrics))
	scanner.Split(bufio.ScanWords)
	for scanner.Scan() {
		line := scanner.Text()
		fmt.Println(line)
	}
}
```

Result:
```
Ladies and gents, this is the moment you've waited for
Been searchin' in the dark, your sweat soakin' through the floor
And buried in your bones there's an ache that you can't ignore

-------------------------

Ladies
and
gents,
this
is
the
moment
you've
waited
for
Been
searchin'
in
the
dark,
your
sweat
soakin'
through
the
floor
And
buried
in
your
bones
there's
an
ache
that
you
can't
ignore
```

[GoLang Playground Link](https://play.golang.org/p/IKvuoZ99SHw)

Code Repository Directory: `0029-bufio-scanner`