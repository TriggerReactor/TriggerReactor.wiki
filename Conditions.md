Conditions in Trigger Reactor are very powerful. You can compare any two values and run scripts based on whether or not a condition is met.

# Creating Conditions

## Boolean Expressions

A boolean expression is an expression that can be either **TRUE** or **FALSE**.  They compare two values with the use of boolean operators ==, !=, >, <, >=, and <=.

|Operator|Comparison|
|:------|:------|
|a == b|a equals b|
|a != b|a does not equal b|
|a > b|a is greater than b|
|a < b|a is less than b|
|a >= b|a is greater than or equal to b|
|a <= b|a is less than or equal to b|

**The result will always be a boolean value.** `1 == 1 will become true` `1 > 5 will become false`

Here are some examples of valid boolean expressions.

* `$isop` - This placeholder is **boolean** itself. You do not need any comparison.
    * `$isop` is identical to `$isop == true`
* `myLocalVariable != 10` - Checks if local variable does not equal 10.
* `{"myGlobalVariable"} >= 10` - Checks if global variable is greater or equal to 10.

## Logical Operators

There are times where you will need to check more than one expression at the same time. Instead of stacking IF ELSE statements, you can use these additional operators in your conditions.

**Logical Operators can be used with boolean values only!**

### &&(AND) Operator
In order for this condition to pass, both expressions must be true. If one or both of them are false, then the entire condition will fail.

* `1 == 1 && 2 == 2` - PASS    ---    `true && true`
* `1 == 2 && 2 == 2` - FAIL    ---    `false && true`
* `1 == 2 && 1 == 2` - FAIL    ---    `false && false`

### ||(OR) Operator
In order for this condition to pass, one or both of the expressions must be true. If both are false, then the condition will fail.

* `1 == 1 || 2 == 2` - PASS    ---    `true || true`
* `1 == 2 || 2 == 2` - PASS    ---    `false || true`
* `1 == 2 || 1 == 2` - FAIL    ---    `false || false`

### !(NOT) Operator
This operator will flip the condition. It the condition was original false, using the NOT operator will make it true.

* `!(1 == 1)` - FAIL    ---    `!(true)`
* `!(1 == 2 && 2 == 2)` - PASS    ---    `!(false && true)`
* `!(1 == 2 || 1 == 2)` - PASS    ---    `!(false || false)`

# IF statement
Here comes the IF statement! This is where things gets really fun. Now you are fully armed with variables and specially, Boolean operations, you are now capable of controlling the flow of the code using the IF statement.

## Basic structure

    IF <boolean>
        <codes to run if the provided boolean is true>
    ELSEIF <boolean>
        <codes to run if IF statement above failed but this boolean is true>
    ELSEIF <boolean>
        <codes to run if ELSEIF statement above failed but this boolean is true>
    ...

    ELSE
        <codes to run if none of the booleans in above are true.>
    ENDIF

* If you started your IF statement, you need to specify ENDIF to denote where the end of the IF statement is.
* ELSEIF and ELSE statement can be omitted if you do not want them.

## Example

Let’s take a look at the example!

    IF takeItem(player, "DIAMOND", 1) // 1
        #SOUND player.getLocation(), "ENTITY_PLAYER_LEVELUP", 1.0, 1.0 // 2
        #CMDCON "econ add "+player.getName()+" 10" // 3
        #MESSAGE "&aSold!" // 4
    ELSE // 5
        #MESSAGE "&cYou do not have an iron ingot." // 6
    ENDIF // 7

1. `IF takeItem(player, "DIAMOND", 1)`

First, takeItem() is one of the functions you can find in [CommonFunctions](https://TriggerReactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html).

In CommonFunctions, you might wonder "what the heck are these?" But don't worry! **you don't have to know every single part of them**. All you need to look at is the **Method Summary**.

Under **Method Summary**, you will be able to find _takeItem(Player player, String id, int amount)_ somewhere towards the bottom of the list. You still do not have to worry about all of the components. All you need to understand is that **its type is boolean**, which is we've been talking about! Just looking at the function we want in the CommonFunctions page, you can know what type it has. And because takeItem()'s type is **boolean**, **you can use it in an IF statement**.

You already know that **boolean** is just the value **true** or **false**, but what true or false will mean for the takeItem() function? **It will be true if it successfully takes the item from the player, but if it fails, it will be false instead.**

2. `IF takeItem() was true`

You get the idea: IF takeItem() is true, we can assume that takeItem() took Diamond and amount 1 from the player. Then, the code 2, 3, and 4 will be executed as they are in the IF statement.

3. `IF takeItem() was false`

IF takeItem() was false, we can make only one conclusion: The player doesn't have enough of the item. In this case, the player doesn't have Diamond at all. Therefore, line 6 will run because **the ELSE statement will run if any of the IF or ELSEIF statements don’t evaluate to true**

4. `ENDIF`

Marks the end of the IF statement at line 1.

### Boolean Placeholders
Do you remember the Boolean type Placeholders (like $isop)? You can plug anything in the place of \<boolean> if the type of it is **boolean**. 

    IF $isop
        #MESSAGE "Hey, you are op!"
    ELSEIF $haspermission:"some.permission"
        #MESSAGE "Hey, you are not op but you have 'some.permission'!"
    ELSE
        #MESSAGE "dang, you have nothing. Sorry!"
    ENDIF

You can also use non-Boolean placeholders combined with a Boolean operator to create a Boolean value yourself!

    IF $playername == "wysohn"
        #MESSAGE "your name is wysohn"
    ELSE
        #MESSAGE "your name is not wysohn"
    ENDIF



    IF $health != $maxhealth
        #MODIFYPLAYER "HEALTH" $maxhealth
        #MESSAGE "You are healed!"
        #MONEY -100
    ELSE
        #MESSAGE "you have full health!"
    ENDIF



    IF $y >= 128 && $worldname == "world_nether"
        #MESSAGE "&aI am on top of the nether!!"
    ENDIF

## Can an IF statement be inside another IF statement?

Of course. Any kind of statement (like loops you will learn in later chapter) can be inside of another statement.

    IF x < 10
        IF x < 6
            #MESSAGE "x is smaller than 6"
        ENDIF 

        #MESSAGE "x is smaller than 10"
    ENDIF
    #MESSAGE "code finished"

For the above code, what can you expect?

If any x value is less than 10, it will pass the `IF x < 10`, but it might not pass inner IF `IF x < 6`. Confusing? Lets put a some different values into x to see what happens:

* Case 1) `x = 11`
In this case, x < 10 will become false as 11 is bigger than 10. Therefore, the code inside it will never run, and the `IF x < 6` will have no chance to be executed at all.

