TR에서 제공하는 조건문은 매우 강력합니다. TR에서는 어떠한 값 두개를 마음대로 비교하는것이 가능합니다. 밑에서 배울 IF문에서 이 조건문을 사용하는데, 이 조건문의 결과값에 따라 코드에 흐름을 마음대로 바꿀 수 있습니다.

# 조건문을 만드는 법

## 비교 연산자

비교 연산자는 **true** 혹은 **false** 가 결과값인 연산자 입니다. 사칙연산에서 + 가 두 수를 더해서 결과값이 숫자가 나오는거라면 비교 연산자(==, !=, >, <, >=, <=)는 두 값을 비교해서 결과에 따라 **true** 혹은 **false** 의 결과값이 나오게 됩니다.

|연산자|비교|
|:------|:------|
|a == b|a 와 b 가 같은지 비교|
|a != b|a 와 b 가 다른지 비교|
|a > b|a 가 b 보다 큰지 비교|
|a < b|a 가 b 보다 작은지 비교|
|a >= b|a 가 b 보다 크거나 같은지 비교|
|a <= b|a 가 b 보다 작거나 같은지 비교|

**결과값은 항상 boolean값 으로 나오게 됩니다.** `1 == 1 의 경우 true` `1 > 5 의 경우 false`

밑의 예제는 몇가지 올바른 비교 연산자 사용 방법 입니다.

* `$isop` - 이 Placeholder 는 데이타 형식 자체가 **boolean** 입니다. 그렇기 때문에 궂이 불리언 연산자를 사용하지 않아도 됩니다
    * 예를들어 `$isop` 와 `$isop == true` 는 사실상 같은 말 입니다
* `myLocalVariable != 10` - 지역변수 myLocalVariable이 10이 아닌지 검사 합니다.
* `{"myGlobalVariable"} >= 10` - 광역변수 myGlobalVariable이 10보다 크거나 같은지 검사 합니다.

## 논리 연산자

다만 비교 연산을 하게 되는 경우 여러개의 비교를 동시에 해야 하는 경우가 있는데, 이런 경우 IF, ELSEIF 등을 겹쳐서 쓰기 보다는 논리 연산자를 이용해서 한번에 검사 할 수 있습니다.

**논리 연산자는 boolean 값에만 사용 할 수 있습니다!**

### &&(AND) 연산자
양 옆의 boolean 값이 true 인 경우 true가 됩니다. 하나라도 false라면 결과값 역시 false가 됩니다.

* `1 == 1 && 2 == 2` - 통과    ---    `true && true`
* `1 == 2 && 2 == 2` - 안됨    ---    `false && true`
* `1 == 2 && 1 == 2` - 안됨    ---    `false && false`

### ||(OR) 연산자
양 옆의 boolean 값 중 하나라도 true 인 경우 true 가 됩니다. 둘 다 false 라면 결과값도 false 가 됩니다.

* `1 == 1 || 2 == 2` - 통과    ---    `true || true`
* `1 == 2 || 2 == 2` - 통과    ---    `false || true`
* `1 == 2 || 1 == 2` - 안됨    ---    `false || false`

### !(NOT) 연산자
단순히 boolean 값을 반대로 바꿔줍니다. true 라면 false로 false라면 true로 바뀝니다.

* `!(1 == 1)` - 안됨    ---    `!(true)`
* `!(1 == 2 && 2 == 2)` - 통과    ---    `!(false && true)`
* `!(1 == 2 || 1 == 2)` - 통과    ---    `!(false || false)`

# IF 문
이제 TR에서 가장 재미있는 부분인 IF문 입니다! 이제 Placeholder나 위의 비교/논리 연산자도 알게 되었으니 이제 코드의 흐름을 바꿔 볼 시간입니다.

## 기본적인 구조

    IF <boolean>
        <위의 값이 true 인 경우 실행 될 코드들>
    ELSEIF <boolean>
        <처음의 IF 문이 false 였고 위의 값이 true 인 경우 실행 될 코드들>
    ELSEIF <boolean>
        <위의 IF와 ELSEIF가 둘다 false 고 위의 값이 true 인 경우 실행 될 코드들>
    ...

    ELSE
        <위의 모든 IF 와 ELSEIF가 false인 경우 실행 할 코드>
    ENDIF

* If you started your IF statement, you need to specify ENDIF to denote where is the end of the IF statement.
* ELSEIF and ELSE statement can be omitted if you do not want it

## Example

Well, lets take a look at the example!

    IF takeItem(player, 265, 1) -- 1
        #SOUND player.getLocation(), LEVEL_UP, 1.0, 1.0 -- 2
        #CMDCON "econ add "+player.getName()+" 10" -- 3
        #MESSAGE "&aSold!" -- 4
    ELSE -- 5
        #MESSAGE "&cYou do not have an iron." -- 6
    ENDIF -- 7

