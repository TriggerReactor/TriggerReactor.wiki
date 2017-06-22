It's quite simple(?) to support third party plugin in Executors, but it wasn't so easy in Trigger. Since 1.1.0, you can directly access third party plugins using plugin() function. I will teach you how it works.

## Check if plugin is enabled.

If you know exact name of the third party plugin's name, you can use following code to retrieve the Plugin object.

    tt = plugin("Factions")

This will save factions plugin object into tt variable.

Then, to access the public methods, simply use .(dot) like always

    tt.someMethod()

The is quite limited as some plugins use static method to provide API support, but still, it's better than nothing.