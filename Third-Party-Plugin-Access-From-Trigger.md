It's quite simple(?) to support third party plugin in Executors, but it wasn't so easy in Trigger. Since 1.1.0, you can directly access third party plugins using plugin() function. I will teach you how it works.

## Check and Use.

### Get Third Party Plugin

If you know exact name of the third party plugin's name, you can use following code to retrieve the Plugin object.

    tt = plugin("Factions")

This will save factions plugin object into tt variable.

### Check Eligibility

But before actually using it, you need to check whether the tt is set or not.

    IF tt
        some actions with tt...
    ENDIF

the IF statement is capable of checking the eligibility of the variable.

### Use Plugin

Then, to access the public methods, simply use .(dot) like always

    IF tt
        tt.someMethod()
    ENDIF

### If other plugins use static method for API

You have [staticMethod()](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html) which will allow you to execute static method.

Though, you still have to check if the plugin is available

    IF tt
        staticMethod("some.full.class.name", "someMethodName")
    ENDIF

or if you have to pass arguments

    IF tt
        staticMethod("some.full.class.name", "someMethodName", <optional arguments>)
    ENDIF