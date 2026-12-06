# 8. Memory Model

## Stack Allocation

Local variables, arrays, structs, and slices are automatically allocated on the stack within the scope where they were created, and are automatically deallocated when the function ends.
> Never return a pointer `&x` or a slice that points to a local variable on the stack, as that memory becomes invalid as soon as the function terminates.

## Heap Allocation & Manual Management

For data whose size is only known at runtime, or which must persist after a function returns, memory must be allocated on the heap (using the native `std.alloc` allocator or external functions such as `malloc`/`free`).
> In revision `W26`, heap management is entirely manual; that is, all allocated memory must be explicitly released by the user to avoid memory leaks.

## Copy Semantics

+ **Primitive Types, Fixed-Size Arrays, and Structs:** These are copied by value (via a shallow or deep copy of their fields) when assigned to another variable or passed as an argument to a function; modifying the copy does not affect the original.
+ **Pointers `*T` and slices `[]T`:** Only the reference is copied (the 8-byte address in a pointer, or the 16-byte ptr + len pair in a slice). They do not duplicate the underlying data, so modifying an element via a copy of a slice changes the original data in memory.
