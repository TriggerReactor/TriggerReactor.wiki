### 플레이어
|플레이스홀더|유형|비고|
|:------|:------|:------|
|$playername|문자열|플레이어 이름
|$playeruuid|문자열|플레이어 UUID
|$ip|문자열|플레이어 IP|
|$gamemode|문자열|서바이벌, 크리에이티브, 어드벤쳐, 관전자|
$health|숫자 
|$maxhealth|숫자 
$food|숫자 
$air|숫자 
|$exp|숫자 
|$explevel|숫자 
|$isop|불리언 
$isflying|불리언|플레이어의 플라이 활성화 여부를 구합니다.|
|$issprinting|불리언 
|$isburning|불리언 
|$issneaking|불리언 
|$haseffect : {문자열}|불리언|`IF $haseffect : "LUCK"`[효과 타입] (https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)
|$emptyslot|숫자|인벤토리의 빈 슬롯 인덱스를 가져옵니다. 인벤토리가 가득 찼으면 -1
|$emptyslots|숫자|인벤토리의 빈 슬롯 수를 구합니다.

### 위치
|플레이스홀더|유형|비고|
|:------|:------|:------|
|$playerloc|문자열|예제 출력)`월드 @ 100,10,100`
|$playerlocexact|문자열|예제 출력)`월드 @ 100.5,10.34,233.55`
|$x|숫자|블록 좌표. _ 소수점이 없습니다. _
|$y|숫자|블록 좌표. _ 소수점이 없습니다. _
|$z|숫자|블록 좌표. _ 소수점이 없습니다. _
|$biome|문자열|바이옴 

### 세계
|플레이스홀더|유형|비고
|:------|:------|:------
$시간|숫자 
|$worldname|문자열|월드이름

### 서버
|플레이스홀더|유형|비고
|:------|:------|:------
|$onlineplayers|숫자
|$tps|숫자|0 ~ 20.0

### 아이템
|플레이스홀더|유형|비고
|:------|:------|:------
|$helditemname|String|들고 있는 아이템의 재료 이름
$helditemdisplayname|String|들고 있는 아이템 표시 이름 (존재하는 경우)
|$helditemid|숫자|들고 있는 아이템 ID
|$helditemlore : {숫자}|문자열|`IF $helditemlore : 0 == "+100 damage"`
|$helditemhasenchant : {String}|불리언|`IF $helditemhasenchant : "LUCK"`
|$helditemhasenchant : {String} : {숫자}|불리언|`IF $helditemhasenchant : "LUCK": 1`

* 1 달러 미만의 $helditemhasenchant는 무시됩니다.

### Vault
|플레이스홀더|유형|비고
|:------|:------|:------
|$group|String|사용 권한 그룹. ** Vault가 필요합니다. **
|$haspermission : {String}|불리언|`IF $haspermission : "some.per.mission"`
|$money|숫자|`#MESSAGE "당신은"+ $money + "dollars!"`
|$prefix|문자열 
|$suffix|문자열 

### MySQL
|플레이스홀더|유형|비고
|:------|:------|:------
|$mysql : {String}|* 의존|제공된 키와 관련된 mysql의 값을 얻는다.

* 평가 된 값 유형은 [#MYSQL] (https://github.com/wysohn/TriggerReactor/wiki/Executors#mysql-mysql-myvalue-hoho) 실행자를 사용하여 입력 한 값에 따라 달라질 수 있습니다.

* 고급 사용자 :
    * TR이 풀링 된 연결을 사용하더라도 항상 비동기 트리거에서만 MYSQL 연산을 사용하는 것이 가장 좋습니다.

### 기타
|플레이스홀더|유형|비고
|:------|:------|:------
|$random : {숫자}|숫자|`#MESSAGE "0에서 5까지 :"+ $random : 6` 
|$random : {숫자}|숫자|`#MESSAGE "1에서 6까지 :"+ $ramdon : 1 : 7` 
|$currenttimeseconds|숫자|시간 (1970 년 1 월 1 일 이후 경과 된 시간)을 초 단위로 가져옵니다.
-----------------------------------

## 추가 예정

이 플레이스홀더는 현재 사용할 수 없습니다! 추가될 예정입니다!

|플레이스홀더|유형
|:------|:------
|$server_name : {String}|불리언
|$server_motd : {String}|불리언
|$server_online_player : {String}|불리언
|$server_max_player : {String}|불리언

-------------------------------
## PlaceHolderAPI

트리거 리엑터는 PlaceHolderAPI를 지원합니다. 다운로드 : [PlaceHolderAPI] (https://www.spigotmc.org/resources/placeholderapi.6245/).

### PlaceHolderAPI 플레이스홀더 구문 분석

`#MESSAGE` 및`#BROADCAST` 실행자는 자동으로 플레이스홀더 API 플레이스홀더를 구문 분석합니다. 단순히 일반 텍스트처럼 플레이스홀더를 넣으면됩니다.

    #MESSAGE "안녕 % playername %"

다른 집행자의 경우 컴파일러에서 플레이스홀더를 구문 분석하도록해야합니다. 다음과 같이 할 수 있습니다.

    #MESSAGE placehoder.parse (플레이어, "안녕 %playername%")

* ** 플레이스홀더는 String ** 내에 있음을 알 수 있습니다. TR 플레이스홀더와 달리 플레이스홀더 API의 플레이스홀더는 String으로 작동합니다. 그러니 혼동하지 마십시오.
    * TR 사용 :`#MESSAGE "안녕하세요"+ $playername`
    * PlaceholderAPI 사용하기 :`#MESSAGE "안녕 %playername%"`
    *이 장의 차이점은 다음 장에서 설명하는 이유를 배우게됩니다 : 변수.

# 트리거 컨텍스트 (고급)

플레이스홀더가 작동하지 않으면 유효하지 않은 트리거 컨텍스트가 원인 일 수 있습니다. 이는 액세스하려는 이벤트에서 사용할 수없는 정보를 참조하려고 할 때 발생합니다.

예를 들어`$playername`은 항상 클릭 트리거에서 작동합니다. 플레이어가 스크립트를 실행하려면 트리거를 클릭해야하므로이 이벤트에서 참조 할 수있는 플레이어 정보를 항상 갖게됩니다. 그러나, PluginReloadEvent에 후킹하는 커스텀 트리거를 사용한다면,`$playername`은 실패 할 것입니다. 이 이벤트의 컨텍스트에는 플레이어 정보가 없으므로 빈 문자열이나 오류가 표시됩니다.

타사 플러그인 이벤트에 연결할 때 특히 고려해야합니다. 이벤트가 PlayerEvent를 상속받지 않으면`$playername`과 같은 플레이스홀더가 실패 할 가능성이 99 %입니다.
