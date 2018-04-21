# Expression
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
Format       | Alternative 1 | Alternative 2 | Description
-------------|---------------|---------------|------------
days         |               | d             | The TimeUnit for days
hours        |               | h             | The TimeUnit for hours
minutes      | min           | m             | The TimeUnit for minutes
seconds      | sec           | s             | The TimeUnit for seconds
milliseconds | millis        | ms            | The TimeUnit for milliseconds
microseconds | micros        | µs            | The TimeUnit for microseconds
nanoseconds  | nanos         | ns            | The TimeUnit for nanoseconds
