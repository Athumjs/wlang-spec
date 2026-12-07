# 4. Declarations

## Visibility Modifiers

By default, any declaration can only be called within the file where it was defined (we call this a private declaration); you can also use the `private` keyword to make this explicit.

```c
set sum(x: int, y: int) return x + y;
// or
private set sum(x: int, y: int) return x + y;
```

You can also make declarations public by adding the `public` keyword, so that other files can also call this declaration.

```c
// file.w
public set sum(x: int, y: int) return x + y;
// main.w
import "file";
set main() return file::sum(10, 10);
```

## Variables & Constants

You can create variables using the `var` keyword and there's no need to type them.

```c
var x: int = 10;
// or
var x: auto = 10;
// or
var x = 10;
```

For constants, you use the `const` keyword.

```c
const x: int = 10;
// or
const x: auto = 10;
// or
const x = 10;
```

> Constants cannot have their value changed.

## Functions

You declare functions using the `set` keyword, and functions do not require an explicit return.

```c
set main(): int {
    return 0;
}
// or
set main(): auto {
    return 0;
}
// or
set main() {
    return 0;
}
```

In W, functions do not require `{}`; you can define a function with just a single statement (see [Statements](statements.md)).

```c
set main() return 0;
```

Parameters are defined within the parentheses and must be typed.
> You can type parameters using `auto`, but it is not recommended.

```c
set sum(x: int, y: int) return x + y;
// or
set sum(x: auto, y: auto) return x + y;
```

> If you opt for automatic inference, you will need the `return` keyword, even if it returns `void`.

## Structs

Structs are declared using the `struct` keyword, and their fields must be typed.
> You can also use `auto` to specify the types of struct fields, but it is not recommended.

```c
struct Person {
    name: []char;
    age: int;
}
```

To access a field of a struct, simply create a variable and access it using `.` followed by the field name.

```c
var person: Person = {
    name: "John",
    age: 35
};

const name = person.name;
const age = person.age;
```

Method declarations are the same as functions.
> Methods must come after the fields; there cannot be any fields after the methods.

```c
struct Calculator {
    set add(x: int, y: int) return x + y;
    set sub(x: int, y: int) return x - y;
}
```

Methods are called in the same way as fields.

```c
var calc: Calculator;
const result_add = calc.add(10, 10);
const result_sub = calc.sub(10, 10);
```

In methods, you access the struct's fields and methods using the `this` keyword.

```c
struct Calculator {
    x: int;
    y: int;

    set add() return this.x + this.y;
    set sub() return this.x - this.y;
}
```
Structs can also have private fields and methods (accessible only via `this`).

```c
enum CalculatorType {
    Add,
    Sub
};

struct Calculator {
    private x: int;
    private y: int;

    set setNums(x: int, y: int): void {
        this.x = x;
        this.y = y;
    }

    set operation(type: CalculatorType) {
        if (type == CalculatorType.Add)
            return this.add();
        else return this.sub();
    }

    private set add() return this.x + this.y;
    private set sub() return this.x - this.y;
}
```

## Enums

Enums are declared using the `enum` keyword, and their elements may or may not be assigned an integer value.

```c
enum Color {
    Red = 50,
    Green = 125,
    Blue
}
```

> If an integer value is not provided, it takes the value of the preceding element and adds one. If the first element is not assigned a value, it defaults to 0.

## Extern Declaration

`extern` is used to tell the compiler that a given function or variable comes from external `.o` files.

```c
extern set printf(format: *char, ...);
extern set sum(x: int, y: int);
extern const variable: int;
```

> External functions can have variadic parameters.

## Attributes

By default, functions, global variables, and struct methods are handled with names during compilation to avoid symbol collisions between modules and types. To preserve the exact symbol name in the generated object file (e.g., for C interoperability), use the `@no_mangle` attribute:
> The `main` function is not subject to name mangling.

```c
@no_mangle
public set exported_sum(x: int, y: int): int {
    return x + y;
}
```
