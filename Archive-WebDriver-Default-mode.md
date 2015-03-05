**Namespace: org.mazarineblue.webdriver**

# Window instructions
## Minimize window
```
Minimize window
```
Minimizes the active window.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.

## Maximize window
```
Maximize window
```
Maximizes the active window.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.

## Move window
```
Move window | x | y
```
Moves the window to the specified location.

Subject    | Description
-----------|------------
Parameters | 2
1          | a positive integer indicating the new x postion of the top left corner.
2          | a positive integer indicating the new y postion of the top left corner.
Error      | When there is no browser selected.

## Validate window position
```
Validate window position | expectedX | expectedY | [deltaX | deltaY]
```
Validates the current window position using the expected position and allowed delta.

Subject    | Description
-----------|------------
Parameters | 2-4
1          | a positive integer indicating the expected x position of the top left corner
2          | a positive integer indicating the expected y position of the top left corner
3          | the maximum delta for the x position between expected and actual for which both numbers are still considered equal
4          | the maximum delta for the y position between expected and actual for which both numbers are still considered equal
Error      | When there is no browser selected.

delta - the maximum delta between expected and actual for which both numbers are still considered equal.

## Resize window
```
Resize window | width | height
```
Resizes the window to the specified width and height.

Subject    | Description
-----------|------------
Parameters | 2
1          | a positive integer indicating the new width of the window.
2          | a positive integer indicating the new heigth of the window.
Error      | When there is no browser selected.

## Validate window size
```
Validate window size | width | height | [epsilonWidth | epsilonHeight]
```
Validates that the current window has the specified size using the allowed delta.

Subject    | Description
-----------|------------
Parameters | 2-4
1          | a positive integer indicating the expected width of the window.
2          | a positive integer indicating the expected height of the window.
3          | the maximum delta between expected and actual width.
4          | the maximum delta between expected and actual height.
Error      | When there is no browser selected.

# Navigation instructions
## Load URL
```
Load URL | url
```
Loads the given URL in the current browser window.

Subject    | Description
-----------|------------
Parameters | 1
1          | The URL to load. It is best to use a fully qualified URL.
Error      | When there is no browser selected.

## Page refresh
```
Page refresh
```
This instruction refreshes the current page.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.

## Page back
```
Page back
```
Navigates the browser backwards in history to the previous page.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.

## Page forward
```
Page forward
```
Navigates the browser fowards in history to the next page.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.

## Copy current URL
```
Copy current URL | variable name
```
Copies the current URL of the current browser to the specifed variable.

Subject    | Description
-----------|------------
Parameters | 1
1          | Variable to copy the current URL to.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.

## Validate current URL
```
Validate current URL | url
```
Validates the current URL of the webpage against the specified URL.

Subject    | Description
-----------|------------
Parameters | 1
1          | A regular expression to use for validation.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.

# Page instructions
## Copy page title
```
Copy page title | variable name
```
Copies the title of the current page to the specified variable.

Subject    | Description
-----------|------------
Parameters | 1
1          | Variable to copy the page title to.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.

## Validate page title
```
Validate page title | regular expression
```
Validates the page title of the current page using a regular expression.

Subject    | Description
-----------|------------
Parameters | 1
1          | Regular expression to match the title against.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.

# Element instructions
## Type
```
Type | element name | [text]
```
Types the specifed text into the specified element. The content of the element is cleared first.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | The name of HTML element to type in.
2          | The text to enter into the specified element.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Continue typing
```
Continue typing | element name | text
```
Adds the specified text into the specified element.

Subject    | Description
-----------|------------
Parameters | 2
1          | The name of HTML element to type in.
2          | The text to enter into the specified element.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Press key
```
Press key | element name | key code | ...
```
Presses one or multiple keys

Subject    | Description
-----------|------------
Parameters | 2+
1          | The name of the HTML element to recieve the keys.
2          | The first key to press down.
...        | The remaining keys to press down.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Submit
```
Submit | element name
```
Submits the form the specified element belongs to.

Subject    | Description
-----------|------------
Parameters | 1
1          | A HTML element belonging to a form.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.

## Validate element exists
```
Validate element exists | element name
```
Validates if the specified element exists.

Subject    | Description
-----------|------------
Parameters | 1
1          | The HTLM element to look for.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Validate element count
```
Validate element count | element name | minimum | [maximum]
```
Validates that the amount of occurrences of the specified element lies between the minimum and maximum specified amounts.

Subject    | Description
-----------|------------
Parameters | 2-3
1          | The specified HTML element to look for.
2          | The minimum amount required.
3          | The maximum amount required. Infinite when not specified .
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Copy element attribute value
```
Copy element attribute value | variable name | element name | attribute
```
Copies the content of an attribute of a element to the specified variable.

Subject    | Description
-----------|------------
Parameters | 3
1          | Variable to copy the attribute value to.
2          | Specified HTML element used in the validation.
3          | Attribute of the element
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Validate element contains attribute
```
Validate element contains attribute | element name | attribute
```
Validates that the specified element conatins the specified attribute.

Subject    | Description
-----------|------------
Parameters | 2
1          | Specified HTML element used in the validation.
2          | Attribute to look for.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Validate element contains attribute value
```
Validate element contains attribute value | element name | attribute | regular expression
```
Validates that the attribute of the specified element contains a value that matches the regular expression.

