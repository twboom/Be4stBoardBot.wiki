This has four actions with configurable permissions. The names in the setup reflect their commands in Discord.

# Available actions
* `soundboard-create`: To create the soundboard
* `channel-join`: Let the bot join a channel
* `channel-leave`: Remove the bot from a channel
* `help`: Display the help embed

# What value type to use
The values you can give the setup tool is either the name of the role or the ID of the role.

## Using the role's name
This is easier to setup, just fill in the name of the role (**case sensitive!**). In addition, it's also easier to check.

## Using the role's ID
This is harder to setup, you need to navigate into the settings and copy the ID and it does not reflect which role it is. However, it will not break when you change the role's name.

In conclusion, for temporary setups, I would recommend using the name, otherwise the role's ID is the only good option.