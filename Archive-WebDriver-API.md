**Namespace: org.mazarineblue.webdriver**

Browser profile instruction                                                      | Description
---------------------------------------------------------------------------------|--------------
[Browser profile](WebDriver-Core-Instructions#browser-profile)                   | Creates a new browser profile based on the specified browser.
[Browser name](WebDriver-Core-Instructions#browser-name)                         | Sets the required browser.
[Version](WebDriver-Core-Instructions#version)                                   | Sets the required browser version.
[Platform](WebDriver-Core-Instructions#platform)                                 | Sets the required operating platform.
[Enable javascript](WebDriver-Core-Instructions#enable-javascript)               | Sets the javascript enabled flag.
[Disable javascript](WebDriver-Core-Instructions#disable-javascript)             | Sets the javascript disabled flag.
[End browser profile](WebDriver-Core-Instructions#end-browser-profile)           | Closes the browser profile. 

Browser instruction                                                              | Description
---------------------------------------------------------------------------------|--------------
[Open browser](WebDriver-Core-Instructions#open-browser)                         | Opens a local or remote browser.
[Select browser](WebDriver-Core-Instructions#select-browser)                     | Select a browser to be the active browser.
[Close browser](WebDriver-Core-Instructions#close-browser)                       | Closes a browser.

Target instruction                                                               | Description
---------------------------------------------------------------------------------|--------------
[Close all popups](WebDriver-Core-Instructions#close-all-popups)                 | Closes all popups.
[Close popup](WebDriver-Core-Instructions#close-popup)                           | Closes the specified popup.
[Expect popup](WebDriver-Core-Instructions#expect-popup)                         | Registers the newly opened popup.
[Switch to alert](WebDriver-Core-Instructions#switch-to-alert)                   | Switches the focus to the alert box.
[Switch to default window](WebDriver-Core-Instructions#switch-to-default-window) | Switches the focus to default window.
[Switch to default frame](WebDriver-Core-Instructions#switch-to-default-frame)   | Switches the focus to default frame.
[Switch to frame](WebDriver-Core-Instructions#switch-to-frame)                   | Switches the focus to the specified frame.
[Switch to popup](WebDriver-Core-Instructions#switch-to-popup)                   | Switches the focus to the specified popup.

Window instruction                                                               | Description
---------------------------------------------------------------------------------|--------------
[Maximize window](WebDriver-Default-Mode#maximize-window)                        | Maximizes the browser window.
[Minimize window](WebDriver-Default-Mode#minimize-window)                        | Minimizes the browser window.
[Move window](WebDriver-Default-Mode#move-window)                                | Move the browser window to the specified postion.
[Resize window](WebDriver-Default-Mode#resize-window)                            | Resizes the browser window to the specified size.
[Validate window position](WebDriver-Default-Mode#validate-window-position)      | Validates the current browser window to the specified location.
[Validate window size](WebDriver-Default-Mode#validate-window-size)              | Validated the current browser window size to the specified size.

Navigation instruction                                                           | Description
---------------------------------------------------------------------------------|--------------
[Copy current URL](WebDriver-Default-Mode#copy-current-url)                      | Copy the current URL to the specified variable.
[Load URL](WebDriver-Default-Mode#load-url)                                      | Loads the URL.
[Page back](WebDriver-Default-Mode#page-back)                                    | Go to the previous page.
[Page forward](WebDriver-Default-Mode#page-forward)                              | Go to the next page.
[Page refresh](WebDriver-Default-Mode#page-refresh)                              | Refresh the current page.
[Validate current URL](WebDriver-Default-Mode#validate-current-url)              | Validates the current URL to the regular expression.

Page instruction                                                                 | Description
---------------------------------------------------------------------------------|--------------
[Copy page title](WebDriver-Default-Mode#copy-page-title)                        | Copies the title of the current page to the specified variable.
[Validate page title](WebDriver-Default-Mode#validate-page-title)                | Validates the page title of the current page using a regular expression.

Element instruction                                                                                           | Description
--------------------------------------------------------------------------------------------------------------|--------------
[Check element is selected](WebDriver-Default-Mode#check-element-is-selected)                                 | Checks if the specified element is selected.
[Copy element attribute](WebDriver-Default-Mode#copy-element-attribute)                                       | Copies the attribute of the specified element to the specified variable.
[Copy element css value](WebDriver-Default-Mode#copy-element-css-value)                                       | Copies the css property from the specfied element to the specified variable.
[Copy element tag name](WebDriver-Default-Mode#copy-element-tag-name)                                         | Copies the tag name of the specified element to a variable.
[Copy element value](WebDriver-Default-Mode#copy-element-value)                                               | Copies the value attribute of the specified element to the specified variable.
[Submit](WebDriver-Default-Mode#submit)                                                                       | Submits the form beloning the the specified element.
[Validate element count](WebDriver-Default-Mode#validate-element-count)                                       | Validates that the amount of element on a page falls within the specified range.
[Validate element contains attribute](WebDriver-Default-Mode#validate-element-contains-attribute)             | Validates that the specified element contains the specified attribute.
[Validate element contains attribute value](WebDriver-Default-Mode#validate-element-contains-attribute-value) | Validates that the attribute of the specified element contains a value that matches the regular expression.
[Validate element contains css](WebDriver-Default-Mode#validate-element-contains-css)                         | Validates that the specified element contains the specified css property.
[Validate element contains css value](WebDriver-Default-Mode#validate-element-contains-css-value)             | Validates the value of the CSS property of the specified element against the regular expression.
[Validate element exists](WebDriver-Default-Mode#validate-element-exists)                                     | Validates that the page contains the specified element.
[Validate element is selected](WebDriver-Default-Mode#validate-element-is-selected)                           | Validates that the specified element is (not) selected.
[Validate element tag name](WebDriver-Default-Mode#validate-element-tag-name)                                 | Validates the specified element contains a tag agains a regular expression.
[Validate element value](WebDriver-Default-Mode#validate-element-value)                                       | Validates that the value of the specified element matches the regular expression.

Keyboard instruction                                                                | Description
------------------------------------------------------------------------------------|--------------
[Continue typing](WebDriver-Default-Mode#continue-typing)                           | Appends a string of text in to the specified element.
[Press key](WebDriver-Default-Mode#press-key)                                       | Presses a key with the specified element having the focus.
[Type](WebDriver-Default-Mode#type)                                                 | Types a string of text in to the specified element.

Mouse instruction                                                                   | Description
------------------------------------------------------------------------------------|--------------
[Click](WebDriver-Default-Mode#click)                                               | Clicks on an element.
[Click and hold](WebDriver-Default-Mode#click-and-hold)                             | Clicks on an element and hold the mouse button.
[Context click](WebDriver-Default-Mode#context-click)                               | Richt click on an element.
[Drag and drop](WebDriver-Default-Mode#drag-and-drop)                               | Drags an element and drop it on another element.
[Drag and drop by offset](WebDriver-Default-Mode#drag-and-drop-by-offset)           | Drags an element and drop it to the specified location.
[Double click](WebDriver-Default-Mode#double-click)                                 | Double clicks on a element.
[Move mouse by offset](WebDriver-Default-Mode#move-by-offset)                       | Move the mouse position by the specified offset.
[Move mouse to element](WebDriver-Default-Mode#move-to-element)                     | Move the mouse position to the specified element.
[Move mouse to element by offset](WebDriver-Default-Mode#move-to-element-by-offset) | Move the mouse position to the specified element and offset.
[Release mouse](WebDriver-Default-Mode#release-mouse)                               | Release the mouse button.

Touch instruction                                                                   | Description
------------------------------------------------------------------------------------|--------------
[Double tap](WebDriver-Default-Mode#double-tap)                                     | Not implemented
[Move](WebDriver-Default-Mode#move)                                                 | Not implemented
[Scroll](WebDriver-Default-Mode#scroll)                                             | Not implemented
[Release touch](WebDriver-Default-Mode#release-touch)                               | Not implemented
[Tap](WebDriver-Default-Mode#tap)                                                   | Not implemented
[Touch](WebDriver-Default-Mode#touch)                                               | Not implemented

Screenshot instruction                                                              | Description
------------------------------------------------------------------------------------|--------------
[Validate screenshot](WebDriver-Default-Mode#validate-screenshot)                   | Validates that the current 
