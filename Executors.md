Executors are the command you can use in the trigger. #MESSAGE is one of the executors provided, and if you are willing to, you can create your own Executor as well. 

# Common Executors

This is a list of the executors you will use most often. Be careful when putting in arguments. 

Things to note:
* **Strings have double quotes, while numbers, variables, and boolean do not.**

### #STOP `#STOP`
Immediately stop the script. Anything after this will not be run. 

### #WAIT `#WAIT 5`
Pause the script for a time in seconds.

### #COOLDOWN `#COOLDOWN 10`
Add a cooldown to the trigger in seconds.

### #BROADCAST `#BROADCAST "Hello Server!"`
Broadcast a message to all players. 

### #CMD `#CMD "spawn"`
Make the current player execute a command. 
* Append arguments like this: `#CMD "spawn" true`

### #CMDOP `#CMDOP "spawn"`
Make the current player execute a command as an OP.
* Append arguments like this: `#CMDOP "spawn" true`

### #CMDCON `#CMDCON "version"`
Executes a command through console.
* Append arguments like this: `#CMDCON "version" true`

### #LOG `#LOG "Hello Console!"`
Sends a message to console.

### #MESSAGE `#MESSAGE "Hello There!"`
Sends a message to the player.

### #TP `#TP 100 60 100`
Teleports the player to coordinates x, y, and z. You can also use a global variable in place of coordinates.

### #SOUND `#SOUND player.getLocation() "LEVEL_UP" 1.0 1.0`
Plays a sound to the player at the given location. The numbers after the sound name are volume, then pitch. 

* [List of Sounds](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)
* **Volume:** Should be 0.0 to 1.0.
* **Pitch:** Can be 0.5 to 2.0.

### #SOUNDALL `#SOUNDALL player.getLocation() "LEVEL_UP" 1.0 1.0`
Same as #SOUND, except all players can hear it. Volume is a bit different here. It can be higher than 1.0, but it will not increase in volume. Instead, it will start to increase the distance that players can hear the sound.

### #CALL `#CALL "NamedTrigger"`
Execute a named trigger. 
* **Advanced Users:** By default, named triggers will run synchronously. To run concurrently: `#CALL "NamedTrigger" false`

### #GUI `#GUI "MainMenu"`
Opens an inventory trigger.

### #CANCELEVENT `#CANCELEVENT`
Cancel the event that has activated the trigger.

### #SERVER `#SERVER "lobby"`
For bungeecord setups. Sends the player to specified server.

### #GIVE `#GIVE {"items.0"}`
Gives an item to the player.
* You can use item() function to create a new item instead. 
    * `#GIVE item(1, 2)` - Give two stones
    * `#GIVE item(1, 2, 3)` - Give two diorites

### #SPAWN `#SPAWN "CREEPER"`
Spawn an entity at the players location.
* [List of Entities](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)
* You can use a global variable to set the location: `#SPAWN {"locations.creeperspawner"} "CREEPER"`

### #CLEARCHAT `#CLEARCHAT`
Clear current player's chat. 

### #CLOSEGUI `#CLOSEGUI`
Close the inventory which the player is currently watching.

### #MODIFYPLAYER `#MODIFYPLAYER "HEALTH" 10`
Modify the current player.

|Type|Value|Desc|
|:------|:------|:------|
|HEALTH|Number|20 is MAX heart for vanilla|
|FOOD|Number|20 is MAX food for vanilla|
|SATURATION|Number|not sure what it does|
|EXP|Number|0.0 to 1.0. 1.0 is full bar|
|WALKSPEED|Number|0.2 is the default|
|FLYSPEED|Number|0.1 is the default|
|FLY|Boolean|true for enable; false for disable|
|GAMEMODE|String|SURVIVAL, CREATIVE, ADVENTURE, SPECTATOR(may not work for old versions)|
|MAXHEALTH|Number|Max health of player. Similar to HEALTH|