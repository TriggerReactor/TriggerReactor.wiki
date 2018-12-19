There is two loops you can use with TriggerReactor: the WHILE and FOR loop.

## WHILE loop

WHILE loop basically will execute the code between itself and ENDWHILE.

Basic structure look like this

    WHILE <boolean>
        <your codes to repeat>
    ENDWHILE

For example, 

    WHILE true
        #BROADCAST "Hi everyone"
    ENDWHILE

This is definitely not a great idea as it will run infinite times until server blow up(or just run forever until server shuts down). So you need to pay attention when you are going to WHILE loop. It's crucial to set the condition invalid inside the loop in order to break the loop at some point.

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

First you are creating new variable named 'count' and saving number 5 into it.

    count = 5

And here comes the WHILE loop. The condition says that the 'count' variable should be bigger than 0. And as of now, we have 5 in variable 'count', so the condition will be valid.

    WHILE count > 0

Inside the loop, I'm subtracting 1 from count and put it back into count. Which means, count - 1 is 4, and you are going to re-assign it to 'count' variable (remember that I said pre-existing variable will be replaced with new value?)

    count = count - 1

Then, the rest of the codes will run, and finally, at the very last, it will meet the point where ENDWHILE is stated. At here, TriggerReactor will go back to the WHILE loop we first started with, and check the condition again. Because we just subtracted 1 from count, what will be inside the count now? it's 4. Easy right?

Once again, codes inside the WHILE loop will run, and obviously subtracting 1 part will execute again. Then the value inside the count will be 3, and this keep goes on until when the condition count > 0 eventually become invalid. We can easily imagine this condition will be invalid whenever the 'count' variable hits 0. If that's the case, everything inside the WHILE loop will be ignored, and the next code will run.

## FOR loop

FOR loop basically will execute the code between itself and ENDFOR.

Basic structure look like this

    FOR <variable> = <iterator>
        <your codes>
    ENDFOR

For example, 

    FOR i = 0:10
        #BROADCAST "Hi everyone "+i
    ENDFOR

This seems a little confusing set up, but it's quite easy. In FOR loop, you specify the variable where you want to save the each value of iteration. For the number left and right of ':', you specify the initial value to start with, and maximum limit of variable. So if our example run, variable i will start from 0, and it will eventually stops at 9. You might wonder why it's not 10; it's because we are specifying limit which is exclusive. if it were 5:10, then it will start from 5, and ends at 9. 

As a result of running the example above, it will print like this:

    Hi everyone 0
    Hi everyone 1
    ...
    Hi everyone 8
    Hi everyone 9

Total of 10 times. (It's easier to count number of iteration this way as whenever you start with 0, the number next to ':' will specify how much times you want to execute the loop.)

### Iterating array

This is a big reason why FOR loop is introduced in TriggerReactor. If you use FOR loop, you can easily iterate through the values in the array.

For example,

    FOR p = getPlayers()
        p.getInventory().addItem({"items.testItem"})
    ENDFOR

This will give item saved in global variable "items.testItem" to every player currently online. 

For description about getPlayers(), see [CommonFunctions](https://wysohn.github.io/io/github/wysohn/triggerreactor/bukkit/manager/trigger/share/CommonFunctions.html#getPlayers--)

## Break and Continue

### #BREAK

#BREAK is a special Executor just like #CANCELEVENT, #STOP, or #WAIT. Internally, TR will attemt to control the flow of loop inside the body of the loop, instead of the conditional statement of the loops. 

#### Using #BREAK Executor

The #BREAK executor used inside the loop can terminate the loop earlier than the defined condition. For example, if you have a `WHITE x < 5` and the code in it is `x = x + 1`, you can expect that the loop will run 5 times (0, 1, 2, 3, 4). However, sometimes you might want to stop the loop inside the body even the contidion didn't meet. #BREAK is what you are looking for.

Simply, in the body of the WHITE or FOR, put #BREAK anywhere you want to stop the iteration.

    x = 0
    WHITE x < 5
        x = x + 1
        IF x > 1
            #BREAK
        ENDIF
    ENDWHILE

The x will be 2 instead of 4 as when x reaches 2 by `x = x + 1`, the conditional statement x > 1 meet, so the #BREAK Executor is fired, and it stopped the loop during its process.

### #CONTINUE

#CONTINUEis a special Executor just like #BREAK, but it works a little bit different. Unlike the #BREAK just stop the entire process of the loop, #CONTINUE just skip the process below it, but does not terminate the loop.

#### Using #CONTINUE Executor

The #CONTINUE skips the code below it and start the next iteration.

Simply, in the body of the WHITE or FOR, put #Continue anywhere you want to stop the iteration.

    i = 0
    x = 0
    WHITE x < 5
        x = x + 1
        IF x > 1
            #CONTINUE
        ENDIF
        i = i + 1
    ENDWHILE

For this time, x will be 4, but i will be 1. Lets make a table:

|iteration|x|i|
|---|---|---|
|init|0|0|
|1|1|1|
|2|2|1|
|3|3|1|
|4|4|1|

As you can see, the `i = i + 1` is ignored as soon as x reaches 2. It's because #CONTINUE ignore the codes below it, but it does not stop the loop unlike #BREAK does.