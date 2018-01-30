# Boolean

The next topic will be about flow control and loop, but in order to understand them, you need to know how logic work. What logic is that, to simply put, some condition. For example, you can have such condition like 1 > 5. Is it a valid statement or invalid statement? Answer is invalid. Because 1 is definitely smaller than 5 right? This comparison will evaluate to **false**, and this kind of value is called **boolean**.

Boolean is special kind of data type, and it has only two values: **true** and **false**

### List of boolean operations

|comparison|boolean|
|:------|:------|
|num1 > num2|if num1 is bigger than num2, this is **true**, otherwise **false**|
|num1 < num2|if num1 is smaller than num2, this is **true**, otherwise **false**|
|num1 >= num2|if num1 is bigger or equal to num2, this is **true**, otherwise **false**|
|num1 >= num2|if num1 is smaller or equal to num2, this is **true**, otherwise **false**|
|num1 == num2|if num1 is same as num2, this is **true**, otherwise **false**|
|string1 == string2|if string1 is exact match of string2, this is **true**, otherwise **false**|
|num1 != num2|if num1 is not same num2, this is **true**, otherwise **false**|
|string1 != string2|if string1 is not exact match of string2, this is **true**, otherwise **false**|

# Logical Operators

Most of the time, you will need to check more than one logic at the same time. For example, you might want to check if player's X position is same as 5 and also Y position is same as 10. How to do that? Use logical operators. You have only two options: &&(AND) and ||(OR).

### &&(AND) operator

AND operator checks the condition on its left and right, and will check if both left and right condition is valid. For example, X == 5 && Y == 10 will first check if X == 5 is valid, Y == 10 is valid, and check if both conditions are valid as well. The result is condition; Which means you can add up as much as possible AND operators. X == 5 && y == 10 && z == 20 && player.isSprining() ...

|&&(AND)|True|False|
|:----:|:----:|:----:|
|**True**|True|False|
|**False**|False|False|

### ||(OR) operator

Unlike AND, OR can be useful if you want to see if at least one condition is valid. For example, X == 5 || y == 10 || z == 20 will be valid if at least one of the three conditions is valid. So if X == 5 is invalid, y == 10 is invalid, and z == 20 is valid, then it's still valid.

|\|\|(OR)|True|False|
|:----:|:----:|:----:|
|**True**|True|True|
|**False**|True|False|


### !(NOT) operator (Added since 1.0.1)

NOT operator simply flip the condition. For example, if it was valid condition and you NOT it, then it becomes invalid. Same thing happens for other way around. if it was invalid and you NOT it, it becomes valid.

    !false is same as true, and !true is same as false

|!(NOT)||
|:----:|:----:|
|**True**|False|
|**False**|True|

## Short Circuit

Since TR 1.4.1, a new concept called 'short circuit' was added. To simply explain it, lets look at the example:

    IF player != null && player.getName() == "wysohn"
    ENDIF

before TR 1.4.1, this logic failed because TR always evaluate both left and right operand to work on the Logical Operators. But because Short Circuit feature is added, above statement can work.

Lets think about the case where player was null. The left comparison `player != null` is return false because the variable player is now **null**, and `!=` operator becomes **true** only when left operand and right operand are not the same. At this time, it's not the case as left is **null** and right operand is also a **null**; therefore, it becomes **false**.

The thing is that, even before `&&` operator will work on `player.getName() == "wysohn"`, you already know that the result will be **false** regardless of the result of `player.getName() == "wysohn"`. In order for `&&` to evaluate into **true**, both operand must be **true**, but we already know the left operand is **false**. This is where the Short Circuit kicks in. Short Circuit checks to see if Logical Operation should be continued depends on the left operand. In our example, the left operand `player != null` became **false**, so TR will just evaluate the whole Logical Operation as **false**.