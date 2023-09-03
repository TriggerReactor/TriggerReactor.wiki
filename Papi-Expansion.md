##### %tr_{variable name}% `%tr_my_global_var%`
Get TriggerReactor's global variable "my.global.var", same as {"my.global.var"}

- You can add `<uuid>` in between to replace it to the uuid of the player who is parsing the placeholder. `%tr_my_global_<uuid>_var%` will become `%tr_my_global_37110ec7-6ae5-4706-b182-6662001f444f_var%`

##### %tr_?{variable name}% `%tr_?my_global_var%`
Get TriggerReactor's temporary global variable "my.temp.global.var", same as {?"my.temp.global.var"}

- You can add `<uuid>` in between to replace it to the uuid of the player who is parsing the placeholder. `%tr_my_global_<uuid>_var%` will become `%tr_my_global_37110ec7-6ae5-4706-b182-6662001f444f_var%`

##### %tr_version% `%tr_version%`
Get version String of TriggerReactor

##### %tr_run_\<expression\>%
Execute the trg script and return the result

- `%tr_run_{"test"} * 33 / 2.0 + 123%`