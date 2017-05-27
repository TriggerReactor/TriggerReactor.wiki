In trigger reactor, Inventory Trigger will be saved in plugins/TriggerReactor/InventoryTrigger/ folder following this rule. For setting size and icons of the inventory, you put those information in <trigger name>.yml file. And the actually Trigger codes will be placed inside the folder <trigger name>. For example, if you've created an Inventory Trigger named Test, then you will have Test.yml under InventoryTrigger folder, and a folder named Test under InventoryTrigger. Each file in the Inventory Trigger should be named for the index of slot. If it's slot 5 of Inventory Trigger, then the Trigger file should have name 5.

    plugins/TriggerReactor/InventoryTrigger/Test.yml
    plugins/TriggerReactor/InventoryTrigger/Test/5
    plugins/TriggerReactor/InventoryTrigger/Test/12
    plugins/TriggerReactor/InventoryTrigger/Test/...

## Creating new Inventory Trigger

As an example, type

    /trg i Test create 90

This will create an Inventory Trigger with capable of 90 slots. **The size should be always multiple of 90.**

You can check plugins/TriggerReactor/InventoryTrigger/ folder to see the following two file/folder are created:

    plugins/TriggerReactor/InventoryTrigger/Test.yml
    plugins/TriggerReactor/InventoryTrigger/Test/

### Adding icon

Now you made your Inventory Trigger, you need to add the icon that will be shown to the users.

to do so, try the following command

    /trg i Test item 0

Notice that the index of Inventory starts from 0 not 1.

When you are using /trg i Test item 0 command, you should be holding item that you want to add as an icon

### Deleting icon

Simply, use the same command as add command, but this time, do not hold anything on your hand.

    /trg i Test item 0

it will delete the icon at index 0

### Adding trigger to slot

Now you probably populated your Inventory Trigger; it's time to add real functionality to the Inventory Trigger.

to do so, try following command:

    /trg i Test slot 0 #MESSAGE "Hey you clicked a button "+player.getName()+"!"

That's all!

Now try if it works by opening the Inventory using following command

    /trg i Test open

or you can use Executor #GUI to open the inventory

    #GUI "Test"

### Deleting slot trigger

Simply, use following command

    /trg i Test delslot 0

However, this command will not delete the icon. Which means that even though the slot 0 now lose functionality, but the icon will remain. In that case, the icon will do nothing when it's clicked.

## Deleting Inventory Trigger

Use following command will delete the Inventory Trigger; this cannot be undone, so be careful!

    /trg i Test delete

## Set custom title and lore for icons

You can set title and lore using simple command provided by TriggerReactor

To change title

    /trg misc title &aMyTitle

To add lore

    /trg misc lore add &6Lore1

To delete lore

    /trg misc lore remove 0

To reset lore

    /trg misc lore set 0 &7New lore!

### Color

You might wonder why the color is not shown but the & sign and color code

the reason is because TriggerReactor will not change it to color code unless you put them into Inventory Trigger

this is because adding color code right into the item is troublesome when it comes to save them into yml file.

some UTF-8 symbols doesn't work with text editors, and minecraft color code is one of them.