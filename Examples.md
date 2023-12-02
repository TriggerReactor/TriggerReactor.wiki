# **Official Examples**
## **Click Trigger**
- Nothing
## **Walk Trigger**
- Nothing
## **Command Trigger**
- [/spawn](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples#spawn)
- [/sellIron](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples#selliron)
- [/enchantment](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples#enchantment)
## **Custom Trigger**
- [PlayerBlockLocationEvent Example](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples#trg-custom-iogithubwysohntriggerreactorbukkitmanagereventplayerblocklocationevent-examplecustom)
## **Repeat Trigger**
- Nothing
## **Inventory Trigger**
- [Bungee Panel](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples#bungee-panel)
## **General Script**
- [Interacting with MinigamesLib](https://github.com/TriggerReactor/TriggerReactor/wiki/Examples#interacting-with-minigameslib)
---
# **User Examples**
## **Click Trigger**
- Nothing
## **Walk Trigger**
- Nothing
## **Command Trigger**
- Nothing
## **Custom Trigger**
### AutoRespawn by Felleus /trg custom org.bukkit.event.entity.PlayerDeathEvent autorespawn
```java
IF {"auto-respawn"} == null
{"auto-respawn"} = true
ENDIF

IF {"auto-respawn"} == true
	SYNC
	event.setDeathMessage(null)
	player.spigot().respawn()
	ENDSYNC
	player.sendTitle("§aAutoRespawn", "§7The death screen was skipped", 0, 20, 20)
ENDIF
```
### CustomDamageEndCrystal /trg custom org.bukkit.event.entity.EntityDamageByEntityEvent CustomDamageEndCrystal
```java
import java.lang.Math
import org.bukkit.util.Vector

damager = event.getDamager()
damagerName = event.getDamager().toString()
	
	IF {"ender-crystal-damage"} == null
	{"ender-crystal-damage"} = 40
	ENDIF
	
		IF damagerName.contains("EnderCrystal")
			vector = Vector(event.getDamager().getLocation().getX(), event.getDamager().getLocation().getY(), event.getDamager().getLocation().getZ())
			vectorPlayer = Vector(event.getEntity().getLocation().getX(), event.getEntity().getLocation().getY(), event.getEntity().getLocation().getZ())
			
			IF Math.round(vector.distance(vectorPlayer)) > -1 && Math.round(vector.distance(vectorPlayer)) < 3
			damage = parseInt({"ender-crystal-damage"})
			ENDIF
			
				IF Math.round(vector.distance(vectorPlayer)) > 2 && Math.round(vector.distance(vectorPlayer)) < 5
				damage = parseInt({"ender-crystal-damage"})*0.5
				ENDIF
				
					IF Math.round(vector.distance(vectorPlayer)) > 4 && Math.round(vector.distance(vectorPlayer)) < 8
					damage = parseInt({"ender-crystal-damage"})*0.2
					ENDIF
				IF damage != null	
				event.setDamage(damage)
				ENDIF
		ENDIF
```
### StackPotions by Felleus /trg custom org.bukkit.event.inventory.InventoryClickEvent stackpotions
```java
import org.bukkit.Material
import org.bukkit.inventory.ItemStack

player = event.getWhoClicked()

prefix = "&7[&cFelleusPotion&7] "
		
		IF {"potion-max-stack"} == null
		#MESSAGE prefix+"&cThe administrator has not set the max. the value for potions in one slot."
		#STOP
		ENDIF
		number = {"potion-max-stack"}
	IF event.getClick().toString() == "LEFT"
        IF event.getClickedInventory() != null && event.getCurrentItem() != null
            IF event.getClickedInventory().equals(event.getWhoClicked().getInventory())
                clickedItem = event.getCurrentItem()
				
                IF clickedItem.getType().equals(Material.POTION) || clickedItem.getType().equals(Material.SPLASH_POTION) || clickedItem.getType().equals(Material.LINGERING_POTION) 
                    cursor = event.getCursor()
                    IF cursor.getType().equals(Material.POTION) || clickedItem.getType().equals(Material.SPLASH_POTION) || clickedItem.getType().equals(Material.LINGERING_POTION) 
					var1 = cursor.getAmount() + clickedItem.getAmount()	
                        IF var1 <= number
							IF var1 > 1
								cursor.setAmount(cursor.getAmount() + clickedItem.getAmount())
								event.setCurrentItem(cursor)
								event.setCursor(null)
							ENDIF
						ELSE
						#MESSAGE prefix+"&cYou can't stack potions more than &6"+number
						#SOUND player.getLocation(), "BLOCK_NOTE_BLOCK_COW_BELL", 1.0, 0.1	
						ENDIF	
					ENDIF	
				ENDIF	
			ENDIF				
		ENDIF
	ENDIF	
```
## **Repeat Trigger**
- Nothing
## **Inventory Trigger**
- Nothing

---

# Examples
### /spawn
```java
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
```
### /sellIron
```java
    IF takeItem(player, "IRON_INGOT", 1)
        #SOUND player.getLocation() "ENTITY_PLAYER_LEVELUP" 1.0 1.0
        #CMDCON "econ add " player.getName() " 10"
        #MESSAGE "&aSucessfully sold 1 Iron Ingot!"
    ELSE
        #MESSAGE "&cYou don't have enough Iron Ingot."
    ENDIF
```
### /enchantment
```java
    IF getItemTitle(player.getItemInHand()) == color( "&9THIS IS THE BEST" ) 
        IF vault.take(player, 26000.0) 
            IF random(3) == 0 
                #SOUND player.getLocation() "ENTITY_PLAYER_LEVELUP" 1.0 1.0 
                #BROADCAST "&6Player "+player.getName()+" successfully added enchantment to his tool." 
                #CMDOP "enchant 32 6" 
                #CMDOP "enchant 33 1" 
                #CMDOP "addlore &a" 
                #CMDOP "addlore &aAuthor : "+player.getName() 
                #CMDCON "mail send CORSA1R "+player.getName()+" successfully added enchantment to his tool." 
                #STOP 
            ELSE 
                #SOUND player.getLocation() "ENTITY_ITEM_BREAK" 1.0 1.0 
                #BROADCAST "&c"+player.getName()+" failed to add enchantment to his tool." 
                #STOP 
            ENDIF 
        ELSE 
            #MESSAGE "&6You don't have enough money!" 
            #STOP 
        ENDIF 
    ELSE 
        #MESSAGE "&7This tool is unable to give custom enchantment!" 
        #STOP 
    ENDIF 
```
### Bungee Panel
```java
    IF trigger == "open"
        IF placeholder	
            WHILE true
                //sky
                skyitem = inventory.getItem(0)
                clearLore(skyitem)
                addLore(skyitem, placeholder.parse(player, "&7Status&8: &6%pinger_isonline_127.0.0.1:25501%"))
                addLore(skyitem, placeholder.parse(player, "&7Online&8: &6%pinger_players_127.0.0.1:25501%"))
                addLore(skyitem, placeholder.parse(player, "&7Version&8: &6%pinger_gameversion_127.0.0.1:25501%"))
                inventory.setItem(0, skyitem)
		
                //war
                waritem = inventory.getItem(2)
                clearLore(waritem)
                addLore(waritem, placeholder.parse(player, "&7Status&8: &6%pinger_isonline_127.0.0.1:25502%"))
                addLore(waritem, placeholder.parse(player, "&7Online&8: &6%pinger_players_127.0.0.1:25502%"))
                addLore(waritem, placeholder.parse(player, "&7Version&8: &6%pinger_gameversion_127.0.0.1:25502%"))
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
    IF currentArea(player) != "holy" //if player doesn't in the area named "holy"
    #STOP //stops the trigger
    ENDIF

    count = {$playeruuid+"riseCount"} //get count value

    IF event.getFrom().getY() > event.getTo().getY() //if the event's movement is 'going down'
    IF count != null && count > 0 //if the count value isn't empty, and is bigger than 0
    count = count - 1 //subtract 1 from count value
    {$playeruuid+"riseCount"} = count //save the modified value
    ENDIF
    #STOP //트리거 종료
    ENDIF

    IF count == null //if count value is empty
    count = 0 //set the value to 0
    ENDIF

    count = count + 1 //add 1 to count value

    IF count >= 10 //if count is bigger than 10
    #POTION "POISON" 100 //give player poison effect for 5 seconds(100 ticks)
    {$playeruuid+"riseCount"} = null //remove previous value 
    ENDIF
```
### Interacting with MinigamesLib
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