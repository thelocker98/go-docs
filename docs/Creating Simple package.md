When creating a simple go app there are a few things that need to be included first. The first thing that has to be done is a folder created for the project. A simple folder can be created with `mkdir go_project`. Next you have to go into that folder and run `go init mod` to initialize the go project and give the project a location:

```bash linenums="1"
cd go_project
go init mod "package name or github url for package location"
```

Now it is time of create the first file. This file can be called what ever you want.

```bash
touch app.go
```

Inside this file we can create a simple hello world:
```go title="app.go" linenums="1"
package main

// Importing the fmt package, which provides formatted I/O functions
import (
	"fmt"
)

// The main function serves as the entry point of the Go application.
// Execution starts here when the program runs.
func main() {
	// Print "Hello World" to the console.
	// fmt.Println is a built-in function that outputs text followed by a newline.
	fmt.Println("Hello World")
}
```