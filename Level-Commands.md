# Reputation Level Commands
Avalon Reputation includes a system allowing admins to have dynamic commands run when a player reaches a certain reputation level. An example of this is displayed in the default `config.yml`, but here we will explore it in a little more detail.

## Format
You can see an example of the format in context in the default `config.yml` or on [this page](https://github.com/destradious/AvN-Reputation/wiki/Config). 
```YAML
    Commands:
      5:
        - "minecraft:say <player> reached reputation level 5 with Example!"
        - "minecraft:give <player> diamond"
      10:
        - "minecraft:give <player> netherstar"
```
Withing a faction's configuration, all you need to do is add a "Commands" section. You then specify a number, indicating the level, and the commands that will be executed when a player reaches that level under it.

In this example, when a player reaches reputation level 5 with this faction, a text message will appear saying the player reached reputation level 5 with the example faction. It will also give the player one diamond. If the player reaches reputation level, they will be given a netherstar.

By default, commands are run as the console, however if you want a command to be run by the player who just leveled up, simply add `!asPlayer` to the start of it. For example, `!asPlayer reputation` will make the player run `/reputation` automatically and display their reputation info.

## Placeholders
The commands support basic placeholders provided by Avalon Reputation, however if PlaceholderAPI is present on the server, any PlaceholderAPI placeholder is also functional within the commands.

- `<player>` :: The player's display name.
- `<level>` :: The level the player reached that triggered this command.
- `<faction>` :: The faction that this command is coming from.