트리거 리액터를 이용 하면 자바의 메소드에 **직접** 액세스가 가능해집니다. 이 말은 즉 스크립트 내에서 불가능 한 것이 없다는 것 입니다.

하지만 메소드를 이용 하시려면 기본적인 자바 지식이 조금 필요합니다. 이 글에서는 조금의 기본 지식을 배워서 스크립트 내에서 사용 가능하게 될 수 있게 도와줄 내용들이 있습니다.

## 메소드란 무엇인가?

**메소드** 라는것은 자바에서 함수를 말하는 것 입니다. 즉 메소드는 어떠한 작업을 실행하는 코드 모음 이라고 할 수 있겠습니다.

트리거 리액터에서는 주로 3가지의 메소드를 보게 될 것 입니다:
### 기본 메소드

이 메소드들은 스크립트 내의 어디서든 사용 가능 합니다. 
* 기본 메소드 목록은 여기서 찾아 볼 수 있습니다: [공유](https://wysohn.github.io/io/github/wysohn/triggerreactor/core/manager/trigger/share/CommonFunctions.html) [버킷용](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html) [스펀지용](https://wysohn.github.io/io/github/wysohn/triggerreactor/sponge/manager/trigger/share/CommonFunctions.html)
* 잘 보시면 버킷용과 스펀지용이 거희 모두 비슷하다는 것을 알 수 있습니다.


### 로컬 변수 메소드

이 메소드들은 **로컬 변수** 자체에서 제공하는 메소드들 입니다. 많은 로컬 변수들이 특정한 트리거 내에서만 사용이 가능합니다.
* 로컬 변수의 경우 [트리거](https://github.com/wysohn/TriggerReactor/wiki/Triggers_kr) 에서 사용하는 트리거를 클릭 하는 경우 아래쪽에서 확인 할 수 있습니다.

### 트리거 리액터에서 제공하는 제 3의 플러그인의 메소드들

이 메소드들을 이용하려면 해당하는 플러그인들이 설치되어야 합니다.
* 목록은 여기에서 확인 할 수 있습니다: [Third Party Methods](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables)

## 스크립트 내에서 메소드 이용하기
메소드들은 스크립트 내에서 특별한 기호 없이 직접 사용이 가능합니다. Javadoc에서 보이는 대로 그대로 사용 할 수 있습니다.

만약 5 ~ 10 사이의 랜덤한 값 하나를 가져오고 싶다면 random() 메소드를 사용 할 수 있습니다. `random(int start, int end)` 를 기본 메소드 목록에서 찾을 수 있는데 스크립트 내에서 이렇게 사용하십시오:

    #MESSAGE "랜덤한 값은 " + random(5, 10)

혹은 만약 로컬 변수 `player` 의 메소드를 사용하고 싶다면 아래 처럼 하십시오:

    #MESSAGE "당신의 이름은 " + player.getName()

getName() 이 어디서 나왔는지 궁금하다면 Javadoc을 읽어 보셔야 합니다. 트리거에서 로컬 변수를 찾았다면 그 로컬 변수의 타입이 해당 Javadoc으로 링크 되어 있습니다.

## 특수한 데이터

메소드를 사용하다보면 숫자나 문자열이 아닌 특수한 데이터 타입을 볼 때가 있을껍니다.

예를들어 Click Trigger 아래에 로컬 변수를 보시면 **item** 이라는 변수가 있는데 보시면 **ItemStack** 이라는 데이터 타입 으로 되어있습니다. 위에서 `player` 처럼 이 역시 Javadoc으로 링크 되어있습니다. 이 역시 메소드를 이용해서 해당 아이템에 대해 여러가지 작업을 할 수 있습니다.

ItemStack을 예로 들자면 이런것들을 할 수 있습니다:
* 인챈트
* 해당 아이템 스택에 아이템이 몇개 인지
* 내구도
* 메타 데이터
    * 아이템 표시 이름 (실제 아이템 명 과는 틀림)
    * 로어
* 아이템 종류

데이터 타입을 모두 명확하게 이해하려면 자바에 대한 이해가 필요합니다.

## Reading Java Docs

In order to use methods to their full potential, you need to understand how to read a javadoc. If you open the java doc for the ItemStack datatype [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html) it will list all the available methods you can use in the **Method Summary**.

In the method summary there are two main things you will want to look at:
1. Method (Input)
2. Modifier and Type (Output)

### Method (Input)

The **Method** is what you will need to put into your script.

For example we can use the method `item.getAmount()` to get the amount of items in the ItemStack.

The brackets are the required *input* arguments that you must provide for the method to function. If the brackets are empty then you do not need to provide an input. So `item.getAmount()` will work as is.

For some methods, the brackets are not empty. For example `vault.give(Player player, double amount)`. For each argument it show the required data type, followed by a brief description of what needs to go there.

So, if we put `vault.give(player, 200)`. 

* **player** is an internal variable for whoever triggered the event, and it has a data type of `Player`. 
* **200** is an integer or `int`. 

This method would give the player who triggered the event 200 in-game currency.

### Modifier and Type (Output)

The **Modifer and Type** is the return data type. This is what what the method will output.

* Int, short, long, and double are all child classes of Number. You can do any mathematical operations on them, like a number, but keep in mind that you cannot input a double, when the method is asking for int.

* Void means that the method does not return a value. These methods are usually for doing an actual function (eg. giving money to a player) rather than that getting data to work with (eg. getting a players balance).

### Dot Operators

Dots are used to access and invoke a classes methods. For `item.getAmount()`, **item** would be class you are referencing, and **getAmount()** is the method you are invoking.

You can invoke multiple methods in a single line by putting in additional dot operators. To get the display name of item, you would do `item.getMeta().getDisplayName()`. In this case, TR would invoke the `getMeta()` method first, which will return a type of ItemMeta. If you look inside the ItemMeta java doc, you will see the method `getDisplayName()`. TR will invoke this method second and return a String to you.

## Handling Enum

Sometimes a data type will be an enumeration or **enum**. An enum is a list of values that a method will allow as an input.

For example:
* The [Statistic](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Statistic.html) enum is a list of available stats. 
* The [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) enum is a list of available materials.

To put them in a method, simply put in as a string.

    player.getStatistic("CRAFT_ITEM", "DIAMOND_SWORD")

### Using enum in conditions

Sometimes a method will return an enum and you want to test for it in a condition. The easiest way to do this is to turn the enum into a string. You can do this by using the `name()` method found in [Enum](https://docs.oracle.com/javase/8/docs/api/java/lang/Enum.html).

    IF item.getType().name() == "DIAMOND_SWORD"
        #MESSAGE "This item is a diamond sword."
    ENDIF