## Using WorldGuard

[worldguard.getRegionNames()](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/worldguard/WorldguardSupport.html#getRegionNames-org.bukkit.Location-)

- Assuming we are creating a CommandTrigger with command /trg cmd mycmd

The code is like

    IF worldguard.getRegionNames(player.getLocation()).contains("SomeWorldGuardRegion")
        #MESSAGE "&cThis command cannot be used here!"
    ELSE
        #GIVE item(1, 1)
        #MESSAGE "&7You got a stone"
    ENDIF