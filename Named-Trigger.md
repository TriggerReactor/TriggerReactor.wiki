_**This trigger can be used only via #CALL executor. You can call other Named Trigger inside Named Trigger too; however, don't ever call itself if you don't know what you are doing (infinite loop)**_

For Named Trigger, you do not have any commands to create it. Instead, you just have create an empty file and start coding from there. 

## Grouping Named Trigger

If your project gets larger, it's always a good idea to put them in the folder to avoid collision. That's why Trigger Reactor supports grouping simply by putting them into folder.

For example, if you have Named Trigger Trigger1, Trigger2, Trigger4, and Trigger6, create a folder named MyTriggers and move your triggers into them.

**And don't forget to /trg reload after creating new folder or files!**

## Using Named Trigger

Unlike other triggers, named trigger should be called from other triggers.

To do so, use #CALL executor in the other triggers.

For example, in your Command Trigger,

    #CALL "Trigger1"

This will activate Trigger1. But if you have more than one code, it might be confusing

For example,

    #MESSAGE "HEY"
    #CALL "Trigger1"
    #MESSAGE "Done!"

this can be a possible scenario. How the execution will go?

First, the #MESSAGE executor will print HEY to the user

Second, the current trigger will hand its execution process to specified Trigger (Trigger1 in our example), and the specified Trigger will begin working. While the specified Trigger is working, current Trigger will wait for the specified Trigger to be end.

Third, when finally the execution of specified Trigger is done, it will hand the execution process back to the current Trigger, and now current Trigger can continue work on its own work. In our example, Done! will be printed.

### Variable sharing

By default, Named Trigger shares the local variable with the current Trigger. So any local variable in the current Trigger can be used in the Named Trigger, and local variable created from Named Trigger can be used in the current Trigger too.

### Concurrency

If you want the Named Trigger to be running concurrently, you may add an additional parameter to the #CALL executor. For example:

    #CALL "MyTrigger1" false

This code will spawn a new task that will be running concurrently besides the Trigger that just started the MyTrigger1.

**But in this case, the variables will be \'copied\' to the Named Trigger, and will not be shared with the current Trigger.**

### Calling trigger that is in the folder

Very simple. You just have to specified the path of Trigger using ':'

if you have your Trigger5 in folder named MyTriggers, then call it like following code:

    #CALL "MyTriggers:Trigger5"