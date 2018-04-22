Awaitility is a small DSL for synchronizing asynchronous operations.
The Awaitility instructions have the namespace **org.mazarineblue.libraries.awaitility**.

```
Import library | org.mazarineblue.libraries.awaitility
```

**Example**  
The example blow will wait until the variable `a` is set to 5 or the timeout of 500ms is reached.

Keyword | Argument 1         | Argument 2
--------|--------------------|-----------
Await   |                    |
Timeout | 500ms              |
Until   | Expression is true | a == 5

# Instructions overview
Instruction                     | Description
--------------------------------|------------
[Await](#await)                 | Starts building an await statement
[At least](#at-least)           | Condition has to be evaluated not earlier than the specified duration
[At most](#at-most)             | Condition has to be evaluated within the specified duration
[Between](#between)             | Condition has to be evaluated within the specified duration window
[Forever](#forever)             | Condition has to be evaluated with no time limits
[Poll delay](#poll-delay)       | Specifies the delay before the condition is evaluated for the first time
[Poll interval](#poll-interval) | Specifies the interval at which the condition is evaluated
[Timeout](#timeout)             | Condition has to be evaluated within the specified duration
[Until](#until)                 | Waits until the instruction returns true

# Main instructions
## Await
```
Await
```
Starts building an await statement.
The default timeout is 10 seconds and the default delay and interval are both 100 ms.
The condition instructions are available after this instruction is called.

Subject    | Description
-----------|------------
Parameters | 0

# Condition instructions
## At least
```
At least | <duration>
```
Condition has to be evaluated not earlier than the specified duration.

Subject    | Description
-----------|------------
Parameters | 1
1          | Minimum required time

## At most
```
At most | <duration>
```
Condition has to be evaluated within the specified duration.

Subject    | Description
-----------|------------
Parameters | 1
1          | Maximum required time

## Between
```
Between | <duration> | <duration>
```
Condition has to be evaluated within the specified duration window.

Subject    | Description
-----------|------------
Parameters | 2
1          | Lower part of the execution window
2          | Upper part of the execution window

## Forever
```
Forever
```
Condition has to be evaluated with no time limits.

Subject    | Description
-----------|------------
Parameters | 0

## Poll delay
```
Poll delay | <duration>
```
Specifies the delay before the condition is evaluated for the first time.

Subject    | Description
-----------|------------
Parameters | 1
1          | Initial delay

## Poll interval
```
Poll interval | <duration>
```
Specifies the interval at which the condition is evaluated. The poll delay is set to the same value as the interval, unless it is specified explicitly.

Subject    | Description
-----------|------------
Parameters | 1
1          | Poll frequency

## Timeout
```
Timeout | <duration>
```
Condition has to be evaluated within the specified duration.

Subject    | Description
-----------|------------
Parameters | 1
1          | Maximum required time

## Until
```
Until | <keyword> | <argument 1> | ...
```
Waits until the instruction returns true.
The condition instruction are no longer available after this instruction is called.

Subject    | Description
-----------|------------
Parameters | 1+
1          | Keyword of the instruction to evaluate true
2          | First argument
...        | Remaining arguments
Error      | If the condition was not fulfilled within the given time period
