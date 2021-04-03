This page will cover the terms in the plugin which you are likely to stumble upon in the upcoming pages.

This is written entirely for clearing up purposes.

## Arena

An arena is the system in which a game runs on. It is the sum of players, game map, tasks, and the game cycle. You can also call it the "game", though this isn't an accurate description.

**An arena can be one of two modes:**

-   **Normal**: This is the default mode. Players here accumulate points in tasks they finish and don't get anything (unless configured) in tasks they don't finish.
-   **Death Match**: This mode offers the concepts of _lives_. All players start with the same amount of lives when the game starts, and every time the player fails a task, their lives will go down by 1. When a player loses all their lives (i.e becomes zero), they will be put into spectating and will be considered out of the game.

See the [Create an arena](https://github.com/OllozSays/OllozSays/wiki/Create-an-aren) wiki page for a full tutorial on creating an arena and setting it up.

## Task

A task represents a mission that players must do in order to acquire points in the arena. An example task is **Tame the horse**, or **Smelt the iron ore**. Upon completion, players are rewarded.

**There are 2 ways of rewarding players:**

-   **By finishing order**: This means players will be rewarded according to the position in which they finished the task. As in:
    -   The player who finishes 1st receives 3 points
    -   The player who finishes 2nd receives 2 points
    -   The rest of the players receive 1 point if they finished.
    -   Players who did not finish the task do not receive any point.
-   **Finishing**: This means all players will be rewarded equally regardless of who finished first. This is usually used in tasks which, by their nature, cannot be finished. For example, **Don't get stricken by lightning** cannot have an order of who finished first, because it's a win-lose task. In such tasks, players are rewarded equally.

## Arena blocks

These represent the blocks that each task has the permission to change in order to carry on the mission.

Arena blocks are used in certain tasks that require blocks. For example, the `Mine X block` task will fill these blocks randomly so players can mine the requested block.

Sponge blocks below demonstrate what is considered "arena blocks".

See [Create an arena - Setting up arena - Set the arena blocks](https://github.com/OllozSays/OllozSays/wiki/Create-an-arena#setting-up-your-arena).

![https://i.imgur.com/L3nLJ2O.png](https://i.imgur.com/L3nLJ2O.png)

## Arena center

This is a position (the center) in an arena in which tasks will revolve around. For example, the `Attack the enderman holding X` task will spawn an amount of endermen around the center within a specific radius.

Lots of checks depend on the arena center. For example, to check if the player is under the arena, their Y level is compared to the Y level of the arena center.

## Musical chairs mode

Musical chairs mode refers to the count of elements available in the task. When enabled (in certain tasks), the elements spawned will be less than the player count by 1.

**Example**:
Musical chairs mode is enabled in the `Get Into Minecart` task. There are 5 players in the arena. The amount of minecarts spawned will be 4.