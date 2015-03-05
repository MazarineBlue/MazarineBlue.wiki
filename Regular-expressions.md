**Table of Content** 
- [Introduction](#introduction)  
- [Characters](#characters)  
  - [Literal characters](#literal-characters)  
  - [Special characters](#special-characters)  
  - [Shorthand characters](#shorthand-characters)  
- [Character sets](#character-sets)  
- [Anchors](#anchors)  
- [Repetition](#repetition)  
- [Greedy and lazy repetition](#greedy-and-lazy-repetition)  
- [Grouping and capturing](#grouping-and-capturing)  
- [Substring example](#substring-example)
- [Other resources](#other-resources)

# Introduction
Regular expression or regex for short is a search pattern. It is very powerful because of its flexibility. Regex looks daunting to novices users, but is actually easy in its use once you get familiar with it. 

Support for MazarineBlue is largely the same as in Java environments. MazarineBlue parses the instruction lines for variables, so any escaping for regular expression needs to be done using a double backslash (\\\\). The variable character ($) also needs to be escaped (\\$). 

# Characters
## Literal characters
The most basis regular expression exist out of literal characters such as letters or digits. A input string matches the regular expression when specified literals appear in order.

## Special characters
There are twelve characters that have a special meaning. Some of then need to escaped using a backslash (\\) to satisfy the variable parser of MazarineBlue.

| Character                 | Meaning
|---------------------------|--------------------------------------------------------------
| backslash: \\\\           | Escape character: the next character is taken literal.
| caret: ^                  | [Anchor](#anchors): matches the beginning of a line
| dollar sign: \\$          | [Anchor](#anchors): matches the end of a line
| dot: .                    | Matches any character
| pipe symbol: \|           | Or statement. The regex ```a|b``` matches a or b.
| question mark: ?          | Previous token is optional.
| asterisk: *               | Matches the previous token zero or more times.
| plus sign: +              | Matches the previous token one or more times.
| opening parenthesis: (    | [Groups](#grouping-and-capturing) characters starts a new group.
| closing parenthesis: )    | [Groups](#grouping-and-capturing) characters end a group.
| opening&nbsp;square&nbsp;bracket:&nbsp;[ | Matches any character in the [character set](#character-sets).
| opening curly brace: {    | Quantifier used in [repetition](#repetition).

## Shorthand characters

| Character            | Meaning
| ---------------------|------------------
| \\\\d                | Matches a single character that is a digit.
| \\\\w                | Matches a word (alphanumeric characters plus underscore).
| \\\\s                | Matches any whitespace character (includes tabs and line breaks).

# Character sets
A character set can be used to match any character within a given set. A character set takes the format ```[<characters>]```. For example user the character set ```[aeiou]``` to match any (lowercase) vowels. A more realistic example is ```gr[ae]y``` to match the words 'gray' and 'grey'.

A hyphen can be used to specify a range of characters. For example the set ```[0-9]``` matches a single digit. And ```[0-9a-zA-z]``` matches any alphanumeric character.

A caret can be use right after the opening square bracket to invert the character set. For example the set ```[^0-9]``` match any character except a digit.

# Anchors
Anchors match a position instead of a character. The caret matches the begin of the line, while the dollar sign matches the ending of a line. For example the regular expression ```^The quick brown fox jumps over the lazy dog$``` matches the phrase "The quick brown fox jumps over the lazy dog" if it is on a single line and doesn't contains any whitespace in the front or the end of the sentence.

# Repetition
The amount can be specified fixed ```{amount}``` or as a range ```{min,max}```. A integer must be used for ```amount``` and ```min```. This is optional for ```max```; when left empty ```max``` is interpreted as infinite.

# Greedy and lazy repetition
The repetition operators (```*``` and ```+```) are greedy. The consume as much characters a possible while still matching. This can be changed by adding a question mark after it. For example, the regular expression ```<.+>``` will match "\<b>bold\</b>" while the expression ```<.+?>``` will match only "\<b>". 

# Grouping and capturing
Parentheses can be used to create a token that exists out of multiple characters. The can be helpful when a part of the pattern is optional or need to be repeated. Using parentheses create a captured group. Some instructions allow you to reference to these groups by using \$1 through \$n. Backreferences are unsupported.

# Substring example

|           |            |        |                                      |                |
| ----------|------------|--------|--------------------------------------|----------------|
| Substring | 2015-04-23 | output | (\\\\d{4})-(\\\\d{1,2})-(\\\\d{1,2}) | \\$3-\\$2-\\$1 |

This line parses the input string '2015-04-23', does something with it and store the result in the output variable. It expects the input to have a date with the year, month and day to be separated by a dash. It allows the month and day to specified by one or two digits while the year needs to be specified by four digits. It then reverses the date so '23-04-2015' is put in to the output variable.

# Other resources
- [Regular-expressions.info](http://www.regular-expressions.info/) contains good tutorials for learning regular expressions.
- [RegExr](http://www.regexr.com/) contains a good reference and online tryout tool.