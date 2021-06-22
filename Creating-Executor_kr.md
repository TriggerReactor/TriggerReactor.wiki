이미 트리거 리엑터 자체에서 제공하는 Executor만으로도 많은 것을 할 수 있습니다. 그러나, 기존에 있는 것은 결국 한정되어 있기 마련입니다. 만약, 기존의 것으로 할 수 없는 것을 해보고 싶을 때, 직접 Executor을 만들어 볼 수도 있습니다. 하지만 조건이 따릅니다. **Executor을 만들기 위해서는, 마인크래프트 플러그인의 기초적 기반인 'Bukkit API'와 프로그래밍 언어인 'JavaScript' 를 잘 다룰 줄 알아야 합니다.**

## 일단 예제를 살펴보며 셜명합니다.

    function MESSAGE(args){
        var str = "";
        for(var i = 0; i < args.length ; i++)
            str += args[i];
        player.sendMessage(ChatColor.translateAlternateColorCodes(Char('&'), str));
        return null;
    }

위 구문은 우리가 가장 많이 사용하는 Executor중 하나인 `#MESSAGE` 의 구문입니다. **여기서 주목할 점은 `function MESSAGE(args)` 부분입니다.** 보시다시피 함수의 이름은 MESSAGE로 정의되어 있으며 이는 우리가 쓰는 Executor의 이름과 같습니다.
즉, **함수의 이름과 파일 이름은 일치해야 합니다 (예를 들어, `MESSAGE.js` 파일의 함수 이름은 `MESSAGE`가 되어야 합니다).**
Executor을 만든 후, `/trg reload`를 입력하기만 하면 변경된 내용을 확인할 수 있습니다.

**(Executor을 저장할 때는 일반적인 트리거와 다르게 구문의 오류를 확인하지 않습니다. 간단한 트리거를 만들어 해당 Executor가 정상적으로 작동하는지 테스트하는 것이 좋습니다.)**

다음으로는 실행자 내부가 어떻게 구성되어 있는지 살펴봅니다.

## 인자값 

'args' 변수에는 트리거를 실행했을 때 제공한 인자값 그대로 가지고 있습니다. 예를 들어 `#MESSAGE "국밥" "다대기"` 가 실행된 경우, MESSAGE 실행자는 args[0]에 "국밥" 을, args[1]에 "다대기" 를 가집니다.


### 인자값 검사 시스템 (3.0.0 부터 지원)

기존의 방식에서는 인자값의 개수, 인자값의 타입 등을 모두 구문 내에서 `if()` 문으로 처리하였습니다. 여러 중첩 조건문이 사용되면서 구문은 필요 이상으로 복잡해졌으며, 이는 Executor을 만들 때, 꽤나 큰 걸림돌이 되었습니다. **하지만 gerzytet의 노력 덕분에, 이러한 수고를 덜게 되었습니다. 그리하여 탄생한 것이 `인자값 검사 시스템` 입니다.** **예제를 살펴보겠습니다.**

    validation={
        "overloads" : [
            [{"type":"string","name":"world"}, //overload == 0
                {"type":"int", "minimum":-999999},
                {"type":"int"},
                {"type":"int"}],
            [{}] //overload == 1
        ]
    }
    function TP(args){
        if(overload == 0){
        } else if(overload == 1){
        }
    }

위 구문에서 "overload" 객체는 2-Dimension (이차원) 배열을 가져야 합니다: 바깥 쪽은 인자에 대한 배열을 가져야 하고, 안쪽은 JavaScript의 객체를 가져야 합니다.

#### JavaScript 객체 목록

|"type"|술어|
|:------|:------|
|"string"||
|"int"|"minimum",""maximum"|

또한, 위 구문에서 볼 수 있듯이, 인자값 검사에서 **가장 중요한 두 변수** 가 있습니다. 바로 **validation** 과 **overload** 입니다.

#### validation

일단 JavaScript 객체 (Executor 또는 Placeholder) 을 만들게 되면, 해당 객체를 포함한 구문을 실행시킬 때, 기능 실행 전 TR 내부의 런타임에서 인자값이 올바르게 입력되었는지 확인하는 과정을 거칩니다.이 과정에서는 validation 내부에 있는 overloads 변수에 들은 인자값의 배열에 대한 정보에 따라서 일치하는 인자 배열(문법적 배열) 가진 객체의 인덱스값을 overload 변수에 저장하게 됩니다. 해당 인덱스 값은 작성할 때 overloads 에서 배열한 순서에 대한 인덱스 값을 따르게 됩니다. 물론 해당 시스템으로 제한한 문법과 일치하는 것이 없을 경우 (이를테면 인자 수가 맞지 않거나, 객체 타입이 맞지 않는 경우)는 validation 자체에서 자동으로 처리합니다. 편리하게도 말이죠.

위에서 제시한 코드를 예를 들어 봅시다. 만약 코드 내에서 #TP `"문자열" 1 2 3` 과 같이 사용한다면 런타임에서 [String, int, int, int] 와 같은 문법 배열로 인식하게 되면서, `overloads` 배열의 0번째 인덱스에 있는 문법 배열과 일치하게 되므로 `overload` 변수에 **0**이 저장되게 됩니다. 또한 `#TP "abc"` 또는 `#TP true` 와 같이 입력하면 `overloads` 의 1번째 인덱스에 있는 문법 배열과 일치하게 됩니다. `[{}]` 라고 표기된 것이 다소 생소할 수도 있지만, 이는 __길이가 1이고 타입은 자유롭다__ 는 것으로, 타입을 지정하지 않으면서 길이만을 판별하는 것(즉, args.length == 1)을 의미하게 됩니다. 따라서 이 경우에는 `overload` 에는 **1**이 저장되게 됩니다.

