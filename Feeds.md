In rare cases you might need a support for a different format or from a different source. In those cases you need to write a `Feed` and/or a `FeedPlugin`.

# Feed
A `Feed` is an object that has the responsibility to read a source and output a stream of events. MazarineBlue comes with two abstract feeds, which can be used to reduce the amount of implementation work. First, the `AbstractFeed` implements the done method. The done method is called whenever the interpreter is done processing the previous event. When the done method is called on `AbstractFeed`, then it passed it to any existing `@EventHandler` of the concrete feed. Second, the `AbstractInstructionFeed` provides a createEvent method that takes a path (namespace.keyword) and any number of parameters (including zero) and calls one of two methods, which creates one of two event types depending on the feeds state of the feed. The `AbstractInstructionFeed` starts out creating `ExecuteInstructionLineEvent`, until one of the events causes an exception to be thrown, when this happens the feed switches to creating `ValidateInstructionLineEvent`, until the reset method is called.

```
public class MyFeed extends AbstractInstructionFeed {
    @Override
    public Event next() {
        ...
        return createEvent(path, arguments);
    }

    @Override
    public final boolean hasNext() {
        ...
    }
}
```

MazarineBlue provides three concrete implementations. First, the `MemoryFeed` takes a number of events in the constructor and returns these though the next method. Second, the `PlainTextFeed` reads a plain text feed, which should contains a table (see the example blow) and produces a `InstructionLineEvent` for each lines, which it returns though the next method. The `PlainTextFeed` also can take it input from `PlainTextTable` that allows it to be used programmatically. Finally, the `ExcelFeed` reads an excel file (xls or xlsx) and produces a `InstructionLineEvent` for each lines, which it returns though the next method. In concision, two of these feeds can be used programmatically and two of these feeds can be used by the end user.

```
| Open account  | John |
| Deposit       | 100  |
| Close account |
```

# FeedPlugin
```
@ServiceProvider(service = FeedPlugin.class)
public MyFeedPlugin implements FeedPlugin {
    @Override
    public boolean canProcess(String mimeType) {
        return mimeType.equals("my format");
    }

    @Override
    public String[] readSheetNames(InputStream input) {
        ...
    }

    @Override
    public Feed createFeed(InputStream input, String sheet)
            throws IOException {
        return new MyFeed();
    }
}
```

# Appendix
## Events
| Event                        | Who                     | What                                    |
|------------------------------|-------------------------|-----------------------------------------|
| ExecuteInstructionLineEvent  | AbstractInstructionFeed | Request to validate an instruction line |
| ValidateInstructionLineEvent | AbstractInstructionFeed | Request to execute an instruction line  |

## Annotations
| Annotation     | Amount per method | Conditions                                                                 |
|----------------|-------------------|----------------------------------------------------------------------------|
| EventHandler   | 0-1               | Only one parameter allowed and must be (a decedent) of type Event.         |