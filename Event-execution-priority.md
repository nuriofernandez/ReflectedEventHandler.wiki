With the ReflectedEventHandler library, you can register multiple event handlers for a single event type. This can require the ability to manage the execution priority of each event. To do that, you will need to use the `priority` property of the `EventHandler` annotation.

```java
@EventHandler(priority = EventPriority.MONITOR)
public void firstHandled(ExampleEvent eve) {
    System.out.println("This event will be executed before the rest.");
}

@EventHandler(priority = EventPriority.NORMAL)
public void secondHandled(ExampleEvent eve) {
    System.out.println("This event will be executed after the 'secondHandled' and before 'lastHandled'.");
}

@EventHandler(priority = EventPriority.LOWEST)
public void lastHandled(ExampleEvent eve) {
    System.out.println("This event will be executed after the rest.");
}
```

The priority order is `MONITOR` -> `HIGHEST` -> `HIGH` -> `NORMAL` -> `LOW` -> `LOWEST`. Beeing `MONITOR` the first one and `LOWEST` the latest.