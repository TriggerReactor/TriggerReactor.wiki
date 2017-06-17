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