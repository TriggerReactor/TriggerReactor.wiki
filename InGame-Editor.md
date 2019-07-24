In-game Editor is one of the representative functions of TR. Many of the scripting plug-ins we've been using were not able to write the scripts in the game. This way was very cumbersome if all you have to do is to write few lines of codes or if you have a server running on a host, and do not want to write the script, upload it, and then reload. To overcome these drawbacks, a so-called "InGame Editor" is introduced so that users can freely create and delete phrases in-game chat. (If you have experience with 'vi' editor of Linux distro, it's the similar idea)

### Where can I find the In-game Editor?

The in-game editor appears whenever you create new Triggers without the quick code arguments.

---

Most of the triggers that support in-game editor are:

* Click Trigger
* Work trigger
* Command trigger
* Custom trigger

---

In fact, all but Named Triggers can use the InGame Editor. However, in order to use the four triggers shown above, see the Wiki page dedicated to the Triggers their own for more details.

# Using the In-game Editor

Let us take a look at the Click Trigger, which is the most frequently used in-game editor, as an example.

---

First, to start the editor, type:

`/trg c`

You will now see the In-game Editor appearing with something similar to this message:

```
In edit mode, you cannot receive any message from the other users. 
You can type save or exit anytime to escape from the edit mode. 
If the code is more than one line, you can go up or down by typing u and d. 
When you are doing so, you can provide number of lines to skip(for example, d 10 will move down 10 lines). 
If you don't provide the number, the default value 1 will be used instead. 
il to insert a new line and dl to delete current line. 
Look for << sign to see where you are currently at. 
You can also type anything and press Tab key to copy the code where the cursor is pointing. 
Because of how minecraft client is made, you need to specify space with ^ to insert spaces. 
For example, you might can add four spaces before the code like this: ^^^^#MESSAGE "Hi"
Now enter anything to continue.
```

---

1. Now enter anything to continue

```
save, exit Click Trigger
-----------------------------------------------------------------------
1. <<















----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
```

It will be displayed as above. You are looking at InGame Editor. You can see that there are lots of spaces, and in here, you may add lines, enter scripts, and so on.

Try typing something in the chat.
Type something in the chat (without the slash '/') and hit enter (enter ABC in the example)

```
save, exit Click Trigger
-----------------------------------------------------------------------
1. ABC <<















----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
```

As you can see, in the editor state, everything you type in the chat is entered in the line you are editing.

If you enter CEF again in Chat,

```
save, exit Click Trigger
-----------------------------------------------------------------------
1. CEF <<















----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
```

That is, there is only CEF, which replaced ABC. This is the concept of "overwriting".

Now we know how to enter a single line. However, we want to enter multiple lines for more exciting stuff!

Let's look at how to enter multiple lines.

enter `il` in chat

If you enter il in chat,

```
save, exit Click Trigger
-----------------------------------------------------------------------
1. CEF <<
2.














----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
```

As shown above, you can see that 2. is added to the space that you were in. As mentioned earlier, il is an abbreviation for "insert line" and adds a line. In other words, you can see that line 2 is created by adding a line below to the code that you were in.

_il creates a line just below the line with the current cursor <<._

However, adding a line does not move it to that line. How would you like to move to line 2 in this situation?

Type `d` in chat.

If you type d in chat

```
save, exit Click Trigger
-----------------------------------------------------------------------
1. CEF
2. <<














----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
```

You can see that the << mark has been moved to line 2 as above. But do not be confused! d is not "make a new line"!

As mentioned earlier, d is an abbreviation for "down", and it moves down by one line unless you enter a number after it. If you enter d 2, it moves down two lines.

On the other hand, what if you want to move up again?

Type `u` in chat.

If you type u in chat,

```
save, exit Click Trigger
-----------------------------------------------------------------------
1. CEF <<
2.














----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
```

You can see that the << sign has moved to line 1 as above. As mentioned earlier, ** u is an abbreviation for "up", and it goes up one line unless you enter a number after it.

If you type u 2, move up 2 lines **

So far we have added a line with `il` and moved the line with `u` and `d`. So how do we delete the line now?

Try `dl` in chat.

Suppose the cursor is at 1. CEF <<. If you enter dl in chat,

```
save, exit Click Trigger
-----------------------------------------------------------------------
1. <<















----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
```

One line will be deleted as above. That is, dl deletes the line where the cursor << is located, and the statement is also deleted.

Now let's say you have completed the code. So now you need to save the codes you have written by far.

Type `save` into chat.

If you type save into chat,

```
save
```

The `save` will be displayed as it is. If this message appears, it means that the save was successful.

If you entered the editor mode incorrectly, or you entered the wrong code and do not want to save it, what should you do?

Type `exit` in chat.

If you enter exit in chat,

```
Are you sure to exit? Unsaved data will be deleted! Type yes to exit or type anything to cancel.
```

Enter anything other than yes to cancel the exit.

[Be written by Pro_Snape and translated by contributors]