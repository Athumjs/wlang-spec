# std.env

Provides access to process environment data, such as command-line arguments passed at startup.

```c
import std.env;
```

## Functions

| Signature             | Description                                                                                                       |
| --------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `args(): [][]char`    | Returns a slice containing all command-line arguments as `[]char` slices, starting with the executable path.      |

> `args()` allocates a heap buffer for the outer `[][]char` slice array, while each inner `[]char` points directly to the underlying OS argument strings without copying them. Call `free(argv.ptr)` when the slice array is no longer needed (see [std.alloc](alloc.md)).

## Example

```c
import std.io;
import std.env;
import std.alloc;
using std.io;
using std.env;
using std.alloc;

set main() {
    var argv = args();

    for (var i: ulong = 0; i < argv.len; i++)
        printl($"arg[{i}]: {argv[i]}");

    free(argv.ptr);
    return 0;
}
```
