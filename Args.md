# What is args?
## Definition of args
args is **an array of strings, which contains the arguments of a command.**  When a command trigger is activated, args will be created as a local variable for your script to use.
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
What we want to do is merging all arguments, so you could guess that args[0] + args[1] +....args[N] is the solution, but it’s not. If you want to do like that way, you should check the length of args, **a collection of strings**.
But there's an easier way, which uses one of [CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html),

    mergeArguments(String[])

So, in conclusion, you can use it like:

    mergeArguments(args)

**Make sure [] is used only when we should initialize index of it. [] isn't used when we use the array instance itself.**