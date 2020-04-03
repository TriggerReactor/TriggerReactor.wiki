# **Official Examples**
## **Click Trigger**
- something
- to
- add
## **Walk Trigger**
- something
- to
- add
## **Command Trigger**
- something
- to
- add
## **Custom Trigger**
- something
- to
- add
## **Repeat Trigger**
- something
- to
- add
## **Inventory Trigger**
- something
- to
- add
---
# **User Examples**
## A
- something
- to
- add
## A
- something
- to
- add
## A
- something
- to
- add
## A
- something
- to
- add
## A
- something
- to
- add
## A
- something
- to
- add
## A
- something
- to
- add
## A
- something
- to
- add
## A
- something
- to
- add

/spawn

    //Save previous location
    previous = $playerloc
    
    #MESSAGE "Do not move!"
    count = 5
        
    WHILE count > 0 //loop while count is larger than 0
        #WAIT 1 //pause trigger for 1 second to make delay
        #MESSAGE count //print the current counter
        count = count - 1 //decrease count by 1

        IF previous != $playerloc //if current location is not same
            #MESSAGE "Cancelled!" //send message
            #STOP //stop trigger immediately
        ENDIF
    ENDWHILE
    
    #CMDOP "spawn" //we wait for 'count' seconds, so now use command

/철괴

    IF takeItem(player, 265, 1)
        #SOUND player.getLocation() "ENTITY_PLAYER_LEVELUP" 1.0 1.0
        #CMDCON "econ add " player.getName() " 10"
        #MESSAGE "&a판매 성공!"
    ELSE
        #MESSAGE "&c철괴가 부족합니다."
    ENDIF

/강화

    //author: wez____@naver.com
    IF getItemTitle(player.getItemInHand()) == color( "&9원하는 아이템이름" ) 
        IF vault.take(player, 26000.0) 
            IF random(3) == 0 
                #SOUND player.getLocation() "ENTITY_PLAYER_LEVELUP" 1.0 1.0 
                #BROADCAST "&6"+player.getName()+" 님이 아이템이름 에 미끼4 강화를 성공하였습니다." 
                #CMDOP "enchant 32 6" 
                #CMDOP "enchant 33 1" 
                #CMDOP "addlore &a" 
                #CMDOP "addlore &a제작자 : "+player.getName() 
                #CMDCON "mail send CORSA1R "+player.getName()+"님이 &9아이템이름 &7에 미끼4 강화에 성공하였습니다." 
                #STOP 
            ELSE 
                #SOUND player.getLocation() "ENTITY_ITEM_BREAK" 1.0 1.0 
                #BROADCAST "&c"+player.getName()+" 님이 아이템이름 강화를 실패하였습니다." 
                #STOP 
            ENDIF 
        ELSE 
            #MESSAGE "&6소지금이 부족합니다." 
            #STOP 
        ENDIF 
    ELSE 
        #MESSAGE "&7강화가 가능한 아이템이 아닙니다." 
        #STOP 
    ENDIF 

InventoryTrigger

    IF trigger == "open"
        IF placeholder	
            WHILE true
                //sky
                skyitem = inventory.getItem(0)
                clearLore(skyitem)
                addLore(skyitem, placeholder.parse(player, "&7상태&8: &6%pinger_isonline_127.0.0.1:25501%"))
                addLore(skyitem, placeholder.parse(player, "&7접속자 수&8: &6%pinger_players_127.0.0.1:25501%"))
                addLore(skyitem, placeholder.parse(player, "&7버전&8: &6%pinger_gameversion_127.0.0.1:25501%"))
                inventory.setItem(0, skyitem)
		
                //war
                waritem = inventory.getItem(2)
                clearLore(waritem)
                addLore(waritem, placeholder.parse(player, "&7상태&8: &6%pinger_isonline_127.0.0.1:25502%"))
                addLore(waritem, placeholder.parse(player, "&7접속자 수&8: &6%pinger_players_127.0.0.1:25502%"))
                addLore(waritem, placeholder.parse(player, "&7버전&8: &6%pinger_gameversion_127.0.0.1:25502%"))
                inventory.setItem(2, waritem)
		
                #WAIT 5
            ENDWHILE
        ENDIF
    ENDIF

    IF trigger == "click"
        IF isCoolddown
            #STOP
        ENDIF
	
        isCoolddown = true
	
        IF slot == 0
            #SERVER "skyblock"
        ENDIF
        IF slot == 2
            #SERVER "war"
        ENDIF
	
        #WAIT 3
        isCoolddown = false
    ENDIF


/trg custom io.github.wysohn.triggerreactor.bukkit.manager.event.PlayerBlockLocationEvent CustomTrigg

    IF currentArea(player) != "1" //1이란 구역에 서있지 않으면
    #STOP //트리거 종료
    ENDIF

    count = {$playeruuid+"riseCount"} //카운트 불러움

    IF event.getFrom().getY() > event.getTo().getY() //만약 내려가는거면
    IF count != null && count > 0 //만약 카운트가 존재하고 0보다 크면
    count = count - 1 //카운트 1 감소
    {$playeruuid+"riseCount"} = count //감소한 값 다시 저장
    ENDIF
    #STOP //트리거 종료
    ENDIF

    IF count == null //만약 카운트가 없으면
    count = 0 //0으로 설정
    ENDIF

    count = count + 1 //카운트에 1 즈가

    IF count >= 10 //카운트가 10이상이면
    #POTION "POISON" 100 //독 5초
    {$playeruuid+"riseCount"} = null //저장된 값 삭제 
    ENDIF

Interacting with MinigamesLib

    // 'targetPluginName' 
    // 'arenaName'

    // 'currentUsers'
    // 'maxUsers'

    pluginMiniGame = plugin("MinigamesLib")

    IF pluginMiniGame
        plugin = plugin(targetPluginName)
	
        IF plugin
                pinstance = pluginMiniGame.getPluginInstance(plugin)
		
                IF pinstance
                    arena = pinstance.getArenaByName(arenaName)
			
                    IF arena
                        currentUsers = arena.getAllPlayers().size()
                    ENDIF
			
                    arenaSetup = pinstance.arenaSetup
			
                IF arenaSetup
                    maxUsers = arenaSetup.getPlayerCount(plugin, arenaName, true)
                ENDIF
            ENDIF
        ENDIF
    ENDIF