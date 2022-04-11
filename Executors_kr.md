Executors는 트리거에서 사용할 수 있는 명령입니다. TriggerReactor는 기본적으로 50개 이상의 실행자를 제공하지만 JavaScript를 잘 쓰신다면 사용하여 직접 실행자를 만들 수 있습니다.

실습 해보기:

`/trg run #POTION "LUCK", 100`

# 기본 Executors

이것들은 TriggerReactor와 함께 제공된 Executor들입니다. 인수를 사용할 때 주의하십시오.

주의사항:
* **문자열에는 쌍따옴표("")가 붙고, 숫자와 변수, 불리언 값은 붙지 않습니다.**

### #ACTIONBAR `#ACTIONBAR color("&cMy Action Bar")`
플레이어에게 액션바를 띄웁니다.

* 특정 플레이어에게 액션바를 보내려면 아래와 같이 인수를 추가할 수 있습니다.
    * `#ACTIONBAR player("wysohn"), color("&cMy Action Bar")`### #BREAK 와 #CONTINUE
반복문을 제어 할 수 있습니다. [Loop](https://github.com/wysohn/TriggerReactor/wiki/Loop) 에서 자세한 내용을 확인하세요.

### #BROADCAST `#BROADCAST "Hello Server!"`
모든 플레이어에게 메세지를 전송합니다.

### #BURN `#BURN 5`
플레이어에게 지정시간동안 불을 붙입니다. 🔥!

* 다른 플레이어 또는 엔티티를 지정하려는 경우 대신 두 개의 매개 변수를 사용할 수 있습니다.
    * #BURN {player name} {seconds}
        * `#BURN "wysohn" 5`
    * #BURN {Entity instance} {seconds}
        *`#BURN player("wysohn") 5`
        *당신이 아직 트리거에 숙련되지 않았다면 이것은 무시하세요.

### #CALL `#CALL "NamedTrigger"`
named trigger를 실행합니다. 
* **고오급 기술:** 기본적으로 Named Trigger는 SYNC(동시적)으로 진행되기 때문에, ASYNC(비동기적)으로 실행시키려면 false 인자를 넣어야 합니다: `#CALL "NamedTrigger" false`

### #CANCELEVENT `#CANCELEVENT`
커스텀트리거에서 이벤트를 취소시킵니다. 
* **고오급 기술:** 트리거가 비동기적(async)으로 실행중인 경우에는 아무 효과가 없습니다. 트리거가 비동기적으로 실행중인 경우 이벤트가 이미 처리되고 트리거가 구문을 인식했을땐 이미 이벤트는 사라져있습니다.

### #CLEARCHAT `#CLEARCHAT`
플레이어의 채팅을 깔끔하게 청소합니다.

**[ver 2.2.1~]**

이제 채팅청소를 받을 플레이어를 부여할 수 있습니다: `#CLEARCHAT player("Pro_Snape")`

### #CLEARENTITY `#CLEARENTITY 5`
설정한 만큼의 반경에 있는 엔티티를 없앱니다.

### #CLEARPOTION `#CLEARPOTION`
표션효과를 초기화합니다.

* 만약 일정 효과만 초기화 하고 싶다면, 인수를 하나 더 추가할 수 있습니다. `#CLEARPOTION "LUCK"`

### #CLOSEGUI `#CLOSEGUI`
플레이어가 현재 보고있는 인벤토리를 닫습니다.

### #CMD `#CMD "spawn"`
플레이어가 명령어를 입력하게 합니다.
* 다음과 같은 인수를 추가할 수 있습니다.: `#CMD "spawn" true`

### #CMDCON `#CMDCON "version"`
콘솔로 명령어를 실행시킵니다.
* 다음과 같은 인수를 추가할 수 있습니다.: `#CMDCON "version" true`

### #CMDOP `#CMDOP "spawn"`
플레이어가 Op 권한으로 명령어가 실행되게 합니다.
* 다음과 같은 인수를 추가할 수 있습니다.: `#CMDOP "spawn" true`

### #COOLDOWN `#COOLDOWN 10`
트리거를 다시 실행시키기 위한 쿨타임을 지정합니다.

### #DOORCLOSE `#DOORCLOSE -204, 78, 266`
지정 좌표에 있는 문을 닫습니다

### #DOOROPEN `#DOOROPEN -204, 78, 266`
지정 좌표에 있는 문을 엽니다

### #DOORTOGGLE `#DOORTOGGLE -204, 78, 266`
지정 좌표에 있는 문을 열거나 닫습니다

### #DROPITEM `#DROPITEM 1, 1, "NONE", -204, 82, 266`
드롭된 아이템을 해당 위치에 생성합니다

* #DROPITEM {ID} {Amount} {Enchantment String} {x} {y} {z}
    * 인챈트 문자열 `EnchantName:Level,EnchantName:Level,...`
        * [인챈트 리스트](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)
        * `#DROPITEM 1, 1, "LUCK:0,POISON:1", -204, 82, 266`
        * 마법 부여를 지정하고 싶지 않으면 "NONE"을 넣으십시오.
            * `#DROPITEM 1, 1, "NONE", -204, 82, 266` 
* #DROPITEM {ID} {Data} {Amount} {Enchantment String} {x} {y} {z}
* #DROPITEM {ID} {Amount} {Enchantment String} {Location instance}
* #DROPITEM {ID} {Data} {Amount} {Enchantment String} {Location instance}
* #DROPITEM {ItemStack instance} {Location instance}
    * 따라서 전역 변수에 저장된 항목을 사용할 수 있습니다.
        * `/trg vars Item {"item.on.hand.saved"}`
        * `#DROPITEM {"item.on.hand.saved"} location($worldname, -204, 82, 266)`
            * 위치 기능은 [Bukkit](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/AbstractCommonFunctions.html#location-java.lang.String-double-double-double-) [Sponge](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/sponge/manager/trigger/share/CommonFunctions.html#location-java.lang.String-int-int-int-) 에서 찾을 수 있습니다.

### #EXPLOSION `#EXPLOSION $worldname, 100, 70, 100`
해당 위치에 폭발을 일으킵니다. 꽈광!
* 다음 매개 변수를 사용할 수 있습니다.
    * power - 폭발력. 4.0은 TNT 폭발강도입니다.
        * `#EXPLOSION $worldname 100, 70, 100, 4.0`
    * fire - 불이 붙는지 여부. true로 하면 불이 붙으면서 폭발합니다.
        * `#EXPLOSION $worldname 100, 70, 100, 4.0, true`

### #FALLINGBLOCK `#FALLINGBLOCK 1, -204, 82, 266`
해당 위치에 떨어지는 블럭을 생성합니다.

* #FALLINGBLOCK {block id} {x} {y} {z}
* #FALLINGBLOCK {block id} {block data} {x} {y} {z}
* #FALLINGBLOCK {block id} {Location instance}
* #FALLINGBLOCK {block id} {block data} {Location instance}

### #GIVE `#GIVE {"items.0"}`
플레이어에게 아이템을 줍니다.
* item() 함수를 사용하여 바닐라(기본) 아이템을 지급할 수 있습니다. 데이터 값은 선택 사항입니다.
    * `#GIVE item(아이템 ID, 양, 데이터 값)`

**아이템 ID는 [Material Enum](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) 기준으로 입력합니다.**

### #GUI `#GUI "MainMenu"`
inventory trigger를 엽니다

### #ITEMFRAMEROTATE

### #ITEMFRAMESET

### #KILL`#KILL`
플레이어 죽이기. 😖

* 오로지 플레이어가 서바이벌 또는 어드벤처 모드인 경우에만 적용됩니다
2.0.0버전 이후로 작동하며 이것은 이제 어떤 게임모드에서도 작동될 것입니다.

### #KICK  `#KICK` [ver 3.0.0 ~ ]

플레이어를 서버에서 강제로 퇴장(킥) 시킵니다.

|퇴장받는 대상|인자 개수|사용 방법|설명|
|:------|:------|:------------|:--------|
|실행한 플레이어|0 |`#KICK`       | 해당 구문 실행의 주체를 서버에서 퇴장시킵니다.|
|실행한 플레이어|1 |`#KICK "사유"`        |해당 구문 실행의 주체를 "사유"를 표시하도록 설정 후, 서버에서 퇴장시킵니다.|
|제공된 플레이어|1 |`#KICK 플레이어`       |제공된 플레이어를 서버에서 퇴장시킵니다.|
|제공된 플레이어|2 |`#KICK 플레이어 "사유"`|제공된 플레이어를 "사유"를 표시하도록 설정 후, 서버에서 퇴장시킵니다.|
### #LEVEROFF

### #LEVERON

### #LEVERTOGGLE

### #LIGHTNING `#LIGHTNING $worldname, 100, 70, 100`
해당 위치에 번개를 치게 합니다. 꽈광!

### #LOG `#LOG "Hello Console!"`
콘솔에 메세지를 보냅니다

### #MESSAGE `#MESSAGE "Hello There!"`
플레이어에게 메세지를 띄웁니다.

* 여러줄의 메세지는 콤마(,)나 공백으로 표기하면 됩니다
    * `#MESSAGE "Hello There!" "How are you?" "Welcome!"`

### #MODIFYHELDITEM`#MODIFYHELDITEM "TITLE" "ThisIsMyItem"`
들고 있는 아이템의 정보를 수정합니다.

|타입|값|사용법|
|:------|:------|:------|
|TITLE|문자열|#MODIFYHELDITEM "TITLE" "ThisIsMyItem"|
|LORE|문자열, 문자열, 문자열, 숫자(선택사항)|#MODIFYHELDITEM "LORE" "ADD" "ThisIsMyItem" 4|
|LORE|문자열, 문자열, 문자열, 숫자|#MODIFYHELDITEM "LORE" "SET" "ThisIsMyItem" 4|
|LORE|문자열, 문자열, 숫자|#MODIFYHELDITEM "LORE" "REMOVE" 4|

* 비고
    * 범위 밖의 인덱스를 가진 LORE ADD를 사용하면 어쨌든 아이템 전설의 끝에 라인이 추가됩니다.
    * 범위를 벗어난 인덱스를 가진 LORE SET를 사용하면 지정된 색인까지 빈 문자열로 정보가 채워집니다.
    * 인덱스가 범위를 벗어나면 LORE DELETE가 자동으로 실패합니다.

### #MONEY `#MONEY 100`
돈! 돈! 플레이어에게 돈을 지급합니다

* Vault가 설치되어 있지 않으면 오류가 발생합니다.
* 돈을 차감하고 싶다면 마이너스(-)를 붙여서 실행시키세요.
    * #MONEY -100

### #MYSQL `#MYSQL "myValue" "Hoho"`
Mysql 데이터베이스에 값을 저장합니다.

* 값 부분은 **문자열** 또는 **숫자** 또는 **불리언** 이 들어가게 됩니다
* 오직 고오급 유저를 위해:
    * Serializable 인터페이스를 구현하는 모든 값을 사용할 수 있습니다.
    * ObjectOutputStream은 Mysql에 저장하기 전에 데이터를 문자열로 직렬화하는 데 사용됩니다.
    * Even though TR uses pooled connection, it's always best practice to use MYSQL operation only in asynchronous Triggers.

### #PERMISSION `#PERMISSION "my.permission"`
플레이어에게 펄미션(권한)을 지급합니다
* Sponge에서는 지원하지 않습니다.

* Vault가 설치되어 있지 않으면 오류가 발생합니다.
* 권한을 빼고 싶다면 마이너스(-)를 붙여서 실행시키세요.
    * #PERMISSION "-my.permission"

### #POTION `#POTION "LUCK" 100`
플레이어에게 포션효과를 지급합니다.

* 표션효과의 지속 시간은 틱(20틱 = 1초)으로 설정해야합니다.
* 포션효과의 강도(레벨)도 조정가능합니다.
    * #POTION "LUCK" 100 1

### #ROTATEBLOCK `#ROTATEBLOCK "EAST", -204, 82, 266`
블록을 주어진 방향으로 돌립니다

* #ROTATEBLOCK {"방향 (아래 링크 확인)"}
* #ROTATEBLOCK {"방향 "} {location}
* #ROTATEBLOCK {"방향 "} {x} {y} {z}

방향 : [버킷](https://jd.bukkit.org/org/bukkit/block/BlockFace.html), [스펀지](https://jd.spongepowered.org/7.1.0/org/spongepowered/api/util/Direction.html)

### #SCOREBOARD `#SCOREBOARD "OBJ" "someobjective:dummy" "SLOT" "SIDEBAR"`
현재 플레이어의 스코어보드를 수정합니다. 이것은 각 플레이어에게 개별적인 요소입니다.

|타입|값|사용법|
|:------|:------|:------|
|OBJ|문자열, 문자열, 문자열, 숫자|#SCOREBOARD "OBJ" "myObjective:someCriteria" "SET" "valuename" 100|
|OBJ||#SCOREBOARD "OBJ" "myObjective:someCriteria" "SET" "valuename" null|
|OBJ|문자열, 문자열, 문자열|#SCOREBOARD "OBJ" "myObjective:someCriteria" "NAME" "displayname"|
|OBJ||#SCOREBOARD "OBJ" "myObjective:someCriteria" "SLOT" "SIDEBAR"|
|TEAM|문자열, 문자열, 문자열|#SCOREBOARD "TEAM" "myteam" "ADD" "someplayername"|
|TEAM||#SCOREBOARD "TEAM" "myteam" "REMOVE" "someplayername"|
|TEAM||#SCOREBOARD "TEAM" "myteam" "PREFIX" "prefix"|
|TEAM||#SCOREBOARD "TEAM" "myteam" "SUFFIX" "suffix"|
|TEAM||#SCOREBOARD "TEAM" "myteam" "NAME" "teamname"|
|TEAM|문자열, 문자열, (불리언)Boolean|#SCOREBOARD "TEAM" "myteam" "INVISHARE" true|
|TEAM||#SCOREBOARD "TEAM" "myteam" "TEAMDAMAGE" false|

* 비고
    * 스코어보드는 이미 플레이어에 설정된 현재 스코어보드를 사용합니다. 스코어보드가 이미 설정되어 있지 않으면 새로운 스코어보드가 생성됩니다.
    * Objective애서 "SLOT" 에 대한 값은 [여기서!](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/scoreboard/DisplaySlot.html) for the names
    * 팀의 경우 제공된 팀이없는 경우 새 팀이 매번 생성됩니다.

### #SERVER `#SERVER "lobby"`
번지코드(Bungeecode)를 위한것으로. 플레이어를 특정 서버로 보냅니다.
* Sponge에는 구현되지 않았습니다.

### #SETBLOCK `#SETBLOCK "STONE", -204, 82, 266`
지정된 좌표에서 블럭을 설치합니다.

_(1.13 부터는 블록 타입으로 숫자를 사용 할 수 없습니다.)_

* #SETBLOCK {block id} {x} {y} {z}
* #SETBLOCK {block id} {block data} {x} {y} {z}
* #SETBLOCK {block id} {Location instance}
* #SETBLOCK {block id} {block data} {Location instance}

#### 특수한 경우

만약 #SETBLOCK 을 '블록' 에 관련된 이벤트, 예를들면 `onBlockBreak` 나 `org.bukkit.event.block.BlockBreakEvent` 등 과 같이 사용한다면 아래의 방법만이 가능합니다:

* #SETBLOCK {block id}
* #SETBLOCK {block id} {block data}

이 경우 해당 블록을 이미 #SETBLOCK 이 인식 했기 때문에 따로 블록의 위치를 따로 지정 하지 않아도 됩니다.

### #SETHEALTH `#SETHEALTH 19.5`
트리거를 실행한 플레이어의 체력을 설정합니다. 최대 체력(기본 20)보다 크거나 0보다 작으면 오류가 발생합니다.
 이 실행자는 체력 바가 보이지 않는 경우에도 작동합니다(크리에이티브(creative)/관전(spectator) 모드 등)

### #SETSATURATION `#SETSATURATION 0`
현재 플레이어의 포화 정도를 설정합니다. 입력 값이 0보다 작으면 오류가 발생합니다. 포화 상태에 대한 자세한 내용은 [다음](https://minecraft.gamepedia.com/Hunger#Mechanics)을 참조하세요.

### #SETXP `#SETXP 0.2`
현재 플레이어의 경험치(xp) 바를 0.0과 1.0 사이의 값을 이용하여 나타냅니다. 이때 0.0(0%)은 불변을 나타내며, 1.0(100%)은 다음 레벨을 나타냅니다. 만약 52%로 나타내고 싶다면 0.52를 입력합니다.

### #SETWALKSPEED `#SETWALKSPEED 0.2`
플레이어의 걷는 속도를 -1.0에서 1.0 사이의 숫자로 설정합니다. 
0.2는 정상적인 걷는 속도, 0.1는 정상적인 관전자 속도입니다.
0.0은 플레이어를 움직이지 않게 하고, 0보다 작은 값은 플레이어의 걷는 방향을 반전시킵니다(이는 걷는 것이 평면백터(2D Vector)의 적용을 받기 때문입니다)

### #SETFLYSPEED `#SETFLYSPEED 0.1`
플레이어의 비행 속도를 -1.0에서 1.0 사이의 수로 설정합니다. 0.1은 정상 비행 속도이며, 0.0은 움직이지 않습니다. 또한 0보다 작은 값은 플레이어의 비행 방향을 반전시키는데, 이때 비행은 공간백터(3D Vector)의 적용을 받기에 y축에도 영향을 주어 상승/하강도 반전시킵니다)

### #SETFLYMODE `#SETFLYMODE true`
플레이어의 비행 허용 여부및 플라이 상태를 설정합니다. 이때, **비행상태도 함께 자동적으로 변경 됨을 기억하세요.** 땅에서 걸을 때 이 실행자에 true값을 부여하여 실행하면 걷는 것을 멈추고 땅에 붙어 날게 됩니다.
똑같이 false값을 부여하여 실행하면 비행 권한이 사라지는 동시에 플레이어의 비행 모드를 비활성화하여 비행 중일 경우 땅으로 바로 떨어집니다.

### #SETGAMEMODE `#SETGAMEMODE 1`
현재 플레이어의 게임모드(gamemode)를 설정합니다. 인수는 두 가지 종류의 값, 문자열과 숫자로 설정할 수 있습니다.

|      인수      |  번호   |
|:--------------:|:------:|
|  "SURVIVAL"     |    0   |
|  "CREATIVE" |    1   |
|     "ADVENTURE"     |    2    |
|    "SPECTATOR"    |    3    |

위 표에서 같은 줄에 있는 것은 같은 값을 나타냅니다.
**SPECTATOR 모드는 낮은 마인크래프트 버전에서 작동하지 않습니다.**

### #SETMAXHEALTH `#SETMAXHEALTH 24`
현재 플레이어의 최대 체력를 설정합니다. 최솟값은 1이며 그 이하로 설정할 경우 오류가 발생합니다.

### #SIGNEDIT `#SIGNEDIT 0, "test", -205, 79, 266`

해당 표지판에 선택한 줄의 텍스트를 변경합니다.

* #SIGNEDIT {line index} {new text} {x} {y} {z}
* #SIGNEDIT {line index} {new text} {Location instance}

### #SOUND `#SOUND player.getLocation(), "ENTITY_PLAYER_LEVELUP", 1.0, 1.0`
지정된 위치의 플레이어에게 사운드를 재생합니다. 사운드 이름 뒤의 숫자는 볼륨, 피치입니다.

* [Sound - Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/effect/sound/SoundTypes.html)
* **볼륨:** 최솟값0.0, 최댓값 1.0.
* **피치:** 최솟값0.5, 최댓값2.0.

### #SOUNDALL `#SOUNDALL player.getLocation(), "ENTITY_PLAYER_LEVELUP", 1.0, 1.0`
모든 플레이어가 들을 수 있다는 점을 제외하고 #SOUND와 동일합니다. 볼륨은 여기서 약간 다릅니다. 1.0보다 클 수는 있지만 볼륨이 증가하지는 않습니다. 대신, 거리를 늘려 플레이어가 소리를들을 수 있게 됩니다.

### #SPAWN `#SPAWN "CREEPER"`
플레이어 위치에 엔티티를 생성합니다.
* 엔티티 목록: [Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/entity/EntityTypes.html)
* 전역 변수를 사용하여 위치를 설정할 수 있습니다: `#SPAWN {"locations.creeperspawner"} "CREEPER"`

### #STOP `#STOP`
구문을 즉시 중지합니다. 트리거의 작동을 중단 시키죠. 이후에 있는 코드는 해석되지 않습니다!

### #TIME `#TIME $worldname 12000`
월드의 시간을 바꿉니다.

### #TP `#TP 100, 60, 100, 90, 30`
플레이어를 입력한 x,y,z,yaw,pitch 좌표로 텔레포트 시킵니다.

* 좌표 대신에 전역 변수를 사용할 수도 있습니다.
    * `/trg vars Location some.place.to.tp`
    * `#TP {"some.place.to.tp"}`

### #VELOCITY `#VELOCITY 0, 2, 0`
플레이어에게 움직임을 부여합니다.

### #WAIT `#WAIT 5`
구문을 입력한 수의 초만큼 중단합니다. 단위는 초 입니다.


### #WEATHER `#WEATHER $worldname true`
월드의 날씨를 설정합니다. true는 비 혹은 눈이 오게 하는것입니다.
# 사용되지 않는 실행자
이 실행자들은 최신 버전에서 더 이상 지원되지 않습니다. 향후 릴리즈에서 제거될 것이며, 언제 사라질 지 모릅니다.

### #MODIFYPLAYER `#MODIFYPLAYER "HEALTH" 10` 

_2.2.0 이후 버전에서는 사용을 추천하지 않는 실행자입니다_
플레이어의 상태를 수정합니다.

|타입|들어갈 값|설명|
|:------|:------|:------|
|HEALTH|숫자|20은 ♡10개입니다.|
|FOOD|숫자|20은 🍗10개입니다.|
|SATURATION|숫자|20은 최대 포만감입니다.|
|EXP|숫자|0.0에서 1.0 설정가능. 1.0은 최대|
|WALKSPEED|숫자|0.2는 기본 속도입니다.|
|FLYSPEED|숫자|0.1는 기본 플라잉속도입니다.|
|FLY|불리언(Boolean)|true는 활성화; false는 비활성화|
|GAMEMODE|문자열|SURVIVAL, CREATIVE, ADVENTURE, SPECTATOR(관전은 이전 버전에서 작동하지 않을 수 있음)|
|MAXHEALTH|숫자|플레이어의 최대체력을 설정합니다.|

#MODIFYPLAYER는 다음 실행자로 대체되었습니다

* #SETFOOD
* #SETHEALTH
* #SETSATURATION
* #SETXP
* #SETWALKSPEED
* #SETFLYSPEED
* #SETFLYMODE
* #SETGAMEMODE
* #SETMAXHEALTH

보시다시피, 위 목록의 항목은 MODIFYPLAYER의 각 옵션에 해당됩니다. 이 목록에 있는 실행자를 사용하도록 코드를 변경하는 것을 더욱 추천합니다. 사용이 권장되지 않는 실행자는 언제 사라질 지 모릅니다.
단, 2.2.0버전 이전의 버전을 사용할 경우에는 #MODIFYPLAYER 을 그대로 사용해야 합니다.