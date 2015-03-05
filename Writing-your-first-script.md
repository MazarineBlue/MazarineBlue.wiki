There are two kinds of sheets: instruction and data sheets. Data sheets can be divided into array and matrix data sheets. An example of the instruction sheet will first be shown. Next an example of an array and matrix data sheet will be shown. A variable used on the instruction sheet will be fetched from these data sheets.

# Instruction sheets
The first instructions load various modules. This is done with the build-in instruction Import. Typically you load the four following modules for testing a website. A line is considered to be a comment, when the first column is empty. 

       |                                   |
-------|-----------------------------------|
Import | org.mazarineblue.datasources      |
Import | org.mazarineblue.test.datadriven  |
Import | org.mazarineblue.test.report      |
Import | org.mazarineblue.webdriver        |

The next step is to setup the data sources.  There are two types of data sources: array and matrix; and you will use them both most of the time. Because other instructions require a single data source you can link multiple data sources using the chain sources instruction. This instruction takes as many data sources as you like to link together.

              |               |               |               |
--------------|---------------|---------------|---------------|
              | _Source name_ | _Type_        | _Sheet_       |
Data sheet    | Config        | Array         | Config        |
Data sheet    | Data          | Matrix        | Data.login    |
              | _Chain name_  | _Source name_ | _Source name_ |
Chain sources |Chain | Config |  Data         |               |
              | _Source name_ |               |               |
Select source | Chain         |               |               |

The data sheets are used when you use a variable in the instruction sheet. A variable starts with a dollar-sign and ends with a space. Alternatively, curly braces can be used. When your variable is named “Expected text” then it needs to be written as ```${Expected text}```.  If you write ```$Expected text``` then MazarineBlue will look for the variable “Expected”, because of the space.

A report will also be needed to be setup. A report contains the outcome of the tests. It is also used to determine the default platforms to test under by the data driven test suite. At this point one can use variables that are fetched from the data source.

              |               |                 |             |
--------------|---------------|-----------------|-------------|
              | _Report name_ | _Title_         | _Platforms_ |
Report        | Report title  | An report title | Firefox     |
Select report | Report title  |                 |             |

After that the test can be written. All the tests are written in block between the ```Data driven suite``` and ```End data driven``` suite. Each suite requires a unique name and can contains a number of section. These sections can appear only once, with the exception of the testcase sections.

The setup section is called before the execution of a test section. And the teardown section is called after the execution of a test section. The data driven suite will fetch the platforms to test on from the active report. And it will execute the testcase for each row from in the active data. 

                        |                                   |                   |
------------------------|-----------------------------------|-------------------|
Data driven suite       | **Login**                         |                   |
**Setup**               |                                   |                   |
Open browser            | Main browser                      | $Platform         |
Select browser          | Main browser                      |                   |
Load URL                | http://www.google.com/            |                   |
                        |                                   |                   |
**Teardown**            |                                   |                   |
Close browser           | Main browser                      |                   |
                        |                                   |                   |
**Testcase**            | **Name replaced by Set testcase** |                   |
Set testcase            | ${My testcase}                    |                   |
Type                    | Login.username                    | $Username         |
Type                    | Login.password                    | $Password         |
Click                   | Login.submit                      |                   |
Validate element exists | ${Expected element}               |                   |
Validate element value  | ${Expected element}               | ${Expected value} |
End data driven suite   |                                   |                   |
                        |                                   |                   |
Call data driven suite  | Login                             |                   |

These instructions are executed in the following order.

1. The ```Open browser``` instruction opens the browser specified in the second parameter and stores it under the name passed by the first parameter. The variable ```$Platform``` is a special variable. It is not declared but is magically available within the sections;
2. The ```Select browser``` instruction activates the browser that was opened in the previous step. The effect of this is that the most other webdriver instructions are passed to this browser;
3. The ```Load URL``` instruction loads a URL in the active browser;
4. The ```Set testcase``` overrides the default testcase name, which in this case is ‘Login’, with a variable from the active data source;
5. The two ```Type``` instructions type the username and password into the specified web elements. These elements are specified in one of the data source types;
6. The ```Click``` instruction clicks on the specified web element;
7. The ```Validate element exists``` validates if the specified element exists. In this case the name is fetched from the active data source;
8. The ```Validate element value``` validates if the specified element contains the specified text;
9. And finally the ```Close browser``` instruction does not work on the active browser but required the specified name of the browser to close it.

# Array data sheet
There are two types of data sheets. The first is the array data sheet. This data sheet can only contain static data and cannot be used for data driven testing. This sheet is represented in a matrix form. The first column contains the name. The remaining columns contain relative names that are added to the name in the first column i.e. ‘Login.username’ + ‘type’, resulting in the variable ‘Login.username.type’ holding the string ‘id’.

name                 | type | key
---------------------|------|-----------------------------------------------------
Login.username	     | id   | session_username	
Login.password	     | id   | session_password	
Login.rembemer_me    | css  | #session_remember_me.off
Login.submit	     | css  | .session .login	
Login.error.username | css  | #session > .username > .errors.errors-on-username>li
Login.error.password | css  | #session > .password > .errors.errors-on-username>li
Login.error.other    | css  | #session > .remaining-errors li
The type and key combination is special. For WebDriver instructions one can often solely the name and the instruction then uses both the type and key variable to fetch the webelement.

# Matrix data sheet
The other type of data sheet is the matrix data sheet. This sheet can be used for data driven testing. Each testcase with a suite is run as many times as there are rows. The Set testcase instruction should be used in cases where each line represents a unique testcase.

My testcase      | Username | Password | Expected Element     | Expected Text
-----------------|----------|----------|----------------------|---------------------------------
Username missing |          | right    | Login.error.username | can't be blank
Password missing | account  |          | Login.error.password | can't be blank
Wrong password   | account  | wrong    | Login.error.other    | Invalid username and/or password
Correct          | account  | right    | Accessories.me       | specialisterren
Wrong testcase   | account  | right    | Login.error.other    | Invalid username and/or password

# Result
The result is an xml report that can be viewed within a browser. The ```Set testcase``` instruction resulted in the test case names to be altered. Without this instruction the report would only hold one line instead of five. The suite name is used in the last line.

Testcase / Browsers | Firefox   | all
--------------------|-----------|-------
Username missing    | passed    | 1 / 1
Password missing    | failed    | 1 / 1
Wrong password      | passed    | 1 / 1
Correct             | passed    | 1 / 1
Wrong testcase      | passed    | 1 / 1
**Login**           | **1 / 5** | **1 / 5**

