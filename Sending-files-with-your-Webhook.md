## Introduction
Instead of using the regular DiscordWebHook Class, we are now going to use the DiscordFileWebHook.

We can still send regular content as well, this has to be defined within the DiscordFileWebHook.

## Example code

```
String urlToWebhook = "";

        DiscordFileWebHook message = new DiscordFileWebHook()
                .addFiles(new WebHookFile(
                        new File("path/to/file/test.png"),
                        ContentType.IMAGE_PNG))
                .setWebhook(new DiscordWebHook()
                        .username("ItsRadiiX")
                        .avatarUrl("https://i.imgur.com/fXWJgvo.png/")
                        .content("This is a test message :)"));

        message.sendToDiscord(urlToWebhook);
```