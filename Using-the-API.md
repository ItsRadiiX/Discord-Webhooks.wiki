We have tried to make our API as easy and self explanatory as possible.

## Creating a basic message.

Creating a basic message is as simple as the following:

    ```sh
    DiscordWebHook message = new DiscordWebHook.Builder()
				.username("ItsRadiiX")
				.avatar_url("https://i.imgur.com/fXWJgvo.png/")
				.content("This is a test message :)")
				.build();
    ```