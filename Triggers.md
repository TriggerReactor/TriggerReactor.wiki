## Triggers
Now you know where are the list of Placeholders and Executors; **you need to write your script**. Pick appropriate Trigger that will execute your script.

#### **Beginner**
- [Click](https://github.com/wysohn/TriggerReactor/wiki/ClickTrigger) : Activates when a player click a block.
- [Walk](https://github.com/wysohn/TriggerReactor/wiki/WalkTrigger) : Activates when a player walk on the trigger(location right above the trigger block)
- [Command](https://github.com/wysohn/TriggerReactor/wiki/CommandTrigger) : Activates when a player use command
#### **Intermediate**
- [Area](https://github.com/wysohn/TriggerReactor/wiki/Area-Trigger) : Activates when a player enter/exit the specified region
- [Named](https://github.com/wysohn/TriggerReactor/wiki/Named-Trigger) : This trigger can be used only via #CALL executor.
#### **Advanced**
- [Custom](https://github.com/wysohn/TriggerReactor/wiki/CustomTrigger) : Activates when any events(This includes Custom Events created by third party plugins) occurs. 
- [Inventory](https://github.com/wysohn/TriggerReactor/wiki/Inventory-Trigger) : Activates when GUI is opened, clicked, or closed
- [Repeating](https://github.com/wysohn/TriggerReactor/wiki/RepeatTrigger) : Repeat itself within specified interval

## Internal Variables (Advanced)

These will work on most triggers.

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