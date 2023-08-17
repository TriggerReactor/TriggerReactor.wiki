트리거 리액터를 이용 하면 자바의 메소드에 **직접** 액세스가 가능해집니다. 이 말은 즉 스크립트 내에서 불가능 한 것이 없다는 것 입니다.

하지만 메소드를 이용 하시려면 기본적인 자바 지식이 조금 필요합니다. 이 글에서는 조금의 기본 지식을 배워서 스크립트 내에서 사용 가능하게 될 수 있게 도와줄 내용들이 있습니다.

## 메소드란 무엇인가?

**메소드** 라는것은 자바에서 함수를 말하는 것 입니다. 즉 메소드는 어떠한 작업을 실행하는 코드 모음 이라고 할 수 있겠습니다.

트리거 리액터에서는 주로 3가지의 메소드를 보게 될 것 입니다:
### 기본 메소드

이 메소드들은 스크립트 내의 어디서든 사용 가능 합니다. 
* 기본 메소드 목록은 여기서 찾아 볼 수 있습니다: [공유](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/core/manager/trigger/share/CommonFunctions.html) [버킷용](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/AbstractCommonFunctions.html) [스펀지용](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/sponge/manager/trigger/share/CommonFunctions.html)
* 잘 보시면 버킷용과 스펀지용이 거희 모두 비슷하다는 것을 알 수 있습니다.


### 내부 변수 메소드

