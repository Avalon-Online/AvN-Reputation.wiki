# Reputation Sources
When creating a faction, the most important part of its configuration is the list of sources that change the players reputation level.

Reputation sources are formatted as `[TRIGGER NAME]:[REPUTATION]`, with [TRIGGER NAME] being replaced by one of the below trigger names, and [REPUTATION] being replaced with how much reputation you want the player to gain (positive value) or lose (negative value.)

For example:
- `KILL_MOB:1` Gain +1 reputation for killing any living mob. Blood for the blood god!
- `BREAK_CORNFLOWER:-1` Lose -1 reputation for breaking a "cornflower" flower block. That's the elves' favorite flower...

## Vanilla Reputation Triggers
#### KILL_[MOB]
Reputation change is triggered by a living mob being killed by a player.
- `KILL_[MOB]` :: The player will gain or lose reputation for killing a specific mob. (Replace \[MOB\] with whatever you like, such as CREEPER)
- `KILL_MONSTER` :: The player will gain or lose reputation for killing a hostile mob.
- `KILL_ANIMAL` :: The player will gain or lose reputation for killing an animal.
- `KILL_MOB` :: The player will gain or lose reputation for killing any mob.

#### BREAK_[BLOCK]
Reputation change is triggered by a block being broken by a player.
- `BREAK_[BLOCK]` :: The player will gain or lose reputation for breaking a specific block. (Replace \[BLOCK\] with whatever you like, such as SPAWNER)
- `BREAK_BLOCK` :: The player will gain or lose reputation for breaking any block.

#### PLACE_[BLOCK]
Reputation change is triggered by a block being placed by a player.
- `PLACE_[BLOCK]` :: The player will gain or lose reputation for placing a specific block. (Replace \[BLOCK\] with whatever you like, such as BEACON)
- `PLACE_BLOCK` :: The player will gain or lose reputation for placing any block.

#### CRAFT_[ITEM]
Reputation change is triggered by a player crafting an item.
- `CRAFT_[ITEM]` :: The player will gain or lose reputation for crafting a specific item. (Replace \[ITEM\] with whatever you like, such as DIAMOND_SWORD)
- `CRAFT_ITEM` :: The player will gain or lose reputation for crafting any item.

#### PLAYER_DEATH
Reputation change is triggered by a player dying.
- `PLAYER_DEATH` :: The player will gain or lose reputation for dying.

#### PLAYER_LEVELUP
Reputation change is triggered by a player gaining EXP levels. Only works if the player's level goes UP, and fires once every time their level increases.
- `PLAYER_LEVELUP` :: The player will gain or lose reputation for gaining EXP levels.

## Plugin Reputation Triggers
#### KILL_MYTHIC_[MOB]
Reputation change is triggered by a player killing a MythicMob.
- `KILL_MYTHIC_[MOB]` :: The player will gain or lose reputation for killing a specific MythicMob. (Replace \[MOB\] with a MythicMob, such as SKELETALKNIGHT)
- `KILL_MYTHIC_MOB` :: The player will gain or lose reputation for killing any MythicMob.

#### CLASS_LEVELUP_[ANY]
Reputation change is triggered by a player leveling up their class in AvalonCombat.
- `CLASS_LEVELUP_[ANY]` :: The player will gain or lose reputation for leveling up their active class to a specific level. (Replace \[ANY\] with a level, such as 50)
- `CLASS_LEVELUP` :: The player will gain or lose reputation for leveling up their active class to any level.

#### AVN_CRAFT_[ITEM]
Reputation change is triggered by a player successfully crafting an item using Avalon Items' crafting interface.
- `AVN_CRAFT_[ITEM]` :: The player will gain or lose reputation for crafting a specific AvalonItem. (Replace \[ITEM\] with an AvalonItem, such as MYTHRILINGOT)
- `AVN_CRAFT_[TYPE]` :: The player will gain or lose reputation for crafting a specific AvalonItem type. (Replace \[TYPE\] with a valid AvalonItem type. Possible types are: MISC, WEAPON, ARMOR, TOOL )
- `AVN_CRAFT_ITEM` :: The player will gain or lose reputation for crafting any AvalonItem.

#### AVN_GATHER_[ITEM]
Reputation change is triggered by a player retrieving one item from an AvalonItems gathering point.
- `AVN_GATHER_[ITEM]` :: The player will gain or lose reputation for gathering a specific AvalonItem. (Replace \[ITEM\] with an AvalonItem, such as MYTHRILORE)
- `AVN_GATHER_ITEM` :: The player will gain or lose reputation for gathering any AvalonItem.