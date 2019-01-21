Because of the current design of the Trigger Reactor, every code execution was held in separated thread, not on the server thread. Because of that, Triggers had no way to 'Cancel' the event upon trigger activation. Sync Mode can solve this problem!

This is possible because Sync Mode will let the Trigger run in the server thread instead of separated thread.

So be aware that Trigger that runs in Sync mode can drain your server thread's resource; therefore, it can lag the server if you don't code it carefully.

All triggers are Async by default, so you need to manually change them into Sync mode if you want to cancel event. Or if you have another reason to use Sync mode(for example, if you want to direct access to Bukkit API such as spawning entity to the world), that's completely valid.

## Setting Sync/Async Mode

To set Sync mode for Trigger, you can do that for only specific Triggers such as Area Trigger or Custom Trigger.

### Area Trigger

    /trg a MyArea sync

### Custom Trigger

    /trg sync MyCustomTrigger

## CANCELEVENT executor

CANCELEVENT executor can be used when you are using sync mode. For example,

    #CANCELEVENT

this simple line of code will cancel the event.

If it was an Area Trigger, and you have #CANCELEVENT in your Enter, player can leave the area but cannot enter the area because the movement event will be canceled.

## Even More Simple Way to Think About

Ok, I know that all this multi-threading or sync/async sounds like alien to you. If you feel that way, you can simply think this way.

### If your trigger doesn't modify anything

For example, if you hook PlayerTeleportEvent and want to cancel this event, you are clearly modifying the natural behavior of the game. So anything that does not change the natural behavior of game, and you think **your trigger only read** data, then you should set **sync mode to false.**

### IF your trigger does modify anything

For example, if you spawn a new Entity to the world, because it's not a natural spawn, it's modifying the natural behavior. Just like that, if you want to cancel movement of player by using #CANCELEVENT in the trigger, you are clearly **modifying the natural behavior of the game**. In these cases, you should set **sync mode to true.**

## SYNC/ASYNC statement

SYNC/ASYNC statement was added to provide more control for your trigger. One downside of this method is that the reserved Executors (`#STOP` `#WAIT` ... ) are not supported because of the design. If you have to use them, consider using NamedTrigger.

### SYNC

Simply, the SYNC statement runs all the task between it and ENDSYNC to be run in server thread. If your trigger is already in sync mode, it simply combines tasks to be run at the same time.

    SYNC
        #MESSAGE "1"
        #MESSAGE "2"
        #MESSAGE "3"
    ENDSYNC

This will print 1 2 3 at the same time.

### ASYNC

ASYNC statement runs all the task between it and ENDASYNC to be run in a separate thread which means that it runs concurrently. Once this block is executed, you do not have any control over it as it will run separately from your trigger.

    ASYNC
        FOR x = 0:10
            #MESSAGE x
        ENDFOR
    ENDASYNC

This will print 0 to 9 concurrently while the trigger running at the same time.

