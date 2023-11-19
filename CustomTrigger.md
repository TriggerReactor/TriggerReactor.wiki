_**Activates when any events(This includes Custom Events created by third party plugins) occurs. PlayerJoinEvent for example.**_

Custom Trigger is where you can specify the (Bukkit/Sponge) Event you want to handle yourself. For example, PlayerJoinEvent is the Bukkit Event fires whenever a player join the server. **It's not limited to Bukkit Events but the Events for sponge or custom events created by third party plugins.**

## Creating new Custom Trigger

The basic command is

    /trg custom <event> <name> [...]

As an example, type

    /trg custom onJoin Greeting #BROADCAST "&aGreetings, &6"+player.getName()

Then, whenever a player join the server, the broadcast Greetings, <playername> will be shown to everybody on the server.

## Editing Custom Trigger

use the following command to edit the trigger:

    /trg custom <anything> <name>

The anything part can be anything as the whole purpose of 'anything' is to fulfill the number of arguments needed.

For example:

    /trg custom pewpew Greeting

will open editor with Greeting's script on it.

## Deleting Custom Trigger

use the following command will delete the custom trigger

    /trg del custom Greeting

## Event Name

### Abbreviation

Trigger Reactor provides some of the pre-defined abbreviations for event name.

|Abbreviation|Description|Availablity|
|:----:|:----:|:----:|
|[onJoin](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerJoinEvent.html)|Triggers when a **player** joins server.||
|[onQuit](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerQuitEvent.html)|Triggers when a **player** quits server.||
|[onPlayerDeath](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/PlayerDeathEvent.html)|Triggers when a **player** dies.||
|[onInteract](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)|Triggers when a **player** interact with blocks.||
|[onInteractEntity](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEntityEvent.html)|Triggers when a **player** interact with entity.||
|[onChat](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/AsyncPlayerChatEvent.html)|Triggers when a **player** chats.||
|[onCommand](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerCommandPreprocessEvent.html)|Triggers before the command used by a **player** being processed.|3.0.0|
|[onEntityDeath](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDeathEvent.html)|Triggers when an **entity** dies.||
|[onBlockPlace](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockPlaceEvent.html)|Triggers when a **player** placed a **block**.||
|[onBlockMultiPlace](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockMultiPlaceEvent.html)|Triggers when a **player** placed a double **block** (bed, etc).|3.0.0|
|[onBlockBreak](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockBreakEvent.html)|Triggers when a **player** breaks a **block**.||
|[onStart](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/event/TriggerReactorStartEvent.html)|Triggers when this plugin first starts.||
|[onStop](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/event/TriggerReactorStopEvent.html)|Triggers when this plugin stops.||

* I bold-ed the mostly used internal variables for your ease.

### Full Event Name

If you want to specifically denote the name of the event, then you can provide full class name as well.

For example

    /trg custom org.bukkit.event.player.PlayerJoinEvent Greeting #BROADCAST "&aGreetings, &6"+player.getName()

## Priority Config (Since 3.5)

To designate the event priority of the Custom Trigger, use the following command:

```
/trg priority <custom trigger name> <priority value>
```

### Priority Value

When you configure the priority, the value has to be passed as an `integer`

The lower the priority value, the 'faster' it will run. For example, if you have a Custom Trigger with priority 100 and another with 200, then the first Custom Trigger will execute first, then the priority with 200 will be executed

A negative value (-1247483648 ~ -1) will always use the default priority as defined by TRG.

#### Platform Specific Behaviors

|Platform|Priority|Desc|
|:----:|:----:|:----:|
|Bukkit|-1247483648 ~ -1|Use the default (HIGHEST)|
||0 ~ 100|LOWEST|
||101 ~ 200|LOW|
||201 ~ 300|NORMAL|
||301 ~ 400|HIGH|
||401 ~ 500|HIGHEST|
||501 ~ 2147483647|MONITOR|

- For Bukkit API, using the smaller value within the same priority range doesn't guarantee the execution order. For example, a priority value of 0 doesn't necessarily execute earlier than 100. However, they always run earlier than the priority value 101 or above.

## Hook Third Party Plugins' Events

**To do so, you need to provide full class name for the event.**

If you look for Zrips' Jobs Reborn plugin's [JobsJoinEvent](https://github.com/Zrips/Jobs/blob/master/src/main/java/com/gamingmesh/jobs/api/JobsJoinEvent.java), it's in the **package com.gamingmesh.jobs.api**. So the full class name for JobsJoinEvent will be **com.gamingmesh.jobs.api.JobsJoinEvent**

    /trg custom com.gamingmesh.jobs.api.JobsJoinEvent JobsJoinHandle #MESSAGE player.getUserName()+" has joined the job "+job.getName()

_It's very unfortunate that the variable name 'player' over-wraps with the JobsJoinEvent's 'player' variable. In this case, 'player' is JobsPlayer, not Player.

The solution to this is to re-assign the 'player' variable back to Player. In Jobs, this can be done as follows:
player = event.getPlayer().getPlayer()
_

as you can see from the above example, you have the variables already extracted from the event's field. Even more, you can access the event itself by using 'event' variable. 'event' variable is the exact same event that was fired by Bukkit.

So code below will do the same work

    /trg custom com.gamingmesh.jobs.api.JobsJoinEvent JobsJoinHandle #MESSAGE player.getUserName()+" has joined the job "+event.getJob().getName()

### If you want to hook Event that is an inner class (Sponge specifically)

The [Login](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/network/ClientConnectionEvent.Login.html) Event is an Event fired when a player join a Sponge installed server. However, notice that its name is somehow ClientConnectionEvent.Login, not just Login. This implies that the Join Event is an **inner class of ClientConnectionEvent**. In this case, the full class name is a little bit different

    /trg custom org.spongepowered.api.event.network.ClientConnectionEvent$Login onLogin #MESSAGE player.getName()+" is here!"

As you can see, the **inner class part is $ not a .(dot).**