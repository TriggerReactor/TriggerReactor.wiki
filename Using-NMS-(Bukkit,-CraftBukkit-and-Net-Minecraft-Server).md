## This information is provided by an amateur, not a professional, who needed to understand how to use NMS, especially its involvement in TriggerReactor. Feel free to correct and complement different things.
### The information will not be lengthy, as there are not that many things to talk about. Here you will find basic, concise, and useful information on using NMS in TriggerReactor.
***
### What is important to understand?
1. If you use the Spigot core, NMS methods, fields and internal classes will be obfuscated on any version, which means that instead of conditionally using `WorldServer#setDayTime(long arg0)`, you will need to use `WorldServer#b(long arg0)` (example from real code), and on different versions, methods will often have different obfuscated names.
2. If you use the Paper core and above, then on versions starting with 1.20.5, the situation changes: NMS methods, fields and internal classes are no longer obfuscated, but have a normal appearance, for example, `WorldServer#setDayTime(long arg0)`, which is much better and more convenient.
3. The import of NMS classes will be the same everywhere starting from version 1.17 and above, full classes always and everywhere have a direct and unobfuscated format, for example, `net.minecraft.server.level.WorldServer` (will be available in Spigot and above from 1.17 version) or `net.minecraft.server.level.ServerLevel` (will only be available in Paper on versions 1.20.5+). Up to 1.17, classes have the version package in their names, for example, `net.minecraft.server.v1_16_R3.WorldServer`. Don't confuse regular classes with internal classes, they are still subject to obfuscation! For example, `net.minecraft.server.level.ServerLevel$EntityCallbacks` on Paper 1.20.5+ will not be the same on Spigot, but `net.minecraft.server.level.WorldServer$a` (this option is also available on Paper 1.20.5+).
4. The import of CraftBukkit (the connection between Bukkit and NMS) classes is always without obfuscation and will also depend on the core and version, for example, in Spigot 1.20.6 it will be `org.bukkit.craftbukkit.v1_20_R4.CraftWorld` (the version package changes depending on the version), and in Paper 1.20.5+ it will simply be `org.bukkit.craftbukkit.CraftWorld` (but the version package option also works).
5. BUT! Importing CraftBukkit classes at runtime (in TriggerReactor scripts), unlike Java code in plugins, is often unnecessary because the Java compiler requires type casting, for example, `org.bukkit.World` to `org.bukkit.craftbukkit.CraftWorld`, but in the script we immediately get an object of the CraftWorld class, not the World interface, and the ability to use all the functionality of CraftWorld, including obtaining an object of the NMS class `net.minecraft.server.level.WorldServer`.
***
### Where to find documentation for NMS and CraftBukkit?

