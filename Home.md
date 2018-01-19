# Home

TriggerReactor is created to replace Variable Triggers. Variable Triggers had been so great that a lot of servers used it, but the author somewhat abandoned it for long time. I believe TriggerReactor can be a good replacement for Variable Triggers.

## Features
* Multi-threading capability (No lagging guaranteed)
* Similar syntax to VariableTriggers' grammar
* Can create your own Executor(built-in commands) to expand more functionality (such as interacting with another plugins)
* Dynamic variables
* Can access third party plugin's API without a problem.
* You can either choose to use placeholder or directly access the BukkitAPI. Instead of $playername, player.getName() will do the exact same thing for you. Or any other methods you can find in https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html
* Commonly used plugins support. For example, you can use PlaceholderAPI by #MESSAGE placeholder.parse("Hi %player%), or use Vault by #MESSAGE "You have "+vault.balance(player), or any other plugins that is supported by plugin. If it's not predefined, you can use plugin("PluginName") to directly access the plugin you want to support.


## Support

Please join our discord if you need help, have suggestions, or just want to say hello!

* English: https://discord.gg/Df8vgut
* Korean: https://discord.gg/KubaFcd

## Useful Links

* Spigot: https://www.spigotmc.org/resources/triggerreactor-script-for-everything.40987/
* Development Builds: http://104.199.115.214:8080/job/TriggerReactor/