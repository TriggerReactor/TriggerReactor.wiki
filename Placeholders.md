# Placeholders

Placeholders are used to reference variables within your server. For example, if you want to
get the name of the player who triggered your script, you can use the `$playername` placeholder.

Try it yourself:

    /trg run #MESSAGE "Hello " + $playername + "."

If my IGN was MidnightSugar, this would output "Hello MidnightSugar.".

Before 3.0.0, If $placeholder is located between double quotes, like "hi $playername", it's not handled as placeholder, but just a part of string.
But after 3.0.0, it will be interpreted as a placeholder and its result is embedded in the string

There are 2 ways to write placeholders inside of strings:

- start with $ and end with the end of the string or a white space
  - `"my name is $playername"` `"hey $playername !"`
  - `"no way to escape, $playername"
- start with ${ and end with }
  - `"hey ${playername}!"`

**WARNING: You should escape all $ symbol if you use it as String, not as PlaceHolder.**
e.g. "Your currency: "+$money+" \\$" (As you know, '\\' is escape symbol.

## List of Placeholders

This is the complete list of placeholders currently available in Trigger Reactor. If your placeholder isn't listed here,
you can access internal methods and variables directly from the javadocs!

https://github.com/wysohn/TriggerReactor/wiki/Accessing-Methods

**Make sure you are using the most recent version of Trigger Reactor, or some of these placeholders WILL NOT work!**

### Player

These placeholders only work if the trigger provides a `player` context variable. For example, ClickTrigger can use all of the placeholders below, but a RepeatTrigger cannot since it doesn't have a player context variable.

_You can still manually set the player context variable though. Example:_

```
player = player("wysohn")
#MESSAGE $playername
```

| Placeholder           | Type      | Remark                                                                                                                                                                                                                                                                                                                                       |
| :-------------------- | :-------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $playername           | String    | current player name                                                                                                                                                                                                                                                                                                                          |
| $playeruuid           | String    | The current player’s UUID. A player’s uuid doesn’t change even if their username does                                                                                                                                                                                                                                                        |
| $ip                   | String    | The current player's numerical IP adress                                                                                                                                                                                                                                                                                                     |
| $gamemode             | String    | SURVIVAL, CREATIVE, ADVENTURE, SPECTATOR                                                                                                                                                                                                                                                                                                     |
| $health               | Number    | The current player’s health, measured in half hearts                                                                                                                                                                                                                                                                                         |
| $maxhealth            | Number    | The current player’s maximum health                                                                                                                                                                                                                                                                                                          |
| $food                 | Number    | The current player’s food level, measured in half-shanks                                                                                                                                                                                                                                                                                     |
| $air                  | Number    | The current player’s remaining air, in ticks                                                                                                                                                                                                                                                                                                 |
| $exp                  | Number    | The current player’s experience points towards the next level as a percentage where 0 is no progress, and 1 is the next level                                                                                                                                                                                                                |
| $explevel             | Number    | The current player’s experience level                                                                                                                                                                                                                                                                                                        |
| $isop                 | Boolean   | True if the current player is an operator                                                                                                                                                                                                                                                                                                    |
| $isflying             | Boolean   | If player's fly is enabled. _doesn't necessary mean they are flying above ground_                                                                                                                                                                                                                                                            |
| $issprinting          | Boolean   | True if the current player is sprinting                                                                                                                                                                                                                                                                                                      |
| $isburning            | Boolean   | True if the current player is burning                                                                                                                                                                                                                                                                                                        |
| $issneaking           | Boolean   | True if the current player is sneaking                                                                                                                                                                                                                                                                                                       |
| $haseffect:{String}   | Boolean   | True if the current player has this effect, for exampe: `IF $haseffect:"LUCK"` For the names of various status effects, see these links: [Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/effect/potion/PotionEffectTypes.html) |
| $emptyslot            | Number    | Get the index of the first empty slot in the current player's inventory, with the first slot numbered at 0. -1 if the inventory is full.                                                                                                                                                                                                     |
| $emptyslots           | Number    | Get number of empty slots in th current player's inventory.                                                                                                                                                                                                                                                                                  |
| $helditem             | ItemStack | the item that the current player is holding. If the player is not holding any item, the result of helditem is an AIR item.                                                                                                                                                                                                                   |
| $slot:{index}         | ItemStack | get item int the position of player's inventory. May be AIR if nothing at that position.                                                                                                                                                                                                                                                     |
| $offhanditem          | ItemStack | the item that the player is holding in their offhand. If the player is not holding any item, the result of helditem is an AIR item.                                                                                                                                                                                                          |
| $iscooldown           | Boolean   | true if the current player is in cooldown caused by the #COOLDOWN executor. (Since TRG 3.5)                                                                                                                                                                                                                                                  |
| $cooldownuntil        | Number    | the time left until the cooldown ends in milliseconds, caused by the #COOLDOWN executor. (Since TRG 3.5)                                                                                                                                                                                                                                     |
| $cooldownuntil:{unit} | Number    | the time left until the cooldown ends, caused by the #COOLDOWN executor. (Since TRG 3.5). Available 'unit': `milliseconds`, `seconds`, `minutes`, `hours`, `days`. Remainders will be dropped.                                                                                                                                               |

### Location

| Placeholder     | Type   | Remark                                                      |
| :-------------- | :----- | :---------------------------------------------------------- |
| $playerloc      | String | example output) `someworld@100,10,100`                      |
| $playerlocexact | String | example output) `someworld@100.5,10.34,233.55`              |
| $x              | Number | the x coordinate of the current player. _No decimal points_ |
| $y              | Number | the y coordinate of the current player. _No decimal points_ |
| $z              | Number | the z coordinate of the current player. _No decimal points_ |
| $biome          | String |                                                             |

### World

| Placeholder                    | Type                        | Remark                                                                                                                   |
| :----------------------------- | :-------------------------- | :----------------------------------------------------------------------------------------------------------------------- |
| $time                          | Number                      | The in-game time of the world, measured in ticks. Will always be between 0 and 23999, where 1000 ticks represents 1 hour |
| $worldname                     | String                      | The name of the world that the current player is in                                                                      |
| $blockname:{World}:{x}:{y}:{z} | String:Number:Number:Number |                                                                                                                          |

### Server

| Placeholder    | Type   | Remark                                                                                                        |
| :------------- | :----- | :------------------------------------------------------------------------------------------------------------ |
| $onlineplayers | Number | The number of online players                                                                                  |
| $tps           | Number | A number between 0 and 20 representing the average ticks per second of the server based on the last 5 seconds |

### Items

| Placeholder                           | Type    | Remark                                                                                               |
| :------------------------------------ | :------ | :--------------------------------------------------------------------------------------------------- |
| $helditemname                         | String  | held item material name                                                                              |
| $helditemdisplayname                  | String  | held item display name if exists                                                                     |
| $helditemid                           | Number  | held item id (**@Deprecated in latest version(1.13+), due to new item id system.**)                  |
| $helditemlore:{Number}                | String  | `IF $helditemlore:0 == "+100 damage"`                                                                |
| $helditemhasenchant:{String}          | Boolean | `IF $helditemhasenchant:"LUCK"`                                                                      |
| $helditemhasenchant:{String}:{Number} | Boolean | `IF $helditemhasenchant:"LUCK":1`                                                                    |
| $idname:{ItemStack}                   | String  | the name of the item’s id. For example: REDSTONE_BLOCK, STONE_PICKAXE                                |
| $id:{ItemStack}                       | Number  | The numerical id of this item (**@Deprecated in latest version(1.13+), due to new item id system.**) |
| $lore:{ItemStack}                     | String  | The lore of the item                                                                                 |
| $count:{item}                         | Number  | the quantity of the item provided (Since TRG 3.1)                                                    |

- $helditemhasenchant with level less than 1 will be ignored.

### Vault

The following placeholders will only work if you have Vault installed:

| Placeholder             | Type     | Remark                                                                                             |
| :---------------------- | :------- | :------------------------------------------------------------------------------------------------- |
| $group                  | String[] | Returns The current player's permission groups as Array of String.                                 |
| $firstgroup             | String   | The current player's permission group.                                                             |
| $haspermission:{String} | Boolean  | True if the current player has the permission. For example: `IF $haspermission:"some.per.mission"` |
| $money                  | Number   | `#MESSAGE "you have "+$money+" dollars!"`                                                          |
| $prefix                 | String   |                                                                                                    |
| $suffix                 | String   |                                                                                                    |

