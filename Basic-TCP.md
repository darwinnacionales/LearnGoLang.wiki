```go
package main

import (
	"fmt"
	"io"
	"log"
	"net"
)

func main() {
	li, err := net.Listen("tcp", ":8080")
	if err != nil {
		log.Panic(err)
	}
	defer li.Close()

	for {
		conn, err := li.Accept()
		if err != nil {
			log.Println(err)
		}

		io.WriteString(conn, "\nHello from TCP\n")
		fmt.Fprintln(conn, "How is your day?")
		fmt.Fprintf(conn, "%v", "Well, I hope!")

		conn.Close()
	}
}
```

The code example above can be tested by using `telnet` or `nc` in MacOS. Here is how to test it in MacOS:

1. Open Terminal
2. Execute the following command:
`nc localhost 8080`

## Explanation
`net.Listen` creates a listener and listens at port `8080`. If there is any connection, it will accept and send the messages.

`li.Accept()` is blocking and will wait for a connection before it proceeds in executing the next lines. The next lines are different ways of sending a message to the client.