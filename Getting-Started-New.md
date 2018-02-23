# Getting Started

## Overview

Trigger reactor (TR) has two main components: **Triggers** and **Scripts**. 

### Triggers

Triggers are events that you want TR to react to so it can run your scripts. For example, if we
wanted TR to react to us walking over a set block we can create a walk trigger:

1. Do the command `/trg walk #MESSAGE "Hello!"`
2. Click on a block on the ground
3. Walk over it

If you did everything correctly, you should see `Hello!` show up in chat. 

_**Note:** You can delete this trigger by using the bone tool, or by deleting it in the WalkTrigger folder._

There are many triggers already built into TR, but if you need to, you can use any event. Even those from third party plugins!

### Scripts

Scripts tell TR what you what it to do. In the above example, you are using the #MESSAGE executor. This tells TR that you want to send the player a message in chat.

Scripts can contain:
* Executors
* Placeholders
* Variables
* Conditions
* Arrays
* Loops

## Creating Scripts







