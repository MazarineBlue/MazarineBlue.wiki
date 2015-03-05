```
public class MyEvent extends AbstractEvent {
    private static MyEvent clone;
    private Object obj;

    private void writeObject(ObjectOutputStream out)
            throws IOException {
        clone = this;
        out.writeObject(obj instanceof Serializable ? value : null);
    }

    private void readObject(ObjectInputStream in)
            throws IOException, ClassNotFoundException {
        if (clone == null)
            return;
        obj = in.readObject();
        if (obj == null)
            obj = clone.obj;
    }
}
```

[Logger](#logger)  
[Engine](#engine)  

# Logger
## Events
| Events                           | Who | What                                          |
|----------------------------------|-----|-----------------------------------------------|
| AddChainModifierListenerEvent    | You | Adds a ChainModifierListener to the logger    |
| AddFeedExecutorListenerEvent     | You | Adds a FeedExecutorListener to the logger     |
| AddInterpreterListenerEvent      | You | Adds an InterpreterListener to the logger     |
| AddPublisherListenerEvent        | You | Adds a PublisherListener to the logger        |
| RemoveChainModifierListenerEvent | You | Removes a ChainModifierListener to the logger |
| RemoveFeedExecutorListenerEvent  | You | Removes a FeedExecutorListener to the logger  |
| RemoveInterpreterListenerEvent   | You | Removes an InterpreterListener to the logger  |
| RemovePublisherListenerEvent     | You | Removes a PublisherListener to the logger     |


## Annotations
| Annotation     | Amount per method | Conditions                                                                 |
|----------------|-------------------|----------------------------------------------------------------------------|

# Engine
## Events

| Events                  | Who    | What                                                              |
|-------------------------|--------|-------------------------------------------------------------------|
| ClosingInterpreterEvent | Engine | The interpreter is closing, last change to clean up.              |
| ExceptionThrownEvent    | Engine | An exception was thrown while processing the events from the feed |
