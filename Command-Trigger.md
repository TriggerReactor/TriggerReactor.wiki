Command triggers allow you to create custom commands on your server.

## Creating the Trigger

First type in the following command:

    /trg cmd <command> <script>

For example:

    /trg cmd hi #MESSAGE "Hi"

After that, do `/hi` and your command should trigger.

**WARNING**) In the recent version of Minecraft (probably starting 1.17), all commands must be in lower case. This is not TriggerReactor specific problem but the change incurred by the changes of Minecraft itself.

## Editing Command Trigger

Simply retype the command you used to create the Command Trigger.

For example, to edit our hi trigger:

    /trg cmd hi

You can also edit the trigger by locating it in the server files, editing the file, then running `/trg reload`.
Delete the trigger by doing `/trg delete cmd <command>`, or by deleting in the server files.

## Tab Completer (3.1.0)

As of 3.1.0, you may can add Tab-Completer feature to your CommandTrigger. In the somecommand.json,

```
{
	"sync": false,
	"aliases": ["this", "andthat"],
	"permissions": ["x.y.z", "y.z.z"],
	"tabs": [{
			"hint": "<set/add/remove>",
			"candidates": "set,add,remove"
		},
		{
			"hint": "<player name>",
			"candidates": "$playerlist"
		},
		{
			"hint": "<money/gold/credit>",
			"candidates": "money,gold,credit"
		},
		{
			"hint": "amount"
		}
	]
}
```

you can see that there is a new section called `tabs`.

Notice, however, we don't recommend you to manually edit it but to use the command.

To add tab-completion, use `/trg cmd <name> tab` command.

Example) `/trg cmd myCommand tab <a,b,c>:a,b,c <playername>:$playerlist this,it,that`

Here, the value left of `:` are hints, and on the right of `:` is the candidates.

### Hints

The hint is a `single string` that will be shown to the user when a player is about to type something.

About to type something means that the player just typed `space`, yet nothing has entered yet. At this point, if the above example is used, the string <a,b,c> will be shown as dark gray.

`/myCommand <a,b,c>`

And as soon as the player type something, it will change into the `candidates`, which will be explained below.

### Candidates

When a player type something in the place of argument, the possible `candidates` will be shown to the player, so that the player can choose one of them using arrow key, and then press tab to complete it.

Notice that the candidates are separated as comma `,`

So if your candidates are `this,it,that`, and a player types `t` in the place of argument

`/myCommand a wysohn t`

Then `this` and `that` will be shown as possible tab completion.

#### Placeholders

Also, for candidates, we are planning to provide placeholders that has to be dynamically allocated. Currently, only one placeholder is provided.

|Placeholder|Description|
|:------|:------:|
|$playerlist|as the name itself suggest, get list of online players.|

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