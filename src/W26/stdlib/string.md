# std.string

Provides low-level null-terminated string utilities and a dynamic `StringBuilder` struct for constructing strings at runtime.

```c
import std.string;
```

## Functions

| Signature                                         | Description                                                                                                |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `strlen(str: *char): ulong`                       | Returns the length of a null-terminated string, excluding the `\0` terminator.                             |
| `strcmp(s1: *char, s2: *char): int`               | Compares two null-terminated strings lexicographically. Returns `0` if equal.                              |
| `strncmp(s1: *char, s2: *char, size: ulong): int` | Compares up to `size` bytes of two strings lexicographically. Returns `0` if equal.                        |
| `strchr(str: *char, ch: int): *char`              | Returns a pointer to the first occurrence of `ch` in `str`, or `null` if not found.                        |
| `strcpy(dst: *char, src: *char): *char`           | Copies the null-terminated string `src` (including `\0`) into `dst` and returns `dst`.                     |
| `strcat(dst: *char, src: *char): *char`           | Appends the null-terminated string `src` to the end of `dst` and returns `dst`.                            |

## Structs

### `StringBuilder`

A heap-allocated, dynamically growing buffer used to build strings incrementally.

| Method                                          | Description                                                                           |
| ----------------------------------------------- | ------------------------------------------------------------------------------------- |
| `new(): StringBuilder`                          | Initializes a new `StringBuilder` with an initial heap capacity of 32 bytes.          |
| `append(str: *char): void`                      | Appends a null-terminated string to the buffer.                                       |
| `append_schar(value: []char): void`             | Appends a `[]char` slice to the buffer.                                               |
| `append_char(ch: char): void`                   | Appends a single `char` to the buffer.                                                |
| `append_int(value: long): void`                 | Formats and appends a signed 64-bit integer.                                          |
| `append_uint(value: ulong): void`               | Formats and appends an unsigned 64-bit integer.                                       |
| `append_float(value: double, precision: int): void` | Formats and appends a floating-point number with the given decimal `precision`.   |
| `append_bool(value: bool): void`                | Appends `"true"` or `"false"`.                                                        |
| `as_slice(): []char`                            | Returns a `[]char` view over the builder's internal buffer without copying.           |
| `free(): void`                                  | Releases the underlying heap buffer and resets the builder.                           |

> `StringBuilder` allocates memory on the heap. Always call `.free()` (or free the returned slice's `.ptr`) when finished to prevent memory leaks.

## Example

```c
import std.io;
import std.string;
using std.io;
using std.string;

set main() {
    var sb = StringBuilder.new();
    sb.append("User: ");
    sb.append_schar("Carlos");
    sb.append(" | Age: ");
    sb.append_int(39);

    printl(sb.as_slice());
    sb.free();
    return 0;
}
```
