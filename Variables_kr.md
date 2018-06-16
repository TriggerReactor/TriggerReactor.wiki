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
    //  괄호가 없었다면 결과값이 '값은 30' 대신 '값은 1020' 가 나오게 됩니다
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

# 지역 변수(local)

**지역변수**의 경우 어느 한 박스 안에 있는 어떠한 값을 저장할수있는 공간을 생각 하시면 됩니다. 그렇기때문에 이 어떠한 값을 저장할수있는 공간은 무조건 그 박스 안에서만 사용이 가능합니다. 여기서 어떠한 값을 저장할수있는 공간이 바로 변수 이고 이 지역변수가 들어가있는 박스가 바로 트리거 입니다. 즉 **지역변수는 무조건 트리거가 실행중일때 트리거 내부에서만 사용이 가능합니다.*

### 지역 변수 생성방법

변수를 생성하려면 **대입연산자 '='** 를 사용합니다. 연산자 '=' 의 오른쪽에 있는 값을 왼쪽의 변수 안에 넣으라는 뜻 입니다. 왼쪽의 변수가 이미 존재하지 않는다면 새로 생성되고 존재한다면 이전값이 새 값으로 덮어씌워집니다.

    temp = 5
    #MESSAGE temp

위의 예제에서는 temp라는 지역 변수를 만든 뒤 5라는 숫자를 넣고있습니다. 위의 스크립트가 실행된다면 **5** 라는 메시지가 나올 것 입니다.

-----------------

그리고 변수에는 다른 변수의 값을 넣을수도 있습니다. 다른 변수에 사칙연산을 해서 대입 할수도 있습니다.

    temp2 = temp - 3
    #MESSAGE temp2

위의 경우 메시지 **2** 가 출력됩니다. 지금 temp에는 5가 들어있고 거기에 3을 뺐으니 temp2에는 2가 들어가겠죠?

----------------

그리고 변수의 경우 문자열 처럼 다른값도 넣을 수 있습니다. 

    temp3 = "text"
    #MESSAGE temp3

실행하면 **text** 라는 메시지가 출력됩니다.

-----------------------

위에서도 말했지만 지역변수는 오직 그 트리거 내에서만 사용 할 수 있습니다. 즉 트리거 내의 스크립트가 한번 실행 된 후 종료되면 스크립트 내에서 쓰던 지역변수는 다시 쓸 수 없습니다. 만약 어떤값을 영구적으로 저장하고 싶다면 밑에서 배울 광역 변수(global)을 사용 해야 합니다.

### 주의사항

일부 변수의 경우 TR에서 자체 제공하는데 이는 Bukkit API와 직접적으로 연결되어 있습니다. 이것들을 내부 변수(internal) 이라고 합니다. 가장 흔히 쓰이는 내부 변수의 경우 player가 있는데 아래의 예제를 보시기 바랍니다:

    player = 5.0

위에서 말했드시 이미 변수가 존재하는 경우 새 값이 이전값을 덮어씌우므로 5.0을 player라는 공간에 넣는다면 더이상 해당 플레이어의 정보에 접근이 불가능 해 집니다. 이 내부 변수들은 덮어씌우지 않도록 주의 하세요!

사용 가능한 내부 변수 목록은 [Accessing Methods](https://github.com/wysohn/TriggerReactor/wiki/Accessing-Methods) 에서 볼 수 있습니다.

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