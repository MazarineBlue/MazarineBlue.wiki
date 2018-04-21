MazarineBlue is a automation framework. Essentially it is an interpreter that is able to read instructions from a data sources, validated them and execute them using additional modules. Several modules are included that allow, among other things, data extraction from excel and other sources, web browser interaction and data driven testing. The modules can be expanded if additional functionality is required.

# Application features
Features | Description
---------|------------
Various input formats | The framework support *excel* as a source and is easily extendable to support other formats.
Various output files | The framework creates a log and optional reports, giving general overview and detailed knowledge about the automated process.
Keyword driven automation | Automation separation the *what* from the *how*, through two distinct stages: a design and development stage. The keywords used during the design stage, such as ```Enter client```, indicated *what* is automated. These keywords are implemented during the development stage.
Data driven testing | The process of writing tests that uses record of test input and verifiable outputs
File system manipulation | Interaction with the file system, such as creating, verifying or deleting directories or files.
Selenium/WebDriver | Interaction with various browsers such as Internet explorer, Firefox and Chrome. SauceLabs and BrowserStack through Selenium Grid.
 
# Framework features
- Behavior adjusting interpreter 
- Intercommunication between modules

# Requirements
- Java Run Time (JRE) environment 1.8
- Firefox, Firebug, Firepath, Xpath checker (optional)
- ChromeDriver (optional)

