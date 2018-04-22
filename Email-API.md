The Email API provides the instructions to read e-mails. The built-in instructions have the namespace **org.mazarineblue.email**.

```
Import library | org.mazarineblue.libraries.email
```

**Example 1**  
The following example will connect to a mail server, open inbox folder with a view on the last 5 messages, apply filter mails with a send date that lies within the range between 5 minutes in the past (inclusive) and now (exclusive) and sets the number of messages that match these criteria into a variable.

Keyword                                       | Argument 1  | Argument 2              | Argument 3
----------------------------------------------|-------------|-------------------------|-----------
Connect to imap server                        | \<username> | \<password>             | \<ip>
Open mail folder                              | inbox       | -5                      |
Filter messages with send date within range   | -5m         | now                     |
Set                                           | \<variable> | =Count messages         |
Close mail folder                             |             |                         |
Disconnect from imap server                   |             |                         |

**Example 2**  
The next example will connect to a mail server, open inbox folder with a view on the last 5 messages, apply filter mails with a send date that lies within the range between 5 minutes in the past (inclusive) and now (exclusive), waits for messages, then opens the last mail and sets the plain text of that message into a variable.

Keyword                                         | Argument 1  | Argument 2              | ...
------------------------------------------------|-------------|-------------------------|-----
Connect to imap server                          | \<username> | \<password>             | \<ip>
Open mail folder                                | inbox       | -5                      |
Filter messages with send date within range     | -5m         | now                     |
_Wait until folder is not empty_                | 5m          |                         |
Open last message                               |             |                         |
Set                                             | \<variable> | =Get message plain text |
Close message                                   |             |                         |
Close mail folder                               |             |                         |
Disconnect from imap server                     |             |                         |

The instruction `Wait until folder is not empty` is a function defined below and depends on the [[Awaitility API]]. Creating a function allows us to write the code of the same abstraction level as the other instructions.

Keyword      | Argument 1                       | Argument 2  | ...
-------------|----------------------------------|-------------|-----
Function     | _Wait until folder is not empty_ | timeout     |
Await        |                                  |             |
Timeout      | $timeout                         |             |
Until        | _Folder is not empty_            |             |
End function |                                  |             |

The instruction `Wait until folder is not empty` first initiate the [[Awaitility API]], then sets the timeout and finally polls the instruction `Folder is not empty` at certain intervals, until the instruction `Folder is not empty` returns `true`. If we where to let `Until` call `Not equal` directly, then `Count messages` would only be polled once.

Keyword      | Argument 1                       | Argument 2      | ...
-------------|----------------------------------|-----------------|-----
Function     | _Folder is not empty_            |                 |
Set          | count                            | =Count messages |
Returns      | =Evaluate expression             | 0 != $count     |
End function |                                  |                 |

