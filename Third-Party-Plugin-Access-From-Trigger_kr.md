## 플러그인 존재여부 확인 및 사용

### 제 3자 플러그인 불러오기

만약 불러오고 싶은 플러그인의 정확한 이름을 알고 있다면, 다음 구문을 트리거에 추가함으로써 불러올 수 있습니다.

    변수이름 = plugin("<플러그인 이름>")

변수이름은 본인이 원하는 어느것이던지 설정 가능합니다. [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables_kr) 의 **지역변수** 를 참고해주세요.

**예:**

    ess = plugin("Essentials")

위 구문은 Essentials 플러그인 자체를 ess라는 지역변수에 저장합니다. 

### 적합성 확인하기

불러온 플러그인을 사용하려면, 먼저 적합성을 체크해주셔야 합니다. 여기서 적합성 확인이란, `plugin()` 내부에 있는 플러그인 이름을 가진 플러그인이 실제로 존재하며, 트리거로 불러와 졌는지를 체크하는 과정을 말합니다.

    IF 변수이름
        <플러그인으로 실행할 구문들 작성>
    ENDIF
    
위에서 볼 수 있듯이 `IF 변수이름` 이 바로 적합성 검사입니다. 즉 `plugin()` 으로 플러그인을 불러오려고 시도하면, 적합성 검사를 하여 검사 결과를 해당 변수에 담습니다. 따라서 변수 그 자체로써는 `<boolean>` 형식의 값을 가지게 되며 적합성 검사에서 통과하면 true를 가지고, 통과하지 못하면 false를 가지게 됩니다.


**예:** 

    IF ess
        <에센셜로 실행할 구문들 작성>
    ENDIF

위 구문에서는 에센셜에 대해서 적합성 검사를 하였습니다.

### 플러그인 사용하기

플러그인 API에서 지원하는 공개적 메소드(Public Method)는 자바와 같이 .(점) 으로 사용할 수 있습니다. 

**예:**

    IF ess
        {$playername+".geoloc"} = ess.getUser($playername).getGeoLocation()
    ENDIF
    
위 구문은 `{<플레이어 이름>.getloc}` 에 유저의 실제 접속 위치(대한민국 서울, 일본 도쿄 등)를 저장합니다.

### If other plug ins use static method for API

You can use IMPORT statement which is newly added since 2.1.0

Though, you still have to check if the plugin is available

    IF tt
        IMPORT some.full.class.name.SomeClass
        SomeClass.somemethod()
    ENDIF

or if you have to pass arguments

    IF tt
        IMPORT some.full.class.name.SomeClass
        SomeClass.somemethod(1, 3, 4, "hoho")
    ENDIF