Subject    | Description
-----------|------------
Parameters | 3
1          | Specified HTML element used in the validation.
2          | Attribute to fetch the value from.
3          | Regular expression to match the attribute value against.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Copy element css value
```
Copy element css value | variable name | element name | css
```
Copies the css property from the specfied element to the specified variable.

Subject    | Description
-----------|------------
Parameters | 3
1          | Variable to copy the attribute value to.
2          | Specified HTML element used in the validation.
3          | CSS property
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Validate element contains css
```
Validate element contains css | element name | css
```
Validates that the specified element contains the specified css property.

Subject    | Description
-----------|------------
Parameters | 2
1          | Variable to copy the attribute value to.
2          | CSS property
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Validate element contains css value
```
Validate element css | element name | css | regular expression
```
Validates the value of the CSS property of the specified element against the regular expression.

Subject    | Description
-----------|------------
Parameters | 3
1          | Specified HTML element used in the validation.
2          | CSS propty to fetch the value from
3          | Regular expression to match the CSS property against.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Copy element tag name
```
Copy element tag name |  variable name | element name
```
Copies the tag name of the specified element to a variable.

Subject    | Description
-----------|------------
Parameters | 2
1          | Variable to copy the attribute value to.
2          | Specified HTML element used in the validation.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Validate element tag name
```
Validate element tag name | element name | regular expression
```
Validates the specified element contains a tag agains a regular expression.

Subject    | Description
-----------|------------
Parameters | 2
1          | Specified HTML element used in the validation.
2          | Regular expression to match the tag against.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Check element is selected
```
Check element is selected | variable name | element name 
```
Checks if the specified element is selected. The variable is set to TRUE (1) if the element was selected and otherwise FALSE (0).

Subject    | Description
-----------|------------
Parameters | 2
1          | Variable to copy the status to.
2          | Specified HTML element used in the validation.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Validate element is selected
```
Validate element is selected | element | [selected]
```
Validates that the specified element is (not) selected. The second argument is optional and set to "true" by default.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | Specified HTML element used in the validation.
2          | Boolean state the element should be in (default: true)
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Copy element value
```
Copy element value | variable name | element name
```
Copies the value attribute of the specified element to the specified variable.

Subject    | Description
-----------|------------
Parameters | 2
1          | Variable to copy the value to.
2          | Specified HTML element used in the validation.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Validate element value
```
Validate element value | element name | regular expression
```
Validates that the value of the specified element matches the regular expression.

Subject    | Description
-----------|------------
Parameters | 2
1          | Specified HTML element used in the validation.
2          | Regular expression to match the tag against.
Error      | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

# Mouse instruction
## Click
```
Click | [element name]
```
Clicks on the specified element.

Subject    | Description
-----------|------------
Parameters | 0-1
1          | The name of HTML element to click on.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Click and hold
```
Click and hold | [element name]
```
Clicks on an element and hold the mouse button.

Subject    | Description
-----------|------------
Parameters | 0-1
1          | The name of HTML element to click on.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Context click
```
Context click | [element name]
```
Richt click on an element.

Subject    | Description
-----------|------------
Parameters | 0-1
1          | The name of HTML element to right click on.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Drag and drop
```
Drag and drop | from element name | to element name
```
Drags an element and drop it on another element.

Subject    | Description
-----------|------------
Parameters | 2
1          | The name of HTML element to drag.
2          | The name of HTML element to drag to.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Drag and drop by offset
```
Drag and drop by offset | from element name | xOffset | yOffset
```
Drags an element and drop it to the specified location.

Subject    | Description
-----------|------------
Parameters | 3
1          | The name of HTML element to drag.
2          | The x-offset to drag the HTML element to.
3          | The y-offset to drag the HTML element to.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Double click
```
Double click | [element name]
```
Double clicks on a element.

Subject    | Description
-----------|------------
Parameters | 0-1
1          | The name of HTML element to double click on.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Move by offset
```
Move mouse by offset | xOffset | yOffset
```
Move the mouse position by the specified offset.

Subject    | Description
-----------|------------
Parameters | 2
1          | The x-offset to move by.
2          | The y-offset to move by.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Move mouse to element
```
Move mouse to element | element name
```
Move the mouse position to the specified element.

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of HTML element to move to.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Move mouse to element by offset
```
Move mouse to element by offset | element | xOffset | yOffset
```
Move the mouse position to the specified element and offset.

Subject    | Description
-----------|------------
Parameters | 3
1          | The name of HTML element to move to.
2          | The x-offset to move from the HTML  element.
3          | The y-offset to move from the HTML element.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

## Release mouse
```
Release mouse | [element name] 
```
Release the mouse button.

Subject    | Description
-----------|------------
Parameters | 0-1
1          | The name of HTML element to release the mouse button on.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
Error      | When the specified element name is not configured.
Error      | When the specified element is not on the webpage.

# Screenshot instructions
## Validate screenshot
```
Validate screenshot | expected screenshot | [width | height]
```
Take a screenshot and validate that it matches the specified screenshot. 
The screenshots can be clipped by specifing the width and height.
Any transparent pixels that exists in the specified screenshot are ignored i.e. always result in a match.
When the screenshots do not match, then two images are calculated.
One shows the pixels that differ and the other shows the pixels that where identical.

Subject    | Description
-----------|------------
Parameters | 1-3
1          | The name of HTML element to release the mouse button on.
2          | The width to clip the screenshot by.
3          | The heigth to clip the screenshot by.
Error	   | When fewer parameters are used then the minimum.
Error      | When there is no browser selected.
