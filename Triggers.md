These are the currently supported Triggers. (More might be added)

|Triggers|Details|
|:------|:------:|
|[Click](https://github.com/wysohn/TriggerReactor/wiki/ClickTrigger)|Activates when a player click a block.|
|[Walk](https://github.com/wysohn/TriggerReactor/wiki/WalkTrigger)|Activates when a player walk on the trigger(location right above the trigger block)|
|[Command](https://github.com/wysohn/TriggerReactor/wiki/CommandTrigger)|Activates when a player use command|
|[Inventory](https://github.com/wysohn/TriggerReactor/wiki/Inventory-Trigger)|Activates when GUI is opened, clicked, or closed|
|[Area](https://github.com/wysohn/TriggerReactor/wiki/Area-Trigger)|Activates when a player enter/exit the specified region|
|[Named](https://github.com/wysohn/TriggerReactor/wiki/Named-Trigger)|This trigger can be used only via #CALL executor. You can call other Named Trigger inside Named Trigger too; however, **don't ever call itself if you don't know what you are doing (infinite loop)**|
|[Custom](https://github.com/wysohn/TriggerReactor/wiki/CustomTrigger)|Activates when any events(This includes Custom Events created by third party plugins) occurs. PlayerJoinEvent for example.|
|[Repeating](https://github.com/wysohn/TriggerReactor/wiki/RepeatTrigger)|Repeat itself within specified interval|

# Variables

Variables are Simple storage where **data** can be stored. **data** is any kind of information. There are two types of variables in TriggerReactor: **local variable** and **global variable.**

## Local Variable

When you think about **local variable**, you can imagine that **a small storage** that is placed **inside a box**. That means, you can access to this storage while you are in this box. The box here is the Trigger we make, and **any local variables in this trigger can be only used by this trigger**. Local variables **will be lost when the trigger execution ends** (This doesn't mean that the changes you made on the variables like 'player' will be gone! Just anything in this box called trigger will disappear).

### Using Local Variable.

When trigger first run, it will be initialized with some of the preprocessed data, and you can use them in your trigger. For example, most of the triggers have 'player' variable; this variable contains several information about the player who activated our trigger.

For example, if you want to message how much health the user has:

    #MESSAGE "Your health is "+player.getHealth();

Notice that the string part, "Your health is", is surrounded by **double quote**. This is very important because **without the double quoting, TriggerReactor will try to parse it as variables**. Lets say you forgot to put double quotes:

    #MESSAGE Your health is +player.getHealth();

Then, TriggerReactor will think that you are passing four variables: Your, health, is, and +player.getHealth(). Eventually, it will crash and never gonna work. But if we quoted it correctly, it will first access the player variables, getHealth() function, and it will append the health of player next to "Your health is " string. _Don't miss the one space at the end of string!_ I put space there otherwise it will show message without a gap next to the string.

If it was a Click Trigger, it will show _Your health is 20.0_ to the player who clicked the trigger. It's 20.0 because that's the health when a player has full health, but it can be different depends on how much health the player has.

### Creating local variable

Other than using preprocessed data, **you can also make your own storage** to save some data. To do so, **use assignment operator '='**.  You might think that = is an equal sign; you are correct at least for mathematics, but in TriggerReactor, we will use it as assignment operator. **Anything on the right side of = will be assigned into left side variable.**

For example, you can create a new local variable temp:

    temp = 5

And of course, this 5 in temp will be removed when trigger execution ends.

You might wonder what is going to happen if you put new data into preprocessed data; the answer is it will be replaced. **So don't do such thing like below:**

    player = 5.0

you are going to lose access to all the player information.

## Global Variables

It's not always so easy to gather information just using the provided local variables. So you can create **your own variable that can be shared among all triggers!** Then you will have to save **the data outside of this box**, and that's the whole purpose of global variable. _And these variables will be permanent unless you manually delete them._

### Using Global Variable

In fact, its usage is not so different than using local variables. Just **you need curly bracket ({ and }) around the variable name.** Unlike the dot(.) of local variable, the **dot in global variable** is not used as accessing the data inside the variable. Instead, it **represent the data tree representation in yaml file**. If you remember how config.yml looks like, they have tree like structure.

For example

    Plugin:
        Enabled: true

In one string, we can represent it as **Plugin.Enabled**. So if you write {"Plugin.Enabled"} in TriggerReactor, it will try to acceess the value of Enable under the parent node Plugin inside the yaml file. _These variables can be found in the Plugin folder's vars.yml._

So if you understand the yaml stuff, everything is quite simple. If you want to message something in vars.yml,

~~#MESSAGE {Plugin.Enabled}~~

is all you need to do. The Player will see 'true' message on the chat box.

**Starting from version 0.1.1:**
**Global Variable id should now be String!**

    #MESSAGE {"Plugin.Enabled"}

**Because the id is String, you can append it like this**

    #MESSAGE {"players."+player.getName()+".points"}

### Creating Global Variable

There are two ways of creating global variable: either inside the trigger or inside the game.

* inside the trigger

You will need to use assignment operator which is '='.

For example, this code will create a new global variable if not exist. Though, if one already exists, it will be replaced with new value.

~~#MESSAGE "Going to assign 20.0 into global variable x.y"~~

~~{x.y} = 20.0~~

~~#MESSAGE {x.y}~~

    #MESSAGE "Going to assign 20.0 into global variable x.y"
    {"x.y"} = 20.0
    #MESSAGE {"x.y"}

yes, use **curly bracket** to notify TriggerReactor to know you want it as global variable.

* In game

if you want to set variables in game, use **/trg vars** command. You can save simple variables using /trg vars, but you can also save item or location.

    /trg vars Location locations.test -- saving your current location into global variable locations.test
    /trg vars Item items.test -- saving the item you are holding on the hand into global variable items.test
    /trg vars some.value 20.0 -- saving 20.0 into global variable some.value (this one has backward order. Be careful!)

# Using functions

In trigger reactor, **you can directly access the methods**. What are the methods? You can think it as sort of function. I'm pretty sure you have learnt about function in school, and it's almost the same concept. You have input, the method will process it, and it spits out output.

For example, we have a method called random() in [CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/manager/trigger/share/CommonFunctions.html), and this method will return some random value depends on the input

lets say that you want to get a random number from 5 to 10. The you can use the random(Integer start, Integer end) function.

    #MESSAGE "Random value is "+random(5, 11)

This will print out Random value is 5 or any random value among 5 to 10

Like this, you have ability to access the methods. This applies to the other variable's methods as well. If you take a look at the [Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), you can find bunch of methods you can use. For example, if you want to get exp of player,

    #MESSAGE "Your level is "+player.getLevel()

_The reason why you have to put 'player.' unlike previous example is that random() method is provided by TriggerReactor, so you can omit the variable. This only works for CommonFunctions_

And of course, you can use those methods to do a lot of things like kicking the player. For example,

    player.kickPlayer("You are kicked!")

This will kick the player.

## Handling Enum

For some methods like [playSound()](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html#playSound-org.bukkit.Location-org.bukkit.Sound-float-float-), you may wonder how to deal with the Enum (The Sound) parameters. Since version 1.3.2, you will be able to access those Enum values by just providing String that has exactly same name as the one in Enum class.

For playSound() for example, the [Sound Enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) has an enum value ENTITY_CREEPER_PRIMED, so if you were to play that sound for specified player, you can do that like this:

    player.playSound(someloc, "ENTITY_CREEPER_PRIMED", (1.0).floatValue(), (1.0).floatValue())

### What if there is a same method with String in the place of Enum parameter?

In this case, just like playSound(), TriggerReactor will first try to conver String into corresponding enum value, and if it fails, it will try the second method with String value itself instead of Enum. Of course, error will occur if there is no such method.

# List of Local Variables

**From version 0.1.6:**
  **functions in 'common' no longer have to be accessed via 'common' variable. For example,**

    IF common.random(1) == 0
        ....

**to**

    IF random(1) == 0
        ....

* Work on Most Triggers

|Variables|Link|
|:------|:------:|
|event|[Child of Event] -- Any event that has activated the trigger. #CANCELEVENT is in fact same as event.setCancelled(true)|
|**common**|[CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html)|
|vault|[VaultSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/vault/VaultSupport.html)|
|mcmmo|[McMmoSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/mcmmo/McMmoSupport.html)|
|placeholder|[PlaceHolderSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/placeholder/PlaceHolderSupport.html)|
|factions|[FactionsSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/faction/FactionsSupport.html)|
|coreprotect|[CoreprotectSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/coreprotect/CoreprotectSupport.html)|
|protocollib|[ProtocolLibSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/protocollib/ProtocolLibSupport.html)|
|worldguard|[WorldGuardSupport](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/api/worldguard/WorldguardSupport.html)|
|player|[Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html)|


* Click Trigger

|Variables|Link|
|:------|:------:|
|block|[Block](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html)|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|

* Walk Trigger

|Variables|Link|
|:------|:------:|
|from|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|
|to|[SimpleLocation](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/location/SimpleLocation.html)|

* Command Trigger

|Variables|Link|
|:------|:------:|
|command|String -- it's the actual command string|
|args|Array(of String) -- the arguments that the player have entered. args[0] for first argument, args[1] for second, ...|
|argslength|Number -- number of argumenets. Equivalent to args.length|

* Inventory Trigger

|Variables|Link|
|:------|:------:|
|inventory|[Inventory](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/Inventory.html)|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|
|slot|Number -- Clicked slot number|
|trigger|String -- indicates what event activated this trigger. (open, click, and close)|

* Repeat Trigger

|Variables|Link|
|:------|:------:|
|trigger|String -- indicates what event activated this trigger. (init, repeat, and stop)|