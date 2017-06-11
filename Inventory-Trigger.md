### 0.1.7 and before
In trigger reactor, Inventory Trigger will be saved in plugins/TriggerReactor/InventoryTrigger/ folder following this 
rule. For setting size and icons of the inventory, you put those information in <trigger name>.yml file. And the actually Trigger codes will be placed inside the folder <trigger name>. For example, if you've created an Inventory Trigger named Test, then you will have Test.yml under InventoryTrigger folder, and a folder named Test under InventoryTrigger. Each file in the Inventory Trigger should be named for the index of slot. If it's slot 5 of Inventory Trigger, then the Trigger file should have name 5.

    plugins/TriggerReactor/InventoryTrigger/Test.yml
    plugins/TriggerReactor/InventoryTrigger/Test/5
    plugins/TriggerReactor/InventoryTrigger/Test/12
    plugins/TriggerReactor/InventoryTrigger/Test/...

### Since 0.1.8
I feel sorry for people who made the inventory trigger following the structure of 0.1.7 and before; I highly doubt that the previous design of inventory trigger is so limited, so it loses a lot of potential to freely modifying the inventory and giving functionality. To solve this problem, I had to change the structure entirely. But I am pretty sure that the new design will give you more chance to deal with various GUI problems.

In new design, you will have one .yml file which saves the Size of inventory, and pre-defined items for the inventory. Then, you have one flat file that has same name with .yml file; that is the actual code file. Unlike the previous design, you have to specify the slot number yourself and define the behaviors depends on the number of slot.

## Creating new Inventory Trigger

As an example, type

    /trg i Test create 54

This will create an Inventory Trigger with capable of 54 slots. **The size should be always multiple of 9 and should not be larger than 54**

You can check plugins/TriggerReactor/InventoryTrigger/ folder to see the following two files are created:

    plugins/TriggerReactor/InventoryTrigger/Test.yml
    plugins/TriggerReactor/InventoryTrigger/Test

TIP) Even though you can one line code like this:

    /trg i Test create 54 #MESSAGE "HI"

but it's not recommended as it will run every time on inventory open, inventory click, and inventory close. There is a specific variable to distinguishing what has 'triggered' this trigger, so I highly recommend to write your code in in-game code editor or notepad etc.

### Trigger behavior (since 0.1.8)

For in depth explanation, there are three possible events that can trigger Inventory Trigger: open, click, and close. These are defined in variable name 'trigger,' and you should use IF statement to differentiate them.

    IF trigger == "open"
        ...
    ENDIF

    IF trigger == "click"
    ENDIF

and so on.

But you might wonder how three events are handled while having only one trigger; the answer is behind the multi-threading. You don't have to understand what 'multi-threading' is. What you have to know is that every time when a trigger is activated, they are translated into a 'task,' and that task is different than the other 'task' that has activated by another. For example, you may can click item in the 0 index of the inventory, and you click it again, then you have total of two 'tasks' running at the same time that does the exact same thing. They run concurrently! 

### Concurrency issue
But most of time, I'm pretty sure that you don't want two exact same 'tasks' running at the same time. Imagine the following scenario: You have created a slot machine game with Inventory Trigger, and if people can activate the start button while the previous one is already running, then they eventually have no 'delay' between every game. That's why you need to stop this using local variable. Unlike other triggers, any local variables will be preserved for the 'inventory' until it is closed. For example:

    IF trigger == "click"
        IF slot == 0
            FOR 0:10
                do some slot thing
                #WAIT 1
            ENDFOR
        ENDIF
    ENDIF  

In this case, the start button in slot index 0 will start the FOR loop for 10 seconds (because WAIT waits 1 second each loop), and you do not want people to start another FOR loop while previous loop is running. To do so:

    IF trigger == "click"
        IF slot == 0
            IF isRunning
                #STOP
            ENDIF

            isRunning = true
            FOR 0:10
                do some slot thing
                #WAIT 1
            ENDFOR
            isRunning = false
        ENDIF
    ENDIF

Basically, it stops the trigger right away if isRunning is set to true. Whenever the FOR loop of previous 'task' is done, the isRunning will set back to false, so user can click the slot 0 button again.

There are a lot of variations to do it, so take your time to come up with the best solution!

** WARNING) Do not put infinite loop inside the trigger == "close" section. open or click section are safe to use infinite loop because the trigger will just stop when the inventory closes, but TriggerReactor cannot automatically stop the "close" section because it starts after the inventory closes. **

But you are encouraged to put infinite loop inside the "open," so you can update the item, title, or lore real time. This can be useful if you want to implement animation for your inventory trigger. **But use #WAIT to give some interval is must! Without the #WAIT, it will be updated too fast, and it can suck up all the CPU usage.**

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