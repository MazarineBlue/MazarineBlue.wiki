Fixtures are plain old java objects (POJO) and can be imported as libraries into MazarineBlue. The Fixtures library allows you to use plain old java objects (POJO) as a library. Any public method can be called from a feed.

The Fixture instructions have the namespace **org.mazarineblue.libraries.fixtures**.

```
Import library | org.mazarineblue.libraries.fixtures
```

# Instructions overview
Instruction                        | Description
-----------------------------------|------------
[Import fixture](#import-fixture)  | Loads a fixture as a library

# Instructions
## Import fixture
```
Import fixture | <path> | <argument 1> | <argument 2> | ...
```

Loads a fixture as a library.
This instruction build a library using all the methods within the fixture and registers it for use. The namespace of a fixture library is the same as the package name of the library. The constructor is called using the specified arguments of this instruction. When a fixture is imported multiple times, then the previous fixture is unregistered.

Public methods are expected to be written in camel case and are degraced by the Fixture library. For example, the method `loginWithUsernameAndPassword` can be called though a feed by using `login with username and password`.

Subject    | Description
-----------|------------
Parameters | 1+
1          | The qualified name of the fixture
2          | The first argument
...        | The remaining arguments
Error      | When the fixture is not found
Error      | When the fixture is not public
Error      | When the fixture does not have the required constructor for the supplied parameters

# Appendix
## Events

Event     | Who           | What
----------|---------------|------------------------------------------------------------------
PathEvent | You           | Adds an path to the fixture API to use for searching for fixtures
