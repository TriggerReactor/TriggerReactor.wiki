# Local Variables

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