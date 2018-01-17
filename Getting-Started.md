For those of you who used Variable Triggers before, you might want to jump right into the main point, but I would like to explain it from the very basic stuff.

# Understanding how things really work

## Triggers and Executors

First of all, there are big two parts in this plugin: triggers and executors.

Just like the name itself suggest, **triggers** are the medium that will run the **exectors**, and **executors** are the medium that will actually work on the Bukkit world. Does it make sense?

For example, if a player enter /test command, the server will receive it and will create an event. What is an event? just think it as it is. When something happens in Bukkit world, we call them all event. In our example, the event will be 'Player typed a command' event. There is a specific name for this kind of events, but it's not necessary if you are not into plugin development.

### Trigger

Anyway, if an 'event' happens, TriggerReactor will look for an appropriate Trigger. If you have followed and have succeeded on the 'Create a command trigger' part, by now you will have a **Command _Trigger_** named '**test**'. And obviously, if an user type **/test** command, your **Command Trigger, 'test', will react to the event**. And trigger will execute codes including zero or more Executors.

### Executor

And if you remember, we have entered something like #MESSAGE "blahblah" at the end of the command. What is it? #<executor name> is the actual executor. When you call an executor, you can pass as much as parameters depends on the executor you are calling. For example, let's say we have one line of Trigger code like #MESSAGE "1" 2 "34", it will show 1234 to the user who entered /test command. MESSAGE executor can accept almost infinite number of arguments, and what it does is simply combine those arguments into one string and print it to the user who has triggered the Trigger. If you are familiar with both Bukkit API and javascript, you can take a look inside the Executor folder. If you are not, then you will have to depend on the documentation of each Executors.

# Create a command trigger

to create a command trigger, use the following command:

    /trg cmd test #MESSAGE "Hey, you entered 'test' command!"

Then, try if /test command works!

if it shows the message, Hey, you entered 'test' command!, then you are all good.


Simple enough? Take some time to dig around.

## Left to Right and Top to Bottom

In TriggerReactor, the codes are **read from left to right, and then top to bottom**.

    #MESSAGE "hi"; #MESSAGE "hi2"
    #MESSAGE "hi3"

How is this code going to be interpreted by TriggerReactor? Just like I said, it reads from left to right, and then top to buttom.

**In the code above, we have two lines of code; the first line has two #MESSAGE executors, separated by semicolon. We call these kind of language 'a statement.' A statement is just a code that contains one task at a time to be executed.**

### Separating Statement

**So how TriggerReactor knows which statement is separate from which statement? To notify that, you have to use either 'enter' or ';(semicolon)' at the end of your statement.**

In the above code example, the first line terminate one statement with semicolon; therefore, TriggerReactor can cut ont statement, #MESSAGE "hi", so that the following code, #MESSAGE "hi2", can be separated by the prior statement. If you were missing the semicolon

    #MESSAGE "hi" #MESSAGE "hi2"

Trigger reactor will process them as one statement, and it will cause error. Unlike we can simply distinguishing those two statements, TriggerReactor will simply process that the statement as whole, and as a result, instead of two separated statements, it becomes one #MESSAGE executor with three arguments passed. 

    //executor arg1 executor arg1 -- This is when semicolon or enter is used correctly
    #MESSAGE "hi"; #MESSAGE "hi2"
    
    //executor arg1 arg2 arg3 -- Notice that missing semicolon caused TriggerReactor to process executor as an argument.
    #MESSAGE "hi" #MESSAGE "hi2"


## Comments

Even though I already used them in example, the comments are useful tool when you want to document your code.

    //#MESSAGE "this is a commnet"
    #MESSAGE "this is not a comment"
    /*#MESSAGE "this is also"
      #MESSAGE "a comment"*/

The first comment is the **'double slash' comment**. The double slash comment can be used when you want TriggerReactor to ignore the entire line next to it before the next line. In example, the first code will be ignore as the double slash is commenting the code next to it. Next line will be not affected.

Another comment is **using '/\* \*/'.** Unline the double slash comment, this comment can be used when you want to specify the region of codes you want to ignore. In the example, the third line starts with /\* comment, and at the forth line, \*/ is closing the comment section. Therefore, the code between /\* and \*/ will be all treated as comment, and it will be ignored by interpreter.