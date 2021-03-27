## Before reading it

Notice that TriggerReactor provides the command, `/trg run <script>` so that you can try the script without writing them in the script file.

For example, `/trg run #MESSAGE "hi"` will print `hi` in your chat. We recommend you try the samples
provided as examples in the descriptions below to get a better idea of how they work. Most of the examples
use #MESSAGE, so it should be straightforward.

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

If you need a large comment, you can also use a multi-line comment.
Multi-line comments begin with `/*` and end with `*/`
For example:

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

You just attach **"**  onto the start and end of the sentence: `"HI I'm Mr.John!  Nice To meet you!"`


#### Adding String

As you know, the + symbol means to add.  This operator is also used to put two String together.

For Example, `"HI! MY NAME IS JEFF!"` is the same as `"HI!" + " MY NAME IS " + "JEFF" + "!"`

You can also add strings to any other type of value, such as a placeholder that evaluates to a String: `"HI! MY NAME IS "+$playername+"!"`

(For more information about $playername and other placeholders, see [Placeholders](https://github.com/wysohn/TriggerReactor/wiki/Placeholders))

#### Escaping with double quotes
If you want to use double quotes(") in your String, you can simply put \\ right back of the symbol.

For example, if you want to print `you can "do" that`,

    #MESSAGE "you can \"do\" this"

You can also use line breaks inside of a String with \n.

    #MESSAGE "This is on one line\nThis is on another"

You also need to put \\ before a backslash inside of a String so that tr won’t look for a quote or an n after it.

    #MESSAGE "C:\\users"

### Defining Integer

An Integer (often abbreviated as `int`) is a positive or negative whole number, including 0.  (In TriggerReactor, Integers are limited to the range -2,147,483,648 to 2,147,438,647) Integers can accept arithmetic operations, such as -4 - 6.

    #MESSAGE 3 * 9
    #MESSAGE 1 - 900

If you attempt to add an Integer and a String together, the Integer will automatically be converted to a String.

    #MESSAGE "Triangle sides: " + 3 // "Triangle sides: 3"
    #MESSAGE 10 + " ways to die in Minecraft"

---

#### If you are learning java, and want to convert it in manually 
First of all, you should import String class through'IMPORT java.lang.String' and then you can convert Integer value to String using 'String.valueOf(int)'

The code given below looks pretty complicated, but it's easy if you understand how it works.

    IMPORT java.lang.String
    A = 22
    str = "My Age is: "
    strA = String.valueOf(A)
    #MESSAGE str + strA

The code above will print `"My Age is: 22"` when it executed. In conclusion, valueOf()  method is a static method in String class, which converts the value that provided as parameter.

### Defining Boolean

Boolean is binary, 0 and 1, true and false.

#### You can just define it with true and false.

Example:

    bool = false
    IF bool == false
        #MESSAGE "hi"
    ELSE
        #MESSAGE "bye"
    ENDIF

Because the local variable named 'bool' has **false** value, It will print "hi".