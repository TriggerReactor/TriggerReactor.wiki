Command triggers are a way to make custom actions on your game server.

## How to Create a Trigger

Start by using this command:

```
/trg cmd <command> <script>
```

For example:

```
/trg cmd hi #MESSAGE "Hi"
```

After that, if you type `/hi`, your custom command will activate.

**Note:** In the newer versions of Minecraft (likely starting from 1.17), all commands must be in lowercase. This is due to changes in Minecraft itself, not a specific issue with TriggerReactor.

## Editing a Command Trigger

To edit a command trigger, simply type the same command you used to create it.

For example, to edit our "hi" trigger:

```
/trg cmd hi
```

You can also edit the trigger by finding it in the server files, making changes, and then reloading with `/trg reload`. To delete a trigger, use `/trg delete cmd <command>` or delete it directly in the server files.

## Tab Completer (Version 3.1.0)

Starting from version 3.1.0, you can add a Tab-Completer feature to your CommandTrigger. In the `somecommand.json` file, you'll find a new section called `tabs`. We recommend using commands to add tab completion instead of manually editing this file.

To add tab completion, use the command:

```
/trg cmd <name> tab
```

For example:

```
/trg cmd myCommand tab <a,b,c>:a,b,c <playername>:$playerlist this,it,that
```

In the example above, the values left of `:` are hints, and those on the right are the candidates that players can choose from.

## Original Command Control (Version 3.4.x)

If you create a Command Trigger with the same name as an existing plugin command, you're essentially "overriding" that command and adding your own behavior. If you want to just execute the original command with its original arguments, use:

```
original.forward()
```

If you want to modify the arguments before forwarding them to the original command, use:

```
original.run("arg1", "arg2")
```

You can pass as many arguments as you need. The script above is equivalent to the command `/the_original_command arg1 arg2` in the game.

## Internal Variables

Here's a list of internal variables you can use in your command triggers. You can also use third-party internal variables. Refer to the provided links for more information.

|Variable|Data Type|Description|
|:------|:------|:------:|
|event|[Bukkit](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerCommandPreprocessEvent.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/command/SendCommandEvent.html)|Called when a player runs a command.|
|player|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/entity/living/player/Player.html)|Player triggering the event.|
|command|String|The actual command string.|
|args|Array of strings|The arguments entered by the player. `args[0]` for the first argument, `args[1]` for the second, and so on.|
|argslength|Number|The number of arguments, equivalent to `args.length`.|
|original|[Link](https://github.com/TriggerReactor/TriggerReactor/wiki/Command-Trigger#original-command-control-version-34x)|Original command handle, e.g., `original.forward()` or `original.run("arg1", "arg2", "arg3")`.|

For more details on variables, visit the [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables) page.