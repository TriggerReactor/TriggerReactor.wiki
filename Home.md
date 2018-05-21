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
* Development Builds: https://github.com/wysohn/TriggerReactor/releases
* 한국어 튜토리얼: [링크](http://paranstudentsgames.tistory.com/category/%EB%A7%88%EC%9D%B8%ED%81%AC%EB%9E%98%ED%94%84%ED%8A%B8/%ED%8A%B8%EB%A6%AC%EA%B1%B0%20%EB%A6%AC%EC%95%A1%ED%84%B0)