# Getting Started

## Overview

Trigger Reactor (TR) has two main components: **Triggers** and **Scripts**. 

### Triggers

Triggers are events that you want TR to react to so it can run your scripts. For example, if we
wanted TR to react to us walking over a set block we can create a walk trigger:

1. Do the command `/trg walk #MESSAGE "Hello!"`
2. Click on a block on the ground
3. Walk over it

If you did everything correctly, you should see `Hello!` show up in chat. 

_**Note:** You can delete this trigger by using the bone tool, or by deleting it in the WalkTrigger folder._

There are many triggers already built into TR, but if you need to, you can use any event. Even those from third party plugins!

Here is a full list of triggers currently available: [Triggers](https://github.com/wysohn/TriggerReactor/wiki/Triggers)

### Scripts

Scripts tell TR what you want it to do. In the above example, you are using the #MESSAGE executor. This tells TR that you want to send the player a message in chat.

Scripts can contain:
* Executors
* Placeholders
* Conditions
* Variables
* Methods
* Arrays
* Loops

#### Very Useful Tip:

You can run a script without a trigger by using the command `/trg run <script>`. This is useful for debugging purposing if you are experiencing errors, or if you want to see how certain variables/placeholders will be parsed.

For example:

`/trg run #MESSAGE "My name is" + $playername`

Run multiple scripts by using a semi-colon:

`/trg run #MESSAGE "Spawning a creeper."; #SPAWN "CREEPER"`

----------------------------------------
### Executors
Executors are what makes things actually happen. You can set the time of day, or teleport players to a different location for example.

* `#MESSAGE`
* `#SPAWN`

Here is a full list of executors currently available: [Executors](https://github.com/wysohn/TriggerReactor/wiki/Executors)

-----------------------------------------
### Placeholders
Placeholders are used to reference variables within your server. You can use them to get a players name for example.

* `$playername`

A full list of placeholders is available here: [Placeholders](https://github.com/wysohn/TriggerReactor/wiki/Placeholders)

----------------------------------------
### Conditions
Conditions allow you to trigger scripts only when certain criteria is met. For example, you can make it so a trigger can only happen during a specific time of day:

    IF $time == 18000
        #MESSAGE "It is midnight."
    ENDIF

For more information on conditions: [Conditions](https://github.com/wysohn/TriggerReactor/wiki/Conditions)

----------------------------------------
### Variables
Variables allow you to store data to be used in other triggers or scripts. For example, you can create a variable called `points` and use it in your scripts.

    points = 10
    #MESSAGE "I have " + points + " points."

This would output `I have 10 points.`

For more information on variables: [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables)

----------------------------------------
### Methods
You can directly access all methods on spigot. With methods, there is almost no limitation with what you can do in your scripts. If there is an executor or placeholder you want but isn't listed, you can usually use methods to do what you want.

For more information on methods: [Methods](https://github.com/wysohn/TriggerReactor/wiki/Methods)

----------------------------------------

## How TR Interprets your Scripts

### Script Syntax

Syntax is the language used by TR in order to run your scripts. If your syntax is incorrect, then you will get errors and your script will not work.

#### Read Order

Trigger Reactor will read your script from left to right, then top to bottom.

    #MESSAGE "First"; #MESSAGE "Second"
    #MESSAGE "Third"

#### Statement

We call a form of instruction **Statement**. For example, in the code above, `#MESSAGE "First"` is an instruction that will display First to the player when run. `#MESSAGE "Second"` is another statement as well. **Each statement will be executed in order**, but the order can altered by control statements like the IF/ELSE statement. Otherwise, **each statement run one by one, from left to right and top to bottom.**

**You can separate each statements by using a semi-colon, or by creating a new line**. The above example has three different
scripts that will run in the specified order. (First, Second, then Third)

### Data Types

There are three main data types in Trigger Reactor:
* Numbers
* Strings (Text)
* Boolean Values (True/False)

#### Numbers
You can do almost any mathematical operation on numbers, using order of operations.

|Operator|Usage|Example|Output|
|:------|:------|:------|:------|
|+|Addition|10 + 2|12|
|-|Subtraction|10 - 2|8|
|*|Multiplication|10 * 2|20|
|/|Division|10 / 2|5|
|%|Modulus|11 % 2|1|
|()|Brackets|10 * (3 - 2)|10|

#### Strings (Text)
Strings must **always** be surrounded by double quotes! If you do not put in double quotes, TR will treat as a [Local Variable](https://github.com/wysohn/TriggerReactor/wiki/Variables), or a number.

You can add strings and numbers together by using **concatenation**. Do this by using the + operator.

For example:
* `"My name is " + "Bob."` will output `My name is Bob.`
* `"I am " + 10 + " years old."` will output `I am 10 years old.`

#### Boolean Values (True/False)
Boolean is value either be **true** or **false**. They are most often used in
[Conditions](https://github.com/wysohn/TriggerReactor/wiki/Conditions).

### Comments
Comments are completely ignored by TR's compiler. So you can add notes to your scripts without throwing any errors. This
is also useful for disabling scripts without having to delete them.

There are two types of comments:

#### Single-Line Comments
You can comment out a single line by putting double slashes in front of it.

`//#MESSAGE "This is a comment and will not be run."`

#### Multi-Line Comments
You can comment multiple scripts by using `/*` and `*/`.

    /*#MESSAGE "This script will not be run"
    #MESSAGE "Nor will this one."*/
