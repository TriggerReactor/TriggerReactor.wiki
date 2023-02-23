# **공식 예제**
## **Click Trigger**
- 없음
## **Walk Trigger**
- 없음
## **Command Trigger**
- [/spawn](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples_kr#spawn)
- [/철괴판매](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples_kr#철괴판매)
- [/강화](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples_kr#강화)
## **Custom Trigger**
- [PlayerBlockLocationEvent 예제](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples_kr#trg-custom-iogithubwysohntriggerreactorbukkitmanagereventplayerblocklocationevent-examplecustom)
## **Repeat Trigger**
- 없음
## **Inventory Trigger**
- [번지코드 상태 GUI](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples_kr#번지코드-상태-gui)
## **일반적 구문**
- [MinigamesLib 플러그인 연동](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples_kr#minigameslib-플러그인-연동)
---
# **유저 추가 예제**
## **Click Trigger**
- 없음
## **Walk Trigger**
- 없음
## **Command Trigger**
- 없음
## **Custom Trigger**
### /trg custom org.bukkit.event.player.PlayerInteractEvent headinteract
손에서 우클릭하여 플레이어 머리 사용 (버프 얻기)
```java
IF event.getAction().name() == "RIGHT_CLICK_AIR"
	//#MESSAGE "허공에 오른쪽 클릭입니다. (사용)"
	IF event.getItem().getType().name() == "PLAYER_HEAD"
		//player.getInventory().remove(player.getItemInHand());
		player.getInventory().getItemInHand().setAmount(player.getInventory().getItemInHand().getAmount()-1);
		#MESSAGE "&6플레이어 머리를 사용하여 버프를 얻었습니다."
		#SOUND player.getLocation(), "ENTITY_PLAYER_BURP", 1.0, 1.0
		#ACTIONBAR color("&4&lYou are a terrible Person.")
		#POTION "ABSORPTION" 1800 1
		#POTION "REGENERATION" 120 2
		#POTION "SPEED" 100 1
	ENDIF
ENDIF
```
## **Repeat Trigger**
### /trg repeat tip
주기적 서버 팁 출력
```java
l=list()
l.add("서버팁 내용 1")
l.add("서버팁 내용 2")
l.add("서버팁 내용 3")
l.add("서버팁 내용 4")

k = l.get($random:l.size())
#BROADCAST "&3[T I P] &r- " + k
```
## **Inventory Trigger**
- 없음
## **일반적 구문**
- 없음

---

# Examples
### /spawn
```java
    //명령어 입력 당시의 플레이어 위치 저장
    previous = $playerloc
    
    #MESSAGE "움직이지 마세요. 5초 후에 이동합니다..."
    count = 5
        
    WHILE count > 0 //count값이 0보다 클 동안 계속적으로 반복
        #WAIT 1 //1초 딜레이
        #MESSAGE count //플레이어에게 매 초 마다 남은 초 전송
        count = count - 1 //count 값 감소
  
        IF previous != $playerloc //현재 플레이어 위치와 명령어 입력 당시의 플레이어 위치가 다른 경우
            #MESSAGE "플레이어가 움직여 이동이 취소되었습니다." //이동 취소 메시지 전송
            #STOP //트리거 종료
        ENDIF
    ENDWHILE
    
    #CMDOP "spawn" //반복문에서 5초를 기다리고 spawn 입력
```
### /철괴판매
```java
    IF takeItem(player, "IRON_INGOT", 1)
        #SOUND player.getLocation() "ENTITY_PLAYER_LEVELUP" 1.0 1.0
        #CMDCON "econ add "+player.getName()+" 10"
        #MESSAGE "&a판매 성공!"
    ELSE
        #MESSAGE "&c철괴가 부족합니다."
    ENDIF
```
### /강화
```java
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
```
### 번지코드 상태 GUI
```java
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
```
### /trg custom io.github.wysohn.triggerreactor.bukkit.manager.event.PlayerBlockLocationEvent exampleCustom
```java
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
```
### MinigamesLib 플러그인 연동
```java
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
```