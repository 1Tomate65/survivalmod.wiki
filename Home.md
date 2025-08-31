# Welcome to the survivalmod wiki!
**This Wiki is not always up-to-date but I try my best to update it regurly.**

## **The Survival Command**
The survival command is a simple but elgent command to menage and send text outputs to players.
Examples:
* Rules - you can set diferent rules and anybody can read them without changing much
* Material List - Working with a team and meneging ethery Item needed can be dificult, here you can set up an list of items and who is responsable for it. 
* Changelog Made an Update to a Server give then the ability to read it with this command.

The Survival command has one commands that can also be found in the toggle command.
* language - Language is well to change the language and text output to the player.

Also the Survival Mod has three unique once:
* version - this can grab and give you the the version on modrinth and your installed one to send a message if the owner could update the mod
* autoupdate - This is more of a devfix if something is more broken and a file in the config needs a rewrite. This could be called hardreset or something.
* reload - Reload reloads the survial.json file located in "config/survival/version/survival.json" and changes the text from the outputs to whataver you changed it too. 
**Quick side note**: 
A Reload does change the output of existing subcommands but it cannnot add new once.


## **Toggle**
Toggle is big and complex but also simple at the same time.

**/toggle timeplayed**
With this command you can show to yourself how long you've been on a world.
Note: This grabs the date from the playerdate in the world directory

**/toggle stone actionbar mined**
I know a lot of perameters, but bear with me ok?
first /toggle is just the command its always there.
Secend "stone" this can be anything if its available. yes even a zombie.
In the fird spot is the location, where you want to see it. So in this case the stone will be showen in the actionbar. The thing above your hotbar, in case you don't know that.
And lastly "mined" in case of a Zombie you could or might want to show killed or killed_by because it shows how much you did a certain thing.

Examples by default 
So If The command is like this:
/toggle stone actionbar mined
it whould show like this:
You've mined 0-(-1) stone

But if you send this command: 
/toggle zombie chat killed
It whould show like this in chat
> You've killed 0 Zombie's.

> You've killed 10 Zombie's.

> You've killed 20 Zombie's.

> You've killed 30 Zombie's.
...

tile is like actionbar constalty updatting while chat is only in groups of ten but this number can be modefied to anything in conf.json   "ChatMsgFrequency"


## **Bugs & Nots**
The Survival Mod is in its early phase, so there are notable bugs and misbehavior that are known und activly or inactivly worked on.
Here is a small list with all of them that are know:
* Nether_shalter_1 + 2 are identicle and spawn always in a grid like pattern on the netheroof
* The Plains Biome Structures spawn always in a group like formation (if it can)
* All End Structures could generate in the void
* The Loot of Most structures are to much and way to op
* There is no structure for the tundra or any snowy biome

