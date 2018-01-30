# Boolean

The next topic will be about flow control and loop, but in order to understand them, you need to know how logic work. What logic is that, to simply put, some condition. For example, you can have such condition like 1 > 5. Is it a valid statement or invalid statement? Answer is invalid. Because 1 is definitely smaller than 5 right? This comparison will evaluate to **false**, and this kind of value is called **boolean**.

Boolean is special kind of data type, and it has only two values: **true** and **false**

### List of boolean operations

|comparison|boolean|
|:------|:------|
|Number1 > Number2|if Number1 is bigger than Number2, this is **true**, otherwise **false**|
|Number1 < Number2|if Number1 is smaller than Number2, this is **true**, otherwise **false**|
|Number1 >= Number2|if Number1 is bigger or equal to Number2, this is **true**, otherwise **false**|
|Number1 >= Number2|if Number1 is smaller or equal to Number2, this is **true**, otherwise **false**|
|Number1 == Number2|if Number1 is same as Number2, this is **true**, otherwise **false**|
|String1 == String2|if String1 is exact match of String2, this is **true**, otherwise **false**|
|Number1 != Number2|if Number1 is not same Number2, this is **true**, otherwise **false**|
|String1 != String2|if String1 is not exact match of String2, this is **true**, otherwise **false**|

# Logical Operators

Most of the time, you will need to check more than one condition at the same time. For example, you might want to check if player's X position is same as 5 and also Y position is same as 10. How to do that? Use logical operators. You have only two options: &&(AND) and ||(OR).

### &&(AND) operator

AND operator checks the condition on its left and right, and will check if both left and right condition is valid. For example, X == 5 && Y == 10 will first check if X == 5 is valid, Y == 10 is valid, and check if both conditions are valid as well. The result is condition; Which means you can add up as much as possible AND operators. X == 5 && y == 10 && z == 20 && player.isSprining() ...

|&&(AND)|Valid|Invalid|
|:----:|:----:|:----:|
|**Valid**|Valid|Invalid|
|**Invalid**|Invalid|Invalid|

### ||(OR) operator

Unlike AND, OR can be useful if you want to see if at least one condition is valid. For example, X == 5 || y == 10 || z == 20 will be valid if at least one of the three conditions is valid. So if X == 5 is invalid, y == 10 is invalid, and z == 20 is valid, then it's still valid.

|\|\|(OR)|Valid|Invalid|
|:----:|:----:|:----:|
|**Valid**|Valid|Valid|
|**Invalid**|Valid|Invalid|


### !(NOT) operator (Added since 1.0.1)

NOT operator simply flip the condition. For example, if it was valid condition and you NOT it, then it becomes invalid. Same thing happens for other way around. if it was invalid and you NOT it, it becomes valid.

    !false is same as true, and !true is same as false

|!(NOT)||
|:----:|:----:|
|**Valid**|Invalid|
|**Invalid**|Valid|

## And Finally

We have been using the term 'condition' here, but there is a formal name for them: **boolean**

Simply think boolean as a variable type which can hold only 'true' and 'false.' And 'true' is equivalent to 'valid,' and 'false' is equivalent to 'invalid.'