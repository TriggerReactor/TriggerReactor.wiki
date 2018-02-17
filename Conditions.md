Conditions in Trigger Reactor are very powerful. You can compare any two values together and run scripts based on whether it passes or not.

## Creating Conditions

Conditions are created by using IF ELSE statements. This is the basic structure:

    IF <Boolean Expression>
        <SCRIPT to run if condition passes>
    ELSE
        <SCRIPT to run if condition fails>
    ENDIF

### Boolean Expressions

A boolean expression is an expression that can be either **TRUE** or **FALSE** which are called **boolean**s. They evaluate two values with the use of boolean operators ==, !=, >, <, >=, and <=.

|Operator|Comparison|
|:------|:------|
|a == b|a equals b|
|a != b|a does not equal b|
|a > b|a is greater than b|
|a < b|a is less than b|
|a >= b|a is greater than or equal to b|
|a <= b|a is less than or equal to b|

Here are some examples of valid boolean expressions.

* `$isop` - This placeholder is **boolean** itself. You do not need any comparison in fact
    * `IF $isop` is identical to `IF $isop == true`
* `myLocalVariable != 10` - Checks if local variable does not equal 10.
* `{"myGlobalVariable"} >= 10` - Checks if global variable is greater or equal to 10.

## Logical Operators

There are times where you will need to check more than one expression at the same time. Instead of stacking IF ELSE statements, you can use these additional operators in your conditions.

### &&(AND) Operator
In order for this condition to pass, both expressions must be true. If one or both of them are false, then the entire condition will fail.

* `1 == 1 && 2 == 2` - PASS
* `1 == 2 && 2 == 2` - FAIL
* `1 == 2 && 1 == 2` - FAIL

### ||(OR) Operator
In order for this condition to pass, one or both of the expressions must be true. If both are false however, then the condition will fail.

* `1 == 1 || 2 == 2` - PASS
* `1 == 2 || 2 == 2` - PASS
* `1 == 2 || 1 == 2` - FAIL

### !(NOT) Operator
This operator will flip the condition. It the condition was original false, using the NOT operator will make it true.

* `!(1 == 1)` - FAIL
* `!(1 == 2 && 2 == 2)` - PASS
* `!(1 == 2 || 1 == 2)` - PASS

## Null Checking
Null basically means "does not exist". For example, if you trying to compare a value to a undefined variable, it will return as "Null". Here is an example of null checking:

    IF {"points"} == null
        {"points"} == 10
    ELSE
        {"points"} == {"points"} + 1
    ENDIF

In this example, the first time you run the trigger, it will create the variable and give it a value of 10. The next time your run the trigger, it will add 1 to your existing variable.

### Direct Comparison

You can also omit the part of the expression if you like. These two examples will both work the same:

    IF value != null

is identical to

    IF value   

## Examples

Here are a few examples to help you understand this concept.

    IF $health == $maxhealth
        #MESSAGE "&cYou already have full health!"
    ELSE
        #MODIFYPLAYER "HEALTH" $maxhealth
        #MESSAGE "&6You have been healed!"
    ENDIF



    IF $y >= 128 && $worldname = "world_nether"
        #MESSAGE "&aI am on top of the nether!!"
    ENDIF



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