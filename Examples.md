/스폰

    loc = player.getLocation()
    x = loc.getBlockX()
    y = loc.getBlockY()
    z = loc.getBlockZ()
    
    #MESSAGE "움직이면 캔슬 됩니다."
    count = 5
        
    WHILE count > 0
        #WAIT 1
        #MESSAGE count
       count = count - 1
    
        loc2 = player.getLocation()
        x2 = loc2.getBlockX()
        y2 = loc2.getBlockY()
        z2 = loc2.getBlockZ()
    
        IF x != x2 || y != y2 || z != z2
            #MESSAGE "캔슬됨"
            #STOP
        ENDIF
    ENDWHILE
    #CMDOP spawn

/철괴

    IF takeItem(player, 265, 1)
        #SOUND player.getLocation() ENTITY_PLAYER_LEVELUP 1.0 1.0
        #CMDCON "econ add " player.getName() " 10"
        #MESSAGE "&a판매 성공!"
    ELSE
        #MESSAGE "&c철괴가 부족합니다."
    ENDIF

/강화

    //author: wez____@naver.com
    #MESSAGE getItemTitle(player.getItemInHand())
    IF getItemTitle(player.getItemInHand()) == "아이템이름"
        IF vault.take(player, 26000.0) 
            IF random(2) == 0 
                #BROADCAST "&6"+player.getName()+"님이 강화에 성공하였습니다." 
            ELSE 
                #BROADCAST "&c"+player.getName()+"님이 강화에 성공하였습니다." 
            ENDIF 
        ELSE 
            #MESSAGE "&6소지금이 부족함." 
        ENDIF 
    ELSE 
        #MESSAGE "&6ㄴㄴ" 
    ENDIF 