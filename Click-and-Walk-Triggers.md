Click and walk triggers are the most basic triggers in TR. 

* Click triggers work like invisible buttons. The script triggers when a player clicks a specific block. 
* Walk triggers work like invisible pressure plates. The script triggers when a player walks over a specific block.

## Creating the Trigger

First type one of these commands, depending on whether you want a click or a walk trigger:

    /trg click <script>
    /trg walk <script>

For example:

    /trg click #MESSAGE "Hi"

After that, TR will ask you to set the location you want the trigger. Click a block to set the location.

If you see the following message in chat, then you have set the trigger successfully.

    - - - - - - - - - -
    Trigger: Click
    Block Type: ?
    Location: ?@?,?,?
    
    Script:
        #MESSAGE "HI"
    - - - - - - - - - -

## Editing the Trigger

There are two methods you can edit the trigger. 

The first method is by **shift-right clicking** the trigger with the bone tool. 

The second method is by opening the ClickTrigger or WalkTrigger folder and finding the file using its coordinates. This is recommended for more advanced scripts.

### Tools

You can use these tools to help manage click and walk triggers.

|Item|Left Click|Right click|
|:------|:------|:------|
|Bone|Delete trigger|Show brief information|
|Shear|Paste cut trigger|Cut trigger|
|Paper|Paste copied trigger|Copy trigger|


## Internal Variables

This is a list of the internal variables you can use in your click and walk triggers. You can also use all [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables).

### Click Trigger

You can use these variables in your click triggers. To learn more about variables, see [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables)

|Variable|Type|Description|
|:------|:------|:------|
|event|[Bukkit](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/block/InteractBlockEvent.html)|The event called when a player interacts with an object or air. The hand can be determined using `getHand()`.
|player|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/entity/living/player/Player.html)|Player who triggered the event
|block|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/block/BlockSnapshot.html)|Represents a block related to the trigger|
|item|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/item/inventory/ItemStack.html)|Represents a stack of items currently on your main hand|
|click|String|one of "left", "right", or "unknown" (Though, "unknown" is just a fallback so most likely will not be used)|

#### Examples
* `item.getDurability()` - Returns durability of held item. 0 being fully repaired.
* `item.getItemMeta().getDisplayName()` - Returns the display name of held item.
* `block.getRelative(EAST, 2).getType().name()` - Returns the name of the block 2 block east relative to the clicked block.
* `event.getAction().name()` - Returns the click type of the event. (LEFT_CLICK_BLOCK, RIGHT_CLICK_BLOCK)






### Walk Trigger

You can use these variables in your walk triggers.

|Variable|Type|Description|
|:------|:------|:------:|
|event|[PlayerBlockLocationEvent](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/event/PlayerBlockLocationEvent.html)|Holds information for player movement events
|player|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/entity/living/player/Player.html)|Player who triggered the event
|from|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|This is not Location. Check out SimpleLocation|
|to|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|This is not Location. Check out SimpleLocation|
|block|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html), [Sponge](https://jd.spongepowered.org/7.1.0/org/spongepowered/api/world/Location.html)|The trigger block. (Sponge use location to handle all the blocks)|