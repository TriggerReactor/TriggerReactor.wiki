Executors are the command you can use in the trigger. #MESSAGE is one of the executors provided, and if you are willing to, you can create your own Executor as well. 

# Executors Provided by TriggerReactor

|Executor|Arguments|Description|Usage|
|:------|:------|:------|:------|
|#STOP|None|Immediately stop the trigger|#STOP|
|#WAIT|[Integer]|Hold on for specified [Integer] seconds before next code execution|#WAIT 5|
|#COOLDOWN|[Integer]|Let players to wait [Integer] seconds until execute the trigger again|#COOLDOWN 10|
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
||[Double, Double, Double]||#TP 30 120 40|
|#SOUND|[Location, String, Volume, Pitch]|Play a sound at given location. Can only be heard by player|#SOUND player.getLocation() "LEVEL_UP" 1.0 1.0|
|#SOUNDALL|[Location, String, Volume, Pitch]|Play a sound at given location. Anyone near the location can hear it|#SOUNDALL player.getLocation() "LEVEL_UP" 1.0 1.0|
|#CALL|[String]|Activate another trigger. **Only Named Trigger can be called.**|#CALL "somecommandtrigger"|
||[Location]|Same context is used(which means if it's a command trigger, then subsequent #CALL will be assumed as command trigger as well.|#CALL block.getLocation()|
|#GUI|[String]|Open Inventory Trigger for specified name|#GUI "MainMenu"|