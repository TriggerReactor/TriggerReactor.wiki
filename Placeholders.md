# Placeholders

## PlaceholderAPI

TR supports placeholderAPI. [PlaceHolderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

- #MESSAGE and #BROADCAST automatically parse the placeholder if PlaceHolderAPI is installed. 
    - `#MESSAGE "Hi %playername%"`
- You also can directly parse it using placeholder. 
    - placeholder.parse(Player, String) `#MESSAGE placehoder.parse(player, "Hi %playername%")`

## TriggerReactor Placeholders

These are the placeholder you can use (mostly)anywhere around the code. A good example can be

    #MESSAGE $playername

or

    IF $haspermission:"some.permission"
        #MESSAGE "hey you have permission"
    ENDIF

### Player

|Placeholder|Type|Usage|
|:------|:------|:------|
|$playername|String||
|$playeruuid|String||
|$helditemname|String||
|$helditemdisplayname|String||
|$helditemid|Number||
|$helditemlore:{Number}|String|`IF $helditemlore:0 == "+100 damage"`|
|$playerloc|String||
|$playerlocexact|String||
|$issprinting|Boolean||
|$issneaking|Boolean||
|$health|Number||
|$worldname|String||
|$x|Number||
|$y|Number||
|$z|Number||
|$biome|String||
|$gamemode|String||
|$food|Number||
|$exp|Number||
|$air|Number||
|$isop|boolean||
|$isflying|boolean||
|$haspermission:{String}|boolean|`IF $haspermission:"some.per.mission"`|
|$money|Number||

## Planned

|Placeholder|Type|
|:------|:------|
|$server_name:{String}|boolean|
|$server_motd:{String}|boolean|
|$server_online_player:{String}|boolean|
|$server_max_player:{String}|boolean|

# Remarks

You should **be aware of the 'context' of what Event has activated the Trigger**. 

For example, $playername can definitely work with ClickTrigger because of following reason; it is obvious that the **current player is the player who clicked the trigger**, but if it is like custom trigger that hooks PluginReloadEvent, **there is no current player associated with the event** (well, player is not related to plugin reloading isn't it?); therefore, $playername will be nothing but empty String. (or error if I didn't code it carefully)

Plus, there is no guarantee if you are hooking the third party plugin's event. It really depends on how the original author of that plugin implemented the event. If it's like a custom event that doesn't inherit PlayerEvent, there are 99% of possibility that placeholders like $playername will not work.
