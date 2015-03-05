Sometimes you need some functionality, which can not be achieved though a `Library`, other times you need to alter the behavior of an interpreter. This can done though the use of subscribers. Subscriber are used to perform some action based upon the received events and to alter the behavior of the interpreter. Subscribers work though the use of methods called event handlers.

Using subscribers is a two step process. First, you need to implement the `Subscriber`. Second, you need to add the to the interpreter.

There are to kinds of subscribers. First, subscribers that implement the interface `Subscriber`. The implementation of `Subscriber` speaks for itself. Second, subscribers that extends the abstract class `ReflectionSubscriber`. The reflection subscribers looks for event handlers using the annotation `@EventHandler`. These methods are required to take one and only one parameter of the type event.

``` 
public class MySubscriber extends ReflectionSubscriber<Event> {

    @EventHandler
    public void myHandler(MyEvent event) {
        ...
    }
}
```

# Usage

# Appendix
## Events
| Event            | Who | What                                   |
|------------------|-----|----------------------------------------|
| SubscribeEvent   | You | Add an subscriber to the event bus.    |
| UnsubscribeEvent | You | Remove an subscriber to the event bus. |

## Annotations 
| Annotation     | Amount per method | Conditions                                                                 |
|----------------|-------------------|----------------------------------------------------------------------------|
| @EventHandler  | 0-1               | Only one parameter allowed and must be (a decedent) of type Event.         |
