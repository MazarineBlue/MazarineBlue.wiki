A variable is a named storage. A variable name can be composed of letters, digits, white-spaces and the underscore character. The first character must be a letter or underscore. The variable name is case-sensitive.

Variables exist within a scope. 
Variables that are declared outside of a function are available as global variables.
Variables that are declared within a function are only available within that function.

Variables can be used in a number of ways.
First, the generic way of using a variable is by marking a name as an variable by starting it with an dollar sign ($).
The short format is `$variable_name` and the long format is `${variable name}`.
MazarineBlue replaces the variable with the content before the instruction is called.
Second, variables used without this format by instructions or algorithms.
See for examples, the instruction [[evaluate expression|Built-in-API#evaluate-expression]] and [[expressions|Data-types#expression]]. Finally, for those feeds that support it, variables can used with the events `GetVariableEvent` and `SetVariableEvent`

Variables can be set with the [[set|Built-in-API#set]] and [[set global|Built-in-API#set]] instructions.