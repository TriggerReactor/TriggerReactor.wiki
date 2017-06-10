Since version 0.1.6, Sync Mode is introduced to Trigger Reactor. Because of the current design of the Trigger Reactor, every code execution was held in separated thread, not on the server thread. Because of that, Triggers had no way to 'Cancle' the event upon trigger activation. Sync Mode can solve this problem!

## CANCELEVENT executor

CANCELEVENT executor can be used when you are using sync mode. For example,

    #CANCELEVENT

this simple line of code will cancel the event.

If it was an Area Trigger, and you have #CANCELEVENT in your Enter, player can leave the area but cannot enter the area because the movement event will be canceled.

This is possible because Sync Mode will let the Trigger run in the server thread instead of separated thread.

So be aware that Trigger that runs in Sync mode can drain your server thread's resource; therefore, it can lag the server if you don't code it carefully.

## Setting Sync/Async Mode

To set Sync mode for Trigger, you can do that for only specific Triggers such as Area Trigger or Custom Trigger.

### Area Trigger

    /trg a MyArea sync

### Custom Trigger

    /trg sync MyCustomTrigger