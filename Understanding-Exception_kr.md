## 'Exception' 의 정의
_옥스포드 영문 사전_에 기재되어 있는 **Exception** 의 정의:
    
    사물, 상황 등이 일반적인 상태에 놓여있지 않은 것
    
먼저, 주목해야 할 부분은 __일반적인 상태에 놓여있지 않은__ 입니다. 
이를 프로그래밍의 측면에서 정의한다면, **Exception** 이라는 것은  _**사용자가 작성한 코드에 문제가 있거나 내부적인 요소로 예기치 못한 문제가 발생하여 예측된 실행을 벗어나는 현상**_ 입니다.
즉, 이 문서는 **오류 발생 시, 오류 메시지를 해석하고 오류를 도출하는 법** 을 주로 하여 다룹니다.
## 오류를 도출하는 방법을 배워야 하는 이유?
간단합니다. **오류가 발생했을 때, 만약 그 오류를 해석해내지 못한다면, 해당 구문 오류를 다른 사람의 도움 없이 직접 해결할 수 없는 상황에 놓이게 되며, 이는 구문 작성에 큰 악영향을 미칠 수 있습니다.**
매번 오류가 생길 때마다 디스코드에 물어볼 수는 없잖아요, 그쵸?
## 기본적 형태

    Could not execute this trigger.
      >> Caused by: 
    Could not finish interpretation for [ A부 ]!
      >> Caused by: 
    P at row[ B부 ], col[ C부 ]
      >> Caused by:
    Q부
      >> Caused by:
    R부
      >> Caused by:
    S부
    ........
      >> Caused by:
    N부
    If you are administrator, see console for detail.

---
### A부
**A부**에서는 오류가 난 트리거의 명칭을 출력하게 됩니다.
다른 트리거와 다르게, Walk, Click 트리거는 명칭보다는 정보를 출력합니다.
* **WalkTrigger, ClickTrigger**: label-world@x,y,z
  + label: 사용자가 정의한 라벨
  + world: 해당 트리거가 위치한 월드
  + x,y,z: 해당 트리거가 위치한 X,Y,Z 좌표
* **AreaTrigger, CustomTrigger, InventoryTrigger, NamedTrigger, RepeatTriggers**: 트리거 명칭을 출력

---
### B부
**B부**에서는 해당 오류가 구문 몇 번째 줄에서 발생했는지 표시합니다. 보통 line이라고 하지만, 프로그래밍에 맞는 단어로는 '행'을 나타내는 'row'가 사용됩니다.

예: **`at row[10]~`** 은 10번째 줄(행)에서 오류가 발생했음을 말합니다,

---
### C부
**C부**에서는 해당 오류가 몇 번째 열에서 발생했는지 표시합니다. 'row'가 **세로**라면, 'cal'은 **가로**라고 볼 수 있습니다. 일반적으로 띄어쓰기를 포함하는 열 수 입니다.

예: **`at row[10] col[14]`** 은 제 10행 14열(10번째 줄 14번째 글자)에서 오류가 발생했음을 말합니다.

---

### P부
**P부**에서는 오류의 기본적 정보를 제공합니다.

예: `Error occured while processing Node [type:`**`EXECUTOR`**`, value:`**`'abcd'`**`] at~`

