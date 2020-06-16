# Client

```go
package main

import (
	"fmt"
	"net"
)

func main() {
	conn, err := net.Dial("tcp", "localhost:8080")
	if err != nil {
		panic(err)
	}

	defer conn.Close()

	fmt.Fprintln(conn, "Heyy from client")
}
````

# Server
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

To test:
1) Open two terminals (one in server directory and one in client directory)
2) Run `main.go` in server directory
3) Run `main.go` in client directory

Code Repository Directory: `1013-Client-to-Server`

# Key Point
`net.Dial()` establishes the connection to a server. In this case, we are connecting to `localhost:8080`.