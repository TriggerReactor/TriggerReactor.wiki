## Creating new Area Trigger

_**Activates when a player enters/exits the specified region**_

### Selecting region

In order to create an Area Trigger, you first have to specify the region. (Planned: you can do this with WorldEdit selection)

To do so, use the following command:

    /trg a toggle

This will change you to selection mode, and now you can specify the region by clicking the two corners of the box diagonal to each other.  To select the first corner, right click.  To select the second corner, left click.

When you have selected both corners, it will show the coordinates of corners by **smallest** and **largest**. **smallest** is the minimum value of two corners' x, y, z, and **largest** is maximum value of two corners' x, y, z.

### Creating Area Trigger

Once you are satisfied with the selection, you can use following command to create a new Area Trigger:

    /trg a MyAreaTrigger create

### Adding trigger

To add trigger, you have two choices: either upon **entering the area** or upon **leaving the area**.

To set trigger for **entering the area**, use the following command:

    /trg a MyAreaTrigger enter #MESSAGE "Welcome!"

To set trigger for **leaving the area**, use the following command:

    /trg a MyAreaTrigger exit #MESSAGE "Bye!"

And just like other triggers, you can set up multiple lines of code if you want:

    /trg a MyAreaTrigger enter

Or

    /trg a MyAreaTrigger exit

This will let you write multiple lines of code with script editing prompt.

## Editing Area Trigger

Use the same command explained in **Adding trigger** to open up the code editor.

## Deleting Area Trigger

Use following command to delete the Area Trigger:

    /trg a MyAreaTrigger delete

This cannot be undone; be careful!

## Internal Variables

This is a list of the internal variables you can use in your area triggers. You can also use all [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables).

|Variable|Type|Description|
|:------|:------|:------:|
|event|[PlayerBlockLocationEvent](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/event/PlayerBlockLocationEvent.html)|Holds information for player movement events
|player|[Bukkit](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html), [Sponge](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/entity/living/player/Player.html)|Player who triggered the event

To learn more about variables, see [Variables](https://github.com/wysohn/TriggerReactor/wiki/Variables).