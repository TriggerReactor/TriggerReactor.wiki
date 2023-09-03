# 클래스 캐스팅 및 메서드 호출 개선

클래스 캐스팅 및 메서드 호출 개선은 Java 9 이상에서 발생하는 모듈 액세스 문제를 해결하기 위해 TriggerReactor에 도입된 중요한 기능입니다. 이 기능은 사용자가 인스턴스를 더 적절한 클래스로 캐스트한 후에 메서드를 호출할 수 있게 합니다. 이 기능은 Java의 모듈 시스템과의 호환성을 보장하기 위해 설계되었으며, `open`으로 명시적으로 표시되지 않은 클래스에 대한 액세스를 제한합니다.

## 배경

Java 9 이상에서는 모듈 시스템이 `open`으로 명시적으로 표시되지 않은 클래스에 대한 액세스를 제한합니다. 이로 인해 특정 클래스의 인스턴스에서 메서드를 호출하려고 할 때 모듈 액세스 문제가 발생할 수 있습니다 (eg. `module x.x does not "opens to x.x"`). 이러한 문제를 해결하기 위해 클래스 캐스팅 및 메서드 호출 개선 기능이 TriggerReactor에 도입되었습니다.

## 사용법

TRG 스크립트에서는 사용자가 인스턴스를 캐스트하고 해당 인스턴스가 지정된 인터페이스 또는 추상 클래스에 속한 것처럼 메서드를 호출할 수 있도록 새로운 문법이 도입되었습니다. 이 기능의 구문은 다음과 같습니다.

```
IMPORT a.b.c.d.InterfaceOrAbstractClass
instance@InterfaceOrAbstractClass.methodName()
```

## 예제

이 기능이 작동하는 방식을 설명하는 예제를 살펴보겠습니다:

클래스 A의 인스턴스 `con`이 있고 클래스 A가 `HttpsURLConnection`을 상속한다고 가정해 보겠습니다. 다음과 같이 개선된 구문을 사용할 수 있습니다.

```java
con@HttpsURLConnection.connect()
```

이 예제에서 `con` 인스턴스에서 `connect()` 메서드를 호출하기 전에 먼저 `HttpsURLConnection`으로 캐스트되고, 그런 다음 `HttpsURLConnection`의 `connect()` 메서드가 `con` 인스턴스의 `connect()` 메서드 대신 호출됩니다.

## 호환성

`3.4.x` 버전 이후 지원됩니다.

이 Markdown 문서를 필요에 따라 복사할 수 있습니다.