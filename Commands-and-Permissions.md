# Commands and Permissions

### Changes

_/trg misc -> /trg item_

## Commands

* **/trg walk {script}** - create a walk trigger
* **/trg click {script}** - create a click trigger
* **/trg command {name} {script}** - create a command trigger
* **/trg inventory {name}** - show inventory commands
    * **/trg inventory {name} create {size}** - create a new inventory. Size can be 9, 18, 27, 36, 45 or 54
    * **/trg inventory {name} delete** - delete an inventory
    * **/trg inventory {name} item {slot}** - set the icon of slot to held item
    * **/trg inventory {name} open** - open an inventory
    * **/trg inventory {name} open** {player} - open an inventory for another player
    * **/trg inventory {name} edit** - edit an inventory
* **/trg area** - show area trigger commands
    * **/trg area toggle** - enable/disable area selection mode
    * **/trg area {name} create** - create new area trigger out of selected region
    * **/trg area {name} delete** - delete an area trigger
    * **/trg area {name} enter {script}** - script to run when region is entered
    * **/trg area {name} exit {script}** - script to run when region is exited
    * **/trg area {name} sync** - enable/disable sync mode
* **/trg repeat** - show repeating trigger commands
    * **/trg repeat {name}** - create a new repeat trigger
    * **/trg repeat {name} interval {time}** - change interval of trigger using format #h#m#s
    * **/trg repeat {name} autostart** - enable/disable automatic start mode
    * **/trg repeat {name} toggle** - start/stop trigger
    * **/trg repeat {name} pause** - pause/unpause trigger
    * **/trg repeat {name} status** - check status of trigger
    * **/trg repeat {name} delete** - delete trigger
* **/trg custom {event} {name} {script}** - create a custom trigger
* **/trg priority {event} {priority}** - set the priority of a custom trigger
* **/trg synccustom {name}** - toggle sync/async mode of a custom trigger
* **/trg item** - show item commands
    * **/trg item title {item title}** - change the title of held item
    * **/trg item lore add {lore)** - add lore to held item
    * **/trg item lore set {line} {lore}** - set lore at specified line
    * **/trg item lore remove {line}** - remove lore at specified line
* **/trg variables {name} {value}** - sets value of a global variable. Omit value to retrieve the value.
* **/trg run {script}** - run a basic script
* **/trg sudo {name} {script}** - run a basic script for a specified player
* **/trg call {named trigger} [codes...]** - run named trigger directly
* **/trg delete {trigger/variable} {name}** - deletes a variable/trigger
* **/trg search** - shows triggers in current chunk as glowstone
* **/trg list [filter...]** - list all triggers
* [**/trg timings** - show timings related commands](https://github.com/wysohn/TriggerReactor/wiki/Timings)
    * **/trg timings toggle** - Turn on/off timings. Off by default.
    * **/trg timings reset** - Reset the current timing info.
    * **/trg timings print** - Print current timing info to the caller.
    * **/trg timings print {file}** - Write current timing info to {file}.timings file.
* **/trg saveall** - saves all scripts, variables, and settings
* **/trg reload** - reload all scripts, variables, and settings

## Aliases

* **trg**: triggerreactor
    * **walk**: w
    * **click**: c
    * **command**: cmd
    * **inventory**: i
    * **area**: a
    * **repeat**: r
    * **synccustom**: sync
    * **variables**: vars
    * **delete**: del

## Permissions

* **triggerreactor.admin** - give access to all trigger reactor commands and tools.
