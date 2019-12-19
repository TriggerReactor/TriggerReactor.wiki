# 타이밍이 무엇인가요?
타이밍은 서버 튜닝을 위해 중요한 정보를 제공합니다. 예를들어 스피갓의 /timings 명령어 등이 있는데 이 정보 안에서의 TriggerReactor는 정보가 제대로 나오지 않습니다. 왜냐하면 TriggerReactor는 서버 스레드가 아닌 독자적인 스레드를 사용 하기 때문에 이 서버에서 제공하는 자체적인 timings에서는 제대로된 정보가 나오지 않습니다. 그래서 3.0.0 에서는 `/trg timings` 로 이 숨겨진 정보를 볼 수 있게 되었습니다. 명령어에 대한 간략한 정보는 [Commands and Permissions](https://github.com/wysohn/TriggerReactor/wiki/Commands-and-Permissions_kr). 에서 찾아 볼 수 있습니다.

# 어떻게 읽어야 하나요?

먼저 `/trg timings toggle` 명령어로 타이밍이 켜져있는지 확인하세요. 켜져 있다면 조금 텀을 두고 기다려서 충분히 정보가 모이기를 기다립시다.

충분히 기다린 것 같다면 `/trg timings print` 명령어를 치세요. 밑의 결과와 비슷한것이 나옵니다:

---
```
 > Root[1] -- (total: 10186ms, count: 102, avg: 99.86ms)
   > CommandTrigger[1] -- (total: 10186ms, count: 102, avg: 99.86ms)
     > temp[2] -- (total: 10186ms, count: 102, avg: 99.86ms)
       > Code Interpretation -- (total: 4982ms, count: 1, avg: 4982ms)
       > Executors[1] -- (total: 221ms, count: 100, avg: 2.21ms)
         > #MESSAGE -- (total: 221ms, count: 100, avg: 2.21ms)  !!MainThread
```
---
한줄한줄 살펴봅시다.

### `Root[1] -- (total: 10186ms, count: 102, avg: 99.86ms)`
이 줄은 항상 등장할탠데 이 Root가 TriggerReactor 플러그인의 실행시간의 총 합을 나타내기 때문입니다. **하지만 이 값이 높다고 해서 서버에 무리가 가는것이 아닙니다!** 이 값은 서버 스레드와 독자 스레드에서의 실행시간을 총 합한 것 이기 때문에 이 값이 높다고 서버가 렉이 걸리는 것이 아닙니다.

직관적으로 영어를 해석해보자면 **total 은 모든 트리거 실행에 걸린 시간의 합**이고 **count 는 이 트리거들이 몇번 실행되었는지의 합**, 그리고 **avg 는 이 total 을 count 로 나눈 값** 입니다.

위의 경우, 평균적으로 TriggerReactor가 100ms 정도의 CPU 시간을 서버 스레드 혹은 독자 스레드에서 소비했다고 볼 수 있습니다.

`Root` 옆에있는 숫자는 이 트리의 아래로 몇개의 항목이 있는지 나타냅니다.

### `CommandTrigger[1] -- (total: 10186ms, count: 102, avg: 99.86ms)` 
##### `temp[2] -- (total: 10186ms, count: 102, avg: 99.86ms)`

Root의 바로 아래있는 값들은 각종 Trigger들의 종류를 나타입니다. 제가 테스트한 서버에는 temp 라는 CommandTrigger 단 하나만이 존재 하기 때문에 위 처럼 나오게 됩니다.

### `Code Interpretation -- (total: 4982ms, count: 1, avg: 4982ms)`

Code Interpretation 은 트리거에 작성된 코드를 모두 실행하는데 걸린 시간을 말합니다. **다시 말씀드리지만 이 숫자에 속지마세요!** TriggerReactor의 timings 명령어는 매우 단순하게 되어있습니다. 단순하다는 뜻은 이 값이 정말 단순하게 [트리거 작동 종료 시간 - 트리거 작동 시작 시간] 을 나타내기 때문에 만약 코드 내에서 뭔가 시간이 오래걸리는 작업이 있다면 트리거 역시 다음 작업을 실행하기전에 그 작업이 끝나기를 기다려야 합니다. 그렇기때문에 현재 작업이 오래 걸린다면 Code Interpretation 의 값 또한 증가 하게 됩니다.

예를들어, Executor 와 Placeholder 를 각각 실행 할때 1틱 만큼의 시간을 서버 스레드에서 보내게 되는데 TriggerReactor가 이 Executor 와 Placeholder를 1틱당 한번씩만 실행 하기 때문에 개별적으로 1틱씩 대기 해야 합니다. 그리고 스피갓 기준으로 1틱은 50ms 가 걸리기 때문에 만약 Executor를 10번 실행한다고 하면 총 500ms 가 걸리게 됩니다! 밑의 설명을 보면 왜 Code Interpretation 이 약 5000ms가 걸렸는지 알게 될 수 있을겁니다.

### `Executors[1] -- (total: 221ms, count: 100, avg: 2.21ms)`

여기에는 몇개의 Executor가 얼마만큼 사용되었는지 나타납니다. 보시는 것 처럼 Executor는 단 하나만 존재하고 또 100번이 실행이 되었다고 나오는데요 **이제 왜 Code Interpretation 이 50ms*100** 만큼 걸렸는지 아시게 되셨을겁니다.

### `#MESSAGE -- (total: 221ms, count: 100, avg: 2.21ms)  !!MainThread`

이 부분애서는 실제로 어떤 Executor가 이용되었는지 개별적으로 볼 수 있습니다. #MESSAGE 가 총 100번 실행 되는데 평균적으로 2.21ms 정도를 사용 한 것으로 나옵니다. 

**!!MainThread 부분을 주목 해 주세요**. 이는 이 작업이 서버 스레드에서 실행 되었다는것을 나타냅니다! 서버 스레드에서 너무 많은 시간을 보내면 서버 크래쉬가 발생 할 수 있기 때문에 이 부분을 항상 눈여겨 보아야 합니다. 위에서 말했다시피 서버의 1틱은 50ms 정도이기 때문에 모든 작업의 합이 50ms 를 넘는다면 서버의 TPS가 떨어지게 됩니다. 하지만 만약 이 값이 50ms 가 넘었다고 하더라도 TriggerReactor 때문이라고 보기는 어렵습니다. 왜냐하면 스피갓등의 서버는 싱글 스레드를 사용 하기 때문에 서버의 자원 (몹, AI, 청크 생성, 패킷, 다른 플러그인) 등이 이 50ms 의 실행시간 내에 모든것을 실행 완료 해야 하므로 이중 다른 하나라도 문제가 있다면 Trigger의 실행 시간 또한 올라가게 됩니다.

# 특수한 경우

몇몇 특별한 경우 실행시간이 무한대로 늘어 날 수 있는데 InventoryTrigger 가 그 예제중 하나입니다.

예를들어 InventoryTrigger 의 응용방법중 하나가 멀티스레딩을 이용한 GUI 애니메이션의 구현인데 (예. 하이픽셀의 메뉴) 이것을 할때 우리가 WHILE문을 사용하게 됩니다. 아시다시피 /trg timings 는 [트리거 작동 종료 시간 - 트리거 작동 시작 시간] 을 실행 시간으로 기록 하기 때문에 만약 플레이어가 GUI를 열고 있는 중이고 또 WHILE 문이 계속 실행중이라면 이 `트리거 작동 종료 시간` 이 무한대로 늘어나게 됩니다. 그러니 만약 이런 특수한 케이스가 발생하더라도 속지 마세요!

---

이상으로 타이밍에 관한 설명이었습니다. 서버 개발에 도움이 되었기를 바랍니다!