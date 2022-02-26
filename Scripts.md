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

## `setup`
A tool helping users to setup.

## `deploy-commands`
The script to deploy the slash commands.

## `download-files`
This will download all the assets, like the sound files, to a folder named `cache` next to your `config` folder.