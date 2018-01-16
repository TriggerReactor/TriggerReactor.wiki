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

You are going to lose access to all the player information. So be careful not use any internal variables when creating local variables.

### Working with Variables

You will come across cases where simply putting in a single variable will not be enough. You may need to work with multiple variables and data types in a single executor.

    age = 16
    #MESSAGE "My age is " + age + "."

This would output "My age is 16." The double quotes tell TR that it is a string and to output the text as is. If there are no double quotes, TR will know that it is a variable. The plus sign is the **concatenation operator**. This adds the strings and variables together so it will output the full sentence.

    age = 16
    year = 2018
    #MESSAGE "My birthday was in the year of " + (year - age) + "."

This would output "My birthday was in the year of 2002." If you are familiar with the order of operations, you should know that the subtraction within the brackets will be done first. After that, TR will parse the variables, then it will add the strings together.

This is just the basics of variables. It is highly recommended you experiment and try out new things. Good luck!

![Hopefully this image helps a little](https://wysohn.github.io/images/11221122.jpg)