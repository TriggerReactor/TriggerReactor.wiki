# Local Variables

Variables are Simple storage where **data** can be stored. **data** is any kind of information. There are three types of variables in TriggerReactor: **local variables**, **global variables**, and **internal variables**.

## Local Variable

When you think about **local variable**, you can imagine that **a small storage** that is placed **inside a box**. That means, you can access to this storage while you are in this box. The box here is the Trigger we make, and **any local variables in this trigger can be only used by this trigger**. Local variables **will be lost when the trigger execution ends** (This doesn't mean that the changes you made on the variables like 'player' will be gone! Just anything in this box called trigger will disappear).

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

Variable can also hold other data types, such as strings. Strings are just a fancy term for **text**.

    temp3 = "text"
    #MESSAGE temp3

This would output "text".

-----------------------

Note that these kind of variables are temporary. When your script is complete, they will be deleted.

### WARNING!


Some variables are used by bukkit. These are called internal variables. If we try to change the following:

    player = 5.0

You are going to lose access to all the player information. So be careful not use any internal variables when creating local variables.

### Using Local Variable.

When trigger first run, it will be initialized with some of the preprocessed data, and you can use them in your trigger. For example, most of the triggers have 'player' variable; this variable contains several information about the player who activated our trigger.

For example, if you want to message how much health the user has:

    #MESSAGE "Your health is " + player.getHealth();

Notice that, "Your health is", is surrounded by **double quote**, and player.getHealth() is not. Why is this? Consider the following below:

    #MESSAGE Your health is + player.getHealth();

In this example, TriggerReactor will think that you are passing four variables: Your, health, is, and +player.getHealth(). Since none of these variables are defined it will start throwing errors. But if we quoted it correctly, it will first access the player variables, getHealth() function, and it will append the health of player next to "Your health is " string.

If it was a Click Trigger, it will show _Your health is 20.0_ to the player who clicked the trigger. It's 20.0 because that's the health when a player has full health, but it can be different depends on how much health the player has.