This bot includes more than just the bot! For example the setup script, to prevent user having to mess with configuration files and a script to download all the assets to the bot's folder.

# How to run a script
All available scripts can be called with the `npx be4stboad` command, when no script is specified, Be4stBoard will run the help script, showing the help menu to help users getting started.

When wanting to run a specific script run `npx be4stboard {script}`, for example `npx be4stboard setup` (which will run the setup script).

# Available scripts
Scripts available to users in the current verions.

## `help`
Shows the help menu, this is also the default when no script is selectecd.

## `bot`
This will start the Discord bot.

Please remember to first run the setup script to add the bot's credentials and the guild ID to the configuration. When skipping this step, the bot will not be able to start up correctly, since it can't log in.

## `setup`
A tool to guide users in entering the bot's credentials, guild ID and the required roles for certain actions.

When running, it will go through the values one by one. For guidance on authentication, please follow [this](https://github.com/twboom/Be4stBoardBot/wiki/Authentication) link.

For information about the permission, follow [this](https://github.com/twboom/Be4stBoardBot/wiki/Permissions) link.

## `deploy-commands`
The script to deploy the slash commands.

To be able to run this successfully, the bot needs all the authentication values to be filled in, this can be done with the [setup script](https://github.com/twboom/Be4stBoardBot/wiki/Scripts#setup).

## `download-files`
This will download all the assets, like the sound files, to a folder named `cache` next to your `config` folder.

This is an completely optional step. When the bot is starting up it will check for local files, if they are not download or aren't complete, the bot will exclusively use remote files. During the checking process, it will tell the user if it will be using the local files or not. When not complete, you can just run this script again and it will fix the files.

When running, it will check for (and if existing, emptying) the cache folder. After that, it will download all necessary files, this includes the list of sounds in JSON format ([found here](https://be4stboard.thijsboom.com/api/sounds.json)) and the sound files themself.

In terms of storage requirements, this will currently only take up about 1 megabyte, which is around 1 percent the total size of all files (with the rest being the bot itself and it's dependencies).