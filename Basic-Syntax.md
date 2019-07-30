## Left to Right and Top to Bottom

In TriggerReactor, the codes are **read from left to right, and then top to bottom**.

    #MESSAGE "hi"; #MESSAGE "hi2"
    #MESSAGE "hi3"

How is this code going to be interpreted by TriggerReactor? Just like I said, it reads from left to right, and then top to buttom.

**In the code above, we have two lines of code; the first line has two #MESSAGE executors, separated by semicolon. We call these kind of language 'a statement.' A statement is just a code that contains one task at a time to be executed.**

### Separating Statement

**So how TriggerReactor knows which statement is separate from which statement? To notify that, you have to use either 'enter' or ';(semicolon)' at the end of your statement.**

In the above code example, the first line terminate one statement with semicolon; therefore, TriggerReactor can cut ont statement, #MESSAGE "hi", so that the following code, #MESSAGE "hi2", can be separated by the prior statement. If you were missing the semicolon

    #MESSAGE "hi" #MESSAGE "hi2"

Trigger reactor will process them as one statement, and it will cause error. Unlike we can simply distinguishing those two statements, TriggerReactor will simply process that the statement as whole, and as a result, instead of two separated statements, it becomes one #MESSAGE executor with three arguments passed. 

    //executor arg1 executor arg1 -- This is when semicolon or enter is used correctly
    #MESSAGE "hi"; #MESSAGE "hi2"
    
    //executor arg1 arg2 arg3 -- Notice that missing semicolon caused TriggerReactor to process executor as an argument.
    #MESSAGE "hi" #MESSAGE "hi2"


## Comments

Even though I already used them in example, the comments are useful tool when you want to document your code.

    //#MESSAGE "this is a commnet"
    #MESSAGE "this is not a comment"
    /*#MESSAGE "this is also"
      #MESSAGE "a comment"*/

The first comment is the **'double slash' comment**. The double slash comment can be used when you want TriggerReactor to ignore the entire line next to it before the next line. In example, the first code will be ignore as the double slash is commenting the code next to it. Next line will be not affected.

Another comment is **using '/\* \*/'.** Unline the double slash comment, this comment can be used when you want to specify the region of codes you want to ignore. In the example, the third line starts with /\* comment, and at the forth line, \*/ is closing the comment section. Therefore, the code between /\* and \*/ will be all treated as comment, and it will be ignored by interpreter.

## Define Value's Type
As you know, because Trigger Reactor is one of Minecraft Java Edition's plugins, Trigger Reactor is based on Java. There are some 'Types' we usually use in Java, String, Integer, Double, and Boolean.

### Defining String
String is a type that have a stream of characters, like **"ABCD"** having a stream of 4 characters A, B, C, and D. So if you want to send a message of a sentence to user, you have to use String value mostly.

Then, **how can we make our message defined as String?** It's simple.
If you attach **" (Double Quote)** on start and end of the sentence, then you defined the sentence between those two Double Quotes as **String**.


For example, if you want  this sentence to be defined as **String** on TR: `HI I'm Mr.John!  Nice To meet you!`

You just attach **"**  on start and end of the sentence:`"HI I'm Mr.John!  Nice To meet you!"`


&nbsp;

#### **BUT** then, **how can we add variable that has String value?**

As you know, **'+ (plus symbol)'** means "ADD". And this symbol is also used to put two String together.

For Example, `"HI! MY NAME IS JEFF!"` is also can be `"HI!" + "MY NAME IS" + "JAFF" + "!"`

