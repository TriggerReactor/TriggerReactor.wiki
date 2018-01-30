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