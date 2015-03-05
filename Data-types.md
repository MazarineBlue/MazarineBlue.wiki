# Expression
An expression is a sequence of operators and their operands, that specifies a computation.
Expressions can only be used on instructions that have an `Expression` parameter.
The available operators are notes in the table below.
The operand can be strings, numbers, and variable names.
A string is a operand with quotation marks at the start and end.
An variable used in an expression is written _without_ using the dollar sign.
An variable is any operand that is not any other operand.
For example, `a < 5 || b == "foo"` is a valid expression using two variables `a` and `b`, the number `5` and the string `foo`.
An error is reported, when an variable is not available.

# Expression Operators
| Precedence | Operator    | Description                            | Associativity
|------------|-------------|----------------------------------------|--------------
| 3          | +a -a       | Unary plus and minus                   | Right-to-left
| 3          | !a          | Logical NOT                            | Right-to-left
| 5          | a*b a/n a%n | Multiplication, devision and remainder | Left-to-right
| 6          | a+b a-b     | Addition and subtraction               | Left-to-right
| 9          | > >=        | Relational operators > and ≥           | Left-to-right
| 9          | < <=        | Relational operators < and ≤           | Left-to-right
| 10         | == !=       | Relational operators = and ≠           | Left-to-right
| 14         | &&          | Logical and                            | Left-to-right
| 15         | \| \|       | Logical or                             | Left-to-right

When parsing an expression and two operators have a different precedence, then the operator with the lower precedence is bound tighter to the surrounding arguments, as if it was surrounded by parentheses. For example, a + b * d will be evaluated as a + (b * c).

When parsing an expression and two operators have a same precedence, then arguments are bound to the arguments in the direction of the associativity of the operators. For example, a * b % c will be evaluated as (a * b) % c, due to the left-to-right associativity.

# Date
| Format                  | Description
|-------------------------|------------
| now                     | current date
| + \<number> \<timeunit> | relative date in the future
| - \<number> \<timeunit> | relative date in the past
| YYYY-MM-DD HH:MM:SS     | date and time format
| YYYY-MM-DD              | date format with undefined time
| HH:MM:SS                | time format, using current date

# Duration
A duration is a `number` followed by a `timeunit`.

# TimeUnit
| Format       | Description
|--------------|------------
| days         | The TimeUnit for days
| d            | The TimeUnit for days
| hours        | The TimeUnit for hours
| h            | The TimeUnit for hours
| minutes      | The TimeUnit for minutes
| min          | The TimeUnit for minutes
| m            | The TimeUnit for minutes
| seconds      | The TimeUnit for seconds
| sec          | The TimeUnit for seconds
| s            | The TimeUnit for seconds
| milliseconds | The TimeUnit for milliseconds
| millis       | The TimeUnit for milliseconds
| ms           | The TimeUnit for milliseconds
| microseconds | The TimeUnit for microseconds
| micros       | The TimeUnit for microseconds
| µs           | The TimeUnit for microseconds
| nanoseconds  | The TimeUnit for nanoseconds
| nanos        | The TimeUnit for nanoseconds
| ns           | The TimeUnit for nanoseconds
