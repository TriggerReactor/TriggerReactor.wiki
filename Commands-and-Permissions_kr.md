# Commands and Permissions (커맨드 및 권한)

## 커맨드

* **/trg walk {script}** - 새로운 Walk Trigger를 만듭니다.
* **/trg click {script}** - 새로운 Click Trigger를 만듭니다.
* **/trg command {name} {script}** - 새로운 Command Trigger를 만듭니다.
* **/trg inventory {name}** - Inventory Trigger와 관련된 명령을 보여줍니다.
    * **/trg inventory {name} create {size}** - 새로운 Inventory Trigger를 만듭니다. `{size}`는 9, 18, 27, 36, 45, 54 중에서만 가능합니다.
    * **/trg inventory {name} delete** - `{name}`으로 된 Inventory Trigger를 삭제합니다.
    * **/trg inventory {name} item {slot}** - `{slot}`에 현재 들고 있는 아이템을 추가합니다. `{slot}`은 1에서 54의 숫자 중 하나여야 합니다.
    * **/trg inventory {name} open** - 인벤토리를 엽니다.
    * **/trg inventory {name} open** {player} - 인벤토리를 다른 플레이어에게 엽니다.
    * **/trg inventory {name} edit** - 인벤토리를 수정합니다.
* **/trg area** - Area Trigger와 관련된 명령을 보여줍니다.
    * **/trg area toggle** - 구역 설정 모드를 활성화/비활성화합니다.
    * **/trg area {name} create** - 새로운 Area Trigger를 선택한 구역으로 만듭니다.
    * **/trg area {name} delete** - 선택한 Area Trigger를 삭제합니다.
    * **/trg area {name} enter {script}** - 구역에 들어갈 때 입력한 구문을 실행시키도록 합니다.
    * **/trg area {name} exit {script}** - 구역에 나갈 때 입력한 구문을 실행시키도록 합니다.
    * **/trg area {name} sync** - 동기화(*sync*) 모드를 활성화/비활성화합니다.
* **/trg repeat** - Repeating Trigger와 관련된 명령을 보여줍니다..
    * **/trg repeat {name}** - 새로운 Repeat Trigger를 만듭니다.
    * **/trg repeat {name} interval {time}** - 트리거의 반복 주기를 설정합니다. `{time}` 형식은 `#h#m#s` 입니다. (3h30m0s / 50s)
    * **/trg repeat {name} autostart** - 트리거의 자동 시작을 활성화/비활성화합니다.
    * **/trg repeat {name} toggle** - 트리거를 시작하거나 멈춥니다.
    * **/trg repeat {name} pause** - 트리거를 일시 중단하거나 계속합니다.
    * **/trg repeat {name} status** - 트리거의 정보를 확인합니다.
    * **/trg repeat {name} delete** - 트리거를 삭제합니다.
* **/trg custom {event} {name} {script}** - 새로운 Custom Trigger를 만듭니다.
* **/trg synccustom {name}** - 커스텀 트리거의 sync/async 모드를 전환합니다.
* **/trg item** - Item과 관련된 명령을 보여줍니다.
    * **/trg item title {item title}** - 들고 있는 아이템의 이름을 바꿉니다.
    * **/trg item lore add {lore)** - 들고 있는 아이템에 설명(Lore)을 추가합니다.
    * **/trg item lore set {line} {lore}** - 해당 라인의 설명(Lore)을 재설정합니다.
    * **/trg item lore remove {line}** - 해당 라인의 설명(Lore)을 지웁니다.
* **/trg variables {name} {value}** - 전역 변수의 값을 설정합니다. 값을 검색하려면 값을 생략하세요.
* **/trg run {script}** - 입력한 구문을 실행합니다.
* **/trg sudo {name} {script}** - 입력한 구문을 해당 플레이어로 실행합니다.
* **/trg delete {trigger/variable} {name}** - 변수 또는 트리거를 삭제합니다.
* **/trg search** - 현재 청크에서 Click Trigger나 Walk Trigger를 발광석으로 표시합니다.
* [**/trg timings** - 타이밍 관련 명령어를 봅니다](https://github.com/wysohn/TriggerReactor/wiki/Timings_kr)
    * **/trg timings toggle** - 타이밍을 켜거나 끕니다. 기본값은 **꺼짐**입니다.
    * **/trg timings reset** - 현재까지의 타이밍 정보를 모두 초기화합니다.
    * **/trg timings print** - 현재까지의 타이밍 정보를 보여줍니다.
    * **/trg timings print {file}** - 현재까지의 타이밍 정보를 {file}.timings 파일에 저장합니다.
* **/trg saveall** - 모든 구문, 변수, 설정을 저장합니다.
* **/trg reload** - 모든 구문, 변수, 설정을 다시 불러옵니다.

## 프로를 위한 짧은 커맨드

* **trg**: trigger, triggerreactor
    * **walk**: w
    * **click**: c
    * **command**: cmd
    * **inventory**: i
    * **area**: a
    * **repeat**: r
    * **synccustom**: sync
    * **variables**: vars
    * **delete**: del

## Permissions(권한)

* **triggerreactor.admin** - Trigger Reactor의 모든 기능을 다룰 권한입니다.
