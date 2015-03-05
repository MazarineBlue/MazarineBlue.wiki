**Namespace: org.mazarineblue.webdriver**

# Browser profile instructions
## Browser profile
```
Browser profile | name | [browser]
```
Creates a new browser profile based on the specified browser.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | The new profile name
2          | The browser name to use as a base
Error      | When fewer parameters are used the minimum.

## Browser name
```
Browser name | name
```
Sets the required browser.

Subject    | Description
-----------|------------
Parameters | 1
1          | The browser name
Error      | When fewer parameters are used the minimum.
Error      | When the ```Browser profile``` instruction has not been called.

## Version
```
Version | version
```
Sets the required browser version.

Subject    | Description
-----------|------------
Parameters | 1
1          | The browser name
Error      | When fewer parameters are used the minimum.
Error      | When the ```Browser profile``` instruction has not been called.

## Platform
```
Platform | platform
```
Sets the required operating platform.

Subject    | Description
-----------|------------
Parameters | 1
1          | The browser name
Error      | When fewer parameters are used the minimum.
Error      | When the ```Browser profile``` instruction has not been called.

## Enable javascript
```
Enable javascript
```
Sets the javascript enabled flag.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When the ```Browser profile``` instruction has not been called.

## Disable javascript
```
Disable javascript
```
Sets the javascript disable flag.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When the ```Browser profile``` instruction has not been called.

## End browser profile
```
End browser profile
```
Closes the browser profile. From this moment on the profile can no longer be modified but is fixed.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When the ```Browser profile``` instruction has not been called.

# Browser instructions
## Open browser
```
Open browser | name | profile | [url]
```
Opens a local or remote browser with the specified profile and registers it under the specified name.

Subject    | Description
-----------|------------
Parameters | 2-3
1          | The name to register the browser under.
2          | The profile contains the requirements the browser must meet.
3          | When a URL is specified then a remote browser is opened.
Error      | When fewer parameters are used the minimum.

Default profiles       | Local | Remote
-----------------------|-------|--------
andriod                | no    | yes
chrome                 | yes   | yes
firefox (ff)           | yes   | yes
htmlunit               | yes   | yes
htmlunit+js            | yes   | yes
internet explorer (ie) | yes   | yes
ipad                   | no    | yes
iphone                 | no    | yes
opera                  | no    | yes
phantomjs              | no    | yes
safari                 | yes   | yes

## Select browser
```
Select browser | name
```
Select a browser to be the active browser, that is used by the remaining WebDriver instructions.

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the registered browser.
Error      | When fewer parameters are used the minimum.
Error      | When no browsers are registered under the specified name.

## Close browser
```
Close browser | name
```
Closes the browser with the specified name.

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the registered browser.
Error      | When fewer parameters are used the minimum.
Error      | When no browsers are registered under the specified name.

# Target instructions
## Switch to alert
```
Switch to alert
```
Switches the focus to the alert box.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.

## Expect popup
```
Expect popup | name
```
Assigns a name to the recent opened popup. This instructions requires that the popup is opened before it is called.

Subject    | Description
-----------|------------
Parameters | 1
1          | The new name for the recent opened popup.
Error      | When fewer parameters are used the minimum.
Error      | When there is no browser selected.
Error      | When there is no fresh popup to be registred.
Error      | When there are two or more fresh popup to be registred.

## Switch to popup
```
Switch to popup | name
```
Switches the focus to the specified popup.

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the registered popup.
Error      | When fewer parameters are used the minimum.
Error      | When there is no browser selected.
Error      | When there is no popup registred under the specified name.

## Switch to default window
```
Switch to default window
```
Switches the focus to default window.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.

## Close popup
```
Close popup | name
```
Closes the specified popup.

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the registered popup.
Error      | When fewer parameters are used the minimum.
Error      | When there is no browser selected.
Error      | When there is no popup registred under the specified name.

## Close all popups
```
Close all popups
```
Closes all popups.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.

## Switch to frame
```
Switch to frame | element key
```
Switches the focus to the specified frame. Instructions like ```Click``` and ```Type``` will look for HTML elements within this frame afterwards.

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of the registered browser.
Error      | When fewer parameters are used the minimum.
Error      | When there is no browser selected.

## Switch to default frame
```
Switch to default frame
```
Switches the focus to the default frame. Instructions like ```Click``` and ```Type``` will look for HTML elements within the default frame afterwards.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When there is no browser selected.
Error	   | When fewer parameters are used the minimum.
