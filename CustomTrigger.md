Custom Trigger is where you can specify the Bukkit Event you want to handle yourself. For example, PlayerJoinEvent is the Bukkit Event fires whenever a player join the server. 

## Creating new Custom Trigger

The basic command is

    /trg custom <event> <name> [...]

As an example, type

    /trg custom onJoin Greeting #BROADCAST "&aGreetings, &6"+player.getName()

Then, whenever a player join the server, the broadcast Greetings, <playername> will be shown to everybody on the server.

## Deleting custom event

use the following command will delete the custom trigger

    /trg del custom Greeting

## Event Name

### Abbreviation

Trigger Reactor provides some of the pre-defined abbreviations for event name.

|Abbreviation|Actual Event name|
|:----:|:----:|
|onJoin |PlayerJoinEvent|
|onQuit| PlayerQuitEvent|
|onPlayerDeath| PlayerDeathEvent|
|onInteract| PlayerInteractEvent|
|onInteractEntity| PlayerInteractEntityEvent|
|onChat| AsyncPlayerChatEvent|
|onEntitySpawn| EntitySpawnEvent|
|onEntityDeath| EntityDeathEvent|
|onBlockPlace| BlockPlaceEvent|
|onBlockBreak| BlockBreakEvent|

### Simple Event Name

PlayerJoinEvent is one of the example of 'simple event name.' You can find more in Spigot's [Javadoc](https://hub.spigotmc.org/javadocs/spigot/). For example, PlayerJoinEvent is under package named org.bukkit.event.player

For example

    /trg custom PlayerJoinEvent Greeting Greeting #BROADCAST "&aGreetings, &6"+player.getName()

### Full Event Name

If you want to specifically denote the name of the event, then you can provide full class name as well.

For example

    /trg custom org.bukkit.event.player.PlayerJoinEvent Greeting #BROADCAST "&aGreetings, &6"+player.getName()