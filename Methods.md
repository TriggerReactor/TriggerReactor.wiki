In Trigger Reactor, you can **directly** access the methods used by plugin developers. This means that there are virtually no limitations in what you can do with your scripts. 

Working with methods does require some knowledge of Java however. This article cover the basics that you will need to use them in your scripts.

## What are Methods?

What are the methods? A **method** is the term used by Java to describe a function. Basically, a method is a small bit of code that does some kind of operation.

There are three kinds of methods used in TR:
### Common Methods

These methods can be used in any trigger.
* A list of common methods can be found here: [Shared](https://TriggerReactor.github.io/io/github/wysohn/triggerreactor/core/manager/trigger/share/CommonFunctions.html) [Bukkit](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/AbstractCommonFunctions.html) [Sponge](https://TriggerReactor.github.io/io/github/wysohn/triggerreactor/sponge/manager/trigger/share/CommonFunctions.html)
* Notice that Bukkit or Sponge specific methods are almost the same.


### Internal Variable Methods

These methods are accessed by using a special kind of variable called **Internal Variables**. Many of these internal variables can only  be used on specific triggers. 
* A list of internal variables you can use can be found in the [Triggers](https://github.com/wysohn/TriggerReactor/wiki/Triggers) section of the wiki.

### Third Party Plugin Methods

These methods require a third party plugin to be installed. 
* A list of supported plugins can be found here: [Third Party Methods](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables)

## Using Methods in your Scripts
Methods can be placed in your scripts as is with no special characters. Simply use the syntax exactly as seen in the javadocs.

Lets say that we want to get a random number between 5 to 10. We can use the common method `random(int start, int end)` and put it in our script like so:

    #MESSAGE "Random value is " + random(5, 10)

Or if you were to use local variable's method, it seems like this:

    #MESSAGE "Your name is " + player.getName()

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

In order to use methods to their full potential, you need to understand how to read a javadoc. If you open the java doc for the ItemStack datatype [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html) it will list all the available methods you can use in the **Method Summary**.

In the method summary there are two main things you will want to look at:
1. Method (Input)
2. Modifier and Type (Output)

### Method (Input)

The **Method** is what you will need to put into your script.

For example we can use the method `item.getAmount()` to get the amount of items in the ItemStack.

The brackets are the required *input* arguments that you must provide for the method to function. If the brackets are empty then you do not need to provide an input. So `item.getAmount()` will work as is.

For some methods, the brackets are not empty. For example `vault.give(Player player, double amount)`. For each argument it show the required data type, followed by a brief description of what needs to go there.

So, if we put `vault.give(player, 200)`. 

* **player** is an internal variable for whoever triggered the event, and it has a data type of `Player`. 
* **200** is an integer or `int`. Integers are a positive or negative whole number; decimals will cause an error.

This method would give the player who triggered the event 200 in-game currency.

### Modifier and Type (Output)

The **Modifer and Type** is the return data type. This is what what the method will output.

* Int, short, long, and double are all child classes of Number. You can do any mathematical operations on them, like a number, but keep in mind that you cannot input a double when the method is asking for an int because doubles can be a decimal number while ints cannot.

* Void means that the method does not return a value. These methods are usually for doing an actual function (eg. giving money to a player) rather than that getting data to work with (eg. getting a players balance).

### Dot Operators

Dots are used to access and invoke a classes methods. For `item.getAmount()`, **item** would be class you are referencing, and **getAmount()** is the method you are invoking.

You can invoke multiple methods in a single line by putting in additional dot operators. To get the display name of item, you would do `item.getMeta().getDisplayName()`. In this case, TR would invoke the `getMeta()` method first, which will return a type of ItemMeta. If you look inside the ItemMeta java doc, you will see the method `getDisplayName()`. TR will invoke this method second and return a String to you.

## Handling Enum

Sometimes a data type will be an enumeration or **enum**. An enum is a pre-defined list of values that a method will allow as an input.

For example:
* The [Statistic](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Statistic.html) enum is a list of available stats. 
* The [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) enum is a list of available materials.

To put them in a method, simply put in as a string.

    player.getStatistic("CRAFT_ITEM", "DIAMOND_SWORD")

### Using enum in conditions

Sometimes a method will return an enum and you want to test for it in a condition. The easiest way to do this is to turn the enum into a string. You can do this by using the `name()` method found in [Enum](https://docs.oracle.com/javase/8/docs/api/java/lang/Enum.html).

    IF item.getType().name() == "DIAMOND_SWORD"
        #MESSAGE "This item is a diamond sword."
    ENDIF