The fixtures instructions have the namespace **org.mazarineblue.libraries.web**.

```
Import library | org.mazarineblue.libraries.web
```

# Instructions overview
## Browsers
The browser instructions set exist out of an [generic] instructions and an amount of setup instruction sets. Only one set of instructions will be available at a time.

### Generic
Instruction                                         | Description
----------------------------------------------------|------------
[Browser count](#browser-count)                     | Gets the number of running browsers
[Setup chrome](#setup-chrome)                       | Beginning of the setup block for Chrome
[Setup edge](#setup-edge)                           | Beginning of the setup block for Edge
[Setup firefox](#setup-firefox)                     | Beginning of the setup block for FireFox
[Setup htmlunit](#setup-htmlunit)                   | Beginning of the setup block for HtmlUnit
[Setup internet explorer](#setup-internet-explorer) | Beginning of the setup block for Internet Explorer
[Setup opera](#setup-opera)                         | Beginning of the setup block for Opera
[Setup phantomjs](#setup-phantomjs)                 | Beginning of the setup block for PhantomJS
[Start chrome](#start-chrome)                       | Starts the browser Chrome
[Start edge](#start-edge)                           | Starts the browser Edge
[Start firefox](#start-firefox)                     | Starts the browser FireFox
[Start htmlunit](#start-htmlunit)                   | Starts the browser HtmlUnit
[Start internet explorer](#start-internet-explorer) | Starts the browser Internet Explorer
[Start opera](#start-opera)                         | Starts the browser Opera
[Start phantomjs](#start-phantomjs)                 | Starts the browser PhantomJS
[Stop browser](#stop-browser)                       | Stops a browser
[Switch browser](#switch-browser)                   | Switches the focus to a browser

### Chrome setup
Instruction                                             | Description
--------------------------------------------------------|------------
[Add arguments](#add-arguments)                         | Adds argument to use when starting the browser
[Add encoded extensions](#add-encoded-extensions)       | Adds base64 encoded data of the extension to install on browser setup
[Add extensions](#add-extensions)                       | Add extensions to install on browser setup
[Browser count](#browser-count)                         | Gets the number of running browsers
[Set accept insecure certs](#set-accept-insecure-certs) | Sets Chrome to accept insecure certifications
[Set binary](#set-binary)                               | Sets the path to the Chrome executable
[Set experimental option](#set-experimental-option)     | Sets an experimental option
[Set headless](#set-headless)                           | Sets Chrome to run without a GUI
[Set capability](#set-capability)                       |
[Set platform](#set-platform)                           |
[Start chrome](#start-chrome)                           | Starts the browser Chrome

# Instructions
## Browser instructions
### Generic
#### Browser count
```
Browser count
```

Gets the number of running browsers.

Subject    | Description
-----------|------------
Parameters | 0

#### Setup chrome
```
Setup chrome
```

Beginning of the setup block for Chrome.
After this call, the [Chrome instructions](#chrome) will be available and the generic browser instructions.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Chrome is not available on the system.

#### Start chrome
```
Start chrome | <browser name> | <tab name>
```

Starts the browser Chrome.
After this call, Chrome will be running, the [Chrome instructions](#chrome) will be unavailable and the generic browser instructions will be available.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | A unique identifier for the browser
2          | When not specified the default tab name will be used.
Error      | When Chrome is not available on the system.

#### Setup edge
```
Setup edge
```

Beginning of the setup block for Edge.
After this call, the [Edge instructions](#edge) will be available and the generic browser instructions.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Edge is not available on the system.

#### Start edge
```
Start edge | <browser name> | <tab name>
```

Starts the browser Edge.
After this call, Edge will be running, the [Edge instructions](#edge) will be unavailable and the generic browser instructions will be available.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | A unique identifier for the browser
2          | When not specified the default tab name will be used.
Error      | When Edge is not available on the system.

#### Setup firefox
```
Setup firefox
```

Beginning of the setup block for FireFox.
After this call, the [FireFox instructions](#firefox) will be available and the generic browser instructions.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When FireFox is not available on the system.

#### Start firefox
```
Start firefox | <browser name> | <tab name>
```

Starts the browser FireFox.
After this call, FireFox will be running, the [Firefox instructions](#firefox) will be unavailable and the generic browser instructions will be available.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | A unique identifier for the browser
2          | When not specified the default tab name will be used.
Error      | When FireFox is not available on the system.

#### Setup htmlunit
```
Setup htmlunit
```

Beginning of the setup block for HtmlUnit.
After this call, the [HtmlUnit instructions](#htmlunit) will be available and the generic browser instructions.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When HtmlUnit is not available on the system.

#### Start htmlunit
```
Start htmlunit | <browser name> | <tab name>
```

Starts the browser HtmlUnit.
After this call, HtmlUnit will be running.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | A unique identifier for the browser
2          | When not specified the default tab name will be used.
Error      | When HtmlUnit is not available on the system.

#### Setup internet explorer
```
Setup internet explorer
```

Beginning of the setup block for Internet Explorer.
After this call, the [Internet Explorer instructions](#internet-explorer) will be available and the generic browser instructions will be unavailable except for `Start explorer`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Internet Explorer is not available on the system.

#### Start internet explorer
```
Start internet explorer | <browser name> | <tab name>
```

Starts the browser Internet Explorer.
After this call, Internet Explorer will be running.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | A unique identifier for the browser
2          | When not specified the default tab name will be used.
Error      | When Internet Explorer is not available on the system.

#### Setup opera
```
Setup opera
```

Beginning of the setup block for Opera.
After this call, the [Opera instructions](#opera-instructions) will be available and the generic browser instructions will be unavailable except for `Start opera`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Opera is not available on the system.

#### Start opera
```
Start opera | <browser name> | <tab name>
```

Starts the browser Opera.
After this call, Opera will be running.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | A unique identifier for the browser
2          | When not specified the default tab name will be used.
Error      | When Opera is not available on the system.

#### Setup phantomjs
```
Setup phantomJS
```

Beginning of the setup block for PhantomJS.
After this call, the [PhantomJS instructions](#phantomjs) will be available and the generic browser instructions will be unavailable except for `Start phantomjs`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When PhantomJS is not available on the system.

#### Start phantomJS
```
Start phantomjs | <browser name> | <tab name>
```

Starts the browser PhantomJS.
After this call, PhantomJS will be running.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | A unique identifier for the browser
2          | When not specified the default tab name will be used.
Error      | When PhantomJS is not available on the system.

#### Setup safari
```
Setup safari
```

Beginning of the setup block for Safari.
After this call, the [Safari instructions](#safari) will be available and the generic browser instructions will be unavailable except for `Start safari`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Safari is not available on the system.

#### Start safari
```
Start safari | <browser name> | <tab name>
```

Starts the browser Safari.
After this call, Safari will be running.

Subject    | Description
-----------|------------
Parameters | 1-2
1          | A unique identifier for the browser
2          | When not specified the default tab name will be used.
Error      | When Safari is not available on the system.

#### Switch browser
```
Switch browser | <name>
```

Switches the focus to the specified browser.

Subject    | Description
-----------|------------
Parameters | 1
1          | The identifier for the specified browser to switch the focus to.
Error      | If the browser does not exists

#### Stop browser
```
Stop browser | <name>
```
Stops the specified browser.

Subject    | Description
-----------|------------
Parameters | 1
1          | The identifier for the specified browser to switch the focus to.
Error      | If you try to stop the current browser and there are multiple browsers running.
Error      | If the browser does not exist

### Chrome
#### Add arguments
```
Add arguments | arg1 | ...
```
Adds arguments to use when starting the browser.

Subject    | Description
-----------|------------
Parameters | 1+
1          | The first argument
...        | The remaining arguments

#### Add encoded extensions
```
Add encoded extensions | extension1 | ...
```
Adds base64 encoded data of the extension to install on browser setup.

Subject    | Description
-----------|------------
Parameters | 1+
1          | The first base64 encoded data
...        | The remaining base64 encoded data

#### Add extensions
```
Add extensions | path1 | ...
```
Add extensions to install on browser setup.
Each path should specify a packed Chrome extension (CRX file).

Subject    | Description
-----------|------------
Parameters | 1+
1          | The first path
...        | The remaining paths

#### Set accept insecure certs
```
Set accept insecure certs | <boolean>
```

Sets Chrome to accept insecure certifications.

Subject    | Description
-----------|------------
Parameters | 1
1          | True if Chrome must accept insecure certifications

#### Set binary
```
Set accept insecure certs | <path>
```

Sets the path to the Chrome executable.

Subject    | Description
-----------|------------
Parameters | 1
1          | The path to the Chrome executable

#### Set experimental option
```
Set experimental option | <key> | <value>
```
Sets an experimental option. 

Subject    | Description
-----------|------------
Parameters | 2
1          | The name of the option
2          | The value of the option

#### Set headless
```
Set headless | <boolean>
```
Sets Chrome to run without a GUI.

Subject    | Description
-----------|------------
Parameters | 1
1          | True of Chrome must run without a GUI

#### Set capability
#### Set platform
#### Set capability
#### Set platform
