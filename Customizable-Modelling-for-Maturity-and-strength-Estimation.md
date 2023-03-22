The open-source firmware code uses this [recursive descent parser](https://github.com/codeplea/tinyexpr) that allows a civil engineer to define custom personalized models for the calculation of maturity and strength estimation. This adds the ability to evaluate math expressions at runtime without adding a bunch of cruft to an engineer's project. In addition to the standard math operators and precedence, TinyExpr also supports the standard C math functions and runtime binding of variables. 


TinyExpr is a very small recursive descent parser and evaluation engine for math expressions. It's handy when you want to add the ability to evaluation math expressions at runtime without adding a bunch of cruft to you project.

In addition to the standard math operators and precedence, TinyExpr also supports the standard C math functions and runtime binding of variables.

### Grammar
TinyExpr parses the following grammar:

`<list>      =    <expr> {"," <expr>}`

`<expr>      =    <term> {("+" | "-") <term>}`

`<term>      =    <factor> {("*" | "/" | "%") <factor>}`

`<factor>    =    <power> {"^" <power>}`

`<power>     =    {("-" | "+")} <base>`

`<base>      =    <constant>`

               `| <variable>`

               `| <function-0> {"(" ")"}`

               `| <function-1> <power>`

               `| <function-X> "(" <expr> {"," <expr>} ")"`

               `| "(" <list> ")"`


In addition, whitespace between tokens is ignored.

Valid variable names consist of a letter followed by any combination of: letters, the digits 0 through 9, and underscore. Constants can be integers, decimal numbers, or in scientific notation (e.g. 1e3 for 1000). A leading zero is not required (e.g. .5 for 0.5)

### Functions supported
TinyExpr supports addition (+), subtraction/negation (-), multiplication (*), division (/), exponentiation (^) and modulus (%) with the normal operator precedence (the one exception being that exponentiation is evaluated left-to-right, but this can be changed - see below).

The following C math functions are also supported:

`abs (calls to fabs), acos, asin, atan, atan2, ceil, cos, cosh, exp, floor, ln (calls to log), log (calls to log10 by default, see below), log10, pow, sin, sinh, sqrt, tan, tanh`

The following functions are also built-in and provided by TinyExpr:

`fac (factorials e.g. fac 5 == 120)`
`ncr (combinations e.g. ncr(6,2) == 15)`
`npr (permutations e.g. npr(6,2) == 30)`

Also, the following constants are available:

`pi, e`

### Compile-time options
By default, TinyExpr does exponentiation from left to right. For example:

`a^b^c == (a^b)^c and -a^b == (-a)^b`

This is by design. It's the way that spreadsheets do it (e.g. Excel, Google Sheets).


To allow constant optimization, surround constant expressions in parentheses. For example "x+(1+5)" will evaluate the "(1+5)" expression at compile time and compile the entire expression as "x+6", saving a runtime calculation. The parentheses are important, because TinyExpr will not change the order of evaluation. If you instead compiled "x+1+5" TinyExpr will insist that "1" is added to "x" first, and "5" is added the result second.


