# std.io

Provides functions for standard input and output via the console.

```c
import std.io;
```

## Functions

| Signature                   | Description                                          |
| --------------------------- | ---------------------------------------------------- |
| `print(str: []char): void`  | Writes a string slice to standard output (`stdout`). |
| `printl(str: []char): void` | Writes a string slice followed by a newline (`\n`).  |
| `readline(): []char`        | Reads a line of text from standard input (`stdin`).  |
| `read(buf: []char): long`   | Reads up to `buf.len` bytes from standard input (`stdin`) into `buf` and returns the number of bytes read. |

> `readline()` allocates memory on the heap for the returned slice; the caller is responsible for freeing the returned slice's `.ptr` when it is no longer needed (see [std.alloc](alloc.md)).

## Example

```c
import std.io;
import std.alloc;
using std.io;
using std.alloc;

set main() {
    printl("Enter your name:");
    var name = readline();
    printl($"Hello, {name}!");
    free(name.ptr);
    return 0;
}
```