1. `IF takeItem(player, 265, 1)`

First, takeItem() is one of the function you can find in [CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html).

In CommonFunctions, you might wonder "what the heck are these?" But don't worry! **you don't have to know every single part of them**. All you need to look at is the **Method Summary**.

Under **Method Summary**, you will be able to find _takeItem(Player player, int id, int amount)_ somewhere bottom of the list. You still do not have to worry about all of the components. All you need to understand is that **its type is boolean**, which is we've been talking about! Just looking at the function we want in the CommonFunctions page, you can know what type it has. And because takeItem()'s type is **boolean**, **you can use it in IF statement**.

Now, just in your intuition, we know that **boolean** is just the value **true** or **false**; what true or false will mean for takeItem() function? Obviously, **it will be true if it successfully take item from the player, but if it fails, it will be false instead.**

2. `IF takeItem() was true`

I think you already got the idea. IF takeItem() is true, we can assume that takeItem() took item id with 265 and amount 1 from the player. Then, the code 2, 3, and 4 will be executed as they are in the IF statement.

3. `IF takeItem() was false`

IF takeItem() was false, we can make only one conclusion: The player doesn't have enough amount of item. In this case, player doesn't have item with id 265 at all. Therefore, code 6 will run as **ELSE statement will run if any of IF or ELSEIF statement doesn't have boolean value true**

4. `ENDIF`

Like I said, if you use IF statement, always close it with ENDIF

### Boolean Placeholders
Do you remember the Boolean type Placeholders (like $isop)? You can plug anything in the place of \<boolean> if the type of it is **boolean**. 

    IF $isop
        #MESSAGE "Hey, you are op!"
    ELSEIF $haspermission:"some.permission"
        #MESSAGE "Hey, you are not op but has 'some.permission'!"
    ELSE
        #MESSAGE "dang, you have nothing. Sorry!"
    ENDIF

And obviously, implement what you've learn from this chapter to create boolean value yourself!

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

## Can IF statement be inside the IF statement?

Of course. Any kind of statements (like loops you will learn in later chapter) can be inside of another statement.

    IF x < 10
        IF x < 6
            #MESSAGE "x is smaller than 6"
        ENDIF 

        #MESSAGE "x is smaller than 10"
    ENDIF
    #MESSAGE "code finished"

For the above code, what can you expect?

If any x value is less than 10, it will pass the `IF x < 10`, but it might not pass inner IF `IF x < 6`. Confusing? Lets put some number in the x.

* Case 1) `11 was in x`
In this case, x < 10 will become false as 11 is bigger than 10. Therefore, the code inside it will never run, and the `IF x < 6` will have no chance to be executed at all.

Result:

    code finished
    

* Case 2) `8 was in x`
Now in this case, x < 10 will become true; therefore, codes in it will be executed. But how about the inner IF statement? we still have 8 in x, so if we compare x < 6, it will become false as 8 is bigger than 6. Therefore codes in the inner IF statement will be ignored. Like I'm keep reminding you, I ended this IF statement with ENDIF already.

However, `#MESSAGE "x is smaller than 10"` doesn't belong to the inner statement (as we already used ENDIF to denote the end of inner IF statement), it will be still executed. Therefore, player will see the message `x is smaller than 10`

Result:

    x is smaller than 10
    code finished

* Case 3) `2 was in x`
In this case, x < 10 will be true obviously, so the codes in it will be executed until it meets the ENDIF.

In outer statement, we once again find inner IF statement, but for this time, x < 6 will become true as 2 is definitely smaller than 6. Now the codes in it will be executed and will show message `x is smaller than 6`

After the Inner IF statement ends, the outer IF statement still continues as it didn't reach the its own ENDIF yet. (The previous ENDIF was for the inner IF statement right?). And before reaching ENDIF, there is code `#MESSAGE "x is smaller than 10"`, so the player will also see the message `x is smaller than 10`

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

Assuming you are using the IF statement like below

    IF value
        ...
    ENDIF

There are some rules apply for this case.

_**1) IF value is boolean**_

In this case, the value can be either true, false, or null. By using the above statement, **IF statement will treat the value as true if and only if the value is actual boolean value true**. if it's **null or false, it will be treated as false.**

_**2) IF value is number**_

In this case, the **value will be false if and only if 0**(or 0.0 if decimal). All **other values will be treated as true.** If you are familiar with C language, it's same concept.

_**3) IF value is other than null**_

For this last case, anything other than the special condition listed above, **if the value is not null, it's always true. **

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