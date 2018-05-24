## Creating new Walk Trigger

_**Activates when a player walk on the trigger(location right above the trigger block)**_

As an example, type

    /trg w #MESSAGE "boom"

in game; you will see the message

    Now click the block to set click trigger

Then, just click the block that you want to make as Walk Trigger

if you see a message something like

    - - - - - - - - - -
    Trigger: Walk
    Block Type: ?
    Location: ?@?,?,?
    
    Script:
        #MESSAGE "boom"
    - - - - - - - - - -

you are all good now

walk right above the block you've clicked and see if it really works!

## Editing Walk Trigger

you may edit the trigger by shift-right click on the WalkTrigger with a bone in your hand.

## Deleting Walk Trigger

To delete a Walk Trigger, hold BONE on your main hand, and left click where the Walk Trigger is set.

if you see a message

    A trigger has deleted.

then it's successfully deleted.

## Internal Variables

|Variable|Type|Description|
|:------|:------|:------:|
|from|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|
|to|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|