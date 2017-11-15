- Assuming we are creating a CommandTrigger with command /trg cmd mycmd

## Using WorldGuard

[worldguard.getRegionNames()](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/worldguard/WorldguardSupport.html#getRegionNames-org.bukkit.Location-)

The code will be

    IF worldguard.getRegionNames(player.getLocation()).contains("SomeWorldGuardRegion")
        #MESSAGE "&cThis command cannot be used here!"
    ELSE
        #GIVE item(1, 1)
        #MESSAGE "&7You got a stone"
    ENDIF

## Using AreaTrigger

[currentArea()](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html#currentArea-org.bukkit.entity.Player-)

The code will be

    IF currentArea(player) == "SomeAreaTriggerName"
        #MESSAGE "&cThis command cannot be used here!"
    ELSE
        #GIVE item(1, 1)
        #MESSAGE "&7You got a stone"
    ENDIF
