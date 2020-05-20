Welcome to the discord-mixer-bot wiki!
Here you'll find some (hopefully useful) info about how to get the application up and running and how to use it's functions. Continue reading for setup instructions, or browse through the other pages.

# Application Setup

This application requires that you have access to your own Discord bot, and that you have administrator privileges on the server you intend to use the bot in.

## Generating a Bot Token

First, you'll need a bot token. I found the [Discord.js guide](https://discordjs.guide/preparations/setting-up-a-bot-application.html#creating-your-bot) about creating a bot and generating a token to be clear and easy to follow. Once you have the token, open the mixer and click on the "Set Token" button at the bottom. Paste your token into the dialog box and click set.

**A note about tokens**: As the guide states, it's very important not to publicly post the token anywhere. This application will _only_ use the token to login to Discord and play the audio that you request. It is not stored anywhere outside of your local machine. If you have doubts about this, you can inspect the code yourself. Builds are generated based on the master branch.

## Inviting the Bot

Now you can login and add the bot to a server. Login by clicking "Connect" at the bottom of the application. Once logged in, you can generate an invite link with the "Invite" button. Clicking on invite will automatically open the invite link. Follow the steps to add the bot to your server. After adding the bot to a new server, you should disconnect and reconnect to refresh the server list (working on addressing that issue in a future update).

## Connecting to a Voice Channel

Once the bot is in your server, you can invite it by clicking on the right side of the Discord status bar. A menu showing the servers the bot is in and the voice channels in each server is shown. Click on the channel you want the bot to join and click on the headphone icon to the right. You can move the bot between channels by selecting a different channel and clicking the headphone icon again. The bot can be disconnected with the "x" button on the right. Once in a channel, the bot is ready to play audio files. Check out the other pages on this wiki to see how to do so.