The fixtures instructions have the namespace **org.mazarineblue.libraries.test**.

```
Import library | org.mazarineblue.libraries.test
```

# Instructions overview
Instruction                           | Description
--------------------------------------|------------
[Test set](#test-set)                 | Indicates the start of the block containing tests
[End test set](#end-test-set)         | Indicates the end of the block containing tests
[Run tests](#run-tests)               | Starts the defined tests
[Maximum jobs](#maximum-jobs)         | Specifies the number of tests that may have running at one time
[Setup](#setup)                       | Instructions to run before a test is run
[Teardown](#teardown)                 | Instructions to run after a test is completed
[Suite](#suite)                       | The suite with tests to run
[Test](#test)                         | A group of instructions that form a test together
[Given](#given)                       | Procedure call
[When](#when)                         | Procedure call
[Then](#then)                         | Procedure call
[And](#and)                           | Procedure call
[Depends on suite](#depends-on-suite) | This suite/test runs after the dependency has passed
[Depends on test](#depends-on-test)   | This suite/test runs after the dependency has passed
[Before suite](#before-suite)         | This suite/test runs before the other suite is run
[Before test](#before-test)           | This suite/test runs before the other test is run
[After suite](#after-suite)           | This suite/test runs after the other suite is run
[After test](#after-test)             | This suite/test runs after the other test is run
[Check equals](#check-equals)         | Check that two parameters have the same value
[Check not equals](#check-not-equals) | Check that two parameters do not have the same value
[Fail](#fail)                         | Fails the test

# Instructions
## Main instructions
These instructions are available after the test library is imported.

### Test set
```
Test set
```
Indicates the start of the block containing tests. This causes the [recording instructions](#recording-instructions) to become available.

Subject    | Description
-----------|------------
Parameters | 0

### Maximum jobs
```
Maximum jobs | <maximum number of jobs>
```
Specifies the maximum number of tests that may have running at one time

Subject    | Description
-----------|------------
Parameters | 1
1          | The number of tests to have running at one time


### Run tests
```
Run tests
```
Starts the tests.

Subject    | Description
-----------|------------
Parameters | 0

## Recording instructions
These instructions are available within the `test set` block.

### End test set
```
End test set
```
Indicates the end of the block containing tests. This causes all the recording instructions to become unavailable.

Subject    | Description
-----------|------------
Parameters | 0

### Setup
```
Setup
```
Instructions to run before a test is run.
You will often find that several test needs to perform the same tasks before actual test steps can be performed. For example, opening a web browser. The setup keyword allows you to create a setup block, which will be executed before the test block. There are two kinds of setup blocks: global setup and suite setup. The former is performed for all tests, while the latter is only performed before tests of the suite it is in. When both kinds are available, then the global setup is run before the suite setup.

Subject    | Description
-----------|------------
Parameters | 0

### Teardown
```
Teardown
```
Instructions to run after a test is completed.
You will often find that several test needs to perform the same tasks after actual test steps have been performed. The teardown keyword is the counterpart of the setup keyword. The teardown keyword allows 
For example, closing the web browser opened in the setup block. The teardown keyword allowes you to create a teardown block, which will be executed after the test block. There are two kinds of teardown blocks: global teardown and suite teardown. The former if performed for all tests, while the latter is only performed after tests of the suite it is in. When both kinds are available, then the global teardown is rune after the suite teardown.

Subject    | Description
-----------|------------
Parameters | 0

### Suite
```
Suite | <suite name>
```
The suite with tests to run.
A suite is a group of test, which group similar tests together. For example, one suite might exists out of only smoke tests and another suite might contain test, which all test a specific feature. It is possible to reuse the name of a suite, this simply means a suite is continued somewhere else.

Subject    | Description
-----------|------------
Parameters | 0-1
1          | The name of suite

### Test
```
Test | <test name>
```
A test is a group of instructions that form a test together.

Subject    | Description
-----------|------------
Parameters | 1
1          | The name of test
Error      | The active suite already has a test with the specified name

Good practices include:
* Write atomic tests, that is writing test that are order-independent. The tests should not have any side effects nor should they rely on a side effect performed by another test. A test should only fail, when a  bug is introduced into the production code, not because another test failed and therefor did not perform a side effect. Also see: [The fundamentals of unit testing : Atomic](http://defragdev.com/blog/?p=714)
* Test should be written at a high level. First, declare the test steps, then define them. A technique often used it to think in steps of Given, When, Then. _Given_ a state, _When_ some action is performed, _Then_ another state is reached. For example, _Given_ the home page, _When_ click on the about button, _Then_ the title page contains about us. Next, you could implement these three procedures.

## Runtime instructions
Besides the buildin instructions, these instructions are available, when the tests are executed. Libraries that where imported outside the setup, test and/or teardown blocks can not be used within these blocks. If you want to use any of these libraries then you will need to import those libraries here. 

### Check equals
```
Check equals | <first argument> | <last argument>
```
Check that two parameters have the same value.

Subject    | Description
-----------|------------
Parameters | 2
1          | First argument
2          | Final argument

### Check not equals
```
Check not equals | <first argument> | <last argument>
```
Check that two parameters do not have the same value.

Subject    | Description
-----------|------------
Parameters | 2
1          | First argument
2          | Final argument

### Fail
```
Fail | <error message>
```
Fails the test.

Subject    | Description
-----------|------------
Parameters | 0-1
1          | An error message
