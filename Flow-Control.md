## IF ELSE statement

To make the trigger more controllable, it's fundamental to understand how flow control works. Simply put, using IF ELSE statement is all about it.

Basic structure should look like this:

    IF <some condition here>
        <your codes when the condition is valid>
    ELSE
        <your codes when the condition is not valid>
    ENDIF

First of all, When you use IF ELSE statement, it should always end with ENDIF. ELSE statement can be omitted, though.

Now lets learn from example:

    IF common.takeItem(player, 265, 1)
        #SOUND player.getLocation() LEVEL_UP 1.0 1.0
        #CMDCON "econ add " player.getName() " 10"
        #MESSAGE "&a판매 성공!"
    ELSE
        #MESSAGE "&c철괴가 부족합니다."
    ENDIF

there are some Korean languages, but you can ignore it.

One thing to notice is that each statement ends with 'enter'. IF common.takeItem(player,265,1) is one statement, and #SOUND player.getLocation LEVEL_UP 1.0 1.0 is another statement as well. Which means, in order to separate each statement to each statement, you need to enter every time.

statement like 

    IF common.takeItem(player, 265, 1) IF true

is not valid because TriggerReactor will think that you have three arguments common.takeItem(player,265,1), IF, and true. To correct it, put nested IF to the next line

    IF common.takeItem(player,256,1)
        IF true
            and so on...

I'm keep inserting tab to organize the code, but it works without a problem regardless of the tab. That's why it's so important to state where is the end of IF statement with ENDIF.

    IF common.takeItem(player,256,1)
        <outer if code>
        IF true
            <inner if code>
        ENDIF
        <outer if code>
    ENDIF

### Null checking (Since 1.0.3)

Sometimes, the variable you want to use can be 'null.' Simply saying, some variable is null means it doesn't exist at all. Obviously, if you try to access the value, functions, or even operations like +, -, *, /, etc. they will all fail. So how would you prevent console from spamming Null Accessing not allowed?

    IF vault
        vault.give(player, 10.0)
    ENDIF

it might seems weird as in Logic chapter, we've learn that only condition(true/false) can be used. So what is this? When IF statement look at the variable, it first checks if the variable actually exists. Then, if the variable doesn't exist, it will treat it as false. In the above example, it is quite useful as not all the API supports are available; they are only available when the plugin that API is supporting exists.

So it's a good practice to use IF statement to see if the variable exists.

When variable exists, TriggerReactor will check if the variable is boolean(true/false) first. If it is, it's same as we've learnt in Logic section. But if it's Object(something like Player, Location, etc. that are not boolean or number), it will be treated as true. Because the vault there is Object when it is available, we can safely assume that 'vault' is okay to use.

## Direct comparison

Since TR 1.4.1, you can directly compare null value if you want to

    IF value != null

or

    IF value

will act as the same