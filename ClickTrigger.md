## Creating new Click Trigger

_**Activates when a player click a block.**_

As an example, type

    /trg c #MESSAGE "HI"

in game; you will see the message

    Now click the block to set click trigger

Then, just click the block that you want to make as Click Trigger

if you see a message something like

    - - - - - - - - - -
    Trigger: Click
    Block Type: ?
    Location: ?@?,?,?
    
    Script:
        #MESSAGE "HI"
    - - - - - - - - - -

you are all good!

click on the block to see if it sends HI to yourself

## Editing Click Trigger

you may edit the trigger by shift-right click on the ClickTrigger with a bone in your hand.

## Deleting Click Trigger

To delete a Click Trigger, hold BONE on your main hand, and left click where the Click Trigger is set.

if you see a message

    A trigger has deleted.

then it's successfully deleted.

## Internal Variables

|Variable|Type|Description|
|:------|:------|:------|
|block|[Block](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html)|Represents a block|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|Represents a stack of items|