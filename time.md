Formatting time is special in GoLang. Let's take a look at the example below:

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	t := time.Now()
	fmt.Println(t)
	
	tf := t.Format(time.Kitchen)
	fmt.Println(tf)
	
	// For custom format, we use the following as reference:
	// 01/02 03:04:05PM '06 -0700
	
	fmt.Println(t.Format("2006-01-02"))
	
	fmt.Println(t.Format("January 2, 2006"))
	
	fmt.Println(t.Format("January 2, 2006 03:04:05PM"))
}
```
Result:
```
2009-11-10 23:00:00 +0000 UTC m=+0.000000001
11:00PM
2009-11-10
November 10, 2009
November 10, 2009 11:00:00PM
```

[GoLang Playground Link](https://play.golang.org/p/6RH8xWjj2pp)

Code Repository Directory: `0028-time`

We need to use the format `01/02 03:04:05PM '06 -0700` as reference  each time we format our date and time. 01 represents the month, 02 represents the date and so on. For constants, we have the following:

```
const (
    ANSIC       = "Mon Jan _2 15:04:05 2006"
    UnixDate    = "Mon Jan _2 15:04:05 MST 2006"
    RubyDate    = "Mon Jan 02 15:04:05 -0700 2006"
    RFC822      = "02 Jan 06 15:04 MST"
    RFC822Z     = "02 Jan 06 15:04 -0700" // RFC822 with numeric zone
    RFC850      = "Monday, 02-Jan-06 15:04:05 MST"
    RFC1123     = "Mon, 02 Jan 2006 15:04:05 MST"
    RFC1123Z    = "Mon, 02 Jan 2006 15:04:05 -0700" // RFC1123 with numeric zone
    RFC3339     = "2006-01-02T15:04:05Z07:00"
    RFC3339Nano = "2006-01-02T15:04:05.999999999Z07:00"
    Kitchen     = "3:04PM"
    // Handy time stamps.
    Stamp      = "Jan _2 15:04:05"
    StampMilli = "Jan _2 15:04:05.000"
    StampMicro = "Jan _2 15:04:05.000000"
    StampNano  = "Jan _2 15:04:05.000000000"
)
```

Here are more details about time package: https://golang.org/pkg/time/