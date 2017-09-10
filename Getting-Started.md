For those of you who used Variable Triggers before, you might want to jump right into the main point, but I would like to explain it from the very basic stuff.

# Create a command trigger

to create a command trigger, use the following command:

    /trg cmd test #MESSAGE "Hey, you entered 'test' command!"

Then, try if /test command works!

if it shows the message, Hey, you entered 'test' command!, then you are all good.

# Understanding how things really work

## Triggers and Executors

First of all, there are big two parts in this plugin: triggers and executors.

Just like the name itself suggest, **triggers** are the medium that will run the **exectors**, and **executors** are the medium that will actually work on the Bukkit world. Does it make sense?

For example, if a player enter /test command, the server will receive it and will create an event. What is an event? just think it as it is. When something happens in Bukkit world, we call them all event. In our example, the event will be 'Player typed a command' event. There is a specific name for this kind of events, but it's not necessary if you are not into plugin development.

### Trigger

Anyway, if an 'event' happens, TriggerReactor will look for an appropriate Trigger. If you have followed and have succeeded on the 'Create a command trigger' part, by now you will have a **Command _Trigger_** named '**test**'. And obviously, if an user type **/test** command, your **Command Trigger, 'test', will react to the event**. And trigger will execute codes including zero or more Executors.

### Executor

And if you remember, we have entered something like #MESSAGE "blahblah" at the end of the command. What is it? #<executor name> is the actual executor. When you call an executor, you can pass as much as parameters depends on the executor you are calling. For example, let's say we have one line of Trigger code like #MESSAGE "1" 2 "34", it will show 1234 to the user who entered /test command. MESSAGE executor can accept almost infinite number of arguments, and what it does is simply combine those arguments into one string and print it to the user who has triggered the Trigger. If you are familiar with both Bukkit API and javascript, you can take a look inside the Executor folder. If you are not, then you will have to depend on the documentation of each Executors.



Simple enough? Take some time to dig around.