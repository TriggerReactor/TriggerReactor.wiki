## Global Variables

It's not always so easy to gather information just using the provided local variables. So you can create **your own variable that can be shared among all triggers!** Then you will have to save **the data outside of this box**, and that's the whole purpose of global variable. _And these variables will be permanent unless you manually delete them._

### Using Global Variable

In fact, its usage is not so different than using local variables. Just **you need curly bracket ({ and }) around the variable name.** Unlike the dot(.) of local variable, the **dot in global variable** is not used as accessing the data inside the variable. Instead, it **represent the data tree representation in yaml file**. If you remember how config.yml looks like, they have tree like structure.

For example

    Plugin:
        Enabled: true

In one string, we can represent it as **Plugin.Enabled**. So if you write {"Plugin.Enabled"} in TriggerReactor, it will try to acceess the value of Enable under the parent node Plugin inside the yaml file. _These variables can be found in the Plugin folder's vars.yml._

So if you understand the yaml stuff, everything is quite simple. If you want to message something in vars.yml,

~~#MESSAGE {Plugin.Enabled}~~

is all you need to do. The Player will see 'true' message on the chat box.

**Starting from version 0.1.1:**
**Global Variable id should now be String!**

    #MESSAGE {"Plugin.Enabled"}

**Because the id is String, you can append it like this**

    #MESSAGE {"players."+player.getName()+".points"}

### Creating Global Variable

There are two ways of creating global variable: either inside the trigger or inside the game.

* inside the trigger

You will need to use assignment operator which is '='.

For example, this code will create a new global variable if not exist. Though, if one already exists, it will be replaced with new value.

    #MESSAGE "Going to assign 20.0 into global variable x.y"
    {"x.y"} = 20.0
    #MESSAGE {"x.y"}

yes, use **curly bracket** to notify TriggerReactor to know you want it as global variable.

* In game

if you want to set variables in game, use **/trg vars** command. You can save simple variables using /trg vars, but you can also save item or location.

    /trg vars Location locations.test -- saving your current location into global variable locations.test
    /trg vars Item items.test -- saving the item you are holding on the hand into global variable items.test
    /trg vars some.value 20.0 -- saving 20.0 into global variable some.value (this one has backward order. Be careful!)