
EventManager records the listening of events and manages event calls. You will need an instance for your application.

You can have more than one event manager instance, but in that case, the [event priority](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/Event-execution-priority) will not work properly. **Each manager will manage just themself events.**

```java
public class Main {

    private static EventManager eventManager = new EventManager();

    public static EventManager getEventManager() {
        return eventManager;
    }

    public static void main(String[] args) {
        System.out.println("Hello world!");
    }

}
```

[More information about execution priority.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/Event-execution-priority)

[More information about how to listen to an event.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/How-to-listen-to-an-event)

[More information about how to register an event listener to an event manager.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/Register-an-event-listener-to-the-event-manager)