# Instructions overview
[Main Instructions](#main-instructions)                     | Description
------------------------------------------------------------|------------
[Connect to pop server](#connect-to-pop-server)             | Connects to a pop server using the specified credentials
[Connect to imap server](#connect-to-imap-server)           | Connects to a imap server using the specified credentials

[Store Instructions](#store-instructions)                   | Description
------------------------------------------------------------|------------
[Disconnect from pop server](#disconnect-from-pop-server)   | Closes the connection to the pop server
[Disconnect from imap server](#disconnect-from-imap-server) | Closes the connection to the imap server
[Open mail folder](#open-mail-folder)                       | Opens a folder for inspection

[Folder Instructions](#folder-instructions)              | Description
---------------------------------------------------------|------------
[Close mail folder](#close-mail-folder)                  | Closes the oped mail folder
[Count messages](#count-messages)                        | Returns the number of messages after filtering
[Open first message](#open-first-message)                | Opens the first message in the folder
[Open last message](#open-last-message)                  | Opens the last message in the folder
[Open message at index](#open-message-at-index)          | Opens the message at the specified index

[Filter Instructions](#filter-instructions)                             | Description
------------------------------------------------------------------------|------------
[Reset filter](#reset-filter)                                           | Reset the filter settings
[Filter answered messages](#filter-answered-messages)                   | Filter answered messages
[Filter deleted messages](#filter-deleted-messages)                     | Filter deleted messages
[Filter draft messages](#filter-draft-messages)                         | Filter draft messages
[Filter flagged messages](#filter-flagged-messages)                     | Filter flagged messages
[Filter messages with bcc address](#filter-messages-with-bcc-address)   | Filters messages with the bcc address
[Filter messages with cc address](#filter-messages-with-cc-address)     | Filters messages with the cc address
[Filter messages with from address](#filter-messages-with-from-address) | Filters messages with the from address
[Filter messages with received date within range](#filter-messages-with-received-date-within-range) | Filters messages with a received date that lies with in the date range
[Filter messages with recipient address](#filter-messages-with-recipient-address) | Filters messages with the recipient address
[Filter messages with replyTo address](#filter-messages-with-replyto-address) | Filters messages with the replyTo address
[Filter messages with send date within range](#filter-messages-with-send-date-within-range) | Filters messages with a send date that lies with in the date range
[Filter messages with to address](#filter-messages-with-to-address)     | Filters messages the to address
[Filter not answered messages](#filter-not-answered-messages)           | Filter non-answered messages
[Filter not deleted messages](#filter-not-deleted-messages)             | Filter non-deleted messages
[Filter not draft messages](#filter-not-draft-messages)                 | Filter non-draft messages
[Filter not flagged messages](#filter-not-flagged-messages)             | Filter non-flagged messages
[Filter not recent messages](#filter-not-recent-messages)               | Filter non-recent messages
[Filter not seen messages](#filter-not-seen-messages)                   | Filter non-seen messages
[Filter recent messages](#filter-recent-messages)                       | Filter recent messages
[Filter seen messages](#filter-seen-messages)                           | Filter seen messages

[Message Instructions](#message-instructions)                       | Description
--------------------------------------------------------------------|------------
[Close message](#close-message)                                     | Closes the recent opened message
[Count attachments](#count-attachments)                             | Returns the number of attachments
[Get message number](#get-message-number)                           | Returns the message number of the opened message
[Get send date of message](#get-send-date-of-message)               | Returns the send date of the opened message
[Get received date of message](#get-received-date-of-message)       | Returns the received date of the opened message
[Get subject of message](#get-subject-of-message)                   | Returns the subject of the opened message
[Get plain text of message](#get-plain-text-of-message)             | Returns the plain text of the opened message
[Get html of message](#get-html-of-message)                         | Returns the html text of the opened message
[Select attachment at index](#select-attachment-at-index)           | Selects the attachment at the specified index.
[Select attachment with filename](#select-attachment-with-filename) | Selects the attachment with the specified filename

[Attachments](#attachments)                                 | Description
------------------------------------------------------------|------------
[Deselect attachment](#deselect-attachment)                 | Deselect the current attachment
[Get filename of selected attachment](#get-filename-of-selected-attachment) | Returns the filename associated with the selected attachment
[Save selected attachment](#save-selected-attachment)       | Save the selected attachment
[Save selected attachment as](#save-selected-attachment-as) | Save the selected attachment at the specified location

# Main instructions
## Connect to pop server
```
Connect to pop server | <username> | <password> | <host> | <port>
```
Connects to a pop server using the specified credentials.
When a connection was already made, then the is first closed before opening the new connection.
The store instructions are available after a call to this instruction.
The folders and filters, messages and attachments instructions are unavailable after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0, 2-4
1          | The username to login with
2          | The password to login with
3          | The host to connect with
4          | The service port on the host
Error      | When the username or password is incorrect
Error      | When a connection with the host can not be made

## Connect to imap server
```
Connect to pop server | <username> | <password> | <host> | <port>
```
Connects to a imap server using the specified credentials.
When a connection was already made, then the is first closed before opening the new connection.
The store instructions are available after a call to this instruction.
The folders, filters, messages and attachments instructions are unavailable after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0, 2-4
1          | The username to login with
2          | The password to login with
3          | The host to connect with
4          | The service port on the host
Error      | When the username or password is incorrect
Error      | When a connection with the host can not be made

# Store instructions
## Disconnect from pop server
```
Disconnect from pop server
```
Closes the connection to the pop server.
The store instructions are unavailable after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Disconnect from imap server
```
Disconnect from imap server
```
Closes the connection to the imap server.
The store instructions are unavailable after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Open mail folder
```
Open mail folder | <folder> | <maximum amount of messages>
````
Opens a folder for inspection.
When a folder was already opened, then the is previous folder is closed before opening the new folder.
The folder and filter instructions are available after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0-2
1          | The folder to open. When these is no folder specified, then the "inbox" folder is opened.
2          | The maximum messages to read. A positive number indicates reading n messages from the top, while a negative number indicates reading n messages from the bottom.
Error      | When the folder can not be opened.

# Folder instructions
## Close mail folder
```
Close mail folder
````
Closes the oped mail folder.
The folders, filters, messages and attachements instructions are unavailable after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Count messages
```
Set | <variable name> | =Count messages
````
Returns the number of messages after filtering.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The amount of messages found after filtering

## Open first message
```
Open first message
```
Opens the first message in the folder.
After this instruction any previous opened message will be closed.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When the folder has no messages

## Open last message
```
Open last message
```
Opens the last message in the folder.
After this instruction any previous opened message will be closed.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When the folder has no messages

## Open message at index
```
Open message at index | <index>
```
Opens the message at the specified index.
After this instruction any previous opened message will be closed.
The first message has the index 0.

Subject    | Description
-----------|------------
Parameters | 1
1          | The index of the message to open
Error      | When the index is lower then 0
Error      | When the index is high or equal to the number of messages in the folder

# Filter instructions
Messages within a opened folder can be filtered using one or more of the filter instructions.
When multiple filter instructions are used, then only messages that meet all filter criteria are shown.
When multiple arguments are used on a single filter instruction, then all messages are shown that meet any filter criteria. For example, the instruction `Filter to | foo@example.com | bar@example.com` matches an e-mail that is address to foo@example.com, but not addressed to bar@example.com. While the following instructions would not match this e-mail, because it is not addressed to both foo@example.com and bar@example.com.
```
Filter to | foo@example.com
Filter to | bar@example.com
```

## Reset filter
```
Reset filter
```
Reset the filter settings.
All messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter answered messages
```
Filter answered messages
```
Filter answered messages.
Only answered messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter not answered messages
```
Filter not answered messages
```
Filter non-answered messages.
Only non-answered messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter deleted messages
```
Filter deleted messages
```
Filter deleted messages.
Only deleted messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter not deleted messages
```
Filter not deleted messages
```
Filter non-deleted messages.
Only non-deleted messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter draft messages
```
Filter draft messages
```
Filter draft messages.
Only draft messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter not draft messages
```
Filter not draft messages
```
Filter non-draft messages.
Only non-draft messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter flagged messages
```
Filter flagged messages
```
Filter flagged messages.
Only flagged messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter not flagged messages
```
Filter not flagged messages
```
Filter non-flagged messages.
Only non-flagged messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter recent messages
```
Filter recent messages
```
Filter recent messages.
Only recent messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter not recent messages
```
Filter not recent messages
```
Filter non-recent messages.
Only non-recent messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter seen messages
```
Filter seen messages
```
Filter seen messages.
Only seen messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter not seen messages
```
Filter not seen messages
```
Filter non-seen messages.
Only non-seen messages will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Filter messages with send date within range
```
Filter messages with send date within range | <start date> | <end date>
```
Filters messages with a send date that lies within the date range.
Only messages with a send date that lies within the date range will be listed, after a call to this instruction.
The start date is inclusive and the end date is exclusive, which means that the send date must be equal to the start date or come after it, and must come before the end date.

Subject    | Description
-----------|------------
Parameters | 2
1          | start date, inclusive
2          | end date, exclusive

## Filter messages with received date within range
```
Filter messages with received date within range | <start date> | <end date>
```
Filters messages with a received date that lies within the date range.
Only messages with a received date that lies within the date range will be listed, after a call to this instruction.
The start date is inclusive and the end date is exclusive, which means that the received date must be equal to the start date or come after it, and must come before the end date.

Subject    | Description
-----------|------------
Parameters | 2
1          | start date, inclusive
2          | end date, exclusive

## Filter messages with replyTo address
```
Filter messages with replyTo address | <e-mail adress> | ...
```
Filters messages with the replyTo address.
Only messages with the specified replyTo address will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 1+
1          | from address
...        | more addresses

## Filter messages with from address
```
Filter messages with from address | <e-mail adress> | ...
```
Filters messages with the from address.
Only messages with the specified from address will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 1+
1          | from address
...        | more addresses

## Filter messages with recipient address
```
Filter messages with recipient address | <e-mail adress> | ...
```
Filters messages with the recipient address.
Only messages with the specified recipient address will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 1+
1          | recipient address
...        | more addresses

## Filter messages with to address
```
Filter messages with to address | <e-mail adress> | ...
```
Filters messages with the to address.
Only messages with the specified to address will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 1+
1          | to address
...        | more addresses

## Filter messages with cc address
```
Filter messages with cc address | <e-mail adress> | ...
```
Filters messages with the cc address.
Only messages with the specified cc address will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 1+
1          | cc address
...        | more addresses

## Filter messages with bcc address
```
Filter messages with bcc address | <e-mail adress> | ...
```
Filters messages with the bcc address.
Only messages with the specified bcc address will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 1+
1          | bcc address
...        | more addresses

## Filter messages with subject
```
Filter messages with subject | <subject pattern> | ...
```
Filters messages with the subject with the specified pattern.
Only messages with the specified pattern within the subject will be listed, after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 1+
1          | bcc address
...        | more addresses

# Message Instructions
## Close message
```
Close message
```
Closes the recent opened message.
The attachments instructions are unavailable after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Get message number
```
Set | <variable name> | =Get message number
```
Returns the message number of the opened message.
The message number of a message is not altered when a [filter](#filter-instructions) is used.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The message number

## Get send date of message
```
Set | <variable name> | =Get send date of message
```
Returns the send date of the opened message.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The send date

## Get received date of message
```
Set | <variable name> | =Get received date of message
```
Returns the received date of the opened message.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The received date

## Get subject of message
```
Set | <variable name> | =Get subject of message
```
Returns the subject of the opened message.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The subject date

## Get plain text of message
```
Set | <variable name> | =Get plain text of message
```
Returns the plain text of the opened message.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The plain text
Error      | When the message has no text/plain part

## Get html of message
```
Set | <variable name> | =Get html of message
```
Returns the html text of the opened message.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The html text
Error      | When the message has no text/html part

## Select attachment with filename
```
Select attachment with filename | <filename>
```
Selects the attachment based with the specified filename.
When a pattern matches multiple filenames of attachment, then any attachment may be returned.

Subject    | Description
-----------|------------
Parameters | 1
1          | Filename pattern
Error      | When there is no attachment that contains the specified pattern

## Select attachment at index
```
Select attachment at index | <index>
```
Selects the attachment at the specified index.
The first message has the index 0.

Subject    | Description
-----------|------------
Parameters | 1
1          | The index of the attachment
Error      | When the index is lower then 0
Error      | When the index is high or equal to the number of attachment in the message

## Count attachments
```
Count attachments
```
Returns the number of attachments of the current message.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The amount of attachments

# Attachments
## Deselect attachment
```
Deselect attachment
```
Deselect the current attachment.
The attachments instructions are unavailable after a call to this instruction.

Subject    | Description
-----------|------------
Parameters | 0

## Get filename of selected attachment
```
Get filename of selected attachment
```
Returns the filename associated with the selected attachment.

Subject    | Description
-----------|------------
Parameters | 0
Returns    | The filename associated with the attachment

## Save selected attachment
```
Save selected attachment
```
Save the selected attachment.
This instruction is the equivalent of `Save selected attachment as | =Get filename of selected attachment`.

Subject    | Description
-----------|------------
Parameters | 0

## Save selected attachment as
```
Save selected attachment as | <path>
```
Save the selected attachment at the specified location

Subject    | Description
-----------|------------
Parameters | 0
1          | The path to save the attachment to
