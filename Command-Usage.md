
# Command Usage
This page will cover information on using commands, with examples and extra details wherever needed.

Main plugin command: **/ollozsays**

# Overview
**Things to know**:
- `<parameter>` means the parameter is required
- `[parameter]` means the parameter is optional
- `[-parameter]` means the parameter is an optional switch. For example, `[-dm]` means you can optionally add `-dm` to your command (in which the switch has certain behavior), or simply not to.
---
**User commands**:
- `/ollozsays join [arena]`
- `/ollozsays leave`
- `/ollozsays forcestart` *not by default*

**Arena commands**:
- `/ollozsays arena create <arena key> <arena display name> [-dm]`
- `/ollozsays arena delete <arena>`
- `/ollozsays arena regenerate <arena>`
- `/ollozsays arena center <arena>`
- `/ollozsays arena spectatingpoint <arena>`
- `/ollozsays arena parkourspawnpoint <arena>`
- `/ollozsays arena parkourfinish <arena>`
- `/ollozsays arena settings <arena>`
- `/ollozsays arena spawnpoint <arena> <index>`

**More arena commands**:
- `/ollozsays editbuilding <arena>`
- `/ollozsays whydisabled <arena>`
- `/ollozsays blocks <arena>`
- `/ollozsays listarenas`

**Tasks commands**:
- `/ollozsays tasks list <arena>`
- `/ollozsays tasks add <arena> <task>`
- `/ollozsays tasks remove <arena> <task>`
- `/ollozsays testparkour <arena>`

**Admin commands**:
- `/ollozsays reload`
- `/ollozsays debugplayer <player>`

## User commands
### `/ollozsays join [arena]`
**Permission**: ollozsays.commands.join<br>
**Description**: Join an arena or find one<br>
**Arguments**:
- `[arena]`: The arena to join. If not specified, they will be sent to the most filled arena that still accepts players.


----------


### `/ollozsays leave`
**Permission**: ollozsays.commands.leave<br>
**Description**: Leave your current arena


----------


### `/ollozsays forcestart`
**Permission**: ollozsays.commands.forcestart<br>
**Description**: Bypass the arena countdown and instantly start the arena. *This will not start the arena if, for example, it does not have enough players.*


----------


## Arena commands
### `/ollozsays arena create <arena key> <arena display name> [-dm]`
**Permission**: ollozsays.commands.arena<br>
**Description**: Creates an arena with the specified settings<br>
**Arguments**:
- `<arena key>`: The *unique* key of the arena. This key only consists of alphanumeric characters and underscore. For example, `test_arena5`, or `JungleArena`, or `wasteLand`
- `<arena display name>`: The *displayed* visible name of the arena. This can be literally *anything*, and will be displayed on signs, scoreboards and chat. For example, `The Great Jungle`.
- `[-dm]`: Whether is the arena a [death match arena](https://github.com/OllozSays/OllozSays/wiki/Plugin-terms#arena) (see: Death Match)

**Examples**: 
- `/ollozsays arena create zoo The Zoo`
- `/ollozsays arena create citadel The Great Citadel -dm`


----------
### `/ollozsays arena delete <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Permanently deletes an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to delete

----------
### `/ollozsays arena regenerate <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Regenerate an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to regenerate

----------
### `/ollozsays arena center <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the [center](https://github.com/OllozSays/OllozSays/wiki/Plugin-terms#arena-center) of an arena to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

----------
### `/ollozsays arena spectatingpoint <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the spectating spawn-point of an arena to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

----------
### `/ollozsays arena parkourspawnpoint <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the spawn-point/starting location of the parkour task in an arena to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

----------
### `/ollozsays arena parkourfinish <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the finishing location of the parkour task in an arena to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

----------
### `/ollozsays arena settings <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Displays the settings GUI for an arena, which allows for further customizing<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

----------
### `/ollozsays arena spawnpoint <arena> <index>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the spawn-point of a specific player index (1, 2, etc.) to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for
- `<index>`: The index of the player. Note that you can use `all` to set the spawn-point of *all* players to your location.

## More arena commands

### `/ollozsays editbuilding <arena>`
**Permission**: ollozsays.commands.editbuilding<br>
**Description**: [Edit the building of an arena](https://github.com/OllozSays/OllozSays/wiki/Edit-arena-building)<br>
**Arguments**:
- `<arena>`: The key of the arena to edit for

----------
### `/ollozsays whydisabled <arena>`
**Permission**: ollozsays.commands.whydisabled<br>
**Description**: Get a summary of what needs to be setup in order for the arena to work.<br>
**Arguments**:
- `<arena>`: The key of the arena to check for

----------
### `/ollozsays blocks <arena>`
**Permission**: ollozsays.commands.blocks<br>
**Description**: Set the [arena blocks](https://github.com/OllozSays/OllozSays/wiki/Plugin-terms#arena-blocks) for an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

----------
### `/ollozsays listarenas`
**Permission**: ollozsays.commands.listarenas<br>
**Description**: Lists all arenas, with clickable chat messages to take actions on<br>

## Tasks commands

### `/ollozsays tasks add <arena> <task>`
**Permission**: ollozsays.commands.tasks<br>
**Description**: Add a task to an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to add for
- `<task>`: The name of the task to add. You can use tab-completions for help in using the appropriate task name.

---
### `/ollozsays tasks remove <arena> <task>`
**Permission**: ollozsays.commands.tasks<br>
**Description**: Remove a task from an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to remove from
- `<task>`: The name of the task to remove. You can use tab-completions for help in using the appropriate task name.

---
### `/ollozsays tasks list <arena>`
**Permission**: ollozsays.commands.tasks<br>
**Description**: Lists all tasks in an arena. This can be helpful in order to effectively add a large number of tasks easily.<br>
**Arguments**:
- `<arena>`: The key of the arena to list tasks for

---
### `/ollozsays testparkour <arena> [parkour]`
**Permission**: ollozsays.commands.testparkour<br>
**Description**: Pastes a schematic of the arena parkour on the center, in order to allow you to examine how it would look in-game as well as set the spawn-point and finishing location<br>
**Arguments**:
- `<arena>`: The key of the arena to paste for
- `[parkour]`: The parkour task to paste. Leave empty to use the first available.

## Admin commands
### `/ollozsays reload`
**Permission**: ollozsays.commands.reload<br>
**Description**: Reloads all configuration files and updates settings<br>

---
### `/ollozsays debugplayer <player> `
**Permission**: ollozsays.commands.debugplayer<br>
**Description**: Prints out some helpful information about a specific player, like the arena they are in, and whether are they spectating or not, etc.<br>
**Arguments**:
- `<player>`: The player to print information for