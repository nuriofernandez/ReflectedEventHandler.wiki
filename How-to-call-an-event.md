Calling an event it's really simple. You just need to create a class instance of any [existing event class](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/How-to-create-an-event) and provide it to the event manager.

To do that, you need access to the [EventManager instance of your application](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/Register-an-event-manager). Then, call the `EventManager#callEvent` method passing your event as an argument.

Here is an example:
```java
public class User {
    // EventManager instance for your whole application.
    private EventManager eventManager = Main.getEventManager();

    // Method that manages the message sending operation.
    public void sendChatMessage(String message) {
        // Creating MessageSendEvent event instance with this class user instance and the message to send.
        MessageSendEvent msgEvent = new MessageSendEvent(this, message);

        // Calling the events related to the MessageSenderEvent.
        eventManager.callEvent(connectEvent);

        // Printing the message of the MessageSendEvent instance.
        // If the MessageSendEvent allows listeners to modify the message...
        // the event message may have been modified by an event handler during the `callEvent()`.
        System.out.println(msgEvent.getMessage());
    }

}
```

[More information about how to register an event manager.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/Register-an-event-manager)

[More information about how to create an event.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/How-to-create-an-event)

[More information about how to listen to an event.](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/How-to-listen-to-an-event)