## Creating new Command Trigger

_**Activates when a player use command**_

As an example, type

    /trg cmd hi #MESSAGE "Hello "+player.getName()

that's all you need to do.

now type

    /hi

to see if it really works!

## Editing Command Trigger

Simply retype the command you used to create the CommandTrigger.

For example, if you typed 

    /trg cmd test

or 

    /trg cmd test #MESSAGE "HI"

Then you can edit it by

    /trg cmd test

## Deleting Command Trigger

To delete command trigger, use the following command:

    /trg del cmd hi

'hi' is where you put the name of command

## Internal Variables

This is a list of the internal variables you can use in your command triggers. You can also use all [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables).

|Variable|Data Type|Description|
|:------|:------|:------:|
|event|[PlayerCommandPreprocessEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerCommandPreprocessEvent.html)|This event is called whenever a player runs a command.
|player|[Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html)|Player who triggered the event
|command|String|The actual command string|
|args|Array\<String>|The arguments that the player have entered. `args[0]` for first argument, `args[1]` for second, ...|
|argslength|Number|The number of arguments. Equivalent to `args.length`|

To learn more about variables, see [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables)