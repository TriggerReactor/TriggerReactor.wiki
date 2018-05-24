_**Click triggers activate when a player clicks a block.**_

**Difficulty:** Beginner

## Creating a Click Trigger

To create a click trigger, you must type the following command:

    /trg click <script>

For example, if we want to do a simple message, we will put in the following command. Don't forget the double quotes!

    /trg click #MESSAGE "Hi"

After that, TR will ask you to set the location you want the click trigger. Click a block to set the location.

If you see the following message in chat, then everything went successfully.

    - - - - - - - - - -
    Trigger: Click
    Block Type: ?
    Location: ?@?,?,?
    
    Script:
        #MESSAGE "HI"
    - - - - - - - - - -

Click on the block to check if your script is working.

## Editing Click Trigger

There are two methods you can edit the click trigger. 

The first method is by **shift-right clicking** the trigger with the bone tool. 

The second method is by opening the ClickTrigger folder and finding the file using it coordinates. Open with a word processor of your choice, for example Notepad++. This is recommended for more advanced scripts.

## Deleting Click Trigger

To delete a Click Trigger, hold BONE on your main hand, and **left click** where the Click Trigger is set. You can also delete the trigger from the ClickTrigger folder.


## Internal Variables

|Variable|Type|Description|
|:------|:------|:------|
|block|[Block](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html)|Represents a block|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|Represents a stack of items|