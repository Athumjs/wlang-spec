# std.mem

Provides low-level, byte-oriented memory manipulation routines.

```c
import std.mem;
```

## Functions

| Signature                                               | Description                                                                                                       |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `memset(dst: *auto, value: int, size: ulong): *auto`    | Fills the first `size` bytes of the memory area pointed to by `dst` with `value as ubyte` and returns `dst`.      |
| `memcpy(dst: *auto, src: *auto, size: ulong): *auto`    | Copies `size` bytes from `src` to `dst` and returns `dst`. The memory areas must not overlap.                    |
| `memmove(dst: *auto, src: *auto, size: ulong): *auto`   | Copies `size` bytes from `src` to `dst` safely even when the source and destination regions overlap.              |
| `memcmp(s1: *auto, s2: *auto, size: ulong): int`        | Compares the first `size` bytes of `s1` and `s2` as unsigned bytes. Returns `0` if equal.                         |
| `memchr(s: *auto, ch: int, size: ulong): *auto`         | Scans the first `size` bytes of `s` for the first occurrence of `ch as ubyte`, returning a pointer or `null`.     |

> Use `memmove()` instead of `memcpy()` whenever the source and destination buffers may overlap in memory.

## Example

```c
import std.io;
import std.mem;
using std.io;
using std.mem;

set main() {
    var buf: char[6];
    memset(&buf[0], 0, 6);
    memcpy(&buf[0], "Hello", 5);

    if (memcmp(&buf[0], "Hello", 5) == 0)
        printl("Buffers match!");

    return 0;
}
```
