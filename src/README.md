# The Wlang Programming Language

Welcome to the official documentation and specifications for **Wlang**.

**Wlang** is a compiled systems language that offers the low-level control of C with a modern syntax that will feel familiar to those coming from TypeScript.

> The official compiler for the language is [wl](https://github.com/athumjs/wlang).

---
## Quick Example

```c
import std.io;
using std.io;

struct Person {
    name: []char;
    age: int;
}

set main() {
    var person: Person = {
        name: "John",
        age: 39
    };

    var status = person.age >= 18 ? "adult" : "minor";
    printl($"Hello, {person.name}! You are an {status}.");
    return 0;
}
```
---
## Language Revisions

The W versions are based on the year the update was released and the version number for that year.

> If it is the first update of the year, `W<YY>`; otherwise, `W<YY>.<N>`, where `N` is the version number for that year. (e.g., W26, W26.2, W27)

## How to Read This Book

+ **[Language Specifications](W26/lexical.md)**
+ **[Standard Library](W26/stdlib/overview.md)**
