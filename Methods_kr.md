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

* **player** 는 트리거를 작동시킨 플레이어 본인을 나타내는 로컬 변수 이고 이 로컬변수는 `Player` 타입입니다. 
* **200** 는 정수 혹은 `int` 입니다. 

이 메소드가 실행되면 트리거를 동작시킨 플레이어에게 200의 게임머니를 주게 될 것 입니다.

### 타입 (출력)

**타입** 은 메소드가 반환하는 값의 타입을 말합니다. 이 부분이 어떠한 값이 메소드를 실행했을때 출력 되는지 나타냅니다.

* int, short, long, and double 의 경우 모두 숫자 타입에 속합니다. 이 값들의 경우 일반적인 사칙연산이 가능합니다. 하지만 메소드가 원하는 입력값이 int 인데 double을 넣거나 할 수는 없습니다.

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