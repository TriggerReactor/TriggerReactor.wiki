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

You can use these variables in your command triggers. These are in addition to the [Shared Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Shared-Internal-Variables) that can be used in all triggers.

|Variable|Data Type|Description|
|:------|:------|:------:|
|command|String|The actual command string|
|args|Array\<String>|The arguments that the player have entered. `args[0]` for first argument, `args[1]` for second, ...|
|argslength|Number|The number of arguments. Equivalent to `args.length`|