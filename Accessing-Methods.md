# Access Methods
### List of Java Docs and Internal Variables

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

* Sign Trigger

|Variables|Link|
|:------|:------:|
|block|[Block](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html)|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|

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