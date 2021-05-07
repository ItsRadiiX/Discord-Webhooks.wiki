Now we will creating our first embedded message.

## Basic embedded message

It's just as simple as creating a new DiscordWebHook message:

    Embed embed = new Embed.Builder()
				.title("A very creative Title :smile:")
				.description("A short but super powerful description")
				.author("ItsRadiiX",
                                        "https://itsradiix.github.io/Definity-Webhooks/",
                                        "https://i.imgur.com/fXWJgvo.png/")
				.build();

We can also combine the Basic message with out new Embed to create an even cooler message!

    DiscordWebHook message = new DiscordWebHook.Builder()
				.username("ItsRadiiX")
				.avatar_url("https://i.imgur.com/fXWJgvo.png/")
				.content("This is a test message :)")
				.embed(new Embed.Builder()
						.title("A very creative Title :smile:")
						.description("A short but super powerful description")
						.author("ItsRadiiX",
                                                        "https://itsradiix.github.io/Definity-Webhooks/",
                                                        "https://i.imgur.com/fXWJgvo.png/")
						.build())
				.build();

This will look like this in Discord:

![](https://i.imgur.com/fA5YX7A.png)



