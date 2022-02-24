# Installing Node.js
This bot is written in Javascript using the [Discord.js](https://discord.js.org/) library (don't worry, you don't have to install all dependencies).

In order to run this bot, you need a recent version of `Node.js` and `npm`. You can download those [here](https://nodejs.org/) (`npm` comes bundled).
If you already have those, I advise you to install the latest update.

# Downloading Be4stBoard Bot
* Create a folder on your computer for the files to live in
* Open your terminal in that folder (on windows you can do this by typing `cmd` into the navigation bar in Windows Explorer)

# Using Be4stBoard
* Run `npx be4stboard`, it might ask you if you want to download it and/or it's dependencies, answer yes to all of it

Now you have be4stboard installed, at least for some time. When booting up the bot later, it might ask to install it again.

## Setting up
* Run `npx be4stboard setup`, this will generate the config files and provides an easy tool 
* Fill in the `Authentication` section, information on how to obtain these values is available [here](https://github.com/twboom/Be4stBoardBot/wiki/Authentication).
* Fill in the `Permissions` section, information on how to obtain these values is available [here](https://github.com/twboom/Be4stBoardBot/wiki/Permissions).
* Run `npx be4stboard deploy-commands`, this will tell Discord which slash commands the bot will use. You'll only need to do this once for every bot account!

## Running the bot
* Run `npx be4stboard bot`, this will start the bot. If it doesn't give any errors, you've set it up right!
* To stop the bot, type `ctrl` + `c`. This will stop the script, after that, you can close the terminal