_**Repeat itself within specified interval**_

Repeat Trigger is to repeat some tasks over specified interval. You can start/stop or pause/unpause it at any time in-game.

## Creating new Repeat Trigger

The basic command is

    /trg r <name>

Unlike most triggers, you cannot use one line command to create this trigger.

As an example,

    /trg r MyRepeat

This will lead you to edit mode.

### Trigger behavior

Just like the Inventory Trigger, there is a variable named 'trigger,' which tells you on what circumstance this trigger has executed. For example,

    IF trigger == "init"
        mymessage = "This is message"
    ENDIF

This works only when the Repeat Trigger was first executed. Usually it's when the plugin loads, /trg reload command was executed, or you used /trg r <name> toggle to start the Repeat Trigger.

Anyway, variables you set in the Repeating Trigger can be shared inside any place in the Repeating Trigger, so it's recommended to initialize the values in "init" trigger section.

Then, you can set repetition part using "repeat" trigger section, and termination part using "stop" trigger section.

    IF trigger == "init"
        mymessage = "This is message"
    ENDIF
    IF trigger == "repeat"
        #BROADCASE mymessage
    ENDIF
    IF trigger == "stop"
        #LOG "repetition stopped"
    ENDIF


## Setting Interval

When you first create the trigger, it will have default values. You can check information using

    /trg r <name> status

command. By default, you can set the interval, by using this command

    /trg r MyRepeat interval <time format>

### Time format

Time format is a string that contains hour, minutes, and seconds in one line. If you are used to CoreProtect, it's similar concept. But if you are not used to it, I will teach you what it is.

In the Time Format string, you first have a number and a character right next to it. The number represents the value, and the character represents unit. For example, 1h represents one hour, 30m represents 30 minutes, and so on.

For example,

    /trg r MyRepeat interval 100h30m20s

This will set the MyRepeat to execute every 100 hours, 30 minutes, and 20 seconds. 


***
### _**Coming in 3.1.0**_
from 3.1.0, Time Format also supports 'tick(s)' unit. 1 second is 20 ticks, and 1 tick is 1/20 second.
you can use it just exactly same way as you used in other units, like `10h30m4s17t`
***
However, if you have two values with same unit, they will add up to one value. For example,

    /trg r MyRepeat interval 80s90s

This will be add up to 170 seconds.

## Editing Repeat Trigger

Simply use the command you used for creating repeating trigger.

For example

    /trg r MyRepeat

## Start Automatically

Usually, people who make the repetition want them to start automatically on server start up, and doing so is not too hard. Just use the following command:

    /trg r MyRepeat autostart

This will let the trigger to automatically start itself whenever the plugin load and /trg reload command has used. For /trg reload command, it will first terminate the previous repetition, and create new repetition again.

## Manually Start/Stop Repeat Trigger

Using following command can toggle between Start/Stop status

    /trg r MyRepeat toggle

This will completely shutting down or fresh start the repetition task; this means "init" and "stop" will be used alongside the "repeat"

## Pause/Un-pause Repeat Trigger

Sometimes, you want to just pause the repetition for some reason, not completely shutting down the task. To do so, you can simply pause the Repeat Trigger.

    /trg r MyRepeat pause

Unlike Start/Stop, it doesn't terminate the repetition, but it just pauses it until you use the same command again to restart the Repeating Trigger from where it was paused.

## Deleting Repeat Trigger

Simply use following command:

    /trg r MyRepeat delete

## Internal Variables

This is a list of the internal variables you can use in your repeat triggers. You can also use all [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables).

|Variable|Data Type|Description|
|:------|:------|:------:|
|trigger|String|Indicates what event activated this trigger. (init, repeat, and stop)|

To learn more about variables, see [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables)