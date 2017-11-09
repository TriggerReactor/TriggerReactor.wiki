Executors are the command you can use in the trigger. #MESSAGE is one of the executors provided, and if you are willing to, you can create your own Executor as well. 

# Executors Provided by TriggerReactor

|Executor|Arguments|Description|Usage|VT|Skript|
|:------|:------|:------|:------|:------|:------|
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
|#CALL|[String, Boolean]|Activate another trigger. **Only Named Trigger can be called.** the second boolean parameter tells TriggerReactor that you want to execute the NamedTrigger Synchronously or not. Set it false will spawn a new thread that executes NamedTrigger concurrently.|#CALL "somenamedtrigger" false|
|#GUI|[String]|Open Inventory Trigger for specified name|#GUI "MainMenu"|
|#CANCELEVENT|None|Cancel the event that has activated the Trigger.|#CANCELEVENT|
|||This Executor is **ONLY** for sync mode.||
|#SERVER|[String]|Send player to specified server|#SERVER "lobby"|
|#GIVE|[ItemStack...]|Give item(s) to the current player.|#GIVE {"items.0"}|
||||#GIVE arrayOfItems|
|#SPAWN|[String]|Spawn entity at player's location. [EntityNames](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)|#SPAWN "CREEPER"|
||[Location, String]|Spawn entity at specified location. [EntityNames](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)|#SPAWN {"locations.creeperspawner"} "CREEPER"|

## WORLD module

|Executor|Arguments|Description|Usage|
|:------|:------|:----:|:------|
|#WORLD:DOORCLOSE|[Location]|||
|#WORLD:DOOROPEN|[Location]|||
|#WORLD:DOORTOGGLE|[Location]|||
|#WORLD:DROPITEM|[ItemStack, Location]|Spawn specified itemstack at location.|#WORLD:DROPITEM item(1,1) player.getLocation()|
||[String, Integer, String<formated>, Location]|Spawn item with specified name, quantity, and enchantments at location. |#WORLD:DROPITEM "STONE" 5 "durability:2,luck:1" player.getLocation()|
|||Every item name must be one from the [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)||
|||Enchantments must be "none" or a list of enchantments formatted in a string like so: "enchantment1:level,enchantment2:level...". Example: "durability:2,luck:1". Every enchantment name must be a name from the [Enchantment](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)||
||[String, Integer, String<formated>, Number, Number, Number]|Same as above, but you can provide location to this executor right away|#WORLD:DROPITEM "STONE" 5 "durability:2,luck:1" 50.5 100 50.8|
||[String, Integer, Integer, String<formated>, Location]|Same as above, but you can specify the data value of block. The order is ItemName, ItemData, and ItemQuantity.|#WORLD:DROPITEM "STONE" 1 5 "durability:2,luck:1" player.getLocation()|
||[String, Integer, Integer, String<formated>, Number, Number, Number]|save as above.|#WORLD:DROPITEM "STONE" 2 5 "durability:2,luck:1" 50.5 100 50.8|
|#WORLD:FALLINGBLOCK|[String, Location]|||
||[String, Integer, Location]|||
|#WORLD:ITEMFRAMEROTATE|[String, Location]|||
|#WORLD:ITEMFRAMESET|[String, Location]|||
||[String, Integer, Integer, Integer]|||
||[String, Integer, Location]|||
||[String, Integer, Integer, Integer, Integer]|||
|#WORLD:LEVEROFF|[Location]|||
|#WORLD:LEVERON|[Location]|||
|#WORLD:LEVELTOGGLE|[Location]|||
|#WORLD:SETBLOCK|[String, Location]|||
||[String, Integer, Location]|||
|#WORLD:SIGNEDIT|[Integer, String, Location]|||