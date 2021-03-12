This page covers all information on creating and setting up an arena.

If you're in a hurry, or simply too lazy to read the whole thing, [jump down for the summary](https://github.com/OllozSays/OllozSays/wiki/Create-an-arena#summary).

## Understanding arena parts
The arena consists of many important parts that are used in tasks and missions.

1. **Arena center**: A location that is set and marked as the "center position". It is used in many tasks and missions that need to have a central location to function on. For example, `Ride a minecart` will spawn and spread X amount of minecarts randomly around the arena center.

2. **Arena blocks**: These represent the modifiable blocks that each task has the permission to change in order to carry on the mission. <br><br>Arena blocks are used in certain tasks that require blocks. For example, the `Mine X block` task will fill these blocks randomly so players can mine the requested block.<br><br>Sponge blocks below demonstrate what is considered "arena blocks".
<br>

![Sponge blocks marking the arena blocks](https://i.imgur.com/L3nLJ2O.png)
   
## Preparing your arena
1. Prepare the map / building you want to use for your arena
   * Generally, it is recommended to use circle-like shapes. These will often leverage the plugin's random-circle distribution and offer overall better gameplay.
  ![A circled arena of 10 blocks radius](https://i.imgur.com/VwgEOv8.png)

2. **Mark the arena center!** This is important as it will be used for many missions and tasks.

3. **Select and copy your arena with WorldEdit**: Run //copy.

## Create your arena
To create your arena, run the following command:
> /ollozsays arena create \<key> \<display name> \[-dm]

Parameters:
- **key**: The arena key. This is unique for every arena and is used whenever referencing to the arena. Once created, it cannot be changed. Can include numbers, alphabet, dashes and underscores.
- **display name**: The display name for the arena. This will be displayed on signs, scoreboards and chat messages. Can be changed any time. Can include includes, alphabet, dashes, underscores, spaces, whatever.
- **-dm**: An optional flag to determine whether is the arena a death match arena[1] or not.

## Setting up your arena
1. **Set the arena center**

![Center](https://i.imgur.com/bPJG1eF.png)

2. **Set spawn-points**
Spawn-points are the locations in which players are teleported to when the game starts / once they join (if no lobby is set)

![Spawn-point](https://i.imgur.com/zl1Vk2O.png)

3. **Configure the tasks in the arena**
Here we want to add or remove the games/tasks/missions in the arena.
 <br>The easiest and fastest way to do this is through the **/ollozsays tasks list \<arena key>**
 <br>This will list all the tasks (40+) in this arena, and you can add or remove them through the chat menu.

![Chat list](https://i.imgur.com/BceDcGT.png)

 The command feedback will appear in your action bar 

![Example of adding a task](https://i.imgur.com/2p3kW08.png)

4. **Configure the arena numbers**
You can configure the arena's minimum and maximum players through the GUI by running **/ollozsays arena settings \<arena key>**

![The settings GUI](https://i.imgur.com/SP4Eeqo.png)

5. **Set the arena blocks (see above for definition)**:
These are the blocks that will be filled by some tasks that need blocks, such as "Mine X Block"

![Sponge blocks marking the arena blocks](https://camo.githubusercontent.com/cfbaeb16f1191bcee54819fbfbb5efb27c395d2b3174e43cf668e6b37b86aa37/68747470733a2f2f692e696d6775722e636f6d2f4c336e4c4a324f2e706e67)

Run **/ollozsays blocks \<arena key>**. You will receive a wand, similar to WorldEdit's. Select the region which contains all the arena blocks (which will scan for sponges, changeable in config). After selecting the 2 corners, run /**ollozsays blocks \<arena key>** again, and it will scan the blocks.

## Finishing up
To make sure your arena is fully setup, run **/ollozsays whydisabled \<arena key>**. If it lists anything, then it means you missed something. Otherwise, you're good to go!

You can also do additional setup if needed:
- **Set a lobby**: Go to the lobby and run **/ollozsays arena lobby \<arena key>**.
- **Create a join sign**: Place a sign and write the following:
> [ollozsays]
> <br>\<arena key>

## Summary

 1. Select the arena with WorldEdit, and run `//copy`
 2. Run `/ollozsays arena create <key> <display name> [-dm]`
 3.  Set the center with `/ollozsays arena center <arena key>`
 4. Set the spawn-points with `/ollozsays arena spawnpoint <arena key> <index>`
 5. Add/list tasks with `/ollozsays tasks list <arena key>`
 6. Configure the arena with `/ollozsays arena settings <arena key>`
 7. Set arena blocks with `/ollozsays blocks <arena>`
 8. **(Optional)** Set the lobby with `/ollozsays arena lobby <arenea key>`
 9. **(Optional)** Create a sign with the following lines:
 > [ollozsays]
 > <br>\<arena key>
 