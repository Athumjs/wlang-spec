# std.fs

Provides functions for reading, writing, and managing files and directories using direct OS syscalls.

```c
import std.fs;
```

## Functions

| Signature                                        | Description                                                                                                       |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| `readf(path: *char): []char`                     | Reads the entire contents of a file into a heap-allocated slice. Returns an empty slice (`ptr == null`) on error. |
| `writef(path: *char, content: []char): bool`     | Creates or truncates a file and writes `content` to it. Returns `true` on success.                                |
| `appendf(path: *char, content: []char): bool`    | Appends `content` to the end of a file, creating it if it does not exist. Returns `true` on success.              |
| `exists(path: *char): bool`                      | Checks whether a file or directory exists at `path`.                                                              |
| `mkdir(path: *char): bool`                       | Creates a new directory at `path` with `0755` permissions. Returns `true` on success.                             |
| `rmfile(path: *char): bool`                      | Deletes the file at `path`. Returns `true` on success.                                                            |
| `rmdir(path: *char): bool`                       | Removes an empty directory at `path`. Returns `true` on success.                                                  |

> All `path` parameters expect null-terminated C strings (`*char`). String literals in Wlang are automatically null-terminated.
> `readf()` allocates memory on the heap for the returned slice (including an extra `\0` terminator). When `res.ptr != null`, the caller is responsible for freeing `res.ptr` using `std.alloc` (see [std.alloc](alloc.md)).

## Example

```c
import std.io;
import std.fs;
import std.alloc;
using std.io;
using std.fs;
using std.alloc;

set main() {
    const path = "example.txt";

    if (writef(path, "Hello from Wlang!\n")) {
        var content = readf(path);
        if (content.ptr != null) {
            print(content);
            free(content.ptr);
        }
        rmfile(path);
    }

    return 0;
}
```