When working with CraftBukkit, its source code can be found [here](https://hub.spigotmc.org/stash/projects/SPIGOT/repos/craftbukkit/browse), you can also select the desired version from the Branches drop-down list.
When working with NMS, [this](https://mappings.dev/index.html) is an extremely useful tool where you can view all the necessary methods, fields and classes for different versions, cores, mappings, and so on. Also, on Paper cores and above from version 1.20.5, you can find obfuscated code and its unobfuscated mappings at plugin/.paper-remapped/mappings (the file can be opened with any text editor).
***
### Examples:

Unlike Executors and Placeholders, Triggers have their drawbacks in certain cases due to the custom interpreter (especially in versions with obfuscated code), so Executors and Placeholders will be used in the examples.

**For example, here is a small example of a quick chunk processing placeholder for counting the number of blocks in it. We are using Paper version 1.20.1, which, as we already know, is no different from Spigot 1.20.1, so the fields and methods are obfuscated here, which adds version dependency, but nevertheless, the code works fine and well:**
```javascript
/*******************************************************************************
 *     Copyright (C) 2018 wysohn
 *     Copyright (C) 2022 Ioloolo
 *
 *     This program is free software: you can redistribute it and/or modify
 *     it under the terms of the GNU General Public License as published by
 *     the Free Software Foundation, either version 3 of the License, or
 *     (at your option) any later version.
 *
 *     This program is distributed in the hope that it will be useful,
 *     but WITHOUT ANY WARRANTY; without even the implied warranty of
 *     MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 *     GNU General Public License for more details.
 *
 *     You should have received a copy of the GNU General Public License
 *     along with this program.  If not, see <http://www.gnu.org/licenses/>.
 *******************************************************************************/

var Blocks = Java.type("net.minecraft.world.level.block.Blocks");
var PalettedContainer$CountConsumer = Java.type("net.minecraft.world.level.chunk.DataPaletteBlock$b");

function getChunkBlocksCount(args) {
    var c = args[0]; // Chunk
    var world = c.getWorld(); // Obtain the chunk's world, it is already CraftWorld
    var nmsChunk = world.getHandle().d(c.getX(), c.getZ()); // Obtain the NMS world, then obtain the NMS chunk, the same as "world.getHandle().getChunk(c.getX(), c.getZ())"

    var count = 0;
    var sections = nmsChunk.d(); // Obtain the chunk sections, the same as "nmsChunk.getSections()"
    java.util.Arrays.asList(sections).forEach(function (s) {
        if (s === null || s.c()) return; // Check whether the section is null or contains only air, "s.c()" is the same as "s.hasOnlyAir()"
        var palette = s.h(); // Obtain the sections states/palettes, the same as "s.getStates()"

        // Function to process the palettes
        var consumer = new PalettedContainer$CountConsumer({
            accept: function(state, amount) {
                if (state !== null && state.b() === Blocks.cA) { // Check whether the state is not null and its block is workbench, "state.b() == Blocks.cA" is the same as "BlockState.getBlock() === Blocks.CRAFTING_TABLE"
                    count += amount;
                }
            }
        });

        palette.a(consumer); // Run the method, the same as "palette.count(PalettedContainer.CountConsumer<T>)"
    });
    return count;
}
```
Why not use Triggers here? Because in the case of obfuscated code, we will encounter a situation where, roughly speaking, the lambda expression does not understand which function to call, since there are several obfuscated methods “a” and we cannot correctly form the parameters of our method for its call. This problem can be solved directly in the trigger through reflection and dynamic method proxying, but this results in significantly more code and reduced efficiency.

**Or another example of a placeholder for obtaining a villager's profession block location. Paper 1.20.6 is used here, that is, with unobfuscated code:**
```javascript
/*******************************************************************************
 *     Copyright (C) 2018 wysohn
 *     Copyright (C) 2022 Ioloolo
 *
 *     This program is free software: you can redistribute it and/or modify
 *     it under the terms of the GNU General Public License as published by
 *     the Free Software Foundation, either version 3 of the License, or
 *     (at your option) any later version.
 *
 *     This program is distributed in the hope that it will be useful,
 *     but WITHOUT ANY WARRANTY; without even the implied warranty of
 *     MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 *     GNU General Public License for more details.
 *
 *     You should have received a copy of the GNU General Public License
 *     along with this program.  If not, see <http://www.gnu.org/licenses/>.
 *******************************************************************************/

var MemoryModuleType = Java.type("net.minecraft.world.entity.ai.memory.MemoryModuleType");

function getVillagerProfessionBlock(args) {
    var villager = args[0]; // Villager
    var nmsVil = villager.getHandle(); // Obtain the NMS villager
                            
    var jobSite = nmsVil.getBrain().getMemory(MemoryModuleType.JOB_SITE); // Obtain villager's job site
                            
    if (jobSite.isPresent()) {
        var global = jobSite.get(); // Obtain job site global position
        var pos = global.pos(); // Get job site position
        var dim = global.dimension(); // Get job site dimension

        var server = nmsVil.getServer(); // Get server instance
        var level = server.getLevel(dim); // Get level (world) from dimension

        var block = level.getWorld().getBlockAt(pos.getX(), pos.getY(), pos.getZ()); // Get block at job site position
        return "World: " + block.getWorld().getName() + "; X: " + block.getX() + "; Y: " + block.getY() + "; Z: " + block.getZ(); // Return location of the block
    }
    return "None";
}
```
Why is Paper 1.20.6 used here? Because, unfortunately, in versions with obfuscation, the full value of `nmsVil.getBrain().getMemory(MemoryModuleType.JOB_SITE)` is lost, and we get an object that is not `net.minecraft.core.GlobalPos` object, but `net.minecraft.core.BlockPos`, which in turn does not store world data, meaning we cannot obtain either the block type or its full location. Such situations sometimes occur.