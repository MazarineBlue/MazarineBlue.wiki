Instructions is implemented functionality, which is provided by one or more libraries, and are documented in the Programming Interface section in the sidebar.


- arguments
- min
- return

A instruction can have a 
A instruction can have a minimum

## Nested
When the symbol `=` appears in a text column, then this column indicates the call to another instruction, with the remaining columns as the arguments for this nested instruction call.
The returned result of nested instruction call is used as the last argument for the outer instruction call.
For example, the following line `keyword | =nested keyword | value` will cause the instruction `nested keyword` to be called first, with the specified argument `value`, followed by a call to the `keyword`, with the returned result as an argument.