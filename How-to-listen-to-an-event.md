Imagine that you have a chat system built with the ReflectedEventHandler library and you want to implement a word censor.
You have to write the necessary logic to apply censorship.

In this case, I've built a fast functional WordCensor class, here is it:

```java
public class WordCensor {

    private static final String CENSORED_MARK = "****";
    private static List<String> censoredWords = Arrays.asList("retard", "fuck");

    public static String censor(String message) {
        for (String word : censoredWords) {
            message = message.replaceAll(word, CENSORED_MARK);
        }
        return message;
    }

    public static boolean containsCensoredWords(String message) {
        return censoredWords.stream()
            .anyMatch(message::contains);
    }

}
```

Then, you just need to create a new class implementing `me.nurio.events.handler.EventListener`. That class will mark your class as an event listener to allow the event manager to work with them and understand the `@EventHandler` annotation.

```java
public class MessageListener implements EventListener {

}
```

Now to listen for an event, you just need to create a new event handler method with the name you want.

Event handlers are just normal methods, they require the `@EventHandler` annotation and an event as a method argument. That's it.

```java
public class MessageListener implements EventListener {

    @EventHandler
    public void onPlayerTalk(MessageSendEvent event) {
        
    }

}
```

Now we are going to add the censor implementation:

```java
public class MessageListener implements EventListener {

    @EventHandler
    public void onPlayerTalk(MessageSendEvent event) {
        String message = event.getMessage();

        if(WordCensorer.containsCensoredWords(message)) {
            // Censore the banned words from the message
            String censoredMessage = WordCensorer.censor(message);
            event.setMessage(censoredMessage);

            // Sent a warning message to the sender user.
            User user = event.getSender();
            user.sendMessage("Your message has been censored.");
        }
    }

}
```

And we have our event listener done! _Remember that you can create too many handlers as you want in a single class._

You should register your event listener to your event manager. **Your handlers won't work without that.** [Click here to view more information](https://github.com/xXNurioXx/ReflectedEventHandler/wiki/Register-an-event-listener-to-the-event-manager)