이 메소드들은 **내부 변수** 자체에서 제공하는 메소드들 입니다. 많은 내부 변수들이 특정한 트리거 내에서만 사용이 가능합니다.
* 내부 변수의 경우 [트리거](https://github.com/wysohn/TriggerReactor/wiki/Triggers_kr) 에서 사용하는 트리거를 클릭 하는 경우 아래쪽에서 확인 할 수 있습니다.

### 트리거 리액터에서 제공하는 제 3의 플러그인의 메소드들

이 메소드들을 이용하려면 해당하는 플러그인들이 설치되어야 합니다.
* 목록은 여기에서 확인 할 수 있습니다: [Third Party Methods](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables)

## 스크립트 내에서 메소드 이용하기
메소드들은 스크립트 내에서 특별한 기호 없이 직접 사용이 가능합니다. Javadoc에서 보이는 대로 그대로 사용 할 수 있습니다.

만약 5 ~ 10 사이의 랜덤한 값 하나를 가져오고 싶다면 random() 메소드를 사용 할 수 있습니다. `random(int start, int end)` 를 기본 메소드 목록에서 찾을 수 있는데 스크립트 내에서 이렇게 사용하십시오:

    #MESSAGE "랜덤한 값은 " + random(5, 10)

혹은 만약 내부 변수 `player` 의 메소드를 사용하고 싶다면 아래 처럼 하십시오:

    #MESSAGE "당신의 이름은 " + player.getName()

## 특수한 데이터

메소드를 사용하다보면 숫자나 문자열이 아닌 특수한 데이터 타입을 볼 때가 있을껍니다.

예를들어 Click Trigger 아래에 내부 변수를 보시면 **item** 이라는 변수가 있는데 보시면 **ItemStack** 이라는 데이터 타입 으로 되어있습니다. 이 역시 메소드를 이용해서 해당 아이템에 대해 여러가지 작업을 할 수 있습니다.

ItemStack을 예로 들자면 이런것들을 할 수 있습니다:
* 인챈트
* 해당 아이템 스택에 아이템이 몇개 인지
* 내구도
* 메타 데이터
    * 아이템 표시 이름 (실제 아이템 명 과는 틀림)
    * 로어
* 아이템 종류

데이터 타입을 모두 명확하게 이해하려면 자바에 대한 이해가 필요합니다.

## Javadoc 읽기

메소드를 완벽하게 활용하려면 Javadoc 을 읽고 이해 할 수 있어야합니다. ItemStack 의 javadoc을 열어 보는 경우 [클릭](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html) **Method Summary** 아래에 사용 가능한 메소드들을 볼 수 있습니다.

Method summary 아래에 딱 두가지만 신경 쓰시면 됩니다:
1. 메소드 (입력)
2. 타입 (출력)

### 메소드 (입력)

**메소드** 가 스크립트 안에서 사용해야 하는 문구 입니다.

예를들어서 `item.getAmount()` 로 아이템 스택에 아이템이 몇개가 있는지 가져 올 수 있습니다

괄호 () 는 *입력* 을 나타내는것으로 해당 메소드에 값을 입력 할 때 꼭 넣어줘야합니다. 만약 괄호안이 비어있다면 입력이 필요가 없는 메소드라는 뜻 입니다. `item.getAmount()` 의 경우 비어있으므로 입력 값이 없어도 작동합니다.

다른 메소드를 보면 괄호 안에 값이 있는 경우도 있습니다. 예를들어 `vault.give(Player player, double amount)` 가 있습니다. 각각의 입력 값은 ,(반점) 으로 나누어져 있고 또 각각의 입력에 어떤 타입이 들어가야 하는지 보여줍니다. 밑의 예제는 해당 칸에 무엇이 들어가야하나 보여줍니다.

만약 우리가 스크립트에서 `vault.give(player, 200)` 라고 넣는다면

* **player** 는 트리거를 작동시킨 플레이어 본인을 나타내는 내부 변수 이고 이 내부변수는 `Player` 타입입니다. 
* **200** 는 정수 혹은 `int` 입니다. 

이 메소드가 실행되면 트리거를 동작시킨 플레이어에게 200의 게임머니를 주게 될 것 입니다.

### 타입 (출력)

**타입** 은 메소드가 반환하는 값의 타입을 말합니다. 이 부분이 어떠한 값이 메소드를 실행했을때 출력 되는지 나타냅니다.

* int, short, long, 그리고 double 의 경우 모두 숫자 타입에 속합니다. 이 값들의 경우 우리가 흔히 사용하는 숫자 타입처럼 일반적인 사칙연산이 가능합니다.

* Void 는 반환값이 없다는 뜻 입니다. 이 메소드들은 값을 받아오기 (예를들어 현재 플레이어가 돈이 얼마나 있는지 가져오기) 보다는 어떠한 작업을 해주는 역할 입니다 (예를들어 플레이어에게 돈을 준다던가 하는 작업)

### .(점) 연산자

점은 어느 클래스의 메소드를 실행 할 때 이용됩니다. `item.getAmount()` 의 경우, **item** 이 접근 하려는 클래스를 말하는 것 이고, **getAmount()** 는 실행하려는 메소드를 말합니다.

여러개의 점을 이용해서 한 줄에 여러 메소드를 연쇄적으로 실행 할 수 있습니다. 아이템의 표시 이름을 보려면 `item.getMeta().getDisplayName()` 라고 할 수 있습니다. 이 경우 getMeta() 가 먼저 실행이 되고, 반환값으로 ItemMeta가 반환됩니다. 또한 ItemMeta에는 getDisplayName()이라는 메소드가 있어서 이 메소드가 다음으로 실행이 되고 마지막에 반환된 값이 아이템의 표시 이름 (String) 이 되는 것 입니다.

## Enum값 처리

메소드를 사용하다보면 입력값이 enumeration 혹은 **enum** 인 경우가 있습니다. Javadoc에서 맨위에 Class라고 된 경우 일반적인 클래스이고 Enum이라고 되어있다면 enum 입니다. Enum은 입력 가능한 값들의 목록 이라고 생각 하면 됩니다.

예제:
* [Statistic](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Statistic.html) 사용 가능한 통계. 
* [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) 사용 가능한 아이템 종류.

만약 메소드가 이러한 Enum값을 요구한다면, 그것과 완전히 같은 이름의 String을 넣으면 됩니다.

    player.getStatistic("CRAFT_ITEM", "DIAMOND_SWORD")

### Enum을 조건문에서 이용하기

일부 메소드의 경우 반환값이 Enum인 경우가 있는데 이것을 비교하려면 먼저 String으로 변환 후에 비교하는게 편합니다. Enum의 경우 모두 기본적으로 String으로 변환해주는 `name()` 이라는 메소드가 있습니다. [Enum](https://docs.oracle.com/javase/8/docs/api/java/lang/Enum.html).

    IF item.getType().name() == "DIAMOND_SWORD"
        #MESSAGE "이 아이템은 다이아몬드 검 입니다."
    ENDIF

## LAMBDA 식 사용

3.3.x 버전부터 LAMBDA(람다) 식 을 사용 할 수 있습니다. 이는 메소드 파라미터중에 콜백 관련 인터페이스가 있는 경우 매우 유용합니다. 파라미터중에 `인터페이스(interface)` 가 있고 또 이게 FunctionalInterface라면 LAMBDA 식을 사용 할 수 있습니다.

### FunctionInterface가 뭔가요?

간단히말해 인터페이스 설명을 봤을때 `Functional Interface` 라는 문구가 있다면 FunctionalInterface 입니다. 예를들어 [Runnable](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) 같은경우가 대표입니다. Runnable의 경우 BukkitScheduler에서도 많이 사용됩니다. 보통 인터페이스 중에 `메소드가 단 하나만 있는` 인터페이스의 경우 대부분 FunctionalInterface 입니다.

위에서 `메소드가 단 하나만 있는` 경우 라고 했는데 면밀히 말하자면 그것도 아닙니다. 예를들어 [Function](https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html) 의 경우 FunctionalInterface 이지만 메소드가 4개나 있습니다. 이 경우 앞에 default가 붙었는지 아닌지가 좌우합니다. Function 의 경우 3개의 메소드 앞에는 default가 붙어있지만 나머지 하나인 apply() 는 붙어있지 않습니다. 이런경우도 FunctionalInterface 라고 볼 수 있습니다.

### 문법

```
LAMBDA [0 개 혹은 여러개의 파라미터] =>
    [코드]
ENDLAMBDA
```

### 예제

가장 유명한 예제로는 Bukkit의 BukkitScheduler 로 새로운 작업을 스케쥴링 하는 것 입니다.

```
p = plugin("TriggerReactor")
Bukkit.getScheduler().runTask(p, LAMBDA => 
    #MESSAGE "hey I run in the bukkit scheduler!"
ENDLAMBDA)
```

### 변수 사용 범위

람다식이 실행되면 해당 람다식을 실행한 환경의 모든 변수들이 '복사' 됩니다. 즉 예를들어:

```
p = plugin("TriggerReactor")
myMessage = "What's up"
Bukkit.getScheduler().runTask(p, LAMBDA => 
    #MESSAGE "hey " + myMessage
ENDLAMBDA)
```

이 경우 `myMessage` 가 람다식의 코드 부분의 변수로써 추가됩니다.

다만 반대의 경우는 다릅니다:

```
p = plugin("TriggerReactor")
Bukkit.getScheulder().runTask(p, LAMBDA => 
    myMessage = "What's up"
ENDLAMBDA)
#MESSAGE "hey " + myMessage
```

이 경우 출력은 "hey null" 이 되는데 이는 람다식의 코드 부분이 람다식을 실행한 환경에 직접적인 접근을 할 수 없기 때문입니다.

### 리턴값이 있는 FunctionalInterface

FunctionalInterface 중 [Function](https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html) 같은 경우 반환값이 있지만 [Runnable](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) 같은 경우는 없습니다.

리턴값이 있는 경우 트리거에서는 `마지막 실행된 코드` 의 값이 반환됩니다.

예를들어서,

```
doWithCallback(LAMBDA x => 
    IF x
        true
    ELSE
        false
    ENDIF
ENDLAMBDA)
```

이 경우 x 가 true 면 `true` 를 반환하고 x 가 false 면 `false` 를 반환하게 됩니다.

혹은,

```
doSomethingForTwoNumbers(LAMBDA a, b => 
    a * b
ENDLAMBDA)
```

이 경우는 `a` 와 `b` 의 곱 연산이 반환 되게 됩니다.

### LAMBDA를 이용한 함수 구현 (버전 3.4.x)

이 LAMBDA를 직접 변수에 저장함으로서 함수를 구현할 수도 있습니다.
```
someFunction = LAMBDA =>
    #MESSAGE "This is function!!!"
ENDLAMBDA

someFunction()
```

#### LAMBDA Function의 파라미터 지정

물론 LAMBDA에 파라미터도 지정 해 줄 수 있습니다.
```
someFunction = LAMBDA pl =>
    IF pl IS Player
        #MESSAGE "Player Name is " + player.getName()
    ELSE
        #MESSAGE "param is not Player"
    ENDIF
ENDLAMBDA

someFunction(player)
```

#### LAMBDA Function에서 값 반환하기.

값이 들어가면 다른 값이 나오는 함수와 같이,
LAMBDA Function도 반환 값을 지정 해 줄 수 있습니다.

```
addFunction = LAMBDA a, b =>
    a + b
ENDLAMBDA

#MESSAGE addFunction(player)
```