위 예시는 [실행자](https://github.com/TriggerReactor/TriggerReactor/wiki/Executors_kr) 를 실행하는 과정에서 오류가 발생했다는 정보를 가지고 있습니다. 위 오류는 일반적으로 존재하지 않는 `#abcd` 실행자를 구문에 입력했을 대 발생하는 오류입니다.

---

### Q,R,S,.....
P부 다음부터 N부 이전까지 나오는 내용들은 오류 내용을 단계적으로 풀이하여 나타납니다. 오류의 복잡성에 따라 개수는 유동적으로 변할 수 있습니다.

예:

    [P부]
      >> Caused by:
    #POTION encountered error.
      >> Caused by:
    <eval>:18 ReferenceError: "helteltymdere" is not defined
      >> Caused by:
    [N부]

위 예시 오류에서 Q,R 부분에 `#POTION encountered error` 과, `<eval>:18 ReferenceError: "helteltymdere" is not defined` 가 왔습니다. `실행자 encountered error`, 즉 실행자 자체 내부에 오류가 있음을 설명하고, `<eval>:18 ~` 해당 실행자 파일 18번째 줄에 오류가 있음과 어떠한 오류가 있는 설명합니다. 이 오류는 **POTION.js** 파일의 18번째 줄에 임의의 단어인 "helteltymdere" 라는 단어를 입력시켜 얻을 수 있는 오류입니다.

---

### N부 (중요)

**N부**에서는 상단에서 보여준 모든 오류의 핵심적인 요소, 즉 오류 해결에 가장 중요하고 가장 도움이 되는 정보를 출력합니다. 이 부분을 통해 대부분의 오류의 원인을 유추할 수 있으며, 오류의 해결 방법을 세울 수 있습니다.

예:

      >> Caused by:
    No Executor named 'dkfa' found!

위 `No Executor name 'dkfa' found!`는 N부에 위치한 메시지로, 말 그대로 dkfa 라는 이름을 가진 실행자가 존재하지 않는다는 오류를 설명합니다.

So, N part gives most helpful information in most error situation, **HOWEVER**, there's some special case **whose N part explains that something is null.**

## Exception Message related to null value
here's an example:

    Could not execute this trigger.
     >> Caused by:
    Could not finish interpretation for [space]!
     >> Caused by:
    Error occured while processing Node [type: OPERATOR, value: '.'] at row[9], col[14]
     >> Caused by:
    Cannot access [type: CALL, value: 'getType'] at row[9], col[22]! c is null.
    If you are administrator, see console for details.
    
this error occurs when you use `ItemStack#getType()` method with **c**, which has null value.
there's no information about c except for it was null on the line. So it would be a little bit harder to find out why c is null in complex code.

Following code is the one prints the error above:
```java
FOR c = player.getInventory().getContents()
    #MESSAGE c.getType().name()
ENDFOR 
```
**TIP: remember that empty slot represents null, not ItemStack with AIR type.**

## Scarce information on N part
There's also a situation when N part has really small information, such as:
```
Could not execute this trigger.
  >> Caused by:
Could not finish interpretation for [temp]!
  >> Caused by:
Error at row[12], col[11]
  >> Caused by:
Function [type: CALL, value: 'getType'] at row[12], col[11] does not exist or parameter types not match.
  >> Caused by:
getType()
If you are administrator, see console for details.
```
You can see that N part has `getType()` only. this means **you cannot use N part as most informative part of the error message.**

In this case, you should read **P,Q,R,S,...** because one of them would act just like N part. For the example above, the  Q part has most of information through those parts in the message.

Following command is the one prints the error above:
```java
/trg run #BROADCAST event.getType()
```
**TIP: you would get similar error when you use method which does not exist on the instances method list.** 
 
## Frequently appearing N part contents
### Using method on null instance

    Could not execute this trigger.
     >> Caused by:
    Could not finish interpretation for [Trigger]!
     >> Caused by:
    Error occured while processing Node [type: OPERATOR, value: '.'] at row[9], col[14]
     >> Caused by:
    Cannot access [type: CALL, value: 'getType'] at row[9], col[22]! item is null.
    If you are administrator, see console for details.
    
How to solve: **the variable is null, so check the variable is null and make it not null so that the method can work.**

---

### Using inappropriate parameter on method
```
Could not execute this trigger.
  >> Caused by:
Could not finish interpretation for [Trigger]!
  >> Caused by:
Function [type: OBJECT, value: 'spawnParticle'] at row[6], col[13] does not exist or parameter types not match.
If you are administrator, see console for details.
```
How to solve: **the method cannot be used to the instance. Make sure you have right information about the instance you used.**