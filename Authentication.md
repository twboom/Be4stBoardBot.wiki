# Authentication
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

## Client ID (`clientId`)
In Discord Developer
1. Select `OAuth2` and `General` (dropdown)
2. Under `Client information` find `Client ID` and copy the value

## Guild ID (`guildId`)
In Discord application/webapp
1. Go to the Discord server you want to use this bot in
2. Right click the server icon (in the server list)
3. Click `Copy ID`

You might not see this option, steps to enable this:
1. Go into Discord settings
2. Find the `Advanced` tab under the `App Settings`
3. Enable `Developer Mode`

## Bot Token (`token`)
In Discord Developer
1. Select `Bot`
2. Find `Token` (right under the `Username` field and copy it
