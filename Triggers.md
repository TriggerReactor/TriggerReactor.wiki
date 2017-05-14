There are currently only three types triggers.


|Triggers|Details|
|:------|:------:|
|Click|Activates when a player click a block.|
|Walk|Activates when a player walk on the trigger(location right above the trigger block)|
|Command|Activates when a player use command|

# Variables

Variables are Simple storage where data can be stored. There are two types of variables in TriggerReactor: local variable and global variable.

## Local Variable

When you think about local variable, you can imagine that a small storage that is placed inside a box. That means, you can access to this storage while you are in this box. The box here is the Trigger we make, and any local variables in this triggers can be only used by this trigger.

### Using Local Variable.

When trigger first run, it will be initialized with some of the preprocessed data, and you can use them in your trigger. For example, most of the triggers have 'player' variable. This variable contains several information about the player who activated our trigger.

For example, if you want to message how much health the user has:

    #MESSAGE "Your health is "+player.getHealth();

Notice that the string part, "Your health is", is surrounded by double quote. This is very important because without the double quoting, TriggerReactor will try to parse it as variables. Lets say you forgot to put double quotes:

    #MESSAGE Your health is +player.getHealth();

Then, TriggerReactor will think that you are passing four variables: Your, health, is, and +player.getHealth(). Eventually, it will crash and never gonna work. But if we quoted it correctly, it will first access the player variables, getHealth() function, and it will append the health of player next to "Your health is " string. Don't miss the one space at the end of string! I put space there otherwise it will show message without a gap next to the string.

If it was a Click Trigger, it will show Your health is 20.0 to the player who clicked the trigger. I said 20.0 because that's the health when a player has full health, but it can be different depends on how much health the player has.

# List of Variables
* Click Trigger

|Variables|Link|
|:------|:------:|
|player|https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html|
|block|https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html|
|item|https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html|

* Walk Trigger

|Variables|Link|
|:------|:------:|
|player|https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html|
|from|https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Location.html|
|to|https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Location.html|

* Command Trigger

|Variables|Link|
|:------|:------:|
|player|https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html|
|command|it's the actual command string|
|args.0, args.1, ...|the arguments that the player have entered. |

