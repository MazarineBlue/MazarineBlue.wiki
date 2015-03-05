MazarineBlue comes with support for writting JUnit tests.

# Pom file
The pom file needs to contain a dependency to the `UnitTest` module. The module does not contain any code, but contains dependencies to all required test modules.

```
    <dependency>
        <groupId>${project.groupId}</groupId>
        <artifactId>MazarineBlue-Engine-Executors-UnitTest</artifactId>
        <version>${project.version}</version>
        <scope>test</scope>
    </dependency>
```

# Library plugin
Testing the library plugin is done by extending `AbstractTestLibraryPlugin` and implementing the three abstract methods. The first returns a instance of your `LibraryPlugin` class and the other two return a valid and invalid namespace.

```
public class MyLibraryPluginTest extends AbstractTestLibraryPlugin {
    @Override
    protected LibraryPlugin getLibraryPlugin() {
        return new MyLibraryPlugin();
    }

    @Override
    protected String getValidNamespace() {
        return "mynamespace";
    }

    @Override
    protected String getInvalidNamespace() {
        return "unkown";
    }
}
```

# Library
The library is tested by extending `AbstractExecutorTestHelper`. This will initialize a in memory `FileSystem` and `FeedExecutor` before running each test and any methods you pass the `@Before` annotation to. You can use the methods `execute(Feed)`, `assertSuccess()`, `assertFailure()` and `assertOutput(String)` for testing, as well as all the FileSystem` and `FeedExecutor` methods.

```
public class MyLibraryTest extends AbstractExecutorTestHelper {
    @Before
    public void setup() {
        execute(new MemoryFeed(
                new ExecuteInstructionLineEvent("Import library",
                                                "mynamespace")));
    }

    @Test
    public void myTest() {
        execute(new MemoryFeed(new MyEvent()));
        assertSuccess();
    }
}
```