# Placeholders

TR has placeholders for commonly used variables. For even more placeholders, install [PlaceHolderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

- #MESSAGE and #BROADCAST automatically parse the placeholder if PlaceHolderAPI is installed. (#MESSAGE "Hi %playername%")
- You also can directly parse it using placeholder. placeholder.parse(Player, String) (#MESSAGE placehoder.parse(player, "Hi %playername%"))

### Player

|Placeholder|Type|Desc|
|:------|:------|:------|
|$playername|String||
|$playeruuid|String||
|$helditemname|String||
|$helditemdisplayname|String||
|$helditemid|Number||
|$playerloc|String||
|$playerlocexact|String||
|$issprinting|Boolean||
|$issneaking|Boolean||
|$health|Number||
|$worldname|String||
|$biome|String||
|$gamemode|String||
|$food|Number||
|$exp|Number||
|$air|Number||
|$isop|boolean||
|$isflying|boolean||
|$haspermission:{String}|boolean||
|$helditemlore:{Number}|String||

## Planned

|Placeholder|Type|
|:------|:------|
|$server_name:{String}|boolean|
|$server_motd:{String}|boolean|
|$server_online_player:{String}|boolean|
|$server_max_player:{String}|boolean|