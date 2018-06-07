In Trigger Reactor, you can **directly** access the methods used by plugin developers. This means that there are virtually no limitations in what you can do with your scripts. 

Working with methods does require some knowledge of java however. This article cover the basics that you will need to use them in your scripts.

## What are Methods?

What are the methods? A **method** is the term used by java to describe a function. Basically, a method is a small bit of code that does some kind of operation.

There are three kinds of methods used in TR:
#### Common Methods

Common methods are methods that can be used in any trigger. 
* [Common Methods Javadoc](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html) 

#### Internal Variable Methods

Trigger Reactor uses a special kind of variable called **Internal Variables**. Many of these internal variables can only  be used on specific triggers. A list of internal variables you can use can be found in the [Triggers](https://github.com/wysohn/TriggerReactor/wiki/Triggers) section of the wiki.

#### Third Party Plugin Methods

## Using Methods in your Scripts

If we look in the [Common Methods Javadoc](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html) , there is a method called `random(int start, int end)`. As described in the javadoc, this method will `get a random integer value between start to end`. 

How do we implement this into our script?

Lets say that we want to get a random number between 5 to 10. We would put it in our script like so:

    #MESSAGE "Random value is " + random(5, 10)

## Special Data Types

When working with methods, you won't always be working with the usual string or numbers. Sometimes you will be using special data types that have their own unique properties.

For example, the click trigger internal variable **item** uses the **ItemStack** data type. This data type includes everything having to do with a stack of items.

It includes:
* Enchantments
* Amount of items in stack
* Durability
* Item Meta
    * Display Name
    * Lore
* Type

In order to fully grasp these data types, you will need to understand a few fundamental java concepts.

## Reading Java Docs

The best way to see what data is in a data type is by looking at its java doc. If you open the java doc for the ItemStack datatype [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html) it will list all the available methods you can use in the **Method Summary**.

In the method summary there are two main things you will want to look at:
1. Method (Input)
2. Modifier and Type (Output)

### Method (Input)

The **Method** is what you will need to put into your script.

For example we can use the method `item.getAmount()` to get the amount of items in the ItemStack.

The brackets are the required input arguments that you must provide for the method to function. If the brackets are empty then you do not need to provide an input. So `item.getAmount()` will work as is.

For some methods, the brackets are not empty. For example `vault.give(Player player, double amount)`.

* **Player and double**: These are the required data types of the inputs.
* **player and amount**: These briefly define the inputs.

So, we can put `vault.give(player, 200)`. 

**player** is a TR internal variable for whoever triggered the event, and it has a data type of **Player**. 200 is an integer with data type **int**. So this method would give the player who triggered the event 200 in-game currency.

### Modifier and Type (Output)

The **Modifer and Type** is the return data type. This is what what the method will output.

* Int, short, long, and double are all child classes of Number. You can do any mathematical operations on them, like a number, but keep in mind that you cannot input a double, when the method is asking for int.

* Void means that the method does not return a value. These methods are usually for doing an actual function (eg. giving money to a player) rather than that getting data to work with (eg. getting a players balance).

### Dot Operators

Dots are used to access and invoke a classes methods. For `item.getAmount()`, **item** would be class you are referencing, and **getAmount()** is the method you are invoking.

You can invoke multiple methods in a single line by putting in additional dot operators. To get the display name of item, you would do `item.getMeta().getDisplayName()`. In this case, TR would invoke the `getMeta()` method first, which will return a type of ItemMeta. If you look inside the ItemMeta java doc, you will see the method `getDisplayName()`. TR will invoke this method second and return a String to you.

## Handling Enum

For some methods like [playSound()](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html#playSound-org.bukkit.Location-org.bukkit.Sound-float-float-), you may wonder how to deal with the Enum (The Sound) parameters. Since version 1.3.2, you will be able to access those Enum values by just providing String that has exactly same name as the one in Enum class.

For playSound() for example, the [Sound Enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) has an enum value ENTITY_CREEPER_PRIMED, so if you were to play that sound for specified player, you can do that like this:

    player.playSound(someloc, "ENTITY_CREEPER_PRIMED", (1.0).floatValue(), (1.0).floatValue())

### What if there is a same method with String in the place of Enum parameter?

In this case, just like playSound(), TriggerReactor will first try to conver String into corresponding enum value, and if it fails, it will try the second method with String value itself instead of Enum. Of course, error will occur if there is no such method.