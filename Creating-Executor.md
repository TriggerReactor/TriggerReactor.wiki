You can already do many things with Executors, but you can do even more if you decided to make your own Executor. In order to make Executor, you need to know both Bukkit API and javascript pretty well. 

## Learn from Example

    function MESSAGE(args){
        var str = "";
        for(var i = 0; i < args.length ; i++)
            str += args[i];
        player.sendMessage(ChatColor.translateAlternateColorCodes(Char('&'), str));
        return null;
    }

This is probably the most used Executor, and it's also a good example to look at.  Obviously, Whenever you make an Executor, the name of javascript function has to exactly match with the file name. If it's MESSAGE.js, function name should be MESSAGE. After creating an Executor, simply type /trg reload to see the change.

**(Saving an Exeuctor doesn't verify the syntax. It's a good idea to test it by making a simple Trigger)**

Lets see what's inside the Exeucuor.

## Arguments

Obviously, the 'args' variable there is the arguments that are passed from Trigger. For example, if #MESSAGE "Hi" "Hello" has executed, the MESSAGE Executor will receive "HI" in args[0] and "Hello" in args[1].

## Return value

You usually just return null and everything will work 99% of the time. But there are some return values if you want to specifically control the Trigger's execution steps. If you return Executor.STOP instead of null, any codes under this Executor will be ignored, and the Trigger will terminate immediately. This is exactly how #STOP trigger stops the Trigger. But as I said, you will return null most of the time anyway, which will indicate normal operation.  Returning anything other than Executor.STOP or null will cause undefined behavior and is never useful.  If you want to return any information to the trigger, create a custom placeholder instead.

**(I believe it will return by default if you don't specify the return value)**

## Bukkit API

Executor runs in bukkit thread; this means that you don't have to worry about the concurrency issue that gives you headache. Just use Bukkit API; there's nothing to worry about.

### Accessing Bukkit class

Bukkit class is a crucial component when you are working on Bukkit API. There are so many things (such as scheduler, plugin manager, etc) that can be accessed via Bukkit class. So, I initialized Bukkit class already for you. What you have to do is just code it. For example, if you take a look at CMDOP.js as an example,

    function CMDOP(args){
        player.setOp(true);
        try{
            Bukkit.dispatchCommand(player, args[0]);
        }finally{
            player.setOp(false);
        }
    
        return null;
    }

you see how we can access Bukkit class directly? It's quite simple.

## Some predefined variables

you might wonder how some of the instances like Player are passed to Executor; the answer is that they are already extracted on run-time. For example, PlayerCommandPreProcessEvent contains several important variables (Player for sure), and you might be wondering how to access it. There is no very 'easy' way to check what variables are available to you, but they are exactly same as they are defined in the class. In PlayerCommandPreProcessEvent, there is a Player field with name 'player', so that's why in Executor, you can directly access this Player instance using 'player' variable. If you do some more research, you might find some more variables, but I think Bukkit class or player variable pretty much all you need.

`Executor.class, Bukkit.class, Location.class, ChatColor.class` -- for static method access

`plugin` -- plugin instance

These are four pre-defined 'Class,' and player and other possible variables are the instance variable of the Bukkit Event.

## Some predefined methods

- get(String) -- get global variable value with given key(String)
- put(String, Object) -- put new global variable(or replace) with given key(String) and value
- has(String) -- check if value exists with given key(String). Returns boolean.

## Using class that is not pre-defined

For those of who never used Nashorn Javascript engine, using Java class in Javascript is quite easy. For example, if you want to instantiate ItemStack, you can do that like this

    var ItemStack = Java.type("org.bukkit.inventory.ItemStack");
    var Material = Java.type("org.bukkit.Material");
    var someItem = new ItemStack(Material.DIAMOND);
    
    player.getInventory().addItem(someItem); 

## Grouping Executors

for 10~20 Executors, it might be not too difficult to find where each Executors is.  But if it's more than 100 or even more, it might be a good idea to group them to make a 'module' of Executors. To do so, just make a folder and put Executor in that folder. And when you write your Trigger, it will be like this:

    #MYFOLDER:MESSAGE "HI"

Folders inside folder?

    #MYFOLDER:MYFOLDERINFODER:MESSAGE "HI"

that's all