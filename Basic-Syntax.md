## Left to Right and Top to Bottom

In TriggerReactor, commands are read **from left to right, and then top to bottom**.

    #MESSAGE "hi"; #MESSAGE "hi2"
    #MESSAGE "hi3"

This snippet will print `hi`, `hi2`, then `hi3`.
 
### Separating Statements

A statement is a single complete command.  The example above has 3 statements.
Each statement must be separated by either a semicolon or a new line.

If the first line in the example were missing the semicolon, like this:

    #MESSAGE "hi" #MESSAGE "hi2"

TriggerReactor will attempt to process both commands as one statement, causing an error.
Use one of the following techniques to properly separate statements:

    //This is when a semicolon is used correctly
    #MESSAGE "hi"; #MESSAGE "hi2"
    
    //This is when a new line is used correctly
    #MESSAGE "hi"
    #MESSAGE "hi2"

## Comments

In the previous example, you’ll notice some text preceded by `//`.  This is called a comment.  Any text inside a comment is ignored and will not be run with the rest of the script.  They are useful for containing important information meant to be seen by anyone reading your code.

    #MESSAGE "&l&cYou do not have enough money" //red and in bold, so players will notice it

The first line contains a single line comment.  Any text from the `//` symbol all the way until the end of the current line will be ignored, even if it contains code that could be executed.

If you need a large comment, you can also use a multi-line comment:

    /* Grief Protection v0.3
    A script by John Smith
    To see configuration options, run /gpconfig */

The contents of a multi-line comment are also ignored, even if it contains executable code.

## Define Value's Type
TriggerReactor scripts can interact with many different types of data.  This section defines the most common types: String, Integer, and Boolean.

### Defining String
String is a type that represents a piece of text.  Strings are used when interfacing with data such as item names, chat messages, and usernames.

To put a String value inside of your script, the text must be surrounded by a double quotes `"` so that TriggerReactor knows that the text should be treated as a String value and not executable code.

For example, if you want this sentence to be defined as a String: `HI I'm Mr.John!  Nice To meet you!`

You just attach **"**  on start and end of the sentence:`"HI I'm Mr.John!  Nice To meet you!"`


&nbsp;

#### **BUT** then, **how can we add variable that has String value?**

As you know, **'+ (plus symbol)'** means "ADD". And this symbol is also used to put two String together.

For Example, `"HI! MY NAME IS JEFF!"` is also can be `"HI!" + "MY NAME IS" + "JAFF" + "!"`

If you use this way, you can also use variable with String value like, `"HI! MY NAME IS "+$playername+"!"` 
(By the way, $playername returns name of a player(who executed a trigger))

### Defining Integer

**What is Integer? It's just number**, actually netural number, negative number or 0 (from -2,147,483,648 to 2,147,438,647). We can **calculate** with this value, like `1 + 1 = 2`, and defining it is really simple. 

**Try it yourself!**

    A = 22
    str = "Hi! My age is: "
    #MESSAGE str + A

This will print `Hi! My age is: 22` indeed.

It's because when Trigger Reactor's **+ (plus symbol)** is encountered and either left or right hand operand is String, the non-String type will be **automatically converted to String type** and then **concatenated together**.

---

If you are Java enthusiast and want to do this manually:

First, you have to add  `IMPORT java.lang.String` on the top of your code. Then, use `String.valueOf(int)`.
This might be complex java code for you, but it's simple. Think this way, **"valueOf() method switches Type of value."` For example:

    IMPORT java.lang.String
    A = 22
    str = "Hi! My age is: "
    strA = String.valueOf(A)
    #MESSAGE str + strA


This code will work, and perfectly prints "Hi! My Age is: 22". 

### Defining Boolean

Boolean is **'0 or 1', or 'True or False'.** This type of value has only both true or false.
#### As a result, you can define Boolean value with `true` or `false`
For Example:

    bool = false
    IF bool == false
        #MESSAGE "Hi"
    ELSE
        #MESSAGE "Bye"
    ENDIF

This code will print `Hi`, because bool has **false** value.
