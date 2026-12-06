# 6. Statements

## Expression & Block Statements

An expression statement is a simple expression terminated by a `;`.

```c
10 + 10;
func();
variable;
```

A block statement is a set of statements enclosed in curly braces.

```c
{
    func();
    if (isAdult) return 1;
    else return 0;
}
```

## Conditional Statements

Conditionals are formed using the `if` keyword, followed by a condition in parentheses, and optionally the `else` keyword.

```c
if (isAdult)
    return 1;
// or
if (isAdult)
    return 1;
else return 0;
```

> The condition must be of type `bool`.

## Loops Statements

There are 3 types of loops: the `for` loop, the `while` loop, and the `do...while` loop.

The `while` loop requires only a `bool` type condition.

```c
var i = 0;
while (i < 10) {
    i++;
}
```

The `do...while` loop also requires a `bool` condition, but unlike the `while` loop, it always executes the first iteration.

```c
var i = 0;
do {
    i++;
} while (i < 10);
```

> Unlike the `for` and `while` loops, the `do...while` loop requires the use of `{}`.

The `for` loop is the most comprehensive, featuring a `bool` condition, an initializer, and an updater.

```c
var index = 0;
for (var i = 0; i < 10; i++) {
    index++;
}
```

## Control Flow

We have 3 flow controls, which are:
+ `break` - immediately terminates the innermost loop and continues execution right after it. 
+ `continue` - interrupts the current iteration and jumps immediately to the next iteration of the innermost loop (in a `for` loop, executing the update expression before testing the condition).
+ `return` - terminates the execution of the current function or method and, if the function is not void, returns the value of the specified expression.
