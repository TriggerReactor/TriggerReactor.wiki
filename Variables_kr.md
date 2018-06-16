# 변수의 종류

모든 변수(internal, local, global) 에는 여러가지 종류가 있습니다. 변수를 사용 하실때는 꼭 변수 안에 들어있는 값의 종류도 생각 해야 합니다. 기본적으로 가장 많이 쓰이는 변수의 종류로: **숫자, 문자열,** 그리고 **불리언(boolean)** 이 있습니다. 

- 문자열
    - 문자열은 문자의 집합을 표현하기 위해 사용합니다. 간단하게 말하자면 메시지 등 여러개의 단어로써 이루어진 것을 말합니다. 문자열의 경우 꼭 쌍따옴표 사이에 써서 표현 해야합니다. `"HI"` 쌍따옴표가 없는경우 일반 변수로써 처리가 됩니다.
    - 예를들어 숫자 111 과 문자열 "111" 이 있을 수 있습니다. 차이점이 보이시나요? 예제를 봐봅시다

예제:

    #MESSAGE "111" + 1 // 1111
    #MESSAGE 111 + 1 // 112

보시다시피 출력값이 틀리게 나옵니다. 문자열의 경우 이미 아시다시피 + 는 더하라는 뜻이 아닌 왼쪽의 문자열에 오른쪽 값을 이어서 붙이라는 뜻이므로 "111" + 1 은 "111" 이란 문자열에 숫자 1을 연장 해서 넣게 됩니다. 결과적으로 문자열 "1111" 이 되고 #MESSAGE 를 하면 1111 이라는 문구를 볼 수 있습니다. 다만 숫자의 경우 보시다시피 쌍따옴표가 없습니다. 이런 경우 숫자로 인식되기 때문에 + 는 사칙 연산인 더하기를 뜻하게 되고 결과적으로 숫자 112 가 되게 됩니다. #MESSAGE 의 경우 아무 데이터값을 출력 할 수 있기때문에 "1111" 이던 112 이던 둘다 출력이 가능합니다.

- 숫자
    - 말 그대로 숫자 입니다. 그리고 숫자이기 때문에 사칙 연산이 가능합니다.
    
예제:

    //사칙 연산의 우선순위를 높히기 위해 괄호가 사용되었습니다. 
    //1번 챕터인 '시작하기' 에서 코드가 왼쪽에서 오른쪽, 위에서 아래로 처리가
    //  된다고 하였는데, 즉 괄호가 없다면 맨왼쪽의 값이 문자열 이기 때문에 
    //  사칙 연산보다 먼저 문자열 합치기(+) 가 실행되어서
    //  결과값이 '값은 30' 대신 '값은 1020' 가 나오게 됩니다
    #MESSAGE "값은 "+(10+20) //값은 30
    #MESSAGE "값은 "+(10-20) //값은 -10
    #MESSAGE "값은 "+(10*20) //값은 200
    #MESSAGE "값은 " + (10/20) //값은 0 *왜 0일까요?
    //0이 나온 이유: 정수값을 정수값으로 나누는 경우 소수점 아랫부분은 버리게 됩니다.
    //예를들어서 2/5 는 0 이 아닌 0.4 가 됩니다
    //만약 결과값에 특별히 소숫점을 포함 하고 싶다면 적어도 둘중 하나가 실수값 이어야 합니다.
    //예를들어 2.0/5 나 2/5.0 의 경우 0.4 가 됩니다

- 불리언(boolean)
    - 불리언은 오직 두가지 값만을 가질 수 있는 특별한 타입 입니다: **true** 와 **false** 이렇게 두개 말이죠. 이것에 대한 자세한 설명은 [Conditions](https://github.com/wysohn/TriggerReactor/wiki/Conditions_kr) 에서 찾을 수 있습니다.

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

You are going to lose access to all the player information within the trigger. So be careful not use any internal variables when creating local variables.

To find out what variable names are currently used by TR, check out [Accessing Methods](https://github.com/wysohn/TriggerReactor/wiki/Accessing-Methods).

### Working with Variables

You will come across cases where simply putting in a single variable will not be enough. You may need to work with multiple variables and data types in a single executor.

    age = 16
    #MESSAGE "My age is " + age + "."

This would output "My age is 16." The double quotes tell TR that it is a string and to output the text as is. If there are no double quotes, TR will know that it is a variable. The plus sign is the **concatenation operator**. This adds the strings and variables together so it will output the full sentence.

    age = 16
    year = 2018
    #MESSAGE "My birthday was in the year of " + (year - age) + "."

This would output "My birthday was in the year of 2002." If you are familiar with the order of operations, you should know that the subtraction within the brackets will be done first. After that, TR will parse the variables, then it will add the strings together.

However, if you are not familiar with the order of operations, the **order is just same as the normal mathematics order**. **Multiplication or Division will be calculated first, and then the Addition(concatenation) and Subtraction.** For the **same orders, operation will go from left to right**. To manually change the order, use the bracket like the above.

![Hopefully this image helps a little](https://wysohn.github.io/images/11221122.jpg)

# Global Variables

Global variables are very similar to local variables. The main differences is you can use them from anywhere in TR, and they will not disappear when your script is complete.

## Creating Global Variables

### Global Variables Using Triggers

The main way of creating global variables in by putting them inside your triggers. They are surrounded by curly brackets and are assigned the same as if it was a local variable.

    {“Plugin.Enabled”} = true
    #MESSAGE {"Plugin.Enabled"}

This would output "true". Notice that we use double quotes inside the curly brackets. This is because global variables are **strings**.

After running the script above, if you open up **var.yml** you will find the following:

    Plugin:
        Enabled: true

This is how TR stores your global variables. It can be accessed from anywhere in TR. Notice how "Enabled" is a child node of "Parent". We use the "." operator to organize global variables in a yaml structure.

### Global Variables Using Commands

You can also create variable in game by using **/trg variables {name} {value}**. If you omit **{value}**, and just do **/trg variables {name}**, it will return the current value of the variable.

* **/trg variables Plugin.Enabled true** - This will create the same variable as above.
* **/trg variables Plugin.Enabled** - This will return "true".

### Location and Item Variables

You can save item and location data into a variable by using the **/trg variables** command.

* **/trg vars Location locations.test** - This will save your current location into global variable locations.test
* **/trg vars Item items.test** - This will save the item you are holding into global variable items.test

Note that when setting Location and Item data, the syntax is actually in reverse! "Location" and "Item" come before the variable name. This is intentional.

## Concatenation within Variables

This is where things get a bit complex, but it is also where global variables really shine.

    playeruuid = player.getUniqueID()
    {playeruuid + ".isActive"} = true

Notice how we use the concatenation operator "+" to add variables and strings together within the global variable. If we opened **var.yml**:

    85532811-ddf2-44b4-83d0-e8b5f2e2ac48:
      isActive: true

Using this method, we can give each user their own variable based on their uuid.

# NULL

**null** is special kind of value that indicates `not exists`. If the specified variable does not exist, it becomes **null**