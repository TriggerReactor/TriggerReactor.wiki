**Please always download latest version! this feature might not work in the previous version!**

# Import

Import statement allows a shortcut to access Java class directly. Sometimes, you need to access static method or create a new instance, then you had to use specific function in the CommonFunctions. By using IMPORT, you don't have to do such tedious work!

---

## Basic Structure

    IMPORT <full class name>

For internal classes, you need to use the symbol $

    IMPORT some.class.name$internal.class

In order to use the imported class, you just provide the class name at the very end of full class name.

### Creating new instance

You can create new instance with brackets.

    IMPORT java.util.Random
    rand = Random()

If the constructor accepts parameters, you just provide appropriate ones in the bracket

    IMPORT java.util.Random
    rand = Random(1) //providing seed

### Accessing static method
    
    IMPORT org.bukkit.GameMode
    player.setGameMode(GameMode.valueOf("CREATIVE"))

### Accessing static field(or Enum, as Enum is in fact static field)

    IMPORT org.bukkit.GameMode
    player.setGameMode(GameMode.CREATIVE)

---

### Simple Example

    IMPORT java.util.Random
    rand = Random()
    #MESSAGE "Some random integer: "+rand.nextInt()

---

### Ordering matters

Depends on where you use IMPORT statement, you may or may not be able to use the class. For example,

    rand = Random()
    #MESSAGE "Some random integer: "+rand.nextInt()
    IMPORT java.util.Random

This will cause error as TR does not know what Random is yet.

## What if class name duplicates?

The rather IMPORT statement always overwrite the one previously imported. For example, if you are importing two classes with different package with same name,

    IMPORT a.b.MyClass
    IMPORT c.d.MyClass

c.d.MyClass would be used.