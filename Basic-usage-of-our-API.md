We have tried to make our API as easy and self explanatory as possible.

## Creating a basic message.

Creating a basic message is as simple as the following:

    DiscordWebHook message = new DiscordWebHook.Builder()
				.username("ItsRadiiX")
				.avatar_url("https://i.imgur.com/fXWJgvo.png/")
				.content("This is a test message :)")
				.build();

## Sending a message to your WebHook.

Sending any message to your WebHook is possible by doing the following:

    DiscordWebHook.sendMessage(url, message);

## Result 

Combining the basic message with out sendMessage() method will result the following in our Discord Server:

![](https://i.imgur.com/lixRe8m.png)

