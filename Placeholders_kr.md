# Placeholders(플레이스 홀더)

Placeholder는 서버 내의 변수를 참조하는 데 사용됩니다. 예를 들어, 원하는 경우
구문에서 트리거를 실행한 플레이어의 이름을 얻으려면 `$playername` 자리 표시자를 사용할 수 있습니다.

실습 해보기:

    /trg run #MESSAGE "Hello " + $playername + "."

만약 내 닉네임이 MidnightSugar라면, 이것은  "Hello MidnightSugar."라고 하는 메세지를 반출할것입니다.

## Placeholder 목롯

이것은 현재 트리거 리액터에서 사용할 수있는 플레이스 홀더의 전체 목록입니다. 자리 표시자가 여기에 표시되지 않은 경우,
javadocs에서 직접 내부 메서드와 변수에 액세스 할 수 있습니다!

https://github.com/wysohn/TriggerReactor/wiki/Accessing-Methods

**최신 버전의 트리거 리액터를 사용하고 있는지 확인하십시오. 그렇지 않으면 작동하지 않을 일부 Placeholder가 있습니다!**

### Player(플레이어)
|Placeholder|반출 타입|참고|
|:------|:------|:------|
|$playername|문자열|현재 플레이어 이름|
|$playeruuid|문자열|현재 플레이어 UUID|
|$ip|문자열|현재 플레이어의 IP|
|$gamemode|문자열|반출내용 : SURVIVAL, CREATIVE, ADVENTURE, SPECTATOR|
|$health|숫자|현재 플레이어의 체력|
|$maxhealth|숫자|현재 플레이어의 최대 체력|
|$food|숫자|현재 플레이어의 배고픔|
|$air|숫자||
|$exp|숫자||
|$explevel|숫자||
|$isop|불리언(Boolean)|플레이어가 오피인지(참이면 true)|
|$isflying|불리언(Boolean)|플레이어가 날 수 있는 상태인지(참이면 true)|
|$issprinting|불리언(Boolean)|플레이어가 달리고 있는지|
|$isburning|불리언(Boolean)|플레이어가 불에 타고 있는지|
|$issneaking|불리언(Boolean)|플레이어가 웅크리고 있는지|
|$haseffect:{문자열}|불리언(Boolean)|`IF $haseffect:"LUCK"` [Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/effect/potion/PotionEffectTypes.html)|
|$emptyslot|숫자|첫번째로 빈 슬롯을 찾아냅니다. -1 은 모든 인벤이 꽉차있다는 것입니다.|
|$emptyslots|숫자|빈 슬롯들을 찾아냅니다.|

### 위치(Location)
|Placeholder|타입|참고|
|:------|:------|:------|
|$playerloc|문자열|예시 반출 내용) `someworld@100,10,100`|
|$playerlocexact|문자열|예시 반출 내용) `someworld@100.5,10.34,233.55`|
|$x|숫자|블록 좌표. _소수점이 없습니다_|
|$y|숫자|블록 좌표. _소수점이 없습니다_|
|$z|숫자|블록 좌표. _소수점이 없습니다_|
|$biome|문자열||

### 월드(World)
|Placeholder|타입|참고|
|:------|:------|:------|
|$time|숫자||
|$worldname|문자열||
|$blockname:{월드이름}:{x}:{y}:{z}|문자열:숫자:숫자:숫자||

### 서버(Server)
|Placeholder|타입|Remark|
|:------|:------|:------|
|$onlineplayers|숫자||
|$tps|숫자|0 ~ 20.0|

### 아이템(Items)
|Placeholder|타입|참고|
|:------|:------|:------|
|$helditemname|문자열|들고 있는 아이템의 메테리얼(material) 이름(`"IRON_INGOT"`)|
|$helditemdisplayname|문자열|들고 있는 아이템의 표시된 이름 (있을 경우)|
|$helditemid|숫자|들고 있는 아이템의 아이디|
|$helditemlore:{숫자}|문자열|`IF $helditemlore:0 == "+100 damage"`|
|$helditemhasenchant:{문자열}|불리언(Boolean)|`IF $helditemhasenchant:"LUCK"`|
|$helditemhasenchant:{문자열}:{숫자}|불리언(Boolean)|`IF $helditemhasenchant:"LUCK":1`|

* 1 미만의 레벨을 가진 $helditemhasenchant는 무시됩니다.

