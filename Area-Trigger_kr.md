## 새로운 '구역 트리거' 생성하기

_**플레이어가 특정 구역을 들어가거나, 나올 때 구문이 실행됩니다.**_

### 구역 설정하기

'구역 트리거'를 만들기 위해서는, 먼저 구역을 지정해야 합니다.  (추가: 월드에딧의 구역 설정으로도, 이 작업을 수행할 수 있습니다)

구역을 설정하려면, 아래의 명령어를 입력합니다.

    /trg a toggle

위 명령어를 입력하면, 이제 우클릭/좌클릭 으로  구역 모서리 양 끝을 클릭하여 구역을 지정할 수 있습니다(선택방법은 월드에딧과 같습니다).

구역 양 모서리의 끝을 선택할 때 마다, **smallest** 와 **largest**라는 단어가 포함되어 좌표가 나타나는 것을 볼 수 있습니다.  **smallest** 는 두 모서리중 x, y, z 의 좌표값이 가장 작은 모서리를 의미하며, 반대로 **largest**는 두 모서리중 x, y, z 의 좌표값이 가장 큰 모서리를 의미합니다.

### 구역 생성하기

두 모서리 지정이 모두 끝났다면, 다음 명령어를 입력해서 새로운 구역을 생성할 수 있습니다.

    /trg a <구역 이름> create

**(추가: <구역 이름> 은 본인이 원하는 구역 이름(예: spawn, MyArea 등)으로 설정하시면 됩니다)**


### 구역에 트리거 추가하기

트리거를 추가할 때, **구역 입장시 실행**되는 트리거와 **구역을 떠날시 실행**되는 트리거, 두가지 선택지가 있습니다.

트리거를 **구역 입장시 실행**되도록 하려면, 다음 명령어를 입력하세요.

    /trg a <구역 이름> enter #MESSAGE "Welcome!"

트리거를 **구역을 떠날시 실행**되도록 하려면, 다음 명령어를 입력하세요.

    /trg a <구역 이름> exit #MESSAGE "Bye!"


그리고 다른 종류의 트리거와 똑같이, 다음과 같이 입력하여 **인게임 코드 에디터** 로 진입, 다중 라인의 구문을 설정할 수 있습니다.

    /trg a <구역 이름> enter

또는,

    /trg a <구역 이름> exit


## '구역 트리거' 편집하기

**구역에 트리거 추가하기**의 마지막 부분에서 설명한 명령어를 똑같이 입력하여 **인게임 코드 에디터**로 진입하고, 수정할 수 있습니다.

    /trg a <구역 이름> enter

또는,

    /trg a <구역 이름> exit



## '구역 트리거' 삭제하기

'구역 트리거'를 삭제하려면 다음 명령어를 입력하세요.

    /trg a <구역 이름> delete

일단 해당 명령어가 입력되면, **취소할 수 없습니다**. 조심하세요!

## 내부 변수 목록

아래는 '구역 트리거'에서 사용할 수 있는 내부변수 목록입니다. 이 목록에 포함된 변수 외에도  [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables) 에 있는 모든 변수를 사용할 수 있습니다.

|변수 종류|변수 타입|설명|
|:------|:------|:------:|
|event|[PlayerBlockLocationEvent](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/event/PlayerBlockLocationEvent.html)|플레이어의 움직임에 대한 정보를 가집니다.
|player|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/entity/living/player/Player.html)|해당 트리거를 실행시킨 플레이어의 정보를 가집니다.

변수에 대하여 궁금하시다면 [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables) 를 참조하시기 바랍니다.