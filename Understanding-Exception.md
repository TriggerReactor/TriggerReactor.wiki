## What is Exception?
the meaning of **'Exception'** in _Oxford Dictionary_ is:
    
    a person or thing that is not included in a general statement
    
We should focus on the words __not included__ and __general statement__. 
So, what the word **'Exception'** in Trigger Reactor(or other programming languages) meana is _**something got unexpected way that is different from expected flow user wrote in code file.**_
Therefore, you can see this document as **"How to understand error message in TriggerReactor?"**
## Why should I have to learn this?
It's simple. **Without understanding error message, you cannot find what's the problem in your code and therefore you would not able to solve your problem when an error comes out.**
You  cannot ask it on Discord everytime you get error, right? that's why we have to know about this.
## Basic form 

    Could not execute this trigger.
      >> Caused by: 
    Could not finish interpretation for [ A ]!
      >> Caused by: 
    P at row[ B ], col[ C ]
      >> Caused by:
    Q
      >> Caused by:
    R
      >> Caused by:
    S 
    ........
      >> Caused by:
    N
    If you are administrator, see console for detail.

---
### A
the part A shows the title of the trigger.
* **WalkTrigger, ClickTrigger**: label-world@x,y,z
  + label: label of the trigger
  + world: world where the trigger is located
  + x,y,z: coordinate of X,Y,Z
* **AreaTrigger, CustomTrigger, InventoryTrigger, NamedTrigger, RepeatTriggers**: name of trigger.

---
### B
the part **B** shows line number of the script where the error occured.

e.g. **`at row[10]~`** means you have error in line number 10.

---
### C
the part **C** shows column number of the script where the error occured.

e.g. **`at row[10] col[14]`** means you have error in line number 10, column 14.

---

### P
the part **P** shows basic information of the error.

e.g. `Error occured while processing Node [type:`**`EXECUTOR`**`, value:`**`'abcd'`**`] at~`

means that you have error related to [Executor](https://github.com/TriggerReactor/TriggerReactor/wiki/Executors),
and the value you gave was **abcd** . This type of error occurs when you use #abcd Executor, which generally doesn't exist.

---

### Q,R,S,.....
the parts, which located after **P** part and before the last **N** part being appeared, contains error informations **step by step**.(this is why this part length can be variable)

e.g.

    [P PART]
      >> Caused by:
    #POTION encountered error.
      >> Caused by:
    <eval>:18 ReferenceError: "helteltymdere" is not defined
      >> Caused by:
    [N PART]

means that you have error in line number 18 on `POTION.js` file in Executor folder. In line 18, "helteltymdere" is located which is unexpected and makes error.

---

### N (IMPORTANT)

N part shows the final error message which give **substantial information** of the error. **You can catch the main topic of the error in this part.**
e.g.

      >> Caused by:
    No Executor named 'dkfa' found!

means that, literally, there's no executor named 'dkfa'. 

So, N part gives most helpful information in most error situation, **HOWEVER**, there's some special case **whose N part explains that something is null.**

## Exception Message related to null value
here's an example:

    Could not execute this trigger.
     >> Caused by:
    Could not finish interpretation for [space]!
     >> Caused by:
    Error occured while processing Node [type: OPERATOR, value: '.'] at row[9], col[14]
     >> Caused by:
    Cannot access [type: CALL, value: 'getType'] at row[9], col[22]! c is null.
    If you are administrator, see console for details.
    
this error occurs when you use `ItemStack#getType()` method with **c**, which has null value.
there's no information about c except for it was null on the line. So it would be a little bit harder to find out why c is null in complex code.

Following code is the one prints the error above:
```java
FOR c = player.getInventory().getContents()
    #MESSAGE c.getType().name()
ENDFOR 
```
**TIP: remember that empty slot represents null, not ItemStack with AIR type.**

## Scarce information on N part
There's also a situation when N part has really small information, such as:
```
Could not execute this trigger.
  >> Caused by:
Could not finish interpretation for [temp]!
  >> Caused by:
Error at row[12], col[11]
  >> Caused by:
Function [type: CALL, value: 'getType'] at row[12], col[11] does not exist or parameter types not match.
  >> Caused by:
getType()
If you are administrator, see console for details.
```
You can see that N part has `getType()` only. this means **you cannot use N part as most informative part of the error message.**

In this case, you should read **P,Q,R,S,...** because one of them would act just like N part. For the example above, the  Q part has most of information through those parts in the message.

Following command is the one prints the error above:
```java
/trg run #BROADCAST event.getType()
```
**TIP: you would get similar error when you use method which does not exist on the instances method list.** 
 
## Frequently appearing N part contents
### Using method on null instance

    Could not execute this trigger.
     >> Caused by:
    Could not finish interpretation for [Trigger]!
     >> Caused by:
    Error occured while processing Node [type: OPERATOR, value: '.'] at row[9], col[14]
     >> Caused by:
    Cannot access [type: CALL, value: 'getType'] at row[9], col[22]! item is null.
    If you are administrator, see console for details.
    
How to solve: **the variable is null, so check the variable is null and make it not null so that the method can work.**

---

### Using inappropriate parameter on method
```
Could not execute this trigger.
  >> Caused by:
Could not finish interpretation for [Trigger]!
  >> Caused by:
Function [type: OBJECT, value: 'spawnParticle'] at row[6], col[13] does not exist or parameter types not match.
If you are administrator, see console for details.
```
How to solve: **the method cannot be used to the instance. Make sure you have right information about the instance you used.**