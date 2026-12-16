# 2. Lexical Structure

## Source Encoding & Whitespace

The `.w` files must be in UTF-8 / ASCII encoding.
Whitespace characters separate tokens and are completely ignored outside of string and character literals:
+ Space (`' '`)
+ Horizontal tab (`\t`)
+ Carriage return (`\r`)
+ Line feed / newline (`\n`)

## Comments

Comments are also completely ignored and fall into two categories:
+ **Single line:** they are initiated by `//`.
+ **Multiple lines:** they begin with `/*` and must be closed with `*/`.

## Identifiers & Keywords

Keywords are reserved words in the language; any other "word" qualifies as an identifier.
Identifiers can begin with `_` or with uppercase or lowercase letters.
> Identifiers cannot begin with numbers, but they may contain numbers after the first character.
W's keywords are:
+ `import` - used to import local files or global modules.
+ `using` - tells the compiler that the program uses the public symbols of a namespace.
+ `public` - used to make declarations public so that other files can import them.
+ `private` - Unlike `public`, it prevents other files from accessing the declaration (by default, declarations are private).
+ `const` - used to create constant variables that cannot be assigned other values.
+ `var` - used for variables whose value can be changed.
+ `set` - used for creating functions or methods.
+ `if` - used for conditions.
+ `else` - they are used in conjunction with `if` in case the condition is false.
+ `do` - used to create a loop that, after the first iteration, checks a condition to continue the iterations.
+ `while` - just like `do`, but without the first iteration.
+ `for` - used to create a loop consisting of an initializer, a condition, and an increment expression.
+ `return` - used in functions to return a value.
+ `continue` - used in loops to skip to the next iteration.
+ `break` - used in loops to terminate iterations.
+ `enum` - used to define a type that consists of a set of named integer constants.
+ `struct` - used to define a composite data type that groups related fields and methods.
+ `this` - used within struct methods to refer to the current instance.
+ `as` - used for explicit type conversions.
+ `extern` - used to access functions or variables from external `.o` files.
+ `sizeof` - used to obtain the bytes of a type.
+ `true` - a boolean literal used to indicate something true.
+ `false` - a boolean literal used to indicate something false.

## Numeric Literals

The supported numerical bases are:
+ **Base 16:** hexadecimal base.
+ **Base 10:** standard decimal base.
+ **Base 8:** octal base.
+ **Base 2:** binary base.
> To use bases other than base 10, use the base prefix: `0x` for hexadecimal, `0o` for octal, and `0b` for binary.
Supported suffixes:
+ **ll:** defines the number of type `long` (see [Primitive Types](types.md#primitive-types))
+ **ull:** defines the number of type `ulong` (see [Primitive Types](types.md#primitive-types))
+ **f:** defines the number of type `float` (see [Primitive Types](types.md#primitive-types))
+ **u:** defines the number of type `unsigned` (see [Primitive Types](types.md#primitive-types))
> Both prefixes and suffixes can be written in uppercase or lowercase.
> There is also support for scientific notation using `e` (e.g., 2.5e-4, 1e6).
> Numbers can also include `_` in their notation to make them easier to identify.

## Character & String Literals

Characters are formed using single quotes and can contain only a single letter or an escape sequence.
Strings are formed using double quotes and can contain various characters, as well as escape sequences.
String interpolation, or string templates, are formed using a `$` symbol and double quotes; they behave identically to regular strings, with the exception that you can include expressions within `{}`.
The allowed escape sequences are:
+ `\n` - Newline (line feed).
+ `\t` - Horizontal tab.
+ `\r` - Carriage return.
+ `\\` - Backslash.
+ `\"` - Double quote (accepted only if they are within strings or templates).
+ `\'` - Single quote (accepted only if they are within chars).
+ `\0` - Null character.
+ '\e' - Escape character.
+ '\033' - Escape character in octal.
+ '\xHH' - Arbitrary byte given by two hexadecimal digits.

## Assignments, Operators & Symbols

The supported assignments are:
+ **ASSIGN `=`**
+ **PLUS_ASSIGN `+=`**
+ **MINUS_ASSIGN `-=`**
+ **ASTERISK_ASSIGN `*=`**
+ **SLASH_ASSIGN `/=`**
+ **MOD_ASSIGN `%=`**
+ **BIT_OR_ASSIGN `|=`**
+ **BIT_XOR_ASSIGN `^=`**
+ **BIT_AND_ASSIGN `&=`**
+ **SHIFT_LEFT_ASSIGN `<<=`**
+ **SHIFT_RIGHT_ASSIGN `>>=`**

The supported operators are:
+ **PLUS `+`**
+ **MINUS `-`**
+ **ASTERISK `*`**
+ **SLASH `/`**
+ **MOD `%`**
+ **NOT `!`**
+ **EQ `==`**
+ **NE `!=`**
+ **GT `>`**
+ **GE `>=`**
+ **LT `<`**
+ **LE `<=`**
+ **BIT_NOT `~`**
+ **BIT_OR `|`**
+ **BIT_XOR `^`**
+ **BIT_AND `&`**
+ **SHIFT_LEFT `<<`**
+ **SHIFT_RIGHT `>>`**
+ **OR `||`**
+ **AND `&&`**
+ **INCREMENT `++`**
+ **DECREMENT `--`**

The supported symbols are:
+ **COMMA `,`**
+ **COLON `:`**
+ **DOUBLE_COLON `::`**
+ **SEMICOLON `;`**
+ **DOT `.`**
+ **LPAREN `(`**
+ **RPAREN `)`**
+ **LBRACE `{`**
+ **RBRACE `}`**
+ **LBRACKET `[`**
+ **RBRACKET `]`**
+ **AT `@`**
+ **ELLIPSIS `...`**
+ **QUESTION `?`**
