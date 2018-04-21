# Nested instructions
MazarineBlue allows to call instructions in a nested way.

When the symbol `=` appears in a text column, then this column indicates the call to another instruction, with the remaining columns as the arguments for this nested instruction call.
The returned result of nested instruction call is used as the last argument for the outer instruction call.
For example, the instruction call `keyword | =nested keyword | value` will cause the instruction nested keyword with the specified argument `value` to be first called followed by `keyword | <returned result>`, w