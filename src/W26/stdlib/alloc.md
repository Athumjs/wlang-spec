# std.alloc

Provides a general-purpose native heap memory allocator, built directly upon the operating system's virtual memory system calls (mmap).

```c
import std.alloc;
```

## Constants

| Constant | Type    | Description                                                    |
| -------- | ------- | -------------------------------------------------------------- |
| `null`   | `*auto` | Represents a null pointer (`0 as *auto`).                      |

## Functions

| Signature                               | Description                                                                                                       |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `alloc(size: ulong): *auto`             | Allocates `size` bytes of 16-byte aligned heap memory and returns a pointer to it. Returns `null` if `size == 0` or allocation fails. |
| `realloc(ptr: *auto, size: ulong): *auto` | Resizes the heap block pointed to by `ptr` to `size` bytes, preserving existing contents.                         |
| `free(ptr: *auto): void`                | Marks the heap block pointed to by `ptr` as free and coalesces adjacent free blocks. No-op if `ptr == null`.      |

> All allocations returned by `alloc()` and `realloc()` are aligned to **16 bytes**. Internally, the allocator requests memory from the OS in 64 KiB (`65536`-byte) chunks and splits/coalesces free blocks automatically.
> Under the `W26` memory model, every non-null pointer returned by `alloc()` or `realloc()` must be explicitly passed to `free()` when no longer needed.

## Example

```c
import std.io;
import std.alloc;
using std.io;
using std.alloc;

set main() {
    var numbers = alloc(3 * sizeof int) as *int;
    if (numbers == null) return 1;

    numbers[0] = 10;
    numbers[1] = 20;
    numbers[2] = 30;

    numbers = realloc(numbers, 4 * sizeof int) as *int;
    numbers[3] = 40;

    printl($"Last element: {numbers[3]}");
    free(numbers);
    return 0;
}
```
