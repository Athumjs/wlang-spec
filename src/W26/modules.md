# 7. Modules & Namespaces

## Imports

You can import both local files and global modules, such as the `stdlib`; the difference between them lies in how you call them.

For local files:
```c
import "path";
```
> You don't need to include the `.w` extension.

For global modules:
```c
import path.file;
```
> Behind the scenes, the compiler infers `path/file`.

## Namespaces & Using

The compiler automatically infers namespaces based on folders and files.

```c
import "local/lib/math";
// the `local`, `lib`, and `math` namespaces are automatically generated
import global.lib.math;
// the `global`, `lib`, and `math` namespaces are automatically generated
```

To access a declaration, you need to use `::` to navigate through the namespaces until you reach the declaration.

```c
local::lib::math::local_func();
global::lib::math::global_func();
```

To avoid it becoming too tedious, you can replace the namespace access with a declaration.

```c
using local.lib.math;
local_func();
using global.lib.math;
global_func();
```

> For the `using` statement, it does not matter whether it is local or global; its usage is always the same.
it only brings in public symbols (see [Declarations](declarations.md#visibility-modifiers))
