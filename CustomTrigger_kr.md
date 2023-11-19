이 트리거는 **어떠한 이벤트가 발생했을 때**, 실행됩니다. (여기서 말하는 이벤트는 버킷에서 기본적으로 지원하는 이벤트 말고도, TriggerReactor 외 타 플러그인에서 생성한 커스텀 이벤트도 지원합니다!). **예: PlayerJoinEvent**

커스텀 트리거는 당신이 사용하는 버킷(Bukkit/ Sponge/ Spigot등)에서 지원하는 이벤트중 선택하여 해당 이벤트가 발생했을 때 실행될 것을 직접 조정할 수 있도록 해줍니다. 예를 들어, `PlayerJoinEvent` 는 플레이어가 접속하면 발생하는 Bukkit 이벤트입니다. **Bukkit 이벤트 뿐만 아니라 Sponge버킷의 이벤트, 더 나아가서 제 3자 플러그인의 커스텀 이벤트까지 지원합니다.**

## 새로운 커스텀 트리거 생성하기

새로운 커스텀 트리거를 생성하기 위한 기본적 명령어는 아래와 같습니다.

    /trg custom <event> <name> [...]

예를 들어,

    /trg custom onJoin Greeting #BROADCAST "&a환영합니다!, &6"+player.getName()+"님"

위 명령을 입력하면 **Greeting** 이라는 이름을 가지고 **onJoin시 실행** 이라는 실행 정보를 가진 커스텀 트리거가 생성되며, 그 트리거 내에는 `#BROADCAST "&a환영합니다! &6"+player.getName()+"님"` 이라는 구문이 입력되어 있습니다. 이 트리거는 즉, `플레이어가 접속할 때, "환영합니다! Steve님" 과 같은 메시지를 서버 전체에 전송하시오` 라는 의미를 담고 있습니다.

## 커스텀 트리거 수정하기

다음 명령을 입력함으로써, 해당 이름 `<name>` 을 가진 커스텀 트리거를 편집할 수 있습니다.

    /trg custom <anything> <name>

 **위 명령에서 `<anything>` 부분이 의아할 수 있습니다. 저 부분에는 말 그대로 _아무거나_ 입력하시면 됩니다.  `<anything>` 부분에 들어간 건 커스텀 트리거에 어느 영향도 미치지 않습니다. `<anything>` 부분이 존재하는 이유는 명령어에서 필요로 하는 인자 개수를 맞추기 위함입니다.**

**예:**

    /trg custom pewpew Greeting

위 명령은 `Greeting` 이라는 이름을 가진 커스텀 트리거를 편집하도록 인게임 에디터를 실행합니다.
**pewpew에 관련해서는 아무 일도 일어나지 않습니다.**

## 커스텀 트리거 삭제하기

다음 명령을 입력함으로써, `<name>` 이라는 이름을 가진 커스텀 트리거를 삭제할 수 있습니다.

    /trg del custom <name> 

**예:**

    /trg del custom Greeting

위 명령은 Greeting이라는 이름을 가진 커스텀 트리거를 삭제할 것 입니다. **일단 입력하면 되돌릴 수 없으니 주의하세요!**

## 이벤트 이름

### Trigger Reactor에서 지원하는 축약어

Trigger Reactor에서는 사용자의 편의를 위하여, 몇몇 이벤트에 사전에 정의된 축약어를 적용하였습니다.

|축약어|이벤트 설명|사용 가능 버전|
|:----:|:----:|:----:|
|onJoin|플레이어( **player** )가 서버에 접속할 때, 발생하는 이벤트 입니다.||
|onQuit|플레이어( **player** )가 서버에서 퇴장할 때, 발생하는 이벤트 입니다.||
|onPlayerDeath|플레이어( **player** )가 죽었을 때, 발생하는 이벤트 입니다.||
|onInteract|플레이어( **player** )가 블럭과 상호작용 했을 때, 발생하는 이벤트 입니다.||
|onInteractEntity|플레이어 ( **player** )가 엔티티와 상호작용 했을 때, 발생하는 이벤트 입니다.||
|onChat|플레이어( **player** )가 채팅을 칠 시에, 발생하는 이벤트 입니다.||
|onCommand|플레이어( **player** )가 명령어 사용 시, 명령어 실행 직전에 발생하는 이벤트 입니다.|3.0.0|
|onEntityDeath|엔티티( **entity** )가 죽었을 때, 발생하는 이벤트 입니다.||
|onBlockPlace|플레이어( **player** )가 블럭( **block** )을 설치하였을 때, 발생하는 이벤트 입니다.||
|onMultiBlockPlace|플레이어( **player** )가 다중블럭(침대 등.)( **block** )을 설치하였을 때, 발생하는 이벤트 입니다.|3.0.0|
|onBlockBreak|플레이어( **player** )가 블럭( **block** )을 파괴하였을 때, 발생하는 이벤트 입니다.||
|onStart|플러그인이 작동을 시작할 때, 발생하는 이벤트 입니다.||
|onStop|플러그인이 작동을 멈출 때, 발생하는 이벤트 입니다.||

* 진하게 표시된 단어들 ( **player, entity** 등)은 해당 이벤트에서 일반적으로 사용되어 지는 내부 변수입니다.

### 이벤트의 전체 경로 입력하기

만약 이벤트명을 구체적으로 설정하고 싶다면, 이벤트의 전체 경로를 입력하여 설정할 수 있습니다.

예를 들어,

    /trg custom org.bukkit.event.player.PlayerJoinEvent Greeting #BROADCAST "&aGreetings, &6"+player.getName()

위와 같이 입력하면, `org.bukkit.event.player` 에 위치한 이벤트인 _PlayerJoinEvent_ 가 **Greeting** 커스텀 트리거의 이벤트 명이 됩니다.

## 우선도 설정 (3.5 부터)

커스텀 트리거의 실행 우선순위를 바꾸려면 다음의 명령어를 사용하세요:

```
/trg priority <커스텀 트리거 이름> <우선도 값>
```

### 우선도 값

우선도 값은 항상 정수 입니다 (-2147483648 ~ 2147483647)

우선도가 낮은경우 항상 높은 우선도 보다 먼저 실행됩니다. 예를들어 우선도가 100 이라면 200 의 우선도인 커스텀 트리거보다 먼저 실행됩니다.

음수 값 (-2147483648 ~ -1) 은 항상 TRG의 기본값을 사용합니다.

#### 플랫폼 별 우선도

|플랫폼|우선도|설명|
|:----:|:----:|:----:|
|Bukkit|-1247483648 ~ -1|기본값 (HIGHEST)|
||0 ~ 100|LOWEST|
||101 ~ 200|LOW|
||201 ~ 300|NORMAL|
||301 ~ 400|HIGH|
||401 ~ 500|HIGHEST|
||501 ~ 2147483647|MONITOR|

- Bukkit API 를 사용하는 경우 같은 범위내에 더 낮은값을 가진다고 하여도 더 빨리 실행된다는 보장은 없습니다. 예를들어 한 커스텀 트리거를 우선도 0으로 설정하고 다른 하나를 100으로 설정한다고 해도 어느것이 더 빨리 실행된다는 보장은 없습니다. 다만 둘 다 우선도 101 이나 그 이상의 우선도의 커스텀 트리거 보다 먼저 실행되는것은 보장됩니다.

## 제 3자 플러그인의 커스텀 이벤트 불러오기(연동하기)

제 3자 플러그인의 이벤트를 불러오려면, 위에서 했던 것과 같이 **이벤트의 전체 경로** 를 트리거에 제공하여야 합니다.

bob7l님의 Clearlagg(아이템 청소)플러그인을 예로 들자면, 해당 플러그인의 [EntityRemoveEvent](https://dev.bukkit.org/projects/clearlagg/pages/developer-api)는 아이템 청소가 실행될 때, 발생하는 이벤트로써 **me.minebuilders.clearlag.events** 패키지에 종속되어 있습니다. 즉, `EntityRemoveEvent` 이벤트의 전체경로는 **me.minebuilders.clearlag.events.EntityRemoveEvent** 가 되는 것 입니다.

위 `EntityRemoveEvent` 를 토대로 커스텀 트리거를 생성한다면,

    /trg custom me.minebuilders.clearlag.events.EntityRemoveEvent ClearLaggHandle #BROADCAST event.getEntityList()

_그리고 위 예시에서는 언급되지 않았지만, 제3자 플러그인의 커스텀 이벤트에서 따로 player(이벤트 실행자) 변수를 필요로 하는 경우가 있습니다. 이 경우에는 기존의 Player타입의 player내부변수가 그 플러그인이 원하는 타입의 변수로 **덮어 씌워 집니다.** 이점 유의하시고 사용하시기 바랍니다._

위 예시에서 보셨듯이, 기본적인 변수는 이미 이벤트에서 추출되어 있습니다. 또한, `event` 내부변수를 통해서 이벤트 자체에 엑세스할 수 있으며, 이는 버킷에서 실행된 이벤트와 정확히 똑같은 이벤트입니다.

**예(이벤트에서 청소된 엔티티 리스트 불러오기):**
    /trg custom me.minebuilders.clearlag.events.EntityRemoveEvent ClearLaggHandle #BROADCAST event.getEntityList()

### 만약 한 클래스 안에 종속되어 있는 이벤트를 가져올 경우 (스폰지 버킷에 해당)

[Login](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/network/ClientConnectionEvent.Login.html) 이벤트는 플레이어가 Sponge로 실행되고 있는 서버에서 접속하면 발생하는 이벤트 입니다. 하지만, 왠지모르게 이벤트 이름이 그냥 Login이 아닌 `ClientConnectionEvent.Login` 입니다. 이것은 즉 `Login` **이벤트가** `ClientConnectionEvent` **클래스 내에 종속되어 있다는 것** 을 의미합니다. 이러한 경우에는 전체 이벤트 경로가 약간 다르게 나타납니다.

위에서 말한 Sponge의 `Login` 이벤트는 다음과 같은 명령으로 불러올 수 있습니다.

    /trg custom org.spongepowered.api.event.network.ClientConnectionEvent$Login onLogin #MESSAGE player.getName()+" 님이 접속했네요!"

위와 같이, **특정 클래스 내부에 종속된 이벤트는 .(점) 이 아닌 $(달러표시)로 나타냅니다.**