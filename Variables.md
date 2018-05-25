# Types of variables

All variables(internal, local, global) can have different type, and you have to be aware the types. For basic, you only have to know about these three variables: **Number, String,** and **Boolean**. 

- String
    - String is some special datatype which represents collection of characters. Most importantly, String are wrapped with the double quotes. `"HI"`
    - For example, we might can have a Number 111 and a String "111". What are their difference? It becomes very obvious just looking at the example

Example Code:

    #MESSAGE "111" + 1 // 1111
    #MESSAGE 111 + 1 // 112

Do you see the difference? For the String, the + sign appended the 1 to the end of it, but For Number, the + sign did arithmetic operation, so the result is 112. For String, + is not addition but **String Concatenation**, which will append whatever value next to + sign to the left String operand.

- Number
    - Pretty much self explanatory. This type regard any number, and because Number type is number just like its name, you can do arithmetic operations on it.
    
Example Code

    //Notice the bracket is used to do arithmetic operation first instead of 
    //  String concatenation.
    //If you remember the first chapter, codes read from left to right,
    //  hence, without the bracket,
    //  the result will be 'sum is 1020' instead of 'sum is 30'
    #MESSAGE "sum is "+(10+20) //sum is 30
    #MESSAGE "sub is "+(10-20) //sub is -10
    #MESSAGE "product is "+(10*20) //product is 200
    #MESSAGE "div is" + (10/20) //div is 0 *Strange huh
    //Remark: For integer by integer division, decimal points will be dropped.
    //For example, 2/5 will be 0 instead of 0.4
    //If you specifically want it to be decimal, one of left operand or right operand
    //    must be decimal.
    //For example, 2.0/5 or 2/5.0 will be 0.4

- Boolean
    - Boolean is a special kind of type that has only two values: **true** and **false**. You will learn more about this in next chapter, [Conditions](https://github.com/wysohn/TriggerReactor/wiki/Conditions).

# Local Variables

When you think about a **local variable**, you can imagine that **a small storage** that is placed **inside a box**. That means, you can access to this storage while you are in this box. The box here is the Trigger we make, and **any local variables in this trigger can be only used by this trigger**. Local variables **will be lost when the trigger execution ends** (This doesn't mean that the changes you made on the variables like 'player' will be gone! Just anything in this box called trigger will disappear).

### Creating local variable

To make a variable, Use **assignment operator '='**. Anything on the right side of '=' will be assigned into left side variable.

    temp = 5
    #MESSAGE temp

Here we are creating a new local variable, and are assigning the value of 5 to it. If we ran the following script, it would output **5**. Notice that there is no quotation marks around **temp**. More on that later.

-----------------

We don't have to assign number, we can also assign other variables. We can also parse math expressions.

    temp2 = temp - 3
    #MESSAGE temp2

This would output **2**, because 5 - 3 equals 2.

----------------

Variables can also hold other data types, such as strings. Strings are just a fancy term for **text**.

    temp3 = "text"
    #MESSAGE temp3

This would output "text".

-----------------------

Note that these kind of variables are temporary. When your script is complete, they will be deleted.

### WARNING!


Some variables are used by bukkit. These are called internal variables. If we try to change the following:

    player = 5.0

You are going to lose access to all the player information within the trigger. So be careful not use any internal variables when creating local variables.

To find out what variable names are currently used by TR, check out [Accessing Methods](https://github.com/wysohn/TriggerReactor/wiki/Accessing-Methods).

### Working with Variables

You will come across cases where simply putting in a single variable will not be enough. You may need to work with multiple variables and data types in a single executor.

    age = 16
    #MESSAGE "My age is " + age + "."

This would output "My age is 16." The double quotes tell TR that it is a string and to output the text as is. If there are no double quotes, TR will know that it is a variable. The plus sign is the **concatenation operator**. This adds the strings and variables together so it will output the full sentence.

    age = 16
    year = 2018
    #MESSAGE "My birthday was in the year of " + (year - age) + "."

This would output "My birthday was in the year of 2002." If you are familiar with the order of operations, you should know that the subtraction within the brackets will be done first. After that, TR will parse the variables, then it will add the strings together.

However, if you are not familiar with the order of operations, the **order is just same as the normal mathematics order**. **Multiplication or Division will be calculated first, and then the Addition(concatenation) and Subtraction.** For the **same orders, operation will go from left to right**. To manually change the order, use the bracket like the above.

![Hopefully this image helps a little](https://wysohn.github.io/images/11221122.jpg)

# Global Variables

Global variables are very similar to local variables. The main differences is you can use them from anywhere in TR, and they will not disappear when your script is complete.

## Creating Global Variables

### Global Variables Using Triggers

The main way of creating global variables in by putting them inside your triggers. They are surrounded by curly brackets and are assigned the same as if it was a local variable.

    {“Plugin.Enabled”} = true
    #MESSAGE {"Plugin.Enabled"}

This would output "true". Notice that we use double quotes inside the curly brackets. This is because global variables are **strings**.

After running the script above, if you open up **var.yml** you will find the following:

    Plugin:
        Enabled: true

This is how TR stores your global variables. It can be accessed from anywhere in TR. Notice how "Enabled" is a child node of "Parent". We use the "." operator to organize global variables in a yaml structure.

### Global Variables Using Commands

You can also create variable in game by using **/trg variables {name} {value}**. If you omit **{value}**, and just do **/trg variables {name}**, it will return the current value of the variable.

* **/trg variables Plugin.Enabled true** - This will create the same variable as above.
* **/trg variables Plugin.Enabled** - This will return "true".

### Location and Item Variables

You can save item and location data into a variable by using the **/trg variables** command.

* **/trg vars Location locations.test** - This will save your current location into global variable locations.test
* **/trg vars Item items.test** - This will save the item you are holding into global variable items.test

Note that when setting Location and Item data, the syntax is actually in reverse! "Location" and "Item" come before the variable name. This is intentional.

## Concatenation within Variables

This is where things get a bit complex, but it is also where global variables really shine.

    playeruuid = player.getUniqueID()
    {playeruuid + ".isActive"} = true

Notice how we use the concatenation operator "+" to add variables and strings together within the global variable. If we opened **var.yml**:

    85532811-ddf2-44b4-83d0-e8b5f2e2ac48:
      isActive: true

Using this method, we can give each user their own variable based on their uuid.

# NULL

**null** is special kind of value that indicates `not exists`. If the specified variable does not exist, it becomes **null**

# Internal Variables

Internal Variables are variables and methods that are built into TR. Some of these variables use basic string, or number data types. Some of these variable use special data types. 

For example, the click trigger internal variable **item** uses the **ItemStack** data type. This data type includes everything having to do with a stack of items.

It includes:
* Enchantments
* Amount of items in stack
* Durability
* Item Meta
    * Display Name
    * Lore
* Type

In order to fully grasp internal variables, you will need to understand a few fundamental java concepts.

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

   