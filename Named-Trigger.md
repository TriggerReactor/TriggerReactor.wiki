_**This trigger can be used only via the #CALL executor. You can call a Named Trigger inside of a Named Trigger too, but don't ever call a named trigger inside of itself if you don't know what you are doing.  It could cause an infinite loop.**_

There are no commands to create a named trigger. Instead, just create an empty file and start coding from there. 

## Using Named Trigger

Unlike other triggers, named triggers can only be called from other triggers.

To do so, use #CALL executor in the other triggers.

For example, in your Command Trigger:

    #CALL "Trigger1"

This will activate Trigger1. But if you have more than one line of code, it might be confusing.

For example:

    #MESSAGE "HEY"
    #CALL "Trigger1"
    #MESSAGE "Done!"

this can be a possible scenario. How the execution will go?

First, the #MESSAGE executor will print HEY to the user.

Second, the current trigger will hand execution control over to the specified Trigger (Trigger1 in our example), and the specified Trigger will begin working. While the specified Trigger is working, current Trigger will wait for the specified Trigger to end.

Third, when the execution of specified Trigger is done, it will hand the execution control back to the current Trigger, and now the current Trigger can continue. In our example, Done! will be printed.

### Variable sharing

By default, Named Triggers share local variables with the Trigger that called them.  So any local variable in the current Trigger can be used in the Named Trigger, and local variables created from a Named Trigger can be used in the current Trigger too.

### Concurrency

If you want the Named Trigger to be running concurrently, you may add an additional parameter to the #CALL executor. For example:

    #CALL "MyTrigger1" false

This code will spawn a new task that will be running concurrently beside the Trigger that just started the MyTrigger1.

**But in this case, the variables will be \'copied\' to the Named Trigger, and will not be shared with the current Trigger.**

## Grouping Named Trigger

If your project gets larger, it's always a good idea to put them in the folder to avoid collision. That's why Trigger Reactor supports grouping simply by putting them into a folder.

For example, if you have the Named Triggers Trigger1, Trigger2, Trigger4, and Trigger6, create a folder named MyTriggers and move your triggers into them.

**Don't forget to /trg reload after creating new folder or files!**

### Calling trigger that is in the folder

Very simple. You just have to specify the path of Trigger using ':'

If you have your Trigger5 in folder named MyTriggers, then call it with the following code:

    #CALL "MyTriggers:Trigger5"