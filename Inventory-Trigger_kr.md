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

위 구문의 경우, 인벤토리 슬롯 넘버 0에 자리한 Start버튼은 FOR반복문을 10초동안 실행합니다.(왜냐하면 매 반복할 때마다 `#WAIT 1` 을 거치게 되며, 이게 10번 반복되면 10초간 실행되는 것 입니다)
위 FOR반복문을 활용하여 FOR반복문이 실행중에는 또다른 FOR문 즉 또다른 task에서 FOR문을 시작하지 못하도록 설정하려면:

    IF trigger == "click"
        IF slot == 0
            IF isRunning
                #STOP
            ENDIF

            isRunning = true

            FOR 0:10
                //슬롯에서 할거 아무거나
                #WAIT 1
            ENDFOR
            isRunning = false
        ENDIF
    ENDIF

기본적으로, isRunning 지역변수가 true로 설정되어 있으면 바로 구문은 종료됩니다. 또한 FOR반복문 'task'가 반복을 종료하여 끝난다면, isRunning 지역변수는 false로 되돌아옵니다.  그리하여 유저는 다시 0번 슬롯을 이용할 수 있게됩니다.

**모든 ''task'' 는 변수를 공유하기 때문에 이러한 것이 가능합니다. 즉, isRunning변수는 두 ''tasks'' 에서 서로 공유하고 있기 때문에 안심하고 이 방식을 채택하여도 됩니다.**

위에서 언급한 방법 말고도 매우 많은 변형의 구문이 있습니다. 잠시 시간을 내어 본인에게 가장 알맞은 방법을 찾아 사용하시기 바랍니다.

**주의바람: 트리거 이벤트 형식이 "close"인 부분에 절대로 무한루프 구문을 넣지 마세요! "open"형식과 "click"형식의 트리거 이벤트는 인벤토리가 종료될 때 함께 종료되어 안전하지만, "close"형식은 인벤토리가 닫힌 후에 실행되기 때문에 TriggerReactor에서 자동적으로 멈출 수 있는 방법이 없습니다.**

하지만 "open" 형식에서는 무한루프를 사용하기를 추천드립니다. 그 이유는 실시간으로 트리거 내부에 위치한 아이템이나 아이템 이름, 또는 아이템의 로어(lore, 부가설명)를 실시간으로 업데이트 하기 위함입니다. 만약 인벤토리 트리거로 GUI를 이용한 애니메이션을 만들고 싶다면 open에 무한루프를 넣는 방법이 꽤 유용하게 사용되어 질 수 있습니다. **하지만** `#WAIT` **을 사용하여 업데이트에 지연시간을 부여하는걸 권장드립니다. 지연시간이 없다면 너무 빠르게 업데이트되어 CPU사용량을 모조리 빨아먹을 수 있습니다.**

### 인벤토리에 아이콘(아이템) 넣기

이제 인벤토리 트리거 하나를 생성하였습니다. 자 이제 유저에게 보여질 아이콘을 넣어봅시다.

아이콘을 추가하려면, 다음 명령을 입력하면 됩니다.

    /trg i Test item 0

**인벤토리 슬롯은 1이 아닌 0에서부터 시작합니다. 이점 꼭 명심하시길 바랍니다.**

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