## 각종 트리거
이제 TR의 부분부분에 대해 알게 되었으니 다음은 각종 Trigger에 대해 알아봅시다. Trigger를 생성 함과 동시에 **스크립트를 짜야 합니다**

#### **입문** (한글 번역 지원)
- [Click/Walk](https://github.com/wysohn/TriggerReactor/wiki/Click-and-Walk-Triggers_kr) : 플레이어가 블록을 클릭하거나 블록 위를 걷는 경우 발동하는 트리거 입니다.
- [Command](https://github.com/wysohn/TriggerReactor/wiki/Command-Trigger_kr) : 플레이어가 명령어를 입력하는 경우 발동 하는 트리거 입니다.
#### **중급** (한글 번역 지원)
- [Area](https://github.com/wysohn/TriggerReactor/wiki/Area-Trigger_kr) : 플레이어가 설정된 지역에 들어가거나 나갈 때 발동 됩니다.
- [Named](https://github.com/wysohn/TriggerReactor/wiki/Named-Trigger_kr) : 이 트리거는 #CALL Executor로만 사용 가능 합니다. 즉 다른 트리거에서 발동 해야지 발동되는 트리거 입니다.
#### **고급** (Repeat 트리거 외 한글 번역 지원)
- [Custom](https://github.com/wysohn/TriggerReactor/wiki/CustomTrigger_kr) : 아무 종류의 이벤트(버킷 이벤트나 다른 플러그인의 이벤트) 가 발생 시 작동합니다. 
- [Inventory](https://github.com/wysohn/TriggerReactor/wiki/Inventory-Trigger_kr) : 인벤토리가 열리거나 인벤토리 내 아이템을 클릭 하거나 또는 인벤토리가 닫힐 때 작동합니다. 일종의 GUI입니다.
- [Repeating](https://github.com/wysohn/TriggerReactor/wiki/Repeating-Trigger_kr) : 일정 주기로 반복해서 작동되는 트리거 입니다.

## 트리거 정리

일부 트리거의 경우 폴더에 넣어서 관리 할 수 있습니다. 예) TriggerReactor/ClickTrigger/myfolder/world@1,2,3.trg

* Click/Walk 트리거
  * .trg 파일을 잘라낸 후 새로 만든 폴더 안에 붙여넣으세요. 플러그인이 자동으로 폴더내에 들어가서 .trg 파일을 찾아 낼 것 입니다.
  * 만약 두개 혹은 많은 .trg 파일이 정확히 같은 이름을 가진 경우 제일 첫번째로 찾은 .trg 파일이 사용되고 또 이에 대한 에러 메시지가 콘솔에 나옵니다.
* Named 트리거
  * [Wiki](https://github.com/wysohn/TriggerReactor/wiki/Named-Trigger_kr) 를 참고
* 다른 트리거
  * 곧 추가 될 예정입니다.