# Standard Library Overview

The **Wlang Standard Library (`std`)** provides essential systems programming utilities, including console I/O, file system operations, string manipulation, type parsing, command-line arguments, and dynamic memory allocation, built directly on top of OS syscalls and the native runtime (`rtw.o`).

## Importing Modules

Standard library modules are imported using dot notation and can be accessed either via their full namespace path or flattened into the current scope with `using`:

```c
import std.io;

set main() {
    // Explicit namespace access
    std::io::printl("Hello via namespace!");

    // Flattened scope access
    using std.io;
    printl("Hello via using!");
    return 0;
}
```

## Available Modules (`W26`)

| Module | Description |
| :--- | :--- |
| **[`std.io`](io.md)** | Standard console input and output (`stdout` and `stdin`). |
| **[`std.fs`](fs.md)** | File and directory reading, writing, and manipulation. |
| **[`std.string`](string.md)** | Null-terminated C string utilities and the dynamic `StringBuilder` struct. |
| **[`std.type`](type.md)** | Parsing `[]char` slices into integers, floats, and booleans. |
| **[`std.env`](env.md)** | Access to startup environment data such as command-line arguments. |
| **[`std.alloc`](alloc.md)** | Native 16-byte aligned heap memory allocator (`alloc`, `realloc`, `free`) and `null`. |
| **[`std.mem`](mem.md)** | Low-level byte-oriented memory manipulation (`memset`, `memcpy`, `memmove`, `memcmp`, `memchr`). |

## Heap Memory Ownership in `std`

Under the `W26` manual memory model, the following standard library routines allocate memory on the heap and require explicit cleanup by the caller when no longer needed (see [std.alloc](alloc.md)):

* **`std::io::readline()`** ,  Free the returned slice's `.ptr` with `std::alloc::free()`.
* **`std::fs::readf()`** ,  Free the returned slice's `.ptr` with `std::alloc::free()` (when `res.ptr != null`).
* **`std::env::args()`** ,  Free the outer slice array's `.ptr` with `std::alloc::free()`.
* **`std::string::StringBuilder`** ,  Call `.free()` on the builder instance (or free `.as_slice().ptr`).
