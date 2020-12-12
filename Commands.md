# Avalon Reputation Commands
Avalon Reputation comes with a set of commands for testing or manipulating reputation values. Commands have not yet been extensively implemented, but here you can find a list of what is present so far.

## List of Commands

### /reputation OR /avnr
The generic Avalon Reputation command. If this command is run without any extra information, it will display the reputation info of whoever ran the command.

If a player name is provided afterwords (`/reputation Marc_Seamus`) then it will display the reputation info for the named player if they are online.

### /reputation version
View version information about the plugin.

### /reputation checklevel [faction] [level]
Check how much reputation would be required for a player to reach a certain faction's reputation level. Replace [faction] with the name of a faction configured in the `config.yml`. Replace [level] with the level you want to see the requirements for.

### /reputation setrep [player] [faction] [amount]
Set a player's reputation to a specific value. Replace [player] with the display name of an online player (offline support coming soon). Replace [faction] with the name of a faction configured in the `config.yml`. Replace [amount] with the amount of reputation you want the player to have.

### /reputation addrep [player] [faction] [amount]
Similar to `setrep`, but instead adds reputation to the players existing reputation value.

### /reputation setlevel [player] [faction] [level]
Set a player's reputation level to a specific value. Replace [player] with the display name of an online player (offline support coming soon). Replace [faction] with the name of a faction configured in the `config.yml`. Replace [level] with the level you want this player to have.
