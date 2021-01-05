TriggerReactor has its own Events that Bukkit API doesn't provide. Since CustomTrigger now can hook any kind of events, these events can be hooked as well if you are willing to.

## List of Custom Events

|Event|Brief Desc|
|:--:|:--:|
|[PlayerBlockLocationEvent](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/event/PlayerBlockLocationEvent.html)|Fires when a player moves from one block to another block|
|[PlayerPermissionCheckEvent](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/event/PlayerPermissionCheckEvent.html)|Fires when player checks for permission (specifically when hasPermission() was invoked). **You have to set PermissionManager.Inject to true in config.yml in order to make it work.**|