## Create a telegram bot / Get Bot Token
0. [Open Chat with @BotFather](https://t.me/BotFather)
1. Write to him `/newbot`
2. Enter a display name for your bot.
3. Enter a username for your bot (has to end with "bot")
4. Copy the **Bot Token** from BotFather's Response and store it in a safe place.

## Get your ChatID
0. Open the chat with your newly created bot. 
1. Write your bot a message.
2. Open this URL in your browser (preferably Firefox since it has JSON Formatting): <br>
   **Replace [YOUR BOT TOKEN] (also the brackets) with your bot token!**<br>
   [https://api.telegram.org/bot{YOUR BOT TOKEN}/getUpdates]()
3. The highlighted area is your **chatID**: <br>
![](https://i.imgur.com/Qoa4SRp.png)