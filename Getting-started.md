[Make sure node js 8 or higher is installed!](https://nodejs.org/en/download/current/) (use the "current" button!)<br> ![current-node](https://cdn.discordapp.com/attachments/347923404357107712/350382857908125697/unknown.png)
<br>
First open a command prompt in the directory where you want your bot to run in.

> Copy the folder location, then navigate to that location using `cd <folder location>`

Install Spark by typing `npm install sparkbots`

In your project folder you can make a javascript file (app.js for example)
and add the following stuff:

```js
const Spark = require("sparkbots")

Spark.start({
prefix: "prefix-here",
token: "token-here"
})
```
Replace `prefix-here` with the prefix you want to use for the bot (! / % $ etc.)

> Prefixes can't have spaces in them.

Replace `token-here` with the token you got when you made a new application and bot user on [the Discord developer site](https://discordapp.com/developers/applications/me)

>  **Never give out your token to anybody!** If somebody has your token, go to [the Discord developer site](https://discordapp.com/developers/applications/me) and immediately reset your token!!

You can run your bot by typing `node app.js` in the command prompt. (change app.js to how you called your app file.)

That's it, you don't need to install discord.js, because that's already taken care of by this package.