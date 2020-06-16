We can set the limit of how long we can keep the connection open. See the example below:

```go
package main

import (
	"bufio"
	"fmt"
	"log"
	"net"
	"time"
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

		go handle(conn)
	}
}

func handle(conn net.Conn) {
	err := conn.SetDeadline(time.Now().Add(time.Second * 10))
	if err != nil {
		log.Fatalln(err)
	}

	scanner := bufio.NewScanner(conn)

	for scanner.Scan() {
		ln := scanner.Text()
		fmt.Println(ln)
		fmt.Fprintf(conn, "I received %v\n", ln)
	}
	defer conn.Close()

	fmt.Println("Code got here")
}
```

`conn.SetDeadline(time.Now().Add(time.Second * 10))` this line sets the time limit to 10 seconds. After 10 seconds, the connection will be closed.

Code Repository Directory: `1012-tcp-deadline`

To test: 
1) Open your terminal and run `nc localhost 8080`.
2) Type few words and press enter
3) Do step 2 multiple times

After ten seconds, the connection will be closed.