There is two loops you can use with TriggerReactor: the WHILE and FOR loop.

## WHILE loop

A WHILE loop will execute the code between itself and ENDWHILE while a specific condition if true

Basic structure look like this:

    WHILE <boolean>
        <your code to repeat>
    ENDWHILE

For example:

    WHILE true
        #BROADCAST "Hi everyone"
    ENDWHILE

This is definitely not a great idea as it will run infinitely until the server blows up (or just run forever until the server shuts down), so you need to pay attention when you are going to make a WHILE loop. It's crucial to make sure the condition will become false at some point in order to break the loop.

Lets see a working example:

    loc = player.getLocation()
    x = loc.getBlockX()
    y = loc.getBlockY()
    z = loc.getBlockZ()
    
    #MESSAGE "Do not move!"
    count = 5
        
    WHILE count > 0
        #WAIT 1
        #MESSAGE count
        count = count - 1
    
        loc2 = player.getLocation()
        x2 = loc2.getBlockX()
        y2 = loc2.getBlockY()
        z2 = loc2.getBlockZ()
    
        IF x != x2 || y != y2 || z != z2
            #MESSAGE "Teleport cancelled."
            #STOP
        ENDIF
    ENDWHILE
    #CMDOP spawn

You might think it's a little complex, but it's not that hard.

First, a local variable called 'count' is created and set to 5.

    count = 5

Next is the declaration of the WHILE loop. The condition says that the 'count' variable should be bigger than 0. And as of now, we have 5 in variable 'count', so the condition will be true.

    WHILE count > 0

Inside the loop, 1 is subtracting from count and put it back into count, which means that on the first cycle of the loop when count is 5, count - 1 is 4, and it will be re-assigned back into the 'count' variable. (the pre-existing value will be replaced with the new value.)

    count = count - 1

Then, the rest of the code will run, and finally, it will meet the point where ENDWHILE marks the end of the loop. At this line, TriggerReactor will go back to the WHILE loop we first started with, and check the condition again. Because we just subtracted 1 from count, what will be inside the count now? it's 4. Easy right?

Once again, codes inside the WHILE loop will run, and 1 will be substrates from count and re-assigned again. Then the value inside count will be 3, and this keeps going until the condition count > 0 eventually becomes invalid. We can easily imagine this condition will be invalid whenever the 'count' variable hits 0. If that's the case, when the execution reaches ENDWHILE and the condition is checked again, everything inside the WHILE loop will be ignored and the next code will run.

## FOR loop

FOR loop basically will execute the code between itself and ENDFOR a specific number of times.

Basic structure look like this

    FOR <variable> = <iterator>
        <your codes>
    ENDFOR

For example, 

    FOR i = 0:10
        #BROADCAST "Hi everyone "+i
    ENDFOR

This seems a little confusing set up, but it's quite simple.  In a FOR loop, you specify the variable where you want to save the each value of iteration. For the number left and right of ':', you specify the initial value to start with, and maximum limit of variable. So if our example run, variable i will start at 0, and it will start at 9. You might wonder why it's not 10; it's because we are specifying limit which is exclusive. if it were 5:10, then it will start from 5 and end at 9. 

The example above will prouduce this output:

    Hi everyone 0
    Hi everyone 1
    ...
    Hi everyone 8
    Hi everyone 9

A total of 10 lines will be printed. (It's easier to count the number of iterations this way as whenever you start with 0, the number next to ':' will specify how much times you want to execute the loop.)

### Iterating array

Array iteration is a big reason why FOR loop is useful in TriggerReactor. If you use FOR loop, you can easily iterate through the values in an array.

For example:

    FOR p = getPlayers()
        p.getInventory().addItem({"items.testItem"})
    ENDFOR

This will give the item saved in global variable "items.testItem" to every player currently online. 

For description about getPlayers(), see [CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html#getPlayers--)

## Break and Continue

### #BREAK

#BREAK is a special Executor just like #CANCELEVENT, #STOP, or #WAIT. Internally, TR will change the flow of the loop to exit a loop early.

#### Using #BREAK Executor

The #BREAK executor used inside the loop can terminate the loop earlier than the defined condition. For example, if you have a `WHILE x < 5` and the code in it is `x = x + 1`, you can expect that the loop will run 5 times (0, 1, 2, 3, 4). However, sometimes you might want to stop the loop inside the body even the contidion didn't meet. #BREAK is what you are looking for.

In the body of the WHILE or FOR, put #BREAK anywhere you want to stop the iteration.

    x = 0
    WHILE x < 5
        x = x + 1
        IF x > 1
            #BREAK
        ENDIF
    ENDWHILE

x will be 2 instead of 4 when the while loop finishes because when x reaches 2, the conditional statement x > 1 becomes true, so the #BREAK Executor is fired, and it stops the loop immediately.

### #CONTINUE

#CONTINUE is a special Executor just like #BREAK, but it works a little bit differently.  Unlike #BREAK, which just stops the loop, #CONTINUE skips the rest of the loop, but does not terminate it.

#### Using #CONTINUE Executor

The #CONTINUE skips the code below it and start the next iteration.

In the body of the WHILE or FOR, put #CONTINUE anywhere you want to stop the iteration.

    i = 0
    x = 0
    WHILE x < 5
        x = x + 1
        IF x > 1
            #CONTINUE
        ENDIF
        i = i + 1
    ENDWHILE

At the end of the script, x will be 4, but i will be 1. Lets make a table:

|iteration|x|i|
|---|---|---|
|initial values|0|0|
|1|1|1|
|2|2|1|
|3|3|1|
|4|4|1|

As you can see, the `i = i + 1` is ignored as soon as x reaches 2 because #CONTINUE ignore the code below it, but it does not stop the loop like #BREAK does.