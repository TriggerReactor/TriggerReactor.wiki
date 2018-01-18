Executors are the command you can use in the trigger. #MESSAGE is one of the executors provided, and if you are willing to, you can create your own Executor as well. 

## Common Executers

This is a list of the executers you will use most often. Be careful when putting in arguments. 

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
Teleports the player to coordinates x, y, and x. You can also use a global variable in place of coordinates.

### #SOUND `#SOUND player.getLocation() "LEVEL_UP"`