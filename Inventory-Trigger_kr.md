_**인벤토리 트리거는 GUI가 열릴 때(open), 닫힐 때(close), GUI내에서 특정 슬롯을 클릭할 때(click) 실행되는 트리거 입니다.**_

새로운 형식의 인벤토리 트리거에서는,  인벤토리의 크기와 사전에 정의된 아이템이 저장되어 있는 .yml 파일을 볼 수 있고, 이 .yml파일과 이름이 같은 또하나의 빈 텍스트파일(.trg)이 생성됩니다. 이 텍스트파일이 바로 우리가 사용하는 구문을 작성하는 파일 입니다. 이전의 형식과는 다르게, 새로운 형식에서는 슬롯 넘버를 선택하고, 그 슬롯넘버를 기반으로 하여 실행될 구문을 작성하여야 합니다.

새롭게 Test라는 이름의 인벤토리 트리거를 만들었다면, 다음과 같이 두 파일이 생성됩니다:

    plugins/TriggerReactor/InventoryTrigger/Test.yml
    plugins/TriggerReactor/InventoryTrigger/Test.trg

## 새로운 인벤토리 트리거 만들기

예를 들어 설명하도록 하겠습니다.


    /trg i Test create 54

위 명령을 입력하면 54슬롯 크기의 인벤토리 트리거가 생성됩니다. 이때 `54` 부분 즉 슬롯 개수를 입력하는 부분에는 **무조건 9의 배수이어야 하며, 54보다 크면 안됩니다.**

위 명령을 입력하고 나서 `plugins/TriggerReactor/InventoryTrigger` 경로의 폴더를 들어가면, 다음 두 파일이 생성되어 있는 것을 볼 수 있습니다:

    plugins/TriggerReactor/InventoryTrigger/Test.yml
    plugins/TriggerReactor/InventoryTrigger/Test.trg

팁) 만약 코드가 그저 1라인밖에 없다면 다음과 같이 입력해도 됩니다:

    /trg i Test create 54 #MESSAGE "HI"

위 명령은 해당 GUI가 열릴 때(open), 닫힐 때(close), 특정 슬롯을 클릭할 때(click) 모두 `#MESSAGE "HI"` 를 실행하며, 이 방법은 추천하지 않습니다. 인벤토리 트리거에는 어떠한 형식의 트리거가 `실행` 되었는지 구별하는 내부 변수가 있기 때문에, **인게임 구문 에디터나 외부 텍스트파일 에디터로 직접 구문을 입력하는 것** 을 추천합니다.

### 인벤토리 트리거 내의 행위 형식(0.1.8버전부터 지원)

깊이 있게 설명을 하자면, 인벤토리 트리거 내에서 실행될 수 있는 이벤트는 **open, close, click** 이 세가지 입니다.이 이벤트명은 `trigger` 이라는 내부 변수에 정의되고, 이 세가지를 구문 내에서 구분지으려면 IF조건문을 사용하여야 합니다.

**IF조건문으로 구분짓는 방법은 다음과 같습니다:**

    IF trigger == "open"
        ...
    ENDIF

    IF trigger == "click"
        ...
    ENDIF

    IF trigger == "close"
        ...
    ENDIF

하지만 어떻게 단지 하나의 트리거에서 3개의 이벤트를 다룰수 있는가 궁금할 수 있습니다. 그것에 대한 답은 바로 Trigger Reactor의 자랑인 **Multi-Threading** 에 있습니다. 하지만 그렇다고 해서 Multi-Threading을 이해려고 하지 않으셔도 됩니다. 알아야 할 것은, 매번 트리거가 실행될 때마다, 그 실행은 "task"로 옮겨지고, 이 "task"는 다른것에서 실행된 "task"와 다르다는 것 입니다. 예를 들어, GUI에서 당신이 인벤토리 슬롯 번호 0번을 클릭 했다고  하고, 그 슬롯을 또다시 한번 클릭했다고 하면, 당신은 똑같은 일을 하지만 서로 다른 task를 실행시킨 것 이라고 볼 수 있습니다. 그리고 task 여러개가 동시에 실행되는 것을 지원하는 기술, 그것이 바로 *Multi-Threading** 입니다. 

### 동시 실행 문제
하지만 언제든지 간에, 두개의 task가 동시에 실행중인 상태가 되는 것은 그다지 원치 않습니다. 

다음 경우를 생각해보세요.

> 당신은 인벤토리 트리거로 슬롯머신 기계를 만들었습니다. 그리고 만약 이용자들이 이전의 task가 이미 실행중에 있음에도 불구하고(이전 슬롯머신이 아직 돌아가고 있음) 또 start버튼을 누른다면, 결론적으로 두 실행간에는 전혀 딜레이가 없습니다.

위 경우같은 상황을 대비하여, 우리는 지역변수를 활용하여 이를 막아주어야 합니다. 다른 트리거들과는 다르게, 인벤토리 트리거 내에서 생성된 지역변수는 인벤토리 표시를 위해, 닫힐때까지 값이 보존됩니다.

**예:**

    IF trigger == "click"
        IF slot == 0
            FOR 0:10
                do some slot thing
                #WAIT 1
            ENDFOR
        ENDIF
    ENDIF  

위 구문의 경우에는, In this case, the start button in slot index 0 will start the FOR loop for 10 seconds (because WAIT waits 1 second each loop), and you do not want people to start another FOR loop while previous loop is running. To do so:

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