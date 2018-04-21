MazarineBlue contains a number of built-in instructions; these instructions are explained on this page.
First, a [overview](#overview) of the built-in instructions are given.
Second, the instructions [import library](#import-library) and [comment](#comment) will be explained separately.
Third, the instructions that work with [feeds](#processing-feeds) are explained.
Last, the instructions that work with the [variable store](#variable-store) are explained.

The built-in instructions have the namespace **org.mazarineblue**.

# Instructions overview
Instruction                                 | Description
--------------------------------------------|------------
[Call feed](#call-feed)                     | Calls the specified feed, similar to a call to a function
[Call sheet](#call-sheet)                   | Calls the specified sheet, similar to a call to a function
[Comment](#comment)                         | A comment line, not to be processed
[Evaluate expression](#evaluate-expression) | Evaluates an expression
[Expression is true](#expression-is-true)   | Evaluates an expression and test if the outcome is true
[Expression is false](#expression-is-false) | Evaluates an expression and test if the outcome is false
[End function](#end-function)               | End a function definition
[Function](#function)                       | Start a function definition
[Import feed](#import-feed)                 | Imports instruction lines from the specified feed
[Import sheet](#import-sheet)               | Imports instruction lines from the specified sheet
[Import library](#import-library)           | Register a library for use
[Reurn](#return)                            | Exports a value out of the scope of the function
[Set](#set)                                 | Set a value to a variable
[Set global](#set-global)                   | Set a value to a global variable

# Instructions
## Import library
```
Import library | <namespace>
```
Register the library for use.
This instructions use the plugin feature, retrieves the requested library from it and registers it for use.

Subject    | Description
-----------|------------
Parameters | 1
1          | The namespace of the library
Error      | If the library is not found or corrupt

## Comment
```
<empty cell> | <First comment> | <Second comment> | ...
Comment | <First comment> | <Second comment> | ...
```
Indicates that this line holds a comment and should not be used as input.

Subject    | Description
-----------|------------
Parameters | 0+
1          | The first comment to ignore
2          | The second comment to ignore
...        | Remaining comments to ignore

## Processing feeds
A feed is a set of instruction lines.
A feed is commonly created reading a file.
When there are multiple sheets within the file, then one of the sheets is used for the creation of the feed.
When the file format does not allow the usage of sheets, then the content of the file is used as a whole.

### Call feed
```
Call feed | <file> | <sheet>
```
Calls the specified feed, similar to a call to a function.
This instruction creates a feed by reading each line on the specified sheet.
This instruction then executes all the lines.
All new defined variables have their own scope.
In addition, for the duration of this scope, a call to `call sheet` or `import sheet` will use the available sheets within this file, for the creation of the feeds.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | The path of the file
2          | The sheet selection
Error      | When the file does not exists
Error      | When the sheet does not exists

### Import feed
```
Import feed | <file> | <sheet>
```
Imports instruction lines from the specified feed.
This instruction creates a feed by reading each line on the specified sheet.
This instruction then executes all the lines.
All new defined variables reuse the previous scope.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | The path of the file
2          | The sheet selection
Error      | When the file does not exists
Error      | When the sheet does not exists

### Call sheet
```
Call sheet | <sheet>
```
Calls the specified sheet from the last read file, similar to a call to a function.
This instruction creates a feed by reading each line on the specified sheet.
This instruction then executes all the lines.
All new defined variables have their own scope.

Subject    | Description
-----------|------------
Parameters | 1
1          | The sheet selection
Error      | When the sheet does not exists
Error      | When there was no feed with sheets (use import/call feed first)

### Import sheet
```
Import sheet | <sheet>
```
Imports instruction lines from the specified feed.
This instruction creates a feed by reading each line on the specified sheet.
This instruction then executes all the lines.
All new defined variables reuse the previous scope.

Subject    | Description
-----------|------------
Parameters | 1
1          | The sheet selection
Error      | When the sheet does not exists
Error      | When there was no feed with sheets (use import/call feed first)

## Variable store
### Set
```
Set | <name> | <value>
```
Sets a value to a variable.
After a variable is set, then it is available using $name or ${name}.
The former is the short version, the latter allows the use of spaces in the variable name.

Subject    | Description
-----------|------------
Parameters | 2
1          | The variable name
2          | The variable (new) value

### Set global
```
Set global | <name> | <value>
```
Sets a value to a global variable.
After a variable is set, then it is available using $name or ${name}.
The former is the short version, the latter allows the use of spaces in the variable name.

Subject    | Description
-----------|------------
Parameters | 2
1          | The variable name
2          | The variable (new) value

## Expressions
### Evaluate expression
```
Evaluate expression | <expression>
```
Evaluates an expression.

Subject    | Description
-----------|------------
Parameters | 1
1          | An expression
Returns    | The result

### Expression is true
```
Expression is true | <expression with boolean outcome>
```
Evaluates an expression and test if the outcome is true.

Subject    | Description
-----------|------------
Parameters | 1
1          | An expression
Returns    | `True` if the expression evaluates to `true` and returns `false` otherwise

### Expression is false
```
Expression is false | <expression with boolean outcome>
```
Evaluates an expression and test if the outcome is false.

Subject    | Description
-----------|------------
Parameters | 1
1          | An expression
Returns    | `True` if the expression evaluates to `false` and returns `false` otherwise

# Functions
## Function
```
Function | foo | arg1 | arg2 | ...
```
Start a function definition.

Subject    | Description
-----------|------------
Parameters | 1+
1          | Function name
2          | First parameter name
3          | Second parameter name
...        | Remaining parameter names

## Return
```
Return | <value>
```
Exports a value out of the scope of the function.
The remainder of the function instructions are skipped.

Subject    | Description
-----------|------------
Parameters | 0-1
1          | Value to return

## End function
```
End function
```
End a function definition.

Subject    | Description
-----------|------------
Parameters | 0

# Events
## Other
Event                               | Description
------------------------------------|------------
CallFileSystemMethodEvent           | Request a the specified method to be invoked on a FileSystem object
CreateFeedExecutorEvent             | Request the creation of a new FeedExecutor
IsAbleToProcessInstructionLineEvent | Prevents the LibraryRegistry from throwing an InstructionNotFoundException
SetFileSystemEvent                  | Set the argument as FileSystem to use

## Variable store
Event                       | Description
----------------------------|------------
GetVariableEvent            | Fetches a variable from the most recent scope or specified scope
SetVariableEvent            | Sets a variable to the most recent scope or specified scope
StartVariableScopeEvent     | Starts a nested scope
EndVariableScopeEvent       | Closes a nested scope
GetGlobalVariableStoreEvent | Fetches the global variable store
SetGlobalVariableStoreEvent | Swaps the current global variable store with the specified store
