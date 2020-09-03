
EventManager records the listening of events and manages event calls. You will need an instance for your application.

You can have more than one event manager instance, but in that case, the event priority will not work properly. **Each manager will manage just themself events.**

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