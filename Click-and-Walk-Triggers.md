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

The second method is by opening the ClickTrigger or WalkTrigger folder and finding the file using it coordinates. This is recommended for more advanced scripts.

## Deleting the Trigger

To delete the Trigger, hold a BONE on your main hand, and **left click** where the trigger is set. You can also delete the trigger from the trigger folder.


## Internal Variables

You can use these variables in your click triggers. These are in addition to the [Shared Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Shared-Internal-Variables) that can be used in all triggers.

|Variable|Type|Description|
|:------|:------|:------|
|block|[Block](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html)|Represents a block related to the trigger|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|Represents a stack of items currently on your main hand|

You can use these variables in your walk triggers.

|Variable|Type|Description|
|:------|:------|:------:|
|from|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|This is not Location. Check out SimpleLocation|
|to|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|This is not Location. Check out SimpleLocation|