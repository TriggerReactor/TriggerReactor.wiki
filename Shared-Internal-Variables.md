## Shared Internal Variables

These variables can be used in most triggers.

|Variable|Data Type|Description|
|:------|:------|:------:|
|event|Event|Any event that has activated the trigger. #CANCELEVENT is in fact same as event.setCancelled(true)
|player|[Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html)|Player who triggered the event

These variables require third-party plugins in order to work.

|Variable|Data Type|Plugin Required|
|:------|:------|:------:|
|vault|[VaultSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/vault/VaultSupport.html)|Vault
|mcmmo|[McMmoSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/mcmmo/McMmoSupport.html)|McMMO
|placeholder|[PlaceHolderSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/placeholder/PlaceHolderSupport.html)|PlaceHolderAPI
|factions|[FactionsSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/faction/FactionsSupport.html)| Factions
|coreprotect|[CoreprotectSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/coreprotect/CoreprotectSupport.html)|CoreProtect
|protocollib|[ProtocolLibSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/protocollib/ProtocolLibSupport.html)|ProtocolLib
|worldguard|[WorldGuardSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/worldguard/WorldguardSupport.html)|WorldGuard
