**항상 최신 버전의 트리거를 다운받아 최신 버전을 유지해주세요! 이 문서 내에 있는 기능들은 버전에 따라 작동하지 않을 수도 있습니다!**

# IMPORT

`IMPORT 선언문`은 **자바 클래스에 접근**하려 할 때, 좀 더 쉽게 해주는 역할을 합니다. 가끔씩, 클래스에 종속된 메소드를 불러오거나 새로운 인스턴스를 생성하려 할 때, 전에는 무조건 [CommandFunctions](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html)에 있는 것으로만 짜고 맞추어 해결을 해야했습니다. 하지만 `IMPORT` 를 사용함으로써, 더이상 그런 힘든 일을 할 필요가 없어졌습니다.

---

## 기본적 구조

    IMPORT <클래스 전체경로>

특정 클래스를 불러오려면, 먼저 트리거에 클래스가 위치한 전체 경로를 처음부터 끝까지 제공해주어야 합니다.

**예:**

    IMPORT org.bukkit.entity.Player

## IMPORT 활용하기

### 새로운 인스턴스 생성하기

자바와 같이, **클래스를 불러오고 그 클래스 이름 뒤에 괄호를 붙여줌으로써 새 인스턴스를 생성할 수 있습니다.**

    IMPORT java.util.Random //자바에서 랜덤 클래스를 불러옵니다.
    rand = Random() //rand 변수에 Random()으로 정해진 인스턴스를 생성합니다.

**만약 클래스 인스턴스 생성자가 매개 변수를 원한다면, 괄호 내부에 적절한 매개 변수를 삽입해주시면 됩니다.**

    IMPORT java.util.Random
    rand = Random(1) //매개 변수 제공하기

### 클래스에 종속된 메소드를 불러오기
    
    IMPORT org.bukkit.GameMode //GameMode 클래스 불러오기 
    player.setGameMode(GameMode.valueOf("CREATIVE")) //GameMode 클래스 내부 메소드 사용하기

### 클래스에 종속된 필드 불러오기 (또는 Enum 불러오기(Enum은 실질적으로 종속된 필드와 같습니다))

    IMPORT org.bukkit.GameMode //GameMode 클래스 불러오기
    player.setGameMode(GameMode.CREATIVE) //클래스 내부에 있는 Enum사용하기


### 클래스에 종속된 내부 클래스 불러오기

```
IMPORT org.spongepowered.api.event.network.ClientConnectionEvent$Login
//ClientConnectionEvent.Login 불러오기
```
---

### 간단한 예문

    IMPORT java.util.Random //Random 클래스 불러오기
    rand = Random() //인스턴트 생성하기
    #MESSAGE "Some random integer: "+rand.nextInt() //랜덤 돌려서 출력하기

---

### 주의사항

**IMPORT 선언문이 어디 위치하느냐에 따라서, 그 클래스는 사용하지 못하고 오류가 발생할 수도 있습니다.**

예를들어,

    rand = Random()
    #MESSAGE "Some random integer: "+rand.nextInt()
    IMPORT java.util.Random

위 구문은 오류를 발생할겁니다. 처음에 인스턴스를 생성 할 때, Random()으로 불러왔는데, 그때는 아직 3번째 줄에있는 IMPORT가 실행되지 않은 상태였습니다. 인스턴트 생성시에 TR은 아직 Random()이 뭔지 모르는 상태라 오류를 출력하게 되어버립니다.

## 만약에 클래스 이름이 겹치면 어떻게 되는겁니까?

**IMPORT 선언문은 짜여진 코드에 따라 이름이 같으면 이전에 불러왔던 클래스를 덮어씌워 버립니다.
예를 들어,


    IMPORT a.b.MyClass
    IMPORT c.d.MyClass

위 같은 구문으로 MyClass라는 클래스가 두개가 이름이 겹쳐 불러와진다면, `c.d.MyClass`보다 먼저 불러와진 `a.b.MyClass`는 덮어쓰기로 인해서 사라져 버리고 `c.d.MyClass` 가 작동하게 됩니다.