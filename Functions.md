# Using functions

In trigger reactor, **you can directly access the methods**. What are the methods? You can think it as sort of function. I'm pretty sure you have learnt about function in school, and it's almost the same concept. You have input, the method will process it, and it spits out output.

## CommonFunctions

Trigger reactor provides some of the pre-defined functions that can be used to make your life easier. Anything in the [CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html) can be used in any Trigger.

For example, we have a method called random() in [CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html), and this method will return some random value depends on the input

lets say that you want to get a random number from 5 to 10. The you can use the random(Integer start, Integer end) function.

    #MESSAGE "Random value is "+random(5, 11)

This will print out Random value is 5 or any random value among 5 to 10

## Functions of Variable

In Java world, variables can have functions. For example, if you have a variable 'player' that contains all the necessary information about the current player, it has functions that you can use to directly deal with the Bukkit API.

If you take a look at the [Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), you can find bunch of functions you can use. For example, if you want to get exp of player,

    #MESSAGE "Your level is "+player.getLevel()

And of course, you can use those methods to do a lot of things like kicking the player. For example,

    player.kickPlayer("You are kicked!")

This will kick the player.

## Handling Enum

For some methods like [playSound()](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html#playSound-org.bukkit.Location-org.bukkit.Sound-float-float-), you may wonder how to deal with the Enum (The Sound) parameters. Since version 1.3.2, you will be able to access those Enum values by just providing String that has exactly same name as the one in Enum class.

For playSound() for example, the [Sound Enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) has an enum value ENTITY_CREEPER_PRIMED, so if you were to play that sound for specified player, you can do that like this:

    player.playSound(someloc, "ENTITY_CREEPER_PRIMED", (1.0).floatValue(), (1.0).floatValue())

### What if there is a same method with String in the place of Enum parameter?

In this case, just like playSound(), TriggerReactor will first try to conver String into corresponding enum value, and if it fails, it will try the second method with String value itself instead of Enum. Of course, error will occur if there is no such method.