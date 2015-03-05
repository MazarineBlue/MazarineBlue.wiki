MazarineBlue is an extensible system. You can implement your own keywords though a couple of steps. First, you need to write a library, which contains the keywords. Finally, you need to write a plugin, which loads the library upon a keyword `import` with the namespace as paramter, or add the library manually to the engine.

# Library
First, extend the `Library` class, which can be found within the MazarineBlue-Engine module. The `Library` class takes a namespace as a argument. The namespace provides away to resolve name conflicts by using it as a preset i.e. `namespace.keyword`. The namespace can be reused on multiple libraries.

```
public class MyLibrary extends Library {
    public MyLibrary() {
        super("My namespace");
    }

    @Override
    protected void doSetup(Invoker invoker) {
    }

    @Override
    protected void doTeardown(Invoker invoker) {
    }

    @Override
    protected void doValidate(ValidateInstructionLineEvent event) {
    }

    @Override
    protected void doBeforeExecution(ExecuteInstructionLineEvent event) {
    }

    @Override
    protected void doAfterExecution(ExecuteInstructionLineEvent event) {
    }
}
```

## Validation and execution of lines
The framework handles the common line validation, when validating of executing instruction. After this stage is completed the Library is asked for it input on this matter. When validating the `setCustomFlag()` method can used to indicate an problem. And while executing an RuntimeException should be thrown to indicate an problem. Most of the time you will not need to implement this methods.

When the validation is done, the one of the instructions is called. These are regular java methods with a few special conditions. An instruction can be marked as such by using the annotation `Keyword`. This annotation takes the keyword as an argument. In addition the annotation `Parameters` can be used to indicate the minimum amount of arguments that must be passed. The framework will check for this during the validation phase. The use of primitives are only allowed within the minimum range, since beyond that the value `null` may be used.
 
```
    @Keyword("My first instruction")
    public void test() {
    }
    
    @Keyword("My second instruction")
    @Parameters(min = 1)
    public void mySecondInstruction(int param1, String param2) {
    }
```

### Parameters
You can various data types, when writing an instruction. First, all java primitives (byte, short, int, long, float, double, boolean and char) and their object counterparts are supported. Next, one additional, framework specific data type is available. The data type `Expression` can be used, when you want the user to enter an expression. Finally, you can add your own data types (TODO).

An expression exists out of numbers, operators and variables. MazarineBlue supports most C operators. Variables exist out of letters, numbers and the characters \_. A variable must match the following regular expression: [a-zA-z_][a-zA-z0-9_]*.

## Communication between libraries.
Libraries can communicate with each other by publishing events of there own, using a invoker. They need an `Invoker` object can obtain these though the use of the `@PassInvoker` annotation and can be used to publish new events.

```
    @PassInvoker
    @Keyword("An invoker example")
    @Keyword("My third instruction")
    @Parameters(min = 2)
    public void mySecondInstruction(Invoker invoker, int param1, String param2) {
        invoker.publish(new MyEvent());
    }
```

And on the receiving library:
```
    @EventHandler
    public void myEventHandler(MyEvent e) {
        ...
    }
```

# Library plugin
Finally, you need to write a library plugin, to let MazarineBlue know about your library. When a `import` call is made on a feed, then MazarineBlue loads the library using three steps. MazarineBlue ask the plugin, if it can handle the specified namespace. Finally, if the plugin answers with a positive response, MazarineBlue ask the plugin to pass it the libraries.

```
@ServiceProvider(service = LibraryPlugin.class)
public class MyLibraryPlugin implements LibraryPlugin {
    private static final String NAMESPACE = "my namespace"; 

    public boolean canHandle(String namespace) {
        return NAMESPACE.equals(namespace);
    }

    public List<Library> getLibraries(String namespace) {
        return NAMESPACE.equals(namespace) ? getMyLibraries()
                : Collections.emptyList();
    }

    private List<Library> getMyLibraries() {
        return asList(...);
    }
}
```

# Manipulating a running interpreter
## Adding a new conversion rule
Conversion rules allow MazarineBlue to provide conversion from the data type it receives from the input into the data type a instructions requires. The builtin conversion rules allow for the conversion for  String, Character, Byte, Short, Integer, Long, Float, Doubles and all primitives into each other. In addition, MazarineBlue can also translate a String into an Expression.

## Adding and removing libraries
Adding and removing libraries, when an instructions is called, is a technique that is often used to make instructions content depended. This is done wrapping a library into an `AddLibraryEvent` or `RemoveLibrayEvent` and publishing this event using the invoker.

## Query of the libraries registry

These application have an `Interpreter` running in the background. This `Interpreter` can be used to add libraries conditionally, usually caused by a call to an instruction. Adding a library conditionally is done by publishing the `AddLibraryEvent` to that `Interpreter`. Other events include `CountLibrariesEvent` and `FetchLibrariesEvent`. You can find a full list of the relevant events blow.

# Appendix
## Events
Events                       | Who    | What
-----------------------------|--------|-----
AddLibraryEvent              | You    | Adds a library to an interpreter
ContainsConversionRuleEvent  | You    | Checks is a conversion rule is registered
ContainsLibrariesEvent       | You    | Test is a library exists matching your selection criteria
CountLibrariesEvent          | You    | Counts all libraries matching your selection criteria
FetchLibrariesEvent          | You    | Fetching all libraries matching your selection criteria
ExecuteInstructionLineEvent  | Engine | Request to execute an instruction line
RegisterConversionRuleEvent  | You    | Registers a new conversion rule to an interpreter
RemoveLibraryEvent           | You    | Removes a library from an interpreter
ValidateInstructionLineEvent | Engine | Request to validate an instruction line

## Annotations
Annotation     | Amount per method | Conditions
---------------|-------------------|-----------
@EventHandler  | 0-1               | Only one parameter allowed and must be (a decedent) of type Event.
@Keyword       | 0-*               | A keyword can be used on only one method.
@Parameters    | 0-1               |
@PassInvoker   | 0-1               | First parameter must be of type Invoker; other parameters are optional.

## Conversion Rules

Input type | output type
-----------|------------
String     | Expression