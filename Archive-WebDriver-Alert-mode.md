**Namespace: org.mazarineblue.webdriver**

# Alert instructions
## Accept alert
```
Accept alert
```
Accepts the alert.

Subject    | Description
-----------|------------
Parameters | 0
Error      | The ```Switch to alert``` instruction was not called.

## Dismiss alert
```
Dismiss alert
```
Dismisses the alert.

Subject    | Description
-----------|------------
Parameters | 0
Error      | The ```Switch to alert``` instruction was not called.

## Copy value
```
Copy value | variable
```
Copies that alert value to the specified variable.

Subject    | Description
-----------|------------
Parameters | 1
1          | The variable name to copy the alert value to.
Error      | When fewer parameters are used the minimum.
Error      | The ```Switch to alert``` instruction was not called.

## Validate value
```
Validate value | regular expression
```
Validates the alert value using the specified regular expression. It fires the result using a SetStatusEvent. And log an error, if the validation is false.

Subject    | Description
-----------|------------
Parameters | 1
1          | The regular expression to using for validation.
Error      | When fewer parameters are used the minimum.
Error      | The ```Switch to alert``` instruction was not called.

## Basic authentication
```
Basic authentication | username | password
```
Login to a website using basic authentication

Subject    | Description
-----------|------------
Parameters | 2
1          | The username to login as.
2          | The password to login with.
Error      | When fewer parameters are used the minimum.
Error      | The ```Switch to alert``` instruction was not called.

## Type
```
Type | text
```
Types and text in an alert.

Subject    | Description
-----------|------------
Parameters | 1
1          | The text to type in the alert.
Error      | When fewer parameters are used the minimum.
Error      | The ```Switch to alert``` instruction was not called.
