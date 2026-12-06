# 3. Type System

## Primitive Types

The primitive types are:
| type   | size               |
| ------ | ------------------ |
| byte   | 1 byte (8 bits)    |
| short  | 2 bytes (16 bits)  |
| int    | 4 bytes (32 bits)  |
| long   | 8 bytes (64 bits)  |
| float  | 4 bytes (32 bits)  |
| double | 8 bytes (64 bits)  |
| char   | 1 byte (8 bits)    |
| bool   | 1 byte (8 bits)    |
| void   | 0 bytes (no value) |

> For unsigned types, simply add the `u` prefix before the type (e.g., ubyte, ushort, uint, ulong).

## Typeof

You can obtain the type of any expression using `typeof`.

```c
var x = 10;
var y: typeof x = 20;
var z: typeof 10 + 10 = 20;
```

> Primitive types and `typeof` are not reserved words. You can use these names in your declarations.

## Pointers

In addition to primitive types, you can have pointers that, instead of storing ordinary values, point to a memory address (where those ordinary values are located).
> Pointers are defined with `*` before the type (e.g., *int).
Since pointers are addresses, how do you read or write the value at that address? To do this, you add an `*` to the variable where you want to store the value.
> To obtain the address of any variable, simply call it with an `&` before it (e.g., &x).

```c
var x: int = 10;
var ptr: *int = &x;
*ptr = 20;
```

> Pointers are always 8 bytes (64 bits).

## Arrays

Arrays are nothing more than a row of values of a specific type.
> Arrays are defined using `[N]`, where N is the number of values the array will contain (e.g., int[2]).
Since arrays are row of values, you can retrieve their values simply by calling the variable followed by `[I]`, where I is the index of the value you wish to obtain.
> When declaring an array variable, you do not need to specify the size of the array. To obtain a value, we must start at `0`.

```c
var arr: int[] = [10, 20, 30, 40, 50];
var value: int = arr[0];
```

> Arrays are always `N * sizeof T`, where N is the number of elements in the array and T is the array's type.

## Slices

Abstractly, a slice `[]T` is a lightweight, dynamic view of a contiguous sequence of elements of type T in memory. Unlike a fixed-size array, a slice does not store the elements directly within itself; instead, it holds a reference to where they begin, along with their length at runtime.
> Slices are defined with `[]` before the type (e.g., []char).
Slices are accessed in the same way as arrays: `[I]`, where I is the index of the element.
> To get the number of elements in a slice, simply access the `.len` field (e.g., x.len).

```c
var slice: []char = "Hello World!";
var ch: char = slice[0];
```

> Slices are always 16 bytes (128 bits).

## Structs

Structs are a user-defined type that groups fields, which may be of the same or different types, and associated methods under a single name.
> Structs are defined using the `struct` keyword, followed by a user-provided name and a block containing fields and methods (e.g., struct Example {...}).

```c
import std.io;
using std.io;

struct Person {
    name: []char;
    age: int;

    set showPerson(): void {
        printl($"Hello, {this.name}!\nYou are {this.age} years old");
    }
}

var person: Person = {
    name: "John",
    age: 35
};
```

> Structs are always the sum of the types of their fields, plus padding to ensure proper alignment.
> To learn more about structs, see [Declarations](declarations.md#structs).

## Enums

A user-defined type that groups a set of named integer constants under a single name.
> To define enums, you use the `enum` keyword followed by a user-provided name and a block containing the names of the values (e.g., enum Example {...}).
If you haven't assigned a value, it adds one to the previous value upon identification.
> If no value is assigned to the first item, it counts as 0.

```c
enum Color {
    Red = 100,
    Green = 56,
    Blue
}
```

> Enums are always 4 bytes (32 bits).
> To learn more about enums, see [Declarations](declarations.md#enums).

## Type Inference & Explicit Casting

Wlang features static type inference, so you can safely omit the `: type` part, or you can use the `auto` type, which achieves the same result.
> You cannot omit types for struct fields or parameters.

```c
var x = 10;
var y = [10, 20, 30, 40, 50];
var z = &x;
```

> Except for structs; structs must be typed.
You can also convert one type to another using the `as` keyword.

```c
var x: long = 10;
var y = x as int;
```
