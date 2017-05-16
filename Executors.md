Executors are the command you can use in the trigger. #MESSAGE is one of the executors provided, and if you are willing to, you can create your own Executor as well. 

# Executors Provided by TriggerReactor

|Executor|Arguments|Description|Usage|
|:------|:------|:------|:------|
|#STOP|None|Immediately stop the trigger|#STOP|
|#WAIT|[Integer]|Hold on for specified [Integer] seconds before next code execution|#WAIT 5|
|#COOLDOWN|[Integer]|Let players to wait [Integer] seconds until execute the trigger again|#COOLDOWN 10|
|#BROADCAST|[String]|Broadcast message to all the players|#BROADCAST "Hello, World!"|
|#CMD|[String, String, ...]|Enforce the current player to execute command|#CMD "spawn"|
|#CMDOP|[String, String, ...]|Enforce the current player to execute command ignoring permissions|#CMDOP "spawn"|
||||#CMDOP "say HI!"|
|#CMDCON|[String, String, ...]|Execute the command on console|#CMDCON "op "+player.getName()|
|#LOG|[String, String, ...]|Send message to console|#LOG "Hi from "+player.getName()|
||||#LOG "Hi from "+player.getName()|
|#MESSAGE|[String, String, ...]|Send message to current player|#MESSAGE "Hi "+player.getName()|
||||#LOG "Hi " player.getName()|
|#TP|[Location]|Teleport the current player to the specified location|#TP {test.locations.loc1}|
||[Double, Double, Double]||#TP 30 120 40|