Result:

    code finished
    

* Case 2) `x = 8`
Now in this case, x < 10 will become true; therefore, codes in it will be executed. But how about the inner IF statement? we still have 8 in x, so if we compare x < 6, it will become false as 8 is bigger than 6. Therefore codes in the inner IF statement will be ignored.

However, since `#MESSAGE "x is smaller than 10"` doesn't belong to the inner IF statement, (it’s outside of the ENDIF that matches the inner IF statement) it will be still executed. Therefore, the player will see the message `x is smaller than 10`.

Result:

    x is smaller than 10
    code finished

* Case 3) `x = 2`
In this case, x < 10 will be true, so the codes in it will be executed until it meets the ENDIF.

In outer statement, we once again find an inner IF statement, but this time, x < 6 will become true as 2 is smaller than 6. Now the codes in it will be executed and will show message `x is smaller than 6`.

After the Inner IF statement ends, the outer IF statement still continues as it didn't reach the its own ENDIF yet. (The previous ENDIF was for the inner IF statement) Before reaching the ENDIF, there is the command: `#MESSAGE "x is smaller than 10"`, so the player will also see the message `x is smaller than 10`.

Result:

    x is smaller than 6
    x is smaller than 10
    code finished

# Null Checking
Null basically means "does not exist". For example, if you trying to compare a value to a undefined variable, it will return as "Null". Here is an example of null checking:

    IF {"points"} == null
        {"points"} = 10
    ELSE
        {"points"} = {"points"} + 1
    ENDIF

In this example, the first time you run the trigger, it will create the variable and give it a value of 10. The next time your run the trigger, it will add 1 to your existing variable.

### Direct Comparison

You can also omit the part of the expression if you like. These two examples will both work the same:

    IF value != null

is identical to

    IF value   

### Rules

If you are using the IF statement like below:

    IF value
        ...
    ENDIF

There are some rules about how non-Booleans are handled in that case:

_**1) IF value is boolean**_

In this case, the value can be either true, false, or null. By using the above statement, **IF statement will treat the value as true if and only if the value is actual boolean value true**. if it's **null or false, it will be treated as false.**

_**2) IF value is number**_

In this case, the **value will be false if and only if 0**(or 0.0 if decimal). All **other values will be treated as true.** If you are familiar with the C programming language, it's the same concept.

_**3) IF value is other than null**_

If none of the other rules above apply to the value, **if the value is not null, it's always true. **

# Examples

Here are a few examples to help you understand this concept.

    IF $gamemode == "SURVIVAL"
        IF $money >= 1000
            #GIVE item(276 1)
            #MONEY -1000
            #MESSAGE "&a$1000 has been deducted from your account!"
        ELSE
            #MESSAGE "&cYou do not have sufficient funds!"
        ENDIF
    ELSE
        #MESSAGE "&cYou must be in survival mode!"
    ENDIF

# SWITCH CASE
More detailed: https://github.com/TriggerReactor/TriggerReactor/pull/567
You can use switch statement in TriggerReactor like the following codes:
```java
IMPORT org.bukkit.GameMode

SWITCH player.getGameMode()
  CASE GameMode.SURVIVAL => #MESSAGE "You are in survival!"
  CASE "CREATIVE" =>
    #MESSAGE "You are in creative mode! Get some diamonds!"
    #GIVE "DIAMOND", random(20, 33)
  ENDCASE
  CASE ADVENTURE => #MESSAGE "You are an adventure! Good luck."
  DEFAULT => #MESSAGE "I guess you are a spectator... Maybe"
ENDSWITCH
```
```java
SWITCH random(0, 21)
  CASE 0..10 => #MESSAGE "Hello, you are between 0 and 9!"
  CASE 10..=17 =>
    #MESSAGE "Lucky guy! Get some diamonds!"
    #GIVE "DIAMOND", 8
  ENDCASE
  CASE 18, 19 => #MESSAGE "Hi, you chose 18 or 19."
  _ => #MESSAGE "Assume you chose 20. Probably..."
ENDSWITCH
dice = random(1, 7)
```
```java
SWITCH dice
  CASE 1, 2, 3 =>
    #MESSAGE "꽝! 다음 기회에..."
    #STOP
  CASE 4, 5 =>
    amount = random(16, 33)
    #MESSAGE "당첨! " + amount + "개의 다이아몬드를 얻었어요."
    #GIVE "DIAMOND", amount
ENDSWITCH
```