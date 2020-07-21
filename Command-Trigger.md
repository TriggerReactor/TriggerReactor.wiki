Command triggers allow you to create custom commands on your server.

## Creating the Trigger

First type in the following command:

    /trg cmd <command> <script>

For example:

    /trg cmd hi #MESSAGE "Hi"

After that, do `/hi` and your command should trigger.

## Editing Command Trigger

Simply retype the command you used to create the Command Trigger.

For example, to edit our hi trigger:

    /trg cmd hi

You can also edit the trigger by locating it in the server files, editing the file, then running `/trg reload`.
Delete the trigger by doing `/trg delete cmd <command>`, or by deleting in the server files.

## Tab Completer

(Coming soon)

## Internal Variables

This is a list of the internal variables you can use in your command triggers. You can also use all [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables).

|Variable|Data Type|Description|
|:------|:------|:------:|
|event|[Bukkit](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerCommandPreprocessEvent.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/command/SendCommandEvent.html)|This event is called whenever a player runs a command.
|player|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/entity/living/player/Player.html)|Player who triggered the event
|command|String|The actual command string|
|args|Array of strings|The arguments that the player have entered. `args[0]` for first argument, `args[1]` for second, ...  See [args](https://github.com/wysohn/TriggerReactor/wiki/Args) for more information|
|argslength|Number|The number of arguments. Equivalent to `args.length`|

To learn more about variables, see [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables)