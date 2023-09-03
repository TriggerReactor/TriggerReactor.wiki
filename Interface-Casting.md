# Class Casting and Method Invocation Enhancement

The Class Casting and Method Invocation Enhancement is a crucial feature introduced in TriggerReactor to address module access issues that arise in Java 9 and later versions. This feature allows users to cast an instance to a more appropriate class before invoking a method on it. It is designed to ensure compatibility with Java's module system, which restricts access to classes that are not explicitly marked as `open`.

## Background

In Java 9 and later, the module system imposes restrictions on accessing classes that are not explicitly marked as `open`. This can lead to module access problems when trying to invoke methods on instances of certain classes (eg. `module x.x does not "opens to x.x"`). To overcome these issues, the Class Casting and Method Invocation Enhancement was introduced to TriggerReactor.

## Usage

In TRG scripts, a new grammar has been introduced to enable users to cast an instance and invoke a method as if it belonged to the specified interface or abstract class. The syntax for this feature is as follows:

```
IMPORT a.b.c.d.InterfaceOrAbstractClass
instance@InterfaceOrAbstractClass.methodName()
```

## Examples

Here's an example to illustrate how this feature works:

Suppose you have an instance `con` of class A, and class A inherits from `HttpsURLConnection`. You can use the enhanced syntax as follows:

```java
con@HttpsURLConnection.connect()
```

In this example, before invoking the `connect()` method on the `con` instance, it is first casted to `HttpsURLConnection`, and then the `connect()` method of `HttpsURLConnection` is invoked instead of the `connect()` method of the instance `con` directly.

## Compatibility

`Supported since 3.4.x`

You can copy this Markdown document as needed.