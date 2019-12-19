# Commands and Permissions (커맨드 및 권한)

### 바뀐 커맨드

_/trg misc -> /trg item_

## 커맨드

* **/trg walk {script}** - walk trigger를 만듭니다.
* **/trg click {script}** - click trigger를 만듭니다.
* **/trg command {name} {script}** - command trigger를 만듭니다.
* **/trg inventory {name}** - inventory 커맨드를 띄워줍니다.
    * **/trg inventory {name} create {size}** - 새로운  인벤토리 제작. Size(슬롯 갯수)는 9, 18, 27, 36, 45, 54만 가능합니다
    * **/trg inventory {name} delete** - 인벤토리 삭제
    * **/trg inventory {name} item {slot}** - 설정한 슬롯에 들고 있는 아이템을 넣습니다.
    * **/trg inventory {name} open** - 인벤토리를 엽니다.
    * **/trg inventory {name} open** {player} - 인벤토리를 다른 플레이어에게 엽니다.
    * **/trg inventory {name} edit** - 인벤토리를 수정합니다.
* **/trg area** - area trigger 의 커맨드를 띄워줍니다.
    * **/trg area toggle** - 구역 설정이모드가 활성화/비활성화 됩니다.
    * **/trg area {name} create** - 새로운 area trigger 를 선택한 구역에 생성합니다.
    * **/trg area {name} delete** - 선택한 area trigger를 삭제합니다.
    * **/trg area {name} enter {script}** - 구역에 들어갈 때 입력한 구문을 실행시키도록 합니다.
    * **/trg area {name} exit {script}** - 구역에 나갈 때 입력한 구문을 실행시키도록 합니다.
    * **/trg area {name} sync** - SYNC(싱크) 모드를 활성화/비활성화 합니다.
* **/trg repeat** - repeating trigger 커맨드를 띄워줍니다.
    * **/trg repeat {name}** - 새로운 repeat trigger를 만듭니다.
    * **/trg repeat {name} interval {time}** - 트리거의 반복주기를 정합니다. 형식은 #h#m#s 입니다.(3h30m0s / 50s)
    * **/trg repeat {name} autostart** - 트리거의 자동 시작을 활성화/비활성화 합니다.
    * **/trg repeat {name} toggle** - 트리거를 (시작/멈춤)하게 합니다.
    * **/trg repeat {name} pause** - 트리거를 중단/계속 합니다.
    * **/trg repeat {name} status** - 트리거의 정보를 확인합니다.
    * **/trg repeat {name} delete** - 트리거를 삭제합니다.
* **/trg custom {event} {name} {script}** - 새로운 custom trigger를 만듭니다.
* **/trg synccustom {name}** - 커스텀 트리거의 sync/async 모드를 전환합니다.
* **/trg item** - item commands를 보여줍니다.
    * **/trg item title {item title}** - 들고 있는 아이템의 이름을 바꿉니다.
    * **/trg item lore add {lore)** - 들고 있는 아이템에 설명(Lore)을 추가합니다.
    * **/trg item lore set {line} {lore}** - 특정한 라인의 설명(Lore)을 재설정합니다.
    * **/trg item lore remove {line}** - 특정한 라인의 설명(Lore)을 지웁니다.
* **/trg variables {name} {value}** - 전역 변수의 값을 설정합니다. 값을 검색하려면 값을 생략하세요.
* **/trg run {script}** - 입력한 구문을 실행합니다.
* **/trg sudo {name} {script}** - 입력한 구문을 선택 플레이어에게 실행시킵니다.
* **/trg delete {trigger/variable} {name}** - 변수 또는 트리거를 삭제합니다.
* **/trg search** - 현재 청크에서 트리거를 발광석으로 표시합니다. (Click, Walk Trigger)
* [**/trg timings** - 타이밍 관련 명령어를 봅니다](https://github.com/wysohn/TriggerReactor/wiki/Timings_kr)
    * **/trg timings toggle** - 타이밍을 켜고 끕니다. 기본으로 꺼져 있습니다.
    * **/trg timings reset** - 현재까지의 타이밍 정보를 모두 리셋 합니다.
    * **/trg timings print** - 현재까지의 타이밍 정보를 사용자에게 출력합니다.
    * **/trg timings print {file}** - 현재까지의 타이밍 정보를 {file}.timings 파일에 저장합니다.
* **/trg saveall** - 모든 구문, 변수, 설정들을 저장합니다.
* **/trg reload** - 모든 구문, 변수, 설정들을 다시 불러옵니다.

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
