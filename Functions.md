A function is defined with the `Function` instruction, followed by a body and the block ended with the `End function` instruction.
The `Function` keyword is followed by the function name and optionally the parameter names.
Within the scope of the function, the variables are accessible using the parameter value.
A function can return a single value though the use of the `Return` instruction and an argument.
When the `Return` instruction is called, then the remainder of the function body is skipped.

Keyword      | Argument 1 | Argument 2 | Argument 3 | ... 
-------------|------------|------------|------------|----
Function     | foo        | arg1       | arg2       | ...
Return       | $arg1
End function |

A function can be called by using the function name as an keyword. 

**Example 1**

Keyword   | Argument 1
----------|-----------
foo       | bar

**Example 2**

Keyword      | Argument 1 | Argument 2 | Argument 3
-------------|------------|------------|-----------
Set          | <variable> | =foo       | bar

After this function call, the variable value will be "bar".
