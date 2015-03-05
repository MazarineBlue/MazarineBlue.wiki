**Namespace: org.mazarineblue.keyworddriven**

Instruction                                         | Description
----------------------------------------------------|--------------
[Comment](#comment)                                 | Comments
[Import](#import)                                   | Loads the specified library
[Set delay](#set-delay)                             | Sets delay after each executed instruction
[Sleep](#sleep)                                     | Sleep for the specified ms

Message instructions                                | Description
----------------------------------------------------|-------------
[Echo](#echo)                                       | Prints messages to standard output
[Info](#info)                                       | Add info messages to the log
[Error](#error)                                     | Add error messages to the log
[Warning](#warning)                                 | Add warning messages to the log

Sheet instructions                                  | Description
----------------------------------------------------|-------------
[Call sheet](#call-sheet)                           | Calls statements from another sheet
[Import sheet](#import-sheet)                       | Import statements from another sheet

Procedure instructions                              | Description
----------------------------------------------------|-------------
[Procedure](#procedure)                             | Starts a procedure defining block
[End procedure](#end-procedure)                     | Ends a procedure defining block
[Call procedure](#call-procedure)                   | Calls a procedure

Variable instructions                               | Description
----------------------------------------------------|-------------
[Declare global variable](#declare-global-variable) | Declares a global variable
[Declare variable](#declare-variable)               | Declares a local variable
[Set](#set)                                         | Sets a variable
[Set condition](#set-condition)                     | Stores a value into a variable
[Substring](#substring)                             | Extracts characters from the input string 
[Validate condition](#validate-condition)           | Validates a expression using a regular expression

Flow instructions                                   | Description
----------------------------------------------------|-------------
[Break](#break)                                     |
[Case](#case)                                       | An block of optional code for selection of a switch statement.
[Default case](#default-case)                       | The default block of code for selection of a switch statement.
[Do](#do)                                           | Executes a block of statements and keeps doing that while a condition is true
[Else](#else)                                       | Executes statements when other condition constructions didn't.
[Else if](#else-if)                                 | Executes statements when other condition constructions didn't.
[End do](#end-do)                                   | Ends a do block
[End if](#end-if)                                   | Ends a if block
[End switch](#end-switch)                           | Ends a switch block
[End while](#end-while)                             | Ends a while block
[For](#for)                                         |
[If](#if)                                           | Executes statements conditionally
[Switch](#switch)                                   | Select an case (or the default) to execute
[While](#while)                                     | Test an condition and executes a block of statements, until the condition is false
# Import
```
Import | namespace
```
Loads the specified library.

Subject    | Description
-----------|------------
Parameters | 1
1          | The namespace of the library to import
Error      | Library not found

# Comment
```
Comment | First comment | Second comment | ...
```
Implements the comment functionality. For all intents and purposes, the instruction does nothing.

Subject    | Description
-----------|------------
Parameters | 0+
1          | The first comment to do nothing with
2          | The second comment to ignore
...        | Remaining comments

# Echo
```
Echo | First message | Second message | ...
```
Prints its parameters to the standard output, which is the command prompt by default.

Subject    | Description
-----------|------------
Parameters | 1+
1          | The first message to print to the standard output.
2          | The second message to print to the standard output.
...        | Remaining messages to print to the standard output.
Error	   | When fewer parameters are used the minimum.

# Log message instructions
## Info
```
Info | First message | Second message | ...
```
Writes its parameters to the log as a single info line. The line will have the status passed and will not change the statuses of the calling instructions.

Subject    | Description
-----------|------------
Parameters | 1+
1          | The first message to include in the log as info.
2          | The second message to include in the log as info.
...        | Remaining messages to include in the log as info.
Error      | When fewer parameters are used the minimum.

## Warning
```
Warning | First message | Second message | ...
```
Writes its parameters to the log as a single warning line. The line will have the status warning and the calling instructions will be changed to the status warn if there status would otherwise be pass.

Subject    | Description
-----------|------------
Parameters | 1+
1          | The first message to include in the log as a warning.
2          | The second message to include in the log as a warning.
...        | Remaining messages to include in the log as a warning.
Error      | When fewer parameters are used the minimum.

## Error
```
Error | First message | Second message | ...
```
Writes its parameters to the log as a single warning line. The line will have the status warning and the calling instructions will be changed to the status error if there status would otherwise be pass or warn. The execution of instruction stops and the remaining instruction are validated instead.

Subject    | Description
-----------|------------
Parameters | 1+
1          | First message
2          | Second message
...        | Remaining messages
Error      | When fewer parameters are used the minimum.

# Sleep
```
Sleep | Millis
```
Causes the validation and execution of statements to be paused for the specified milliseconds.

Subject    | Description
-----------|------------
Parameters | 1
1          | Millisecond to wait
Error      | When fewer parameters are used the minimum.
Error      | When a negative number was passed

# Set delay
```
Set delay | millis
```
Causes the interpreter to pause after the execution of each statement for the specified milliseconds.

Subject    | Description
-----------|------------
Parameters | 1
1          | Millisecond to wait
Error      | When fewer parameters are used the minimum.
Error      | When a negative number was passed

# Sheet instructions
## Call sheet
```
Call sheet | sheet name
```
Causes the interpreter to execute the instructions off another sheet. Afterward the interpreter continues the execution of the current sheet. After the call, the functions on the other sheet are forgotten.

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the sheet to call.
Error      | When fewer parameters are used the minimum.
Error      | When the sheet doesn't exists.

## Import sheet
```
Import sheet | sheet name
```
Causes the interpreter to execute the statements off another sheet. Afterward the interpreter continues the execution of the current sheet. After the call, the functions on the other sheet are remembered.

The difference with ```call sheet``` is that import sheet

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the sheet to call.
Error      | When fewer parameters are used the minimum.
Error      | When the sheet doesn't exists.

# Procedure instructions
A procedure is a sequence of program statements that perform a specific task.

## Procedure
```
Procedure | name | [paramter1 | [parameter2 | [...]]]
```
Starts a procedure defining block. The parameters are available as local variables. Every line between the ```Procedure``` statement and the ```End procedure``` are recorded and executed when the ```Call procedure``` instruction is called.

Subject    | Description
-----------|------------
Parameters | 1-
1          | The name of the procedure to call.
2+         | A parameter value to pass to the procedure.
Error      | When fewer parameters are used the minimum.
Error      | A procedure block was already started.

## End procedure
```
End procedure
```
Ends a procedure defining block.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When fewer parameters are used the minimum.
Error      | A procedure block was not started.

## Call procedure
```
Call procedure | name | [paramter1 | [parameter2 | [...]]]
name | [paramter1 | [parameter2 | [...]]]
```
Calls a procedure with the specified name providing optional parameters. 

Subject    | Description
-----------|------------
Parameters | 1-
1          | The name of the procedure to call.
2+         | A parameter value to pass to the procedure.
Error      | When fewer parameters are used the minimum.
Error      | When the procedure doesn't exists.

# Variable instructions
## Declare global variable
```
Declare global variable | variable name
```
Defines a global variable on the internal data store (blackboard).

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the variable.
Error      | When fewer parameters are used the minimum.
Error      | When a variable name is used that already exists.

## Declare variable
```
Declare variable | variable name
```
Declare a local variable on the internal data store (blackboard).

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the variable.
Error      | When fewer parameters are used the minimum.
Error      | When a variable name is used that already exists.

## Set
```
Set | variable name | value
```
Stores the value in the specified variable. When the variable is undeclared then a local variable is declared.

Subject    | Description
-----------|------------
Parameters | 2
1          | The name of the variable.
2          | The value to set. This is usually a string, but any object is possible. 
Error      | When fewer parameters are used the minimum.

## Set condition
```
Set condition | variable name | expression
```
Parses and evaluates the expression and stores the result in the variable. When the variable is undeclared then a local variable is declared.

Subject    | Description
-----------|------------
Parameters | 2
1          | The name of the variable.
2          | The value to set. This is usually a string, but any object is possible. 
Error      | When fewer parameters are used the minimum.
Error      | When the expression couldn't be parsed.

## Validate condition
```
Validate condition | expression
```
Parses and evaluates the expression and fires a status event stores the result in the variable. When the variable is undeclared then a local variable is defined.

Subject    | Description
-----------|------------
Parameters | 1
1          | The expression to parse.
Error      | When fewer parameters are used the minimum.
Error      | The expression doesn't yield a boolean.
Error      | When the expression couldn't be parsed.

## Substring
```
Substring | input | variable name | regular expression | replacement string
```
Extracts characters from the input string using a regular expression, constructs a replacement string using an expression and stores the replacement string in to the specified variable. The regular expression can hold capturing groups using the syntax (regex) to which you reference using backreferences $1 through $99.

Subject    | Description
-----------|------------
Parameters | 4
1          | The input string
2          | The name of the variable.
3          | A regular expression where.
4          | Replacement string containing optionally backreferences.
Error      | When fewer parameters are used the minimum.
Error      | The expression doesn't yield a boolean.
Error      | When the expression couldn't be parsed.
Example    | Substring | 12 april 2015 | month | ([0-9]{2}) ([a-z]*) ([0-9]{4}) | \$2
See also   | http://www.regular-expressions.info/replacebackref.html http://www.regular-expressions.info/refcapture.html

# Flow-control instructions
## If
```
If | boolean expression
```
A conditional instruction that causes the statements after it to be executed only if the specified expression is true.

Subject    | Description
-----------|------------
Parameters | 1
1          | A boolean expression that if true results in the execution of the next statements
Error      | When fewer parameters are used the minimum.
Error      | The expression doesn't yield a boolean.

### Else
```
Else
```
A conditional instruction, that is part of an if-else construction, that causes the statements after it to be executed only if the specified expression in the if statement to be false.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When fewer parameters are used the minimum.
Error      | The expression doesn't yield a boolean.
Error      | When a if block was not started.

### Else if
```
Else if | expression
Elseif | expression
```
A conditional instruction, that is part of an if-elseif construction, that causes the statements after it to be executed only if the specified expression is true and the if the earlier condition expression in the if and other elseif statement to be false.

Subject    | Description
-----------|------------
Parameters | 1
1          | A boolean expression that if true results in the executes the next statements.
Error      | When fewer parameters are used the minimum.
Error      | The expression doesn't yield a boolean.
Error      | When a if block was not started.

### End if
```
End if
Endif
```
Ends a if block.

Subject    | Description
-----------|------------
Parameters | 0
Error      | A if block was not started.

## Switch
```
Switch | data
```
Select an case (or the default) to execute. If an case exists with the same data argument then it is called, otherwise the default case is called if it exists.

Subject    | Description
-----------|------------
Parameters | 1
1          | An piece of data to compare to each case data argument.
Error	   | When fewer parameters are used the minimum.

### Case
```
Case | data
```
An block of optional code for selection of a switch statement.

Subject    | Description
-----------|------------
Parameters | 1
1          | An piece of data to compare to the switch data argument.
Error	   | When fewer parameters are used the minimum.
Error      | When a switch block was not started.

### Default case
```
Default case
```
The default block of code for selection of a switch statement.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When a switch block was not started.

### End switch
```
End switch
```
Ends a switch block.

Subject    | Description
-----------|------------
Parameters | 0
Error      | A switch block was not started.

## Do
```
Do
```
Executes a block of statements and keeps doing that while a condition is true.

### End do
```
End do | boolean expression
```
Test the  TODO

Subject    | Description
-----------|------------
Parameters | 1
1          | TODO
Error      | A switch block was not started.

## While
```
While | boolean expression
```
Test an condition and executes a block of statements, until the condition is false

### End while
```
End while
```
Ends a while block.

Subject    | Description
-----------|------------
Parameters | 0
Error      | A while block was not started.

## For
```
For
```

## Break
```
Break
```