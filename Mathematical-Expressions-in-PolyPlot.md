## Syntax 
You can write mathematical expressions in PolyPlot like you would in a programming language.

### The following operators are available:
Operator | Binary Operation | Syntax
---------|------------------|------------------
`^`      | exponentiation   | `base ^ exponent`
`*`      | multiplication   | `factor * factor`
`/`      | division         | `dividend / divisor`
`%`      | modulus          | `dividend % divisor`
`+`      | addition         | `addend + addend`
`-`      | subtraction      | `minuend - subtrahend`

Operator | Unary Operation   | Syntax
---------|-------------------|------------------
`+`      | no-op             | `+ operand`
`-`      | negates the input | `- operand`

### Brackets
You can use either of these brackets: `()`, `[]`, `{}`.
They are treated in exactly the same way. 
They don't even have to match, so the following is correct:
```
f(x] = [4 * x} ^ {x + 2)
```

### Whitespace
Whitespace is ignored.
The following to lines result in the same function.

```
f(x)=x^2
f   (        x)        =   x^      2
```

Note that whitespace is not preserved in the function overview.
Both of the above functions will look like this:
```
f(x) = x ^ 2
```

### Defining functions
Functions are defined using the following syntax:
```
<function_name>(<arguments>) = <expression>
```
In the expression, you can use the argument variables, other functions or global constants (see section "Constants").

#### Drawable Functions
Drawable functions must have exactly one argument.
The name can be any valid symbol (see section "Symbols")

Examples:
```
f(x) = x ^ 2
myFunction(myArgument) = sin(myArgument * 2 * 42 * pi)
```

#### Non-drawable Functions
Functions that use more than one argument cannot be drawn.
You can only use them inside other functions.
Other than that, they are the same as drawable functions.

Examples:
```
f(x, y) = x ^ (y * cos(x * y))
function(arg1, arg2, arg3) = arg1 / arg2 / arg3
```

#### Pre-defined functions
* abs(x)
* acos(x)
* asin(x)
* atan(x)
* atan2(x, y)
* IEEEremainder(x, y)
* max(x, y)
* min(x, y)
* cbrt(x)
* ceil(x)
* cos(x)
* cosh(x)
* exp(x)
* expm1(x)
* floor(x)
* log(x)
* log10(x)
* log1p(x)
* round(x)
* sin(x)
* sinh(x)
* sqrt(x)
* √(x)
* tan(x)
* toDegrees(x)
* toRadians(x)
* ulp(x)

(The functions internally use the implementation in `java.lang.Math`. `√(x)` is the same as `sqrt(x)`)

### Defining constants
Constants are like functions without parameters.
The syntax is the same, but the expression cannot contain variables. However, you can use other functions and constants in the expression.

Examples:
```
c = sin(2) + pi
myConstant = myFunction(sin(pi))
```

#### Pre-defined constants
* pi
* π
* e

(The constants' values come from `java.lang.Math`. `π` is the same as `pi`.)

### Symbols
At the moment symbols (i.e. names of constants or functions) can only consist of ASCII characters.
(More specifically, they have to match the regular expression `\w+`.)
They have to be at least one character long.

The symbols for constants and functions are completely independent.
That means, the following is legal:
```
f(x) = x ^ 2
f = f(42)
```

### Chaining expressions
You can chain multiple expressions by separating them with a semicolon (`;`).

Example: `const = 42; f(x) = x + const^2`

### Redefining functions or constants
You can redefine functions or constants just by writing the definition again.

Example:
```
f(x) = 4 * x
f(x) = 42 * x
```

Other functions or constants that make use of your function will be updated.
For this purpose, all the your functions and constants will have to be recompiled,
which might take some time.

### Deleting functions or constants (hack)
Deleting functions is not officially supported by the math module of PolyPlot,
because it can make other functions/constants invalid.
However, you can use the following workaround:

```
f(x) = x * 2
f(x) = f(x)
```

Defining a function in terms of itself will remove it and give you the following error:
`the function 'f()' has not been defined`

Note that this will also remove all other functions that make use of `f(x)`.

The same applies to constants.

## Implementation Details
The expressions are parsed internally by a recursive descent parser, that uses the syntax explained in the next section.
The parser creates a binary tree which is then converted into a postfix expression for better drawing performance.
Constants parts of the expression are evaluated at compile time. They must not be infinite or `NaN`.

Example:
`2 * 3 + x ^ 2 ^ 3` -> `6 x 8 ^ +`

### Formal Syntax
In (a variation of) the Backus-Naur Form the syntax looks (roughly) like this:  
(`[<...>]` means "one or more times" and `{<...>}` means "zero or more times")
```
<digit>         ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
<unary_sign>    ::= "-" | "+"
<number>        ::= [<digit>] | <function_call> | <symbol> | "(" <expression> ")"
<power>         ::= <number> | <number> "^" <factor>
<factor>        ::= <power> | <unary_sign> <factor>
<product>       ::= <factor> {("*" | "/" | "%") <factor>}
<expression>    ::= <product> {("+" | "-")  <product>}
<function_call> ::= <symbol> "(" <argument_list> ")"
<argument_list> ::= <expression> {"," <expression>}
<symbol>        ::= [<ascii_letter>]
<function_def>  ::= <symbol> "(" <symbol_list> ")" "=" <expression>
<symbol_list>   ::= <symbol> | <symbol> "," <symbol_list>
# expression has to be constant
<constant_def>  ::= <symbol> "=" <expression> | <symbol> "=" <constant_def>
<definition>    ::= <function_def> | <constant_def>
```
