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