# std.type

Provides functions for parsing `[]char` string slices into primitive numeric and boolean types.

```c
import std.type;
```

## Functions

| Signature                          | Description                                                                                                       |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `parse_int(str: []char): long`     | Parses a signed 64-bit integer from `str`, skipping leading whitespace and optional `-` sign.                     |
| `parse_uint(str: []char): ulong`   | Parses an unsigned 64-bit integer from `str`, skipping leading whitespace.                                        |
| `parse_float(str: []char): double` | Parses a 64-bit floating-point number (`double`) from `str`, supporting decimal points and leading `-` sign.      |
| `parse_bool(str: []char): bool`    | Parses a boolean from `str`, skipping leading whitespace. Returns `true` if the text starts with `"true"`.        |

> All parsing functions ignore leading whitespace characters (`' '`, `\t`, `\n`, `\r`) and stop reading at the first non-digit character without allocating heap memory.

## Example

```c
import std.io;
import std.type;
using std.io;
using std.type;

set main() {
    var count = parse_int("  -42");
    var price = parse_float("19.99");
    var active = parse_bool("true");

    if (active)
        printl($"Count: {count} | Price: {price:.2}");

    return 0;
}
```
