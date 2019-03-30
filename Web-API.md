The fixtures instructions have the namespace **org.mazarineblue.libraries.web**.

```
Import library | org.mazarineblue.libraries.web
```

# Instructions overview

Instruction                                         | Description
----------------------------------------------------|------------
[Setup chrome](#setup-chrome)                       | Beginning of the setup block for Chrome
[Start chrome](#start-chrome)                       | Starts the browser Chrome
[Setup edge](#setup-edge)                           | Beginning of the setup block for Edge
[Start edge](#start-edge)                           | Starts the browser Edge
[Setup firefox](#setup-firefox)                     | Beginning of the setup block for FireFox
[Start firefox](#start-firefox)                     | Starts the browser FireFox
[Setup htmlunit](#setup-htmlunit)                   | Beginning of the setup block for HetmlUnit
[Start htmlunit](#start-htmlunit)                   | Starts the browser HetmlUnit
[Setup internet explorer](#setup-internet-explorer) | Beginning of the setup block for Chrome
[Start internet explorer](#start-internet-explorer) | Starts the browser Chrome
[Setup opera](#setup-opera)                         | Beginning of the setup block for Opera
[Start opera](#start-opera)                         | Starts the browser Opera
[Setup phantomjs](#setup-phantomjs)                 | Beginning of the setup block for PhantomJS
[Start phantomjs](#start-phantomjs)                 | Starts the browser PhantomJS
[Switch browser](#switch-browser)                   | Switches the focus to a browser
[Close browser](#close-browser)                     | Stops a browser

# Instructions
## Browser instructions
### Main
#### Setup chrome
```
Setup chrome
```

Beginning of the setup block for Chrome.
After this call, the Chrome instructions will be available and the main browser instructions will be unavailable except for `Start chrome`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Chrome is not available on the system.

#### Start chrome
```
Start chrome | <browser name> | <tab name>
```

Starts the browser Chrome.
After this call Chrome will be running.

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
After this call, the Edge instructions will be available and the main browser instructions will be unavailable except for `Start edge`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Edge is not available on the system.

#### Start edge
```
Start edge | <browser name> | <tab name>
```

Starts the browser Edge.
After this call Edge will be running.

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
After this call, the FireFox instructions will be available and the main browser instructions will be unavailable except for `Start firefox`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When FireFox is not available on the system.

#### Start firefox
```
Start firefox | <browser name> | <tab name>
```

Starts the browser FireFox.
After this call, FireFox will be running.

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
After this call, the HtmlUnit instructions will be available and the main browser instructions will be unavailable except for `Start htmlunit`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When HtmlUnit is not available on the system.

#### Start htmlunit
```
Start htmlunit | <browser name> | <tab name>
```

Starts the browser HtmlUnit.
After this call HtmlUnit will be running.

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
After this call, the Internet Explorer instructions will be available and the main browser instructions will be unavailable except for `Start explorer`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Internet Explorer is not available on the system.

#### Start internet explorer
```
Start internet explorer | <browser name> | <tab name>
```

Starts the browser Internet Explorer.
After this call Internet Explorer will be running.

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
After this call, the Opera instructions will be available and the main browser instructions will be unavailable except for `Start opera`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Opera is not available on the system.

#### Start opera
```
Start opera | <browser name> | <tab name>
```

Starts the browser Opera.
After this call Opera will be running.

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
After this call, the PhantomJS instructions will be available and the main browser instructions will be unavailable except for `Start phantomjs`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When PhantomJS is not available on the system.

#### Start phantomJS
```
Start phantomjs | <browser name> | <tab name>
```

Starts the browser PhantomJS.
After this call PhantomJS will be running.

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
After this call, the Safari instructions will be available and the main browser instructions will be unavailable except for `Start safari`.

Subject    | Description
-----------|------------
Parameters | 0
Error      | When Safari is not available on the system.

#### Start safari
```
Start safari | <browser name> | <tab name>
```

Starts the browser Safari.
After this call Safari will be running.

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

    @Keyword("Add argument")
    @Keyword("Add encoded extentions")
    @Keyword("Add extentions")
    @Keyword("Set accept insecure certs")
    @Keyword("Set binary")
    @Keyword("Set experimental option")
    @Keyword("Set headless")
    @Keyword("Set capability")
    @Keyword("Set platform")
