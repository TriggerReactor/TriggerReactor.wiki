서버에 새로운 명령어를 추가 합니다. (이미 있는 명령어와 겹치는경우 트리거로 생성된 명령어가 우선적으로 처리됩니다.)

## 생성

아래의 명령어를 입력하세요:

    /trg cmd <새명령어> <스크립트>

예제:

    /trg cmd hi #MESSAGE "Hi"

생성이 되었다면 `/hi` 라는 명령어를 게임내에서 실행 해서 확인 해 보세요.

## 수정

그냥 생성시에 사용한 명령어를 그대로 치면 됩니다. (<스크립트> 부분은 없어도 상관없으나 있는경우 무시됩니다)

예를들어 방금 생성한 hi 트리거를 수정하려면:

    /trg cmd hi

또한 CommandTrigger폴더 안에서 해당 스크립트를 찾아서 수정 하신 뒤 `/trigger reload` 명령어를 이용해도 됩니다.
삭제하려면 `/trigger delete cmd hi` 나 폴더 에서 삭제 후 리로드 하시면 됩니다.

## 탭 완성

(Coming soon)


## 내부 변수

command 트리거 내에서 사용 가능한 내부 변수 목록입니다. 또한 [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables) 에 있는 내부 변수 들 역시 사용 가능합니다.

|변수|타입|설명|
|:------|:------|:------:|
|event|[PlayerCommandPreprocessEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerCommandPreprocessEvent.html)|해당 트리거를 작동시킨 이벤트 입니다.
|player|[Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html)|트리거를 작동시킨 플레이어
|command|String|명령어 이름 입니다.|
|args|Array\<String>|명령어 뒤의 인자값 입니다. `args[0]` 가 첫번째, `args[1]` 가 두번째, ...|
|argslength|Number|인자값의 수 입니다. `args.length` 와 같습니다.|

변수가 뭔지 잘 모른다면 [변수](https://github.com/wysohn/TriggerReactor/wiki/Variables_kr)