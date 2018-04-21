# Instructions
Instructions is implemented functionality, which is provided by one or more libraries, and are documented in the Programming Interface section in the sidebar.


- arguments
- min
- return

A instruction can have a 
A instruction can have a minimum

## Nested
When the symbol `=` appears in a text column, then this column indicates the call to another instruction, with the remaining columns as the arguments for this nested instruction call.
The returned result of nested instruction call is used as the last argument for the outer instruction call.
For example, the instruction call `keyword | =nested keyword | value` will cause the instruction nested keyword with the specified argument `value` to be first called followed by `keyword | <returned result>`, w

A function is a sequence of instructions grouped together under a name.
A function is defined with the `Function` instruction, followed by a body and the block ended with the `End function` instruction.
The `Function` keyword is followed by the function name and optionally the parameter names.
Within the scope of the function, the parameters are available in the same way as variables.
A function can return a single value though the use of the `Return` instruction and an argument.
When the `Return` instruction is called, then the remainder of the function body is skipped.

A function can be called by using the function name as an keyword.
Arguments can be supplied after the use of the keyword.
A parameter is set to `null`, if no argument was supplied for it.

In the example blow, function is used in a nested way, as indicated by the equals sign (=), to set a variable with the result of the function `foo`.
First, the function `foo` is called.
The first and second arguments are respectively "bar" and `null`.
The function `foo` return the value "bar" and ignores the second argument.
Second, the returned value "bar" is stored into the variable.

Keyword      | Argument 1  | Argument 2 | ... 
-------------|-------------|------------|-----
Function     | foo         | arg1       | arg2
Return       | $arg1       |            |
End function |             |            |
|            |             |            |
Set          | \<variable> | =foo       | bar
