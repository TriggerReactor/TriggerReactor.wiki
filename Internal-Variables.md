# Internal Variables
### Using Internal Variables.

When trigger first run, it will be initialized with some of the preprocessed data, and you can use them in your trigger. For example, most of the triggers have 'player' variable; this variable contains several information about the player who activated our trigger.

For example, if you want to message how much health the user has:

    #MESSAGE "Your health is " + player.getHealth();

Notice that, "Your health is", is surrounded by **double quote**, and player.getHealth() is not. Why is this? Consider the following below:

    #MESSAGE Your health is + player.getHealth();

In this example, TriggerReactor will think that you are passing four variables: Your, health, is, and +player.getHealth(). Since none of these variables are defined it will start throwing errors. But if we quoted it correctly, it will first access the player variables, getHealth() function, and it will append the health of player next to "Your health is " string.

If it was a Click Trigger, it will show _Your health is 20.0_ to the player who clicked the trigger. It's 20.0 because that's the health when a player has full health, but it can be different depends on how much health the player has.

### List of Internal Variables

* Work on Most Triggers

|Variables|Link|
|:------|:------:|
|event|[Child of Event] -- Any event that has activated the trigger. #CANCELEVENT is in fact same as event.setCancelled(true)|
|vault|[VaultSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/vault/VaultSupport.html)|
|mcmmo|[McMmoSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/mcmmo/McMmoSupport.html)|
|placeholder|[PlaceHolderSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/placeholder/PlaceHolderSupport.html)|
|factions|[FactionsSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/faction/FactionsSupport.html)|
|coreprotect|[CoreprotectSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/coreprotect/CoreprotectSupport.html)|
|protocollib|[ProtocolLibSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/protocollib/ProtocolLibSupport.html)|
|worldguard|[WorldGuardSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/worldguard/WorldguardSupport.html)|
|player|[Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html)|


* Click Trigger

|Variables|Link|
|:------|:------:|
|block|[Block](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html)|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|

* Walk Trigger

|Variables|Link|
|:------|:------:|
|from|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|
|to|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|

* Command Trigger

|Variables|Link|
|:------|:------:|
|command|String -- it's the actual command string|
|args|Array(of String) -- the arguments that the player have entered. args[0] for first argument, args[1] for second, ...|
|argslength|Number -- number of argumenets. Equivalent to args.length|

* Inventory Trigger

|Variables|Link|
|:------|:------:|
|inventory|[Inventory](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/Inventory.html)|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|
|slot|Number -- Clicked slot number|
|trigger|String -- indicates what event activated this trigger. (open, click, and close)|

* Repeat Trigger

|Variables|Link|
|:------|:------:|
|trigger|String -- indicates what event activated this trigger. (init, repeat, and stop)|