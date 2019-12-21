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

위 구문에서 "overload" 객체는 2-Dimension 배열을 가져야 합니다: 바깥 쪽은 배열을 가져야 하고, 안쪽은 JavaScript의 객체를 가져야 합니다.

#### JavaScript 객체 목록

|"type"|술어|
|:------|:------|
|"string"||
|"int"|"minimum",""maximum"|

또한, 위 구문에서 볼 수 있듯이, 인자값 검사에서 **가장 중요한 두 변수** 가 있습니다. 바로 **validation** 과 **overload** 입니다.

#### validation

It's quite obvious what it does. Once you create a javascript object with the appropriate format, it will be read by TR runtime, and the `args` will be checked accordingly right before the Executor will be invoked. Then, according to the order of arguments, it will set the `overload` variable with the same index as to where you put your argument definition for the `validation` variable. Of course, we do not have to worry about the arguments that are not matching the length or invalid type being passed to it since it will be all handled by the validator itself! How convenient.

Above code, for example, the `overload` will be 0 if the input argument is in form of [String, int, int, int] and will be 1 if the input argument is in form of [Anything]. For the second argument validator, because the "type" is not specified for the second argument validator, it only checks the size of the argument (which is equivalent to args.length == 1), not the type.

#### overload

As already mentioned, overload is just a variable containing an integer which corresponds to the index of argument-validation definition you have provided for the 'validation' variable.

## 반환 값

일반적으로 null을 반환하면 모든 시간이 99 % 작동합니다. 그러나 트리거의 실행 단계를 구체적으로 제어하려는 경우 일부 반환 값이 있습니다. null 대신 Executor.STOP을 반환하면 실행자 아래의 모든 코드가 무시되고 트리거가 즉시 종료됩니다. 이것이 바로 #STOP 실행자이고 트리거를 중지시키는 방법입니다. 그러나 대부분의 경우 null을 반환하므로 정상적인 작동을 나타냅니다. Executor.STOP 또는 null 이외의 다른 것을 반환하면 정의되지 않은 동작이 발생하고 결코 유용하지 않습니다. 정보를 트리거로 반환하려면 대신 사용자 지정 자리 표시자를 만듭니다.

**(반환값을 지정하지 않으면 기본값으로 반환됨)**

## 버킷 API

실행자는 버킷의 쓰레드에서 작동한다. 이것은 두통을 일으키는 동시성 문제에 대해 걱정할 필요가 없다는 것을 의미한다. 버킷 API만 사용해도 걱정할 것 없다.

### 버킷 클래스 액세스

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