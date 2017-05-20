|Command|Description|Example|
|:------|:------|:------|
|/trg|Show all the available commands|/trg|
|/trg walk[w]|Create a walk trigger|/trg w #MESSAGE "HI"|
||Create a walk trigger with multiple lines of code|/trg w|
|/trg click[c]|Create a click trigger|/trg c #MESSAGE "HI"|
||Create a click trigger with multiple lines of code|/trg c|
|/trg command[cmd] <command name>|Create a command trigger|/trg cmd test #MESSAGE "test command entered"|
||Create a command trigger with multiple lines of code|/trg cmd test|
|/trg variables[vars] Item <key>|save the item on hand into global variable named <key>|/trg vars Item test.items.item1|
|/trg variables[vars] Location <key>|save your location into global variable named <key>|/trg vars Location test.locations.loc1|
|/trg variables[vars] <key> <value>|save <value> into global variable named <key>|/trg vars test.value 555|
|/trg delete[del] variables[vars] <key>|remove the variable named <key>|/trg del vars test.value|
|/trg delete[del] command[cmd] <key>|remove the command trigger named <key>|/trg del cmd test|
|/trg search|show all the click/walk triggers in the current chunk as glowstone|/trg search|