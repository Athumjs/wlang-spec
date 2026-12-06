# 5. Expressions

## Primary & Postfix Expressions

The primary expressions are:

+ **Literals:** constant values (e.g., 42, 3.14, 'a', "hello", true).
+ **This:** reference to the current struct instance inside a method (e.g., this.x).
+ **Namespace:** access symbols within an imported module using `::` (e.g., std::io::printl)
+ **Template:** interpolated strings (e.g., $"Value: {x}").
+ **Array:** array literal initialization (e.g., [1, 2, 3]).
+ **Struct:** struct literal initialization (e.g., { x: 10, y: 20 }).
+ **Sizeof:** compile-time size of a type in bytes (e.g., sizeof int).
+ **Identifier:** names referring to variables, constants, or functions (e.g., count).
+ **Grouping:** expressions wrapped in parentheses to override precedence (e.g., (a + b)).

The postfix expressions are:

+ **Call:** invoke a function or method (e.g., sum(10, 20)).
+ **Index:** access an element in an array, slice, or pointer using a zero-based index (e.g., arr[0]).
+ **Member:** access a field or method on a struct, slice, or enum (e.g., person.name, slice.len).

## Unary & Binary Expressions

The unary expressions are:

+ **Cast:** explicit type conversion using the as keyword (e.g., x as long).
+ **Unary:** operations applied to a single operand, including arithmetic negation `-x`, logical NOT `!x`, bitwise NOT `~x`, address-of `&x`, pointer dereference `*ptr`, and prefix/postfix increment/decrement `++x` & `x--`.

The binary expressions are:

+ **Assign:** stores a value into a mutable target using `=` or compound operators `+=`, `-=`, `*=`, `/=`, `%=`, `|=`, `^=`, `&=`, `<<=`, `>>=` associating from right to left.
+ **Logical:** boolean conjunction `&&` and disjunction `||` using short-circuit evaluation (the right operand is not evaluated if the left operand already determines the outcome).
+ **Compare:** relational and equality checks `==`, `!=`, `<`, `<=`, `>`, `>=` that evaluate to a bool result.
+ **Binary:** arithmetic `+`, `-`, `*`, `/`, `%` and bitwise `&`, `|`, `^`, `<<`, `>>` operations between two compatible operands.

## Ternary Expression

A ternary operator evaluates a condition and returns the result of one of two expressions.

```c
condition ? true_expression : false_expression
```

The condition must be of type `bool`, and both expressions must be of the same type.

```c
var max = x > y ? x : y;
```

## Precedence Table

| Precedence | Expression                      |
| ---------- | ------------------------------- |
| 1.         | Primary                         |
| 2.         | Postfix                         |
| 3.         | Unary                           |
| 4.         | Cast                            |
| 5.         | Binary (Asterisk / Slash / Mod) |
| 6.         | Binary (Plus / Minus)           |
| 7.         | Bitwise (Shift)                 |
| 8.         | Bitwise (Xor)                   |
| 9.         | Bitwise (Or)                    |
| 10.        | Compare (Inequality)            |
| 11.        | Compare (Equality)              |
| 12.        | Logical (And)                   |
| 13.        | Logical (Or)                    |
| 14.        | Ternary                         |
| 15.        | Assign                          |