### Mysql

| Placeholder     | Type      | Remark                                                          |
| :-------------- | :-------- | :-------------------------------------------------------------- |
| $mysql:{String} | \*Depends | **Advanced** Get value from mysql associated with provided key. |

_\*Evaluated value type can different depends on what value you put using [#MYSQL](https://github.com/wysohn/TriggerReactor/wiki/Executors#mysql-mysql-myvalue-hoho) Executor._

- For Advanced User:
  - Even though TR uses pooled connection, it's always best practice to use MYSQL operation only in asynchronous Triggers.

### Special

| Placeholder                                                | Type    | Remark                                                                                                                                                                                                                                                 |
| :--------------------------------------------------------- | :------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $random:{Number}                                           | Number  | `#MESSAGE "From 0 to 5: "+$random:6`                                                                                                                                                                                                                   |
| $random:{Number}:{Number}                                  | Number  | `#MESSAGE "From 1 to 6: "+$random:1:7`                                                                                                                                                                                                                 |
| $currenttimeseconds                                        | Number  | Get epoch time(time passed since Jan 1st, 1970) in seconds.                                                                                                                                                                                            |
| $round:{Number}:{digit}                                    | Number  | round the number provided in {Number} to {digit} after the decimal point. {digit} can be null. default is 0. **e.g.** `$round:1.3449:2` = 1.35                                                                                                         |
| $packlist:{type of value}:{value1}:{value2}:.....:{valueN} | List    | **Advanced** Create a List that has values provided. {type of value} cannot be null, but value can be null. In this situation, the placeholder will return empty list. **Make sure provide value according to type that provided in {type of value}.** |
| $isnumber:{String}                                         | Boolean | true if the String contains only Number, which checks if the String can be parsed to Number.                                                                                                                                                           |
| $cmdline:{from}:{to}                                       | String  | get command line as a String. (**Works in Command Trigger or onCommand Custom Trigger only**).                                                                                                                                                         |
| $entityname                                                | String  | get display name of the entity. (**Works in entity related triggers only**)                                                                                                                                                                            |
| $killername                                                | String  | get name of the killer. (**Only useful in death related triggers such as onDeath CustomTrigger**)                                                                                                                                                      |

---

## Planned

These placeholders are currently not usable!

| Placeholder                  | Type    |
| :--------------------------- | :------ |
| $servername:{String}         | boolean |
| $servermotd:{String}         | boolean |
| $serveronlineplayer:{String} | boolean |
| $servermaxplayer:{String}    | boolean |

---

## PlaceholderAPI

Trigger Reactor supports PlaceholderAPI. Get it here: [PlaceHolderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

### Parsing PlaceholderAPI placeholders

The `#MESSAGE` and `#BROADCAST` executors automatically parse the PlaceholderAPI placeholders. Simply put the placeholder into the script like normal.

    #MESSAGE "Hi %playername%"

For any other executors, you will need to force the compiler to parse the placeholder. You can do this like so:

    #MESSAGE placeholder.parse(player, "Hi %playername%")

- **Notice that the placeholder is inside the String**. Unlike the TR placeholder, placeholder of PlaceholderAPI works as String. So do not be confused by that
  - Using TR : `#MESSAGE "Hi "+$playername`
  - Using PlaceholderAPI : `#MESSAGE "Hi %playername%"`
  - You will learn why these differences happens in later chapter: Variables.

# Trigger Context (Advanced)

If your placeholder is not working, it might be because of an invalid trigger context. This happens when you are trying to reference information that is not available in the event you are trying to access.

For example, `$playername` will always work in a click trigger. A player needs to click on the trigger in order for the script to run, therefore you will always have player information that you can reference in this event. However, if you are using a custom trigger that hooks into the PluginReloadEvent, `$playername` will fail. There is no player information in the context of this event, so you will either get an empty string or an error.

This is especially important to consider when hooking into third party plugin events. If the event doesn't inherit PlayerEvent, there is a 99% chance that placeholders like `$playername` will fail.

You can manually set the player information by using methods though. See [The Player Variable](https://github.com/TriggerReactor/TriggerReactor/wiki/Variables#the-player-variable)