### Vault
|Placeholder|타입|참고|
|:------|:------|:------|
|$group|문자열|펄미션 그룹 **Vault가 요구됩니다!**|
|$haspermission:{문자열}|불리언(Boolean)|`IF $haspermission:"some.per.mission"`|
|$money|숫자|`#MESSAGE "you have "+$money+" dollars!"`|
|$prefix|문자열||
|$suffix|문자열||

### Mysql
|Placeholder|타입|참고|
|:------|:------|:------|
|$mysql:{문자열}|*Depends|제공된 키와 관련된 mysql에서 값을 가져옵니다.|

_*반출되는 값은 [#MYSQL](https://github.com/wysohn/TriggerReactor/wiki/Executors#mysql-mysql-myvalue-hoho)에서 Executor의 사용에 따라 달라질 수 있습니다._

* 고오급 기술:
    * TR에사 풀링된 것을 사용하더라도, MYSQL는 비동기적(async) 트리거에서 사용하는것이 가장 정확합니다.

### 특수
|Placeholder|타입|참고|
|:------|:------|:------|
|$random:{숫자}|숫자|`#MESSAGE "0~5. 뭘까요?: "+$random:6`|
|$random:{숫자}:{숫자}|Number|`#MESSAGE "1~7. 뭘까요?: "+$random:1:7`|
|$currenttimeseconds|숫자|현재 시각(1970.01.01 이후) 초단위로 구해냅니다. 예) 2018년 11월 2일 2시 30분 : `1541136600`|
-----------------------------------

## 플랜(Planned)

**현재 지원하지 않는 기능입니다!! =(**

|Placeholder|타입|
|:------|:------|
|$server_name:{문자열}|불리언(boolean)|
|$server_motd:{문자영}|불리언(boolean)|
|$server_online_player:{문자열}|불리언(boolean)|
|$server_max_player:{문자열}|불리언(boolean)|

-------------------------------
## PlaceholderAPI

Trigger Reactor는 PlaceholderAPI를 지원합니다. 다운로드는 여기서!: [PlaceHolderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

### PlaceholderAPI로 플레이스홀더 구문 분석

`#MESSAGE` 및`#BROADCAST` 실행자는 자동으로 PlaceholderAPI 를 구문 분석합니다. 단순히 일반 텍스트처럼 플레이스 홀더를 넣으면됩니다.

    `#MESSAGE "안녕하세요, %playername%님!"`

다른 Executor의 경우 컴파일러에서 Placeholder를 분석하도록 해야합니다. 다음과 같이 할 수 있습니다.

    #MESSAGE placehoder.parse(player, "Hi %playername%")

* **Placeholder는 문자열** 안에 있음을 알 수 있습니다. TR의 Placeholder와 달리 Placeholderapi의 자리 표시자는 문자열로 작동합니다. 그러니 혼동하지 마십시오.
    * TR 플레이스 홀더 : `#MESSAGE "Hi "+$playername`
    * PlaceholderAPI : `#MESSAGE "Hi %playername%"`
    * 왜 이러한 차이점이 다음 장에서 발생하는지 배우게 됩니다 : 변수(Variable)

# 트리거 문맥 (고오급)

Placeholder가 작동하지 않으면 유효하지 않은 트리거 문맥(또는 구문)이 원인 일 수 있습니다. 이는 액세스하려는 이벤트에서 **사용할 수 없는 정보**를 참조하려고 할 때 발생합니다.

예를 들어, `$playername`은 항상 트리거를 클릭해야(Click Trigger와는 조금 다릅니다) 작동합니다. 플레이어가 구문을 실행하려면 트리거를 클릭해야 하므로 이 이벤트에서 참조 할 수 있는 플레이어 정보를 항상 갖게됩니다. 그러나, PluginReloadEvent(플러그인이 리로드될때 발생하는 이벤트)에 후킹하는 커스텀 트리거를 사용한다면,`$playername`은 실패 할 것입니다. 이 이벤트의 구문에는 플레이어 정보가 없으므로 빈 문자열이나 오류가 표시됩니다.

다른 플러그인 이벤트에 연결할 때 특히 고려해야합니다. 이벤트가 PlayerEvent를 상속받지 않으면`$playername`과 같은 자리 표시자가 실패 할 가능성이 99.9%입니다.
