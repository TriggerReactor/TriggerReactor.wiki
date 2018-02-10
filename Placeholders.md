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
|$helditemname|String||
|$helditemdisplayname|String||
|$helditemid|Number||
|$playerloc|String||
|$playerlocexact|String||
|$issprinting|Boolean||
|$issneaking|Boolean||
|$health|Number||
|$worldname|String||
|$biome|String||
|$gamemode|String||
|$food|Number||
|$exp|Number||
|$air|Number||
|$isop|boolean||
|$isflying|boolean||

* Since 1.4.1

|Placeholder|Type|Usage|
|:------|:------|:------|
|$playeruuid|String||
|$x|Number||
|$y|Number||
|$z|Number||
|$helditemlore:{Number}|String|`IF $helditemlore:0 == "+100 damage"`|
|$haspermission:{String}|boolean|`IF $haspermission:"some.per.mission"`|
|$money|Number||

* Since 1.4.2

|Placeholder|Type|Usage|
|:------|:------|:------|
|$haseffect:{String}|Boolean|`IF $haseffect:"LUCK"` [TypeNames](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)|
|$explevel|Number||
|$maxhealth|Number||
|$ip|String||
|$isburning|Boolean||
|$tps|Number|0 ~ 20.0|
|$time|Number||
|$onlineplayers|Number||
|$money|Number|Current economy balance. **Vault is required**|
|$group|String|Permission group. **Vault is required**|
|$random:{Number}|Number|`#MESSAGE "From 0 to 5: "+$random:6`|
|$random:{Number}:{Number}|Number|`#MESSAGE "From 1 to 6: +$ramdon:1:7`|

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
