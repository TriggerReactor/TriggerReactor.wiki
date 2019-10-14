Translation will be started.


_**구문이 설정된 일정한 간격(interval) 을 가지고 반복적으로 실행되도록 합니다.**_

Repeat Trigger는 정해진 간격(interval) 을 가지고 어떠한 구문을 실행하는 트리거입니다. 이 트리거는 인게임에서 시작, 종료할 수 있으며, 일시정지, 재개 역시 인게임에서 조작할 수 있습니다.

## 새로운 Repeat Trigger 생성하기

기본적인 명령어는 아래와 같습니다:

    /trg r <이름>

다른 종류의 트리거와 다르게, Repeat 트리거에서는 one-line command, 즉, 인게임 에디터로 진입하지 않고 커맨드에서 한 줄로 구문을 입력하는 방식이 작동하지 않습니다. 

예를 들어,

    /trg r MyRepeat

위 명령어는 MyRepeat이라는 이름을 가진 Repeat Trigger을 생성하기 위해 In-Game Editor로 진입합니다.

### 트리거 가동 형태

인벤토리 트리거와 같이, Repeat Trigger에는 'trigger' 라는 내부 변수가 존재합니다. 이 변수는 현재 해당 Repeat Trigger 실행이 어떠한 환경에서 실행되었는지에 개한 정보를 담고 있습니다.

예를 들어,

    IF trigger == "init"
        mymessage = "이건 메시지 입니다."
    ENDIF

위 mymessage 변수는 해당 Repeat Trigger가 맨 처음 실행될 때, 즉 /trg r <name> toggle 로 해당 트리거의 반복을 시작했을 때나 서버레서 플러그인이 로드될 때, 그리고 또/trg reload를 통한 리로드가 시행됐을 때 시행됩니다.

아무튼, Repeat Trigger 내 에서는 반복이 실행되는 동안은 지역 변수가 유지되고 공유되기 때문에, init에서 필요한 변수를 초기화하는 것을 추천합니다.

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


## 실행 간격 설정하기 

Repeat Trigger을 처음 생성했을 때, 여러 설정은 기본값을 가지고 있습니다. 

다음 명령어를 통해 트리거의 설정및 반복 상태 등을 확인할 수 있습니다:

    /trg r <이름> status


또한 일반적으로, 다음 명령어를 통해 실행 간격을 설정할 수 있습니다:

    /trg r MyRepeat interval <시간설정 포맷>

### 시간설정 포맷

시간 설정 포맷은 시간(hour), 분(minute), 그리고 초(second) 값을 모두 한 번에 나타내는 포맷으로, 특정 량의 시간을 나타내는 데에 사용합니다. CoreProtect 플러그인을 사용해봤다면 비슷함을 알 수 있지만, 사용해보지 않았다면 사용 방법을 아래에서 기술하도록 하겠습니다. 

In the Time Format string, you first have a number and a character right next to it. The number represents the value, and the character represents unit. For example, 1h represents one hour, 30m represents 30 minutes, and so on.

For example,

    /trg r MyRepeat interval 100h30m20s

This will set the MyRepeat to execute every 100 hours, 30 minutes, and 20 seconds. 

However, if you have two values with same unit, they will add up to one value. For example,

    /trg r MyRepeat interval 80s90s

This will be add up to 170 seconds.

## Editing Repeat Trigger

Simply use the command you used for creating repeating trigger.

For example

    /trg r MyRepeat

## Start Automatically

Usually, people who make the repetition want them to start automatically on server start up, and doing so is not too hard. Just use the following command:

    /trg r MyRepeat autostart

This will let the trigger to automatically start itself whenever the plugin load and /trg reload command has used. For /trg reload command, it will first terminate the previous repetition, and create new repetition again.

## Manually Start/Stop Repeat Trigger

Using following command can toggle between Start/Stop status

    /trg r MyRepeat toggle

This will completely shutting down or fresh start the repetition task; this means "init" and "stop" will be used alongside the "repeat"

## Pause/Un-pause Repeat Trigger

Sometimes, you want to just pause the repetition for some reason, not completely shutting down the task. To do so, you can simply pause the Repeat Trigger.

    /trg r MyRepeat pause

Unlike Start/Stop, it doesn't terminate the repetition, but it just pauses it until you use the same command again to restart the Repeating Trigger from where it was paused.

## Deleting Repeat Trigger

Simply use following command:

    /trg r MyRepeat delete

## Internal Variables

This is a list of the internal variables you can use in your repeat triggers. You can also use all [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables).

|Variable|Data Type|Description|
|:------|:------|:------:|
|trigger|String|Indicates what event activated this trigger. (init, repeat, and stop)|

To learn more about variables, see [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables)
