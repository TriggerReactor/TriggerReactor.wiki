## Third Party Internal Variables

---

### Bukkit

These variables require third-party plugins in order to work. They are used in format `vault.balance(player)`. This method will return the balance of a player.

|Variable|Data Type|Plugin Required|
|:------|:------|:------:|
|vault|[VaultSupport](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/vault/VaultSupport.html)|Vault
|mcmmo|[McMmoSupport](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/mcmmo/McMmoSupport.html)|McMMO
|placeholder|[PlaceHolderSupport](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/placeholder/PlaceHolderSupport.html)|PlaceHolderAPI
|factions|[FactionsSupport](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/faction/FactionsSupport.html)| Factions
|coreprotect|[CoreprotectSupport](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/coreprotect/CoreprotectSupport.html)|CoreProtect
|protocollib|[ProtocolLibSupport](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/protocollib/ProtocolLibSupport.html)|ProtocolLib
|worldguard|[WorldGuardSupport](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/worldguard/WorldguardSupport.html)|WorldGuard

##### Accessing other plugins

You can access plugins that aren't listed here by doing `plugin("PluginName")`. The plugin name can be found by doing `/plugins`.

---

### Sponge

|Variable|Data Type|Plugin Required|
|:------|:------|:------:|
|nucleus|[NucleusSupport]()|Nucleus|