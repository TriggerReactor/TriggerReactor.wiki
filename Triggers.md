## Available Triggers
Now you know where are the list of Placeholders and Executors; **you need to write your script**. Pick appropriate Trigger that will execute your script.

#### **Beginner**
- [Click/Walk](https://github.com/wysohn/TriggerReactor/wiki/Click-and-Walk-Triggers) : Activates when a player clicks or walks on a block.
- [Command](https://github.com/wysohn/TriggerReactor/wiki/Command-Trigger) : Activates when a player use command
#### **Intermediate**
- [Area](https://github.com/wysohn/TriggerReactor/wiki/Area-Trigger) : Activates when a player enter/exit the specified region
- [Named](https://github.com/wysohn/TriggerReactor/wiki/Named-Trigger) : This trigger can be used only via #CALL executor.
#### **Advanced**
- [Custom](https://github.com/wysohn/TriggerReactor/wiki/CustomTrigger) : Activates when any events(This includes Custom Events created by third party plugins) occurs. 
- [Inventory](https://github.com/wysohn/TriggerReactor/wiki/Inventory-Trigger) : Activates when GUI is opened, clicked, or closed
- [Repeating](https://github.com/wysohn/TriggerReactor/wiki/RepeatTrigger) : Repeat itself within specified interval

## Organizing Triggers

For some triggers, you can organize them by putting them in folders (Ex. TriggerReactor/ClickTrigger/myfolder/world@1,2,3.trg)

* Click/Walk Trigger
  * Just cut and paste the trigger and put them into sub-folders. The plugin will go into the folders and look for .trg files automatically.
  * If two or more .trg file has the identical name, the first one found will be used, and the error message will indicate it happened.
* Named Trigger
  * Written in the [Wiki](https://github.com/wysohn/TriggerReactor/wiki/Named-Trigger)
* Other Triggers
  * Will be added soon