_**Activates when GUI is opened, clicked, or closed**_

In new design, you will have one .yml file which saves the Size of inventory, and pre-defined items for the inventory. Then, you have one flat file that has same name with .yml file; that is the actual code file. Unlike the previous design, you have to specify the slot number yourself and define the behaviors depends on the number of slot.

    plugins/TriggerReactor/InventoryTrigger/Test.yml
    plugins/TriggerReactor/InventoryTrigger/Test.trg

## Creating new Inventory Trigger

As an example, type

    /trg i Test create 54

This will create an Inventory Trigger with capable of 54 slots. **The size should be always multiple of 9 and should not be larger than 54**

You can check plugins/TriggerReactor/InventoryTrigger/ folder to see the following two files are created:

    plugins/TriggerReactor/InventoryTrigger/Test.yml
    plugins/TriggerReactor/InventoryTrigger/Test.trg

TIP) Even though you can one line code like this:

    /trg i Test create 54 #MESSAGE "HI"

It's not recommended as it will run every time on inventory open, inventory click, and inventory close. There is a specific variable to distinguishing what has 'triggered' this trigger, so I highly recommend to write your code in in-game code editor or notepad etc.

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

**This is possible because all the ''tasks'' share the variables together. So you can safely assume that the isRunning will be both shared between two ''tasks''**

There are a lot of variations to do it, so take your time to come up with the best solution!

**WARNING! Do not put infinite loop inside the trigger == "close" section. open or click section are safe to use infinite loop because the trigger will just stop when the inventory closes, but TriggerReactor cannot automatically stop the "close" section because it starts after the inventory closes.**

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

## Editing Inventory Trigger

Simply use

    /trg i <name> edit

Command.

## Deleting Inventory Trigger

Use following command will delete the Inventory Trigger; this cannot be undone, so be careful!

    /trg i Test delete

## Set custom title and lore for icons

You can set title and lore using simple command provided by TriggerReactor

To change title

    /trg item title &aMyTitle

To add lore

    /trg item lore add &6Lore1

To delete lore

    /trg item lore remove 0

To reset lore

    /trg item lore set 0 &7New lore!

### Color

You might wonder why the color is not shown but the & sign and color code

the reason is because TriggerReactor will not change it to color code unless you put them into Inventory Trigger

this is because adding color code right into the item is troublesome when it comes to save them into yml file.

some UTF-8 symbols doesn't work with text editors, and minecraft color code is one of them.


### Long example

.../plugins/TriggerReactor/InventoryTrigger/menu.trg

    IF trigger == "open" // This only happens when the inventory first open
        WHILE true // infinite loop is safe in the "open" as closing the inventory will terminate it later.
            //sky
            index = 0 //set index variable to zero before calling "Bungee:ItemServerInfo" NamedTrigger
            address = "127.0.0.1:25501" //set address variable
            message = "&a>> Click to move to wild server" //set message variable
            #CALL "Bungee:ItemServerInfo" //now let the "Bungee:ItemServerInfo" NamedTrigger to handle the rest
            //war
            index = 2
            address = "127.0.0.1:25502"
            message = "&a>> Click to move to pvp server"
            #CALL "Bungee:ItemServerInfo"
            //mini
            index = 4
            address = "127.0.0.1:25503"
            message = "&a>> Click to move to minigames server"
            #CALL "Bungee:ItemServerInfo"

            #WAIT 1 //be aware of this part. This makes the loop to wait for one second before proceed
                    //without the #WAIT, the update will be too fast, and it will be buggy on client side
            
            //sky
            index = 0
            address = "127.0.0.1:25501"
            message = "&f>> Click to move to wild server"
            #CALL "Bungee:ItemServerInfo"
            //war
            index = 2
            address = "127.0.0.1:25502"
            message = "&f>> Click to move to pvp server"
            #CALL "Bungee:ItemServerInfo"
            //mini
            index = 4
            address = "127.0.0.1:25503"
            message = "&f>> Click to move to minigames server"
            #CALL "Bungee:ItemServerInfo"

            #WAIT 1
        ENDWHILE
    ENDIF

    IF trigger == "click" // This is when a player click the slot. Doesn't matter if there is icon or not.
                          // Still will be called even if the slot is empty.
        IF isCoolddown // check if the player pressed icon too quickly.
                       // notice that if isCooldown is not set, it will be treated as false
                       // check out Conditions section of Wiki for more information.
            #MESSAGE "&6Please slow down!"
            #STOP //stop the trigger immediately, so the codes below will not be executed
        ENDIF
        
        isCoolddown = true // set isCooldown to 'true.' This will stop player from clicking the slot until
                           // isCooldown is set to 'false' again.
        
        IF slot == 0
            #SERVER "skyblock"
            #BROADCAST "&8[&6ServerMove&8]&7 &6"+$playername+" &7-> &6Wild"
        ENDIF
        IF slot == 2
            //#SERVER "war"
            //#BROADCAST "&8[&6ServerMove&8]&7 &6"+$playername+" &7-> &6War"
        ENDIF
        IF slot == 4
            #SERVER "minigames"
            #BROADCAST "&8[&6ServerMove&8]&7 &6"+$playername+" &7-> &6MiniGames"
        ENDIF
        
        #WAIT 1 // wait for one second
        isCoolddown = false // now set isCooldown to false so player can click the slots again.
    ENDIF

.../plugins/TriggerReactor/NamedTriggers/Bungee/ItemServerInfo

    //'inventory' inventory to update
    //'index' item index
    //'address' address of server
    //'message' message color

    IF placeholder //check if PlaceholderAPI exists.
        item = inventory.getItem(index) // get item in the 'index'th slot of the inventory
        clearLore(item) // first delete all lores
        addLore(item, placeholder.parse(player, "&7Status&8: &6%pinger_isonline_"+address+"%"))
        addLore(item, placeholder.parse(player, "&7Online Players&8: &6%pinger_players_"+address+"%"))
        addLore(item, placeholder.parse(player, "&7Version&8: &6%pinger_gameversion_"+address+"%"))
        addLore(item, "")
        addLore(item, color(message))
        inventory.setItem(index, item) // you put item back the inventory
    ENDIF

## Internal Variables

This is a list of the internal variables you can use in your inventory triggers. You can also use all [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables).

|Variable|Data Type|Description|
|:------|:------|:------:|
|event|[Bukkit](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryOpenEvent.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/item/inventory/InteractInventoryEvent.Open.html)|The event called when a player opens an inventory. Used in **open** trigger.
|event|[Bukkit](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryClickEvent.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/item/inventory/ClickInventoryEvent.html)|The event called when a player clicks a slot in an inventory. Used in **click** trigger.
|event|[Bukkit](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryCloseEvent.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/item/inventory/InteractInventoryEvent.Close.html)|The event called when a player closes an inventory. Used in **close** trigger.
|player|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/entity/living/player/Player.html)|Player who triggered the event
|inventory|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/Inventory.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/item/inventory/type/GridInventory.html)|The current inventory the playing is looking at. You may add or delete items to/from GUI dynamically with it.|
|item|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/item/inventory/ItemStack.html)|The item player clicked.|
|slot|Number|Clicked slot number|
|trigger|String|Indicates what trigger is being used. (**open**, **click**, or **close**)|

To learn more about variables, see [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables)