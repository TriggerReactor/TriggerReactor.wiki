이 트리거는 **어떠한 이벤트가 발생했을 때**, 실행됩니다. (여기서 말하는 이벤트는 버킷에서 기본적으로 지원하는 이벤트 말고도, TriggerReactor 외 타 플러그인에서 생성한 커스텀 이벤트도 지원합니다!). **예: PlayerJoinEvent**

커스텀 트리거는 당신이 사용하는 버킷(Bukkit/ Sponge/ Spigot등)에서 지원하는 이벤트중 선택하여 해당 이벤트가 발생했을 때 실행될 것을 직접 조정할 수 있도록 해줍니다. 예를 들어, `PlayerJoinEvent` 는 플레이어가 접속하면 발생하는 Bukkit 이벤트입니다. **Bukkit 이벤트 뿐만 아니라 Sponge버킷의 이벤트, 더 나아가서 제 3자 플러그인의 커스텀 이벤트까지 지원합니다.
**

## 새로운 커스텀 트리거 생성하기

새로운 커스텀 트리거를 생성하기 위한 기본적 명령어는 아래와 같습니다.

    /trg custom <event> <name> [...]

예를 들어,

    /trg custom onJoin Greeting #BROADCAST "&a환영합니다!, &6"+player.getName()+"님"

위 명령을 입력하면 **Greeting** 이라는 이름을 가지고 **onJoin시 실행** 이라는 실행 정보를 가진 커스텀 트리거가 생성되며, 그 트리거 내에는 `#BROADCAST "&a환영합니다! &6"+player.getName()+"님"` 이라는 구문이 입력되어 있습니다. 이 트리거는 즉, `플레이어가 접속할 때, "환영합니다! Steve님" 과 같은 메시지를 서버 전체에 전송하시오` 라는 의미를 담고 있습니다.

## 커스텀 트리거 수정하기

다음 명령을 입력함으로써, 해당 이름 `<name>` 을 가진 커스텀 트리거를 편집할 수 있습니다.

    /trg custom <anything> <name>

 **위 명령에서 `<anything>` 부분이 의아할 수 있습니다. 저 부분에는 말 그대로 _아무거나_ 입력하시면 됩니다.  <anything> 부분에 들어간 건 커스텀 트리거에 어느 영향도 미치지 않습니다. `<anything>` 부분이 존재하는 이유는 명령어에서 필요로 하는 인자 개수를 맞추기 위함입니다.**

**예:**

    /trg custom pewpew Greeting

위 명령은 `Greeting` 이라는 이름을 가진 커스텀 트리거를 편집하도록 인게임 에디터를 실행합니다.
**pewpew
에 관련해서는 아무 일도 일어나지 않습니다.**

## 커스텀 트리거 삭제하기

다음 명령을 입력함으로써, `<name>` 이라는 이름을 가진 커스텀 트리거를 삭제할 수 있습니다.

    /trg del custom <name> 

**예:**

    /trg del custom Greeting

위 명령은 Greeting이라는 이름을 가진 커스텀 트리거를 삭제할 것 입니다. **일단 입력하면 되돌릴 수 없으니 주의하세요!**

## 이벤트 이름

### Trigger Reactor에서 지원하는 축약어

Trigger Reactor에서는 사용자의 편의를 위하여, 몇몇 이벤트에 사전에 정의된 축약어를 적용하였습니다.

|축약어|이벤트 설명|
|:----:|:----:|
|onJoin|플레이어( **player** )가 서버에 접속할 때, 발생하는 이벤트 입니다.|
|onQuit|플레이어( **player** )가 서버에서 퇴장할 때, 발생하는 이벤트 입니다.|
|onPlayerDeath|플레이어( **player** )가 죽었을 때, 발생하는 이벤트 입니다.|
|onInteract|플레이어( **player** )가 블럭과 상호작용 했을 때, 발생하는 이벤트 입니다.|
|onInteractEntity|플레이어 ( **player** )가 엔티티와 상호작용 했을 때, 발생하는 이벤트 입니다.|
|onChat|플레이어( **player** )가 채팅을 칠 시에, 발생하는 이벤트 입니다.|
|onEntitySpawn|엔티티( **entity** )가 스폰되었을 때, 발생하는 이벤트 입니다.|
|onEntityDeath|엔티티( **entity** )가 죽었을 때, 발생하는 이벤트 입니다.|
|onBlockPlace|플레이어( **player** )가 블럭( **block** )을 설치하였을 때, 발생하는 이벤트 입니다.|
|onBlockBreak|플레이어( **player** )가 블럭( **block** )을 파괴하였을 때, 발생하는 이벤트 입니다.|
|onStart|플러그인이 작동을 시작할 때, 발생하는 이벤트 입니다.|
|onStop|플러그인이 작동을 멈출 때, 발생하는 이벤트 입니다.|

* 진하게 표시된 단어들 ( **player, entity** 등)은 해당 이벤트에서 일반적으로 사용되어 지는 내부 변수입니다.

### 이벤트의 전체 경로 입력하기

만약 이벤트명을 구체적으로 설정하고 싶다면, 이벤트의 전체 경로를 입력하여 설정할 수 있습니다.

예를 들어,

    /trg custom org.bukkit.event.player.PlayerJoinEvent Greeting #BROADCAST "&aGreetings, &6"+player.getName()

위와 같이 입력하면, `org.bukkit.event.player` 에 위치한 이벤트인 _PlayerJoinEvent_ 가 **Greeting** 커스텀 트리거의 이벤트 명이 됩니다.

## 제 3자 플러그인의 커스텀 이벤트 불러오기(연동하기)

제 3자 플러그인의 이벤트를 불러오려면, 위에서 했던 것과 같이 **이벤트의 전체 경로** 를 트리거에 제공하여야 합니다.

bob7l님의 Clearlagg(아이템 청소)플러그인을 예로 들자면, 해당 플러그인의 [EntityRemoveEvent]는
If you look for Zrips' Jobs Reborn plugin's [JobsJoinEvent](https://github.com/Zrips/Jobs/blob/master/src/main/java/com/gamingmesh/jobs/api/JobsJoinEvent.java), it's in the **package com.gamingmesh.jobs.api**. So the full class name for JobsJoinEvent will be **com.gamingmesh.jobs.api.JobsJoinEvent**

    /trg custom com.gamingmesh.jobs.api.JobsJoinEvent JobsJoinHandle #MESSAGE player.getUserName()+" has joined the job "+job.getName()

_It's very unfortunate that the variable name 'player' over-wraps with the JobsJoinEvent's 'player' variable. In this case, 'player' is JobsPlayer, not Player._

as you can see from the above example, you have the variables already extracted from the event's field. Even more, you can access the event itself by using 'event' variable. 'event' variable is the exact same event that was fired by Bukkit.

So code below will do the same work

    /trg custom com.gamingmesh.jobs.api.JobsJoinEvent JobsJoinHandle #MESSAGE player.getUserName()+" has joined the job "+event.getJob().getName()

### If you want to hook Event that is an inner class (Sponge specifically)

The [Login](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/network/ClientConnectionEvent.Login.html) Event is an Event fired when a player join a Sponge installed server. However, notice that its name is somehow ClientConnectionEvent.Login, not just Login. This implies that the Join Event is an **inner class of ClientConnectionEvent**. In this case, the full class name is a little bit different

    /trg custom org.spongepowered.api.event.network.ClientConnectionEvent$Login onLogin #MESSAGE player.getName()+" is here!"

As you can see, the **inner class part is $ not a .(dot).**