Once you have created an [event listener](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/How-to-listen-to-an-event) class you will have to register it on a [event manager](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/Register-an-event-manager), doesn't matter where you place the register, but it has to be registered before calling an event got called or your [event listener](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/How-to-listen-to-an-event) handlers won't be called.

```java
public class Main {

    @Getter
    private static EventManager eventManager = new EventManager();

    public static void main(String[] args) {
        // Register MessageListener class has event lister.
        eventManager.registerEvents(new MessageListener());
    }

}
```
[More information about how to register an event manager.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/Register-an-event-manager)

[More information about how to create an event.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/How-to-create-an-event)

[More information about how to listen to an event.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/How-to-listen-to-an-event)