# Skipping Events
When you need to skip instructions, so that you can perform some conditionally, then you can use the `SkipEventsSubscriber`. The subscriber waits for a event of a specified type to remove it self from the interpreter.

```
SkipEventsSubscriber skipEvents = new SkipEventsSubscriber(invoker, stopCondition);
invoker.addLink(subscriber);
```

# Recording Events
When you want to record instructions, so that you can replay them at a later date, then you can use the `RecorderSubscriber`. The subscriber waits for a event of a specified type to remove it self from the interpreter. At this time you can get the events recorded.

```
RecorderSubscriber subscriber = new RecorderSubscriber(invoker, e -> stopCondition(e));
invoker.addLink(subscriber);
...
List<Event> events = subscriber.recording();
```

# Procedures
When you want to group instructions and name the group so that they can be understand on a higher level, then you can the `ProcedureLink`.

```
interpreter.addLink(new ProcedureLink(invoker));
```

The following events can be used:

Event                        | What
-----------------------------|-----
StartRecordingProcedureEvent | Starts recording events under a specified name
StopRecordingProcedureEvent  | Stops recording events
CallProcedureEvent           | Executes a procedure
CheckProcedureLinkState      | Checks the state of the link
