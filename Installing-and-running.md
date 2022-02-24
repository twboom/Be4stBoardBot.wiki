# Installing Node.js
This bot is written in Javascript using the [Discord.js](https://discord.js.org/) library (don't worry, you don't have to install all dependencies).

# In order to run this bot, you need a recent version of `Node.js` and `npm`. You can download those [here](https://nodejs.org/) (`npm` comes bundled).
If you already have those, I advise you to install the latest update.

# Downloading Be4stBoard Bot
* Create a folder on your computer for the files to live in
* Open your terminal in that folder (on windows you can do this by typing `cmd` into the navigation bar in Windows Explorer)

# Running
* Run `npx be4stboard`, it might ask you if you want to download it and/or it's dependencies, answer yes to all of it

Now you have be4stboard installed, at least for some time. When booting up the bot later, it might ask to install it again.

## Setting up
* Run `npx be4stboard setup`, this will generate the config files and provides an easy tool 

### Authentication
You'll need to create a Discord bot account. This is easier than it sounds:
1. Go to [Discord Developers](https://discord.com/developers)
2. Click `New Application`
3. Name your it however you want
4. Go to `Bot` (left sidebar)
5. Click the `Add Bot` button and confirm
6. **(OPTIONAL)** You can change the profile icon and username of the bot independently of the 'application'. The bot's icon and username will appear in Discord
7. **(OPTIONAL)** It might be wise to turn off `Public Bot`, with this enabled, everyone can add your bot to their servers
8. Head to `OAuth2` and click `URL Generator` (dropdown)
9. Click `bot` and `application.commands`
10. In the extra fields, click `Connect` and `Speak` under the voice permissions
11. Copy to URL (bottom of page) and paste it in your browser
12. Follow the steps (same with adding any bot)
13. Check if it appears in your Discord Server

You've successfully created a bot account!

Now you just need to get the right ID's and tokens.

**IMPORTANT:** Never share any of the values you'll get below with anyone! Once someone gets this information they can use your bot account!

#### Client ID (`clientId`)
In Discord Developer
1. Select `OAuth2` and `General` (dropdown)
2. Under `Client information` find `Client ID` and copy the value

#### Guild ID (`guildId`)
In Discord application/webapp
1. Go to the Discord server you want to use this bot in
2. Right click the server icon (in the server list)
3. Click `Copy ID`

You might not see this option, steps to enable this:
1. Go into Discord settings
2. Find the `Advanced` tab under the `App Settings`
3. Enable `Developer Mode`

#### Bot Token (`token`)
In Discord Developer
1. Select `Bot`
2. Find `Token` (right under the `Username` field and copy it
