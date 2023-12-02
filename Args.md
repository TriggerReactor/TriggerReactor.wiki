# What is args?
## Definition of args
args is **an [array](https://github.com/wysohn/TriggerReactor/wiki/Array) of strings, which contains the arguments of a command.**  When a command trigger is activated, args will be created as a local variable for your script to use.
For instance, if you type `/hello apple banana gerzytet` , args will contain "apple", "banana", and "gerzytet".
__args will not contain the command name itself__


## Usage
The default usage is `args[index]`. (as you know, index starts at 0.)
For example, if you want to print `chicken sir` when you type `/hello chicken`, then you can make a command trigger like this:

    #MESSAGE args[0]+" sir"

so `/command args[0] args[1] args[2]..... args[N]` will be the basic logic of using args[].

### get length of args
You can get length of args with `args.length`.
For example, command `/try your best` will have args with two strings, 'your' and 'best'. So args.length will be 2.
**to avoid errors, always check the length of args before trying to access any of its data.** For example, to access args[0], args.length should be at least 1.

### What if you want to merge all of parameters after a command?
What if you wanted to create your own broadcast command, which has a usage like:
`/broadcast Shutting down in 5 seconds...`
Unfortunately, it would be difficult to treat the message as a single string, since each word is treated as a separate argument.  Using args[0] + args[1] +....args[N] is one way to combine it into a single string, but there's an easier way, which uses one of [CommonFunctions](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/core/manager/trigger/share/CommonFunctions.html),

    mergeArguments(String[])

mergeArguments will turn an array of strings into one larger string, separating them with a space.
To combine all the args use it like this:

    mergeArguments(args)

Using mergeArguments, the full code of the broadcast command would be:

    #BROADCAST mergeArguments(args)
    #BROADCAST mergeArguments(args, int from, int to)

**Make sure [] is used only when accessing an index of it. [] isn't used when we use the array itself.**

### Applications
trg cmd adminchat
 trg cmd adminchat permission op
ingameediter
 #BROADCAST "&c[admin]&b $playername : &f"+args[0] save
 start
/adminchat test &c[admin] &bnickname :&f test