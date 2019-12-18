Translation will be started.


_**구문이 설정된 일정한 간격(interval) 을 가지고 반복적으로 실행되도록 합니다.**_

Repeat Trigger는 정해진 간격(interval) 을 가지고 어떠한 구문을 실행하는 트리거입니다. 이 트리거는 인게임에서 시작, 종료할 수 있으며, 일시정지, 재개 역시 인게임에서 조작할 수 있습니다.

## 새로운 Repeating Trigger 생성

기본적인 명령어는 아래와 같습니다:

    /trg r <이름>

다른 종류의 트리거와 다르게, Repeating 트리거에서는 one-line command, 즉, 인게임 에디터로 진입하지 않고 커맨드에서 한 줄로 구문을 입력하는 방식이 작동하지 않습니다. 

예를 들어,

    /trg r MyRepeat

위 명령어는 MyRepeat이라는 이름을 가진 Repeating Trigger을 생성하기 위해 In-Game Editor로 진입합니다.

### 트리거 가동 형태

인벤토리 트리거와 같이, Repeating Trigger에는 'trigger' 라는 내부 변수가 존재합니다. 이 변수는 현재 해당 Repeating Trigger 실행이 어떠한 환경에서 실행되었는지에 개한 정보를 담고 있습니다.

예를 들어,

    IF trigger == "init"
        mymessage = "이건 메시지 입니다."
    ENDIF

위 mymessage 변수는 해당 Repeating Trigger가 맨 처음 실행될 때, 즉 /trg r <name> toggle 로 해당 트리거의 반복을 시작했을 때나 서버레서 플러그인이 로드될 때, 그리고 또/trg reload를 통한 리로드가 시행됐을 때 시행됩니다.

아무튼, Repeating Trigger 내 에서는 반복이 실행되는 동안은 지역 변수가 유지되고 공유되기 때문에, init에서 필요한 변수를 초기화하는 것을 추천합니다.

또한, 처음 실행 이후에 반복되면서 실행되는 구문은 'trigger' 내부변수에 "repeat" 가 저장되어 실행되며, 반복을 종료할 때 실행되는 구문에서는 'trigger' 내부 변수에 "stop" 이 저장되어 실행됩니다:

    IF trigger == "init"
        mymessage = "이건 메시지 입니다."
    ENDIF
    IF trigger == "repeat"
        #BROADCASE mymessage
    ENDIF
    IF trigger == "stop"
        #LOG "반복 종료"
    ENDIF


## 실행 간격 설정

Repeating Trigger을 처음 생성했을 때, 여러 설정은 기본값을 가지고 있습니다. 

다음 명령어를 통해 트리거의 설정및 반복 상태 등을 확인할 수 있습니다:

    /trg r <이름> status


또한 일반적으로, 다음 명령어를 통해 실행 간격을 설정할 수 있습니다:

    /trg r MyRepeat interval <시간설정 포맷>

### 시간설정 포맷

시간 설정 포맷은 시간(hour), 분(minute), 그리고 초(second) 값을 모두 한 번에 나타내는 포맷으로, 특정 량의 시간을 나타내는 데에 사용합니다. CoreProtect 플러그인을 사용해봤다면 비슷함을 알 수 있지만, 사용해보지 않았다면 사용 방법을 아래에서 기술하도록 하겠습니다. 

시간 설정 포맷을 설정할 때에는 무조건 숫자 뒤에 바로 문자가 와야 합니다. 이때 숫자는 해당  단위의 값을 나타내며, 문자는 단위를 나타냅니다. 예를 들어, 1h는 한 시간을 나타내며, 30m는 30분을 나타냅니다.

예를 들어,

    /trg r MyRepeat interval 100h30m20s

위 명령어는 MyRepeat 트리거의 실행 간격을 100시간 30분 20초로 설정합니다.

***
### _**3.1.0에서 업데이트될 사항**_
3.1.0 부터는, 시간 설정 포맷에서 'tick(s)' 단위도 지원합니다. 1초는 20 ticks이며, 1 tick은 1/20 초 입니다.
여느 시간 설정 포맷의 단위와 같이, 수 뒤에 `t`를 붙여 사용할 수 있습니다. 예) `10h30m4s17t`
***

그러나, 만약 같은 단위의 값이 여러 개 포함되어 있을 경우, 합산되어 적용됩니다.
이를테면,

    /trg r MyRepeat interval 80s90s

위 명령어는 MyRepeat 트리거의 실행 간격을 170초로 설정합니다.

## Repeat Trigger 수정

특정 Repeat Trigger을 수정하려면, 해당 트리거를 생성했을 때 입력했던 커맨드를 똑같이 입력하면 됩니다.

예를 들어,

    /trg r MyRepeat

위 명령어는 MyRepeat 트리거를 수정하기 위해 In-Game Editor모드로 진입합니다.

## 자동 시작 설정

보통, Repeat Trigger을 통해 반복을 생성하는 사용자는 서버 로드 시 자동적으로 반복이 시작되는 걸 원하는 경우가 많습니다. Repeat Trigger에서 이를 설정하기는 그리 어렵지 않습니다.

예를 들어,

    /trg r MyRepeat autostart

위 명령어는 MyRepeat 트리거를 서버 로드 시에 자동적으로 반복을 시작하도록 시작합니다. 이때, 서버 로드 시가 아니라도 /trg reload 명령어를 통한 트리거 리로드시에는 서버 로드로 간주하여 기존 반복을 종료 후에 자동 재시작됩니다.

## 수동으로 특정 Repeat Trigger의 반복을 시작/종료

예를 들어,

    /trg r MyRepeat toggle

위 명령어는 MyRepeat 트리거의 반복을 시작 또는 종료합니다. 반복이 진행 중인 경우에는 반복을 멈추고, 반복이 진행 중이지 않은 경우에는 반복을 시작합니다. 이때, 트리거의 "init" 부분과 "stop"부분이 "repeat" 부분과 나란히 실행됩니다.

## 특정 Repeat Trigger 일시정지/재개

가끔, 해당 반복을 종료시키지 않고 단지 일시적인 정지를 하고 싶은 경우가 있습니다. 이런 경우에는 다음 기능을 사용할 수 있습니다.

예를 들어,

    /trg r MyRepeat pause

위 명령어는 MyRepeat 트리거를 일시 정지 시킵니다. 또한 정지시킨 상태에서 위 명령어를 입력하면 재개됩니다.
`/trg MyRepeat toggle` 명령어와는 다르게, 해당 반복을 종료시키지 `/trg MyRepeat pause` 명령어를 통한 사용자의 재개 요청이 있을 때까지 반복을 일시 정지합니다.
## Repeat Trigger 삭제

에를 들어, 

    /trg r MyRepeat delete

위 명령어는 MyRepeat 트리거를 삭제합니다.
 
## 내부 변수 목록

아래에 기술된 것은 Repeat Trigger 내에서 에약되어 있는 내부 변수 목록입니다. 또한 [트리거 연동 플러그인 내부변수 목록](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables)  에서 기술된 변수 역시 사용 가능합니다.

|변수명|값 타입|설명|
|:------|:------|:------:|
|trigger|문자열|해당 실행이 어떠한 환경(반복 시작, 반복 중, 반복 종료)에서 실행되었는지 문자열로 반환합니다.(init, repeat, 그리고 stop 등을 반환합니다.)|

변수에 대한 더 많은 정보는 [Variables_kr](https://github.com/wysohn/TriggerReactor/wiki/Variables_kr) 을 참조하시기 바랍니다.
