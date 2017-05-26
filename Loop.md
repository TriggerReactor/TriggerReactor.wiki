There is only one loop you can use with TriggerReactor, the WHILE loop.

WHILE loop basically will execute the code between itself and ENDWHILE.

Basic structure look like this

    WHILE <some condition>
        <your codes>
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
    
    #MESSAGE "움직이면 캔슬 됩니다."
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
            #MESSAGE "캔슬됨"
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