#### overload

상단에서 언급했듯이, `overload` 변수에는 실행했을 때 판별된 문법 배열의 인덱스 값이 들어가게 됩니다. 이 변수는 코드 내에서 그대로 사용할 수 있습니다.

## 반환 값

일반적으로 Executor에서 null을 반환하면 99% 이상은 잘 작동합니다. 그러나 트리거 실행 자체를 제어하고 싶은 경우, 트리거 리액터 내부적으로 설정된 특정 값을 반환할 수도 있습니다. 이를테면, null 대신 Executor.STOP을 반환하면 Executor 아래에 위치한 모든 코드가 무시되고 트리거가 즉각적으로 종료됩니다. `#STOP` Executor의 트리거 종료 원리가 바로 이 값을 반환하는 것입니다. 단, 이러한 경우를 제외하고는 null 로 반환시키는 것이 정상적인 경로이며, 상기한 두 반환값 이외의 값을 반환할 경우 예기치 못한 오류가 발생할 수 있으므로 시도하지 마십시오. 값을 반환하길 원한다면 커스텀 PlaceHolder 제작을 고려하시기 바랍니다.

**(반환값을 지정하지 않으면 기본값으로 반환됩니다)**

## 버킷 API

Executor은 서버쓰레드에서 실행됩니다. 즉, Executor 자체 내에서는 동시성 문제를 고려하지 않아도 됩니다. Bukkit API도 문제없이 사용할 수 있습니다.

### Bukkit 클래스 접근

버킷 API를 작업할 때 버킷 클래스는 매우 중요한 요소다. 버킷 클래스를 통해 접근할 수 있는 것(스케줄러, 플러그인 관리자 등)이 너무 많다. 그래서 나는 이미 너를 위해 버킷 수업을 완료했다. 네가 해야 할 일은 그냥 코드를 짜는 거야. 예를 들어 CMDOP.js를 예로 들면,

    function CMDOP(args){
        player.setOp(true);
        try{
            Bukkit.dispatchCommand(player, args[0]);
        }finally{
            player.setOp(false);
        }
    
        return null;
    }

어떻게 하면 버킷 클래스에 직접 접근할 수 있는지 아십니까? 아주 간단하죠.

## 일부 미리 정의된 변수

플레이어와 같은 일부 인스턴스가 실행자에게 어떻게 전달되는지 궁금할 수 있다. 정답은 실행 시간에 이미 추출되었다는 것이다. 예를 들어 PlayerCommandPreProcessEvent에는 몇 가지 중요한 변수(플레이어 확실)가 포함되어 있으며 어떻게 액세스해야 하는지 궁금할 수 있다. 어떤 변수를 사용할 수 있는지 확인하는 매우 '쉬운' 방법은 없지만, 클래스에서 정의한 것과 정확히 동일하다. PlayerCommandPreProcessEvent에는 'player'라는 이름의 플레이어 필드가 있으므로 Executor에서는 'player' 변수를 사용하여 이 플레이어 인스턴스에 직접 액세스할 수 있다. 좀 더 조사를 해보면 변수가 더 있을 수 있겠지만, 버킷 클래스나 플레이어 변수가 필요한 것은 거의 다라고 생각한다.

`Executor.class, Bukkit.class, Location.class, ChatColor.class` -- 정적 메서드 액세스용

`plugin` -- 플러그인 인스턴스

이것들은 미리 정의된 4개의 '클래스'이며, 플레이어와 다른 가능한 변수가 버킷 이벤트의 인스턴스 변수다.

## 일부 사전 정의된 방법

- get(String) -- 지정된 키(스트링)로 전역 변수 값 가져오기
- put(String, Object) -- 지정된 키(스트링)를 사용하여 전역 변수를 객체에 설정. 전역 변수인 경우,존재하지 않아, 널 위해 만들어 줄 거야
- has(String) -- 주어진 키(스트링)로 값이 존재하는지 확인한다. 부울 반환.

## 사전 정의되지 않은 클래스 사용

내슈론 자바스크립트 엔진을 사용하지 않은 사람들에게는 자바 클래스를 자바스크립트에서 사용하는 것은 꽤 쉽다. 예를 들어 아이템스택을 인스턴스화하려면 이렇게 하면 된다.

    var ItemStack = Java.type("org.bukkit.inventory.ItemStack");
    var Material = Java.type("org.bukkit.Material");
    var someItem = new ItemStack(Material.DIAMOND);
    
    player.getInventory().addItem(someItem); 

## 실행자 그룹화

10~20개의 실행자에서는 각 실행자가 있는 위치를 찾는 것이 그리 어렵지 않을 수 있다. 그러나 그것이 100개 이상이거나 그 이상이라면, 그들을 묶어 실행자들을 '모듈'로 만드는 것이 좋을지도 모른다. 이렇게 하려면 폴더를 만들고 해당 폴더에 실행자를 넣으십시오. 트리거를 쓸 때 다음과 같다.

    #MYFOLDER:MESSAGE "안녕"

폴더의 내부 폴더?

    #MYFOLDER:MYFOLDERINFOLDER:MESSAGE "안녕"

이것이 다야