Executors are the command you can use in the trigger. #MESSAGE is one of the executors provided, and if you are willing to, you can create your own Executor as well. 

# Executors Provided by TriggerReactor

|Executor|Arguments|Description|Usage|
|:------|:------|:------|:------|
|#STOP|None|Immediately stop the trigger|#STOP|
|#WAIT|[Number]|Hold on for specified [Number] seconds before next code execution|#WAIT 5|
|||You **CANNOT USE** this Executor in sync mode.||
|#COOLDOWN|[Number]|Let players to wait [Number] seconds until execute the trigger again|#COOLDOWN 10|
|#BROADCAST|[String]|Broadcast message to all the players|#BROADCAST "Hello, World!"|
|#CMD|[String]|Enforce the current player to execute command|#CMD "spawn"|
||[String, Boolean]|    and also append arguments|#CMD "spawn" true|
|#CMDOP|[String]|Enforce the current player to execute command ignoring permissions|#CMDOP "spawn"|
||[String, Boolean]|    and also append arguments|#CMDOP "spawn" true|
|#CMDCON|[String]|Execute the command on console|#CMDCON "op "+player.getName()|
||[String, Boolean]|    and also append arguments|#CMDCON "op" true|
|#LOG|[String, String, ...]|Send message to console|#LOG "Hi from "+player.getName()|
||||#LOG "Hi from "+player.getName()|
|#MESSAGE|[String, String, ...]|Send message to current player|#MESSAGE "Hi "+player.getName()|
||||#LOG "Hi " player.getName()|
|#TP|[Location]|Teleport the current player to the specified location|#TP {"test.locations.loc1"}|
||[Number, Number, Number]||#TP 30 120 40|
|#SOUND|[Location, String, Number(volume), Number(pitch)]|Play a sound at given location. Can only be heard by player. [SoundList](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)|#SOUND player.getLocation() "LEVEL_UP" 1.0 1.0|
|#SOUNDALL|[Location, String, Number(volume), Number(pitch)]|Play a sound at given location. Anyone near the location can hear it. [SoundList](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)|#SOUNDALL player.getLocation() "LEVEL_UP" 1.0 1.0|
|#CALL|[String]|Activate another trigger. **Only Named Trigger can be called.**|#CALL "somenamedtrigger"|
|#GUI|[String]|Open Inventory Trigger for specified name|#GUI "MainMenu"|
|#CANCELEVENT|None|Cancel the event that has activated the Trigger.|#CANCELEVENT|
|||This Executor is **ONLY** for sync mode.||
|#SERVER|[String]|Send player to specified server|#SERVER "lobby"|
|#GIVE|[ItemStack...]|Give item(s) to the current player.|#GIVE {"items.0"}|
||||#GIVE arrayOfItems|
|#SPAWN|[String]|Spawn entity at player's location. [EntityNames](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)|#SPAWN "CREEPER"|
||[Location, String]|Spawn entity at specified location. [EntityNames](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)|#SPAWN {"locations.creeperspawner"} "CREEPER"|
|#GIVE|[ItemStack]|Give item to current player|#GIVE {items.myItem}|
|#SPAWN|[String]|Spawn entity at current player's location|#SPAWN "CPEEPER"|
||[Location, String]|Spawn entity at provided location|#SPAWN player.getLocation() "CREEPER"|