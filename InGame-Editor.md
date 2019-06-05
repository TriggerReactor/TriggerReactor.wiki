In-game Editor is one of the representative functions of TR. Many of the scripting plug-ins we've been using were not able to check syntax through the view command or add them to a single line. This method was very cumbersome because it repeated the process of adding and verifying a few lines of syntax. To overcome these drawbacks, our developers who already know this, introduced a so-called "InGame Editor" that allows users to freely create and delete phrases such as Windows Notepad using In Chat.

Where can I see the In-game Editor?
In-game Editor was created to make it easier for users to write syntax. In other words, the In-game Editor is ready to use when you create a trigger that creates a syntax in in-game.

Most of the triggers that create syntax in InGame are:

* Click Trigger
* Work trigger
* Command trigger
* Custom trigger
In fact, all but Named Triggers use the InGame Editor. However, in order to use the four triggers shown most often, please understand that I have mentioned in the text.

Using the In-game Editor
We will explain the Click Trigger, which is the most frequently used in-game editor, as an example.

First, to enter the syntax, type:

<lines>
/trg c
<lines>

If you type, you will see the In-game Editor not appearing and only the unknown English in the chat window for a long time:

In edit mode, you cannot receive any message from the other users. 
You can type save or exit anytime to escape from the edit mode. 
If the code is more than one line, you can go up or down by typing u and d. 
When you are doing so, you can provide number of lines to skip(for example, d 10 will move down 10 lines). 
If you don't provide the number, the default value 1 will be used instead. 
il to insert a new line and dl to delete current line. 
Look for << sign to see where you are currently at. 
You can also type anything and press Tab key to copy the code where the cursor is pointing. 
Because of how minecraft client is made, you need to specify space with ^ to insert spaces. 
For example, you might can add four spaces before the code like this:

^^^^#MESSAGE "Hi"

Now enter anything to continue.

In edit mode, you can not view other players' chats or send chats.
You can exit edit mode at any time by typing save or exit.
If the syntax to input is longer than one line, you can use u and d to go to the top or bottom line.
When you use u and d, you can also give a number directly to what line to move (for example, d 10 goes down by 10 lines)
If u and d are used, if you do not provide a number to move a few lines, the default 1 line will be moved.
il is an abbreviation for insert line, "add line", and dl is "delete line" for abbreviation of delete line.
You can see the line you are currently editing with the << mark.
Type anything and press Tab to copy the entire line that is currently being edited (<< line) into the input window.
Because of the design type of the MyCraft client, you must enter ^ instead of the spacebar when entering spaces.
For example, if you want to put four spaces in front of your code, you should type ^^^^ # MESSAGE "Hi".
Enter anything and go to In-game Editor.
Is there too much content? Fine. I'll explain it step by step..

1. After the long English comes out, enter anything and enter.
If you enter anything in the chat after the long English spoken above,

save, exit Click Trigger
-----------------------------------------------------------------------
1. <<















----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
It will be displayed as above. You are looking at InGame Editor. You can see that there are lots of spaces, like a spine, and you can add lines, type phrases, and so on.

Try typing something in the chat.
Type something in the chat (without the slash '/') and hit enter (enter ABC in the example)

save, exit Click Trigger
-----------------------------------------------------------------------
1. ABC <<















----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
As you can see, in the editor state, everything you type in the chat is entered in the line you are editing.

If you enter CEF in Chat in the idle state,

save, exit Click Trigger
-----------------------------------------------------------------------
1. CEF <<















----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
The above is entered. That is, there is only CEF, not behind existing ABC. This is the concept of "overwriting".

I saw the process of entering the syntax. However, we enter multiple lines of syntax instead of a single line.

Let's look at how to enter multiple lines of syntax instead of just one line.

Please enter il in chat.
If you enter il in chat,

save, exit Click Trigger
-----------------------------------------------------------------------
1. CEF <<
2.














----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
As shown above, you can see that 2. is added to the space that you were in. As mentioned earlier, il is an abbreviation for "insert line" and adds a line. In other words, you can see that line 2 is created by adding a line to the syntax that you were in.

il creates a line just below the line with the current cursor <<.

However, adding a line does not move it to that line. How would you like to move to line 2 in this situation?

Type d in chat.
If you type d in chat

save, exit Click Trigger
-----------------------------------------------------------------------
1. CEF
2. <<














----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
You can see that the << mark has been moved to line 2 as above. But do not mistake it! d is not "move to a new line"!

As mentioned earlier, d is an abbreviation for "down", and it moves down by one line unless you enter a number after it. If you enter d 2, it moves down two lines.

On the other hand, what if you want to move up again?

Type u in chat.
If you type u in chat,

save, exit Click Trigger
-----------------------------------------------------------------------
1. CEF <<
2.














----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
You can see that the << sign has moved to line 1 as above. As mentioned earlier, ** u is an abbreviation for "up", and it goes up one line unless you enter a number after it.

If you type u 2, move up 2 lines **

So far we have added a line to il and moved the line to u, d. So how do we delete the line now?

Try dl in chat.
Suppose the cursor is at 1. CEF <<. If you enter dl in chat,

save, exit Click Trigger
-----------------------------------------------------------------------
1. <<















----------------------------------------------------------------------
u <lines>, d <lines>, il, dl
One line will be deleted as above. That is, dl deletes the line where the cursor << is located, and the statement is also deleted.

Now let's say you have completed the syntax. So now you need to save the syntax you entered? How do I save a phrase?

Type save into chat.
If you type save into chat,

save
The above save will be displayed as it is. If this message appears, it means that the save was successful.

In other words, save literally means save.

If you entered the editor mode incorrectly, or you entered the syntax, but you want to delete it without saving it, what should you do?

Type exit in chat.
If you enter exit in chat,

Are you sure to exit? Unsaved data will be deleted! Type yes to exit or type anything to cancel.
If you translate it in English as above,

If you translate it in English as above,
Type 'yes' to exit editor mode and return to the original chat. To cancel the exit, type 'anything'.
As above.

You can leave the editor mode by typing yes as in the translated text, and all the syntax you are writing will be deleted.

Enter anything other than yes to cancel the exit.

So far, we have learned how to write syntax in the in-game editor. It is very beneficial to learn once.