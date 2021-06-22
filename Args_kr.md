# args[] 란?
## args[] 의 정의
args[] 는 **string이 여러 개가 모여있는 집합** 으로써, 명령어의 뒤에 오는 인자를 가지고 있습니다. **대체적으로 CommandTrigger에서 사용합니다.**
예를 들어, 만약 당신이 `/hello apple banana gergytet` 라고 입력한다면, args[] 는 "apple"이라는 단어와 "banana", 그리고 "gergytet" 이라는 단어를 포함하는 집합으로 정의됩니다. 이때, 단어는 띄어 씀(Space)를 기준으로 나눠집니다.
__args[]는 커맨드의 이름, 예를 들면 위 명령어에서의 hello와 같은 것은 포함하고 있지 않습니다.__

## 사용법
일반적인 사용법은 `args[index]` 입니다. (알다시피, index는 0부터 시작합니다.)
args[]도 어쨌든 변수의 일종이기 때문에, 지역 변수처럼 사용할 수 있습니다. 단, index값을 부여해주어야 합니다.
예를 들어, 만약 당신이 `/hello chicken` 이라 입력했을 때, `chicken sir` 라고 출력하고 싶다면, 해당 커맨드 트리거 구문을 다음과 같이 적을 수 있습니다:

    #MESSAGE args[0]+" sir"

결론적으로, `/command args[0] args[1] args[2]..... args[N]` 가 args 사용의 기본적 로직(공식)이라고 볼 수 있습니다.

### args[]의 길이 호출
`args.length`를 통해서 args의 길이를 불러올 수 있습니다.
예를 들어, 커맨드 `/try your best`는 'your' 과 'best' 라는 **두 개**의 문자열을 가진 args를 가질 것이고, 즉 arg.length 는 2를 반환할 것입니다.

### 만약 한 커맨드에 입력된 모든 인자들을 합쳐 불러오고 싶다면 어떻게 할까요?
`args[0] + args[1] +....args[N]` 가 방법이라고 생각할 수도 있지만, 아닙니다. 만약 해당 기능을 구현하고 싶다면, [CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html)중 하나인,

    mergeArguments(Collection<String>)

를 사용하여 구현할 수 있습니다. 따라서, 결론적으로, 다음과 같이 입력하여 구현할 수 있습니다:

    mergeArguments(args)

**[]는 이 글에서 Collection이라는 것을 강조하기 위해 사용되었을 뿐, 실질적으로 args 조합 그 자체를 말할 때는 []를 사용하지 않습니다. []는 index를 부여할 때만 사용됩니다.**


### args[] 

**응용방법**

**trg cmd 어드민챗**
**trg cmd 어드민챗 permission op**
**인게임에디터**
**#BROADCAST "&c[어드민]&b $playername : &f"+args[0]**
**save**
**실행**
**/어드민챗 테스트입니다**
**&c[어드민] &bnickname :&f 내용**