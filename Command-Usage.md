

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
- [`/ollozsays join [arena]`](#ollozsays-join-arena)
- [`/ollozsays leave`](#ollozsays-leave)
- [`/ollozsays forcestart`](#ollozsays-forcestart) *not by default*

**Arena commands**:
- [`/ollozsays arena create <arena key> <arena display name> [-dm]`](#ollozsays-arena-create-arena-key-arena-display-name--dm)
- [`/ollozsays arena delete <arena>`](#ollozsays-arena-delete-arena)
- [`/ollozsays arena regenerate <arena>`](#ollozsays-arena-regenerate-arena)
- [`/ollozsays arena center <arena>`](#ollozsays-arena-center-arena)
- [`/ollozsays arena spectatingpoint <arena>`](#ollozsays-arena-spectatingpoint-arena)
- [`/ollozsays arena parkourspawnpoint <arena>`](#ollozsays-arena-parkourspawnpoint-arena)
- [`/ollozsays arena parkourfinish <arena>`](#ollozsays-arena-parkourfinish-arena)
- [`/ollozsays arena settings <arena>`](#ollozsays-arena-settings-arena)
- [`/ollozsays arena spawnpoint <arena> <index>`](#ollozsays-arena-spawnpoint-arena-index)

**More arena commands**:
- [`/ollozsays editbuilding <arena>`](#ollozsays-editbuilding-arena)
- [`/ollozsays whydisabled <arena>`](#ollozsays-whydisabled-arena)
- [`/ollozsays blocks <arena>`](#ollozsays-blocks-arena)
- [`/ollozsays listarenas`](#ollozsays-listarenas)

**Tasks commands**:
- [`/ollozsays tasks add <arena> <task>`](#ollozsays-tasks-add-arena-task)
- [`/ollozsays tasks remove <arena> <task>`](#ollozsays-tasks-remove-arena-task)
- [`/ollozsays tasks list <arena>`](#ollozsays-tasks-list-arena)
- [`/ollozsays testparkour <arena>`](#ollozsays-testparkour-arena-parkour)

**Admin commands**:
- [`/ollozsays reload`](#ollozsays-reload)
- [`/ollozsays debugplayer <player>`](#ollozsays-debugplayer-player-)

## User commands
### `/ollozsays join [arena]`
**Permission**: ollozsays.commands.join<br>
**Description**: Join an arena or find one<br>
**Arguments**:
- `[arena]`: The arena to join. If not specified, they will be sent to the most filled arena that still accepts players.

<br>[↑ Back to top](#overview)

----------


### `/ollozsays leave`
**Permission**: ollozsays.commands.leave<br>
**Description**: Leave your current arena
<br>[↑ Back to top](#overview)

----------


### `/ollozsays forcestart`
**Permission**: ollozsays.commands.forcestart<br>
**Description**: Bypass the arena countdown and instantly start the arena. *This will not start the arena if, for example, it does not have enough players.*
<br>[↑ Back to top](#overview)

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

<br>[↑ Back to top](#overview)

----------
### `/ollozsays arena delete <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Permanently deletes an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to delete

<br>[↑ Back to top](#overview)

----------
### `/ollozsays arena regenerate <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Regenerate an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to regenerate

<br>[↑ Back to top](#overview)

----------
### `/ollozsays arena center <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the [center](https://github.com/OllozSays/OllozSays/wiki/Plugin-terms#arena-center) of an arena to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

<br>[↑ Back to top](#overview)

----------
### `/ollozsays arena spectatingpoint <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the spectating spawn-point of an arena to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

<br>[↑ Back to top](#overview)

----------
### `/ollozsays arena parkourspawnpoint <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the spawn-point/starting location of the parkour task in an arena to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

<br>[↑ Back to top](#overview)

----------
### `/ollozsays arena parkourfinish <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the finishing location of the parkour task in an arena to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

<br>[↑ Back to top](#overview)

----------
### `/ollozsays arena settings <arena>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Displays the settings GUI for an arena, which allows for further customizing<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

<br>[↑ Back to top](#overview)

----------
### `/ollozsays arena spawnpoint <arena> <index>`
**Permission**: ollozsays.commands.arena<br>
**Description**: Sets the spawn-point of a specific player index (1, 2, etc.) to your location<br>
**Arguments**:
- `<arena>`: The key of the arena to set for
- `<index>`: The index of the player. Note that you can use `all` to set the spawn-point of *all* players to your location.

<br>[↑ Back to top](#overview)

## More arena commands

### `/ollozsays editbuilding <arena>`
**Permission**: ollozsays.commands.editbuilding<br>
**Description**: [Edit the building of an arena](https://github.com/OllozSays/OllozSays/wiki/Edit-arena-building)<br>
**Arguments**:
- `<arena>`: The key of the arena to edit for

<br>[↑ Back to top](#overview)

----------
### `/ollozsays whydisabled <arena>`
**Permission**: ollozsays.commands.whydisabled<br>
**Description**: Get a summary of what needs to be setup in order for the arena to work.<br>
**Arguments**:
- `<arena>`: The key of the arena to check for

<br>[↑ Back to top](#overview)

----------
### `/ollozsays blocks <arena>`
**Permission**: ollozsays.commands.blocks<br>
**Description**: Set the [arena blocks](https://github.com/OllozSays/OllozSays/wiki/Plugin-terms#arena-blocks) for an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to set for

<br>[↑ Back to top](#overview)

----------
### `/ollozsays listarenas`
**Permission**: ollozsays.commands.listarenas<br>
**Description**: Lists all arenas, with clickable chat messages to take actions on<br>

<br>[↑ Back to top](#overview)

## Tasks commands

### `/ollozsays tasks add <arena> <task>`
**Permission**: ollozsays.commands.tasks<br>
**Description**: Add a task to an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to add for
- `<task>`: The name of the task to add. You can use tab-completions for help in using the appropriate task name.

<br>[↑ Back to top](#overview)

---
### `/ollozsays tasks remove <arena> <task>`
**Permission**: ollozsays.commands.tasks<br>
**Description**: Remove a task from an arena<br>
**Arguments**:
- `<arena>`: The key of the arena to remove from
- `<task>`: The name of the task to remove. You can use tab-completions for help in using the appropriate task name.

<br>[↑ Back to top](#overview)

---
### `/ollozsays tasks list <arena>`
**Permission**: ollozsays.commands.tasks<br>
**Description**: Lists all tasks in an arena. This can be helpful in order to effectively add a large number of tasks easily.<br>
**Arguments**:
- `<arena>`: The key of the arena to list tasks for

<br>[↑ Back to top](#overview)

---
### `/ollozsays testparkour <arena> [parkour]`
**Permission**: ollozsays.commands.testparkour<br>
**Description**: Pastes a schematic of the arena parkour on the center, in order to allow you to examine how it would look in-game as well as set the spawn-point and finishing location<br>
**Arguments**:
- `<arena>`: The key of the arena to paste for
- `[parkour]`: The parkour task to paste. Leave empty to use the first available.

<br>[↑ Back to top](#overview)

## Admin commands
### `/ollozsays reload`
**Permission**: ollozsays.commands.reload<br>
**Description**: Reloads all configuration files and updates settings<br>

<br>[↑ Back to top](#overview)

---
### `/ollozsays debugplayer <player> `
**Permission**: ollozsays.commands.debugplayer<br>
**Description**: Prints out some helpful information about a specific player, like the arena they are in, and whether are they spectating or not, etc.<br>
**Arguments**:
- `<player>`: The player to print information for

<br>[↑ Back to top](#overview)
