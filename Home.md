# Welcome to the StructureBlock wiki!

StructureBlock is a mod that will allow you to ensure structures are protected.

## Getting started
After launching the game (client or server, depending on where you're using it), it will create two config files for you.  <br>
`config/structureblock/config.properties` <br>
`config/structureblock/locked_structures.json` <br>
These files allow you to customize the behaviour of the mod.

### config.properties
This is the general config file for the mod, where you can change the settings of the mod.<br>
**TIP:** If your game or server is already running, use the `/sb reload` command to reload the config without restarting your game/server!

```properties
# StructureBlock Config

# If true, will use the structure's large bounding box
use_expanded_boundingbox=false
# If true, will send a message to the player when they try to break a block
notify_player_on_break=true
# If true, will send a message to the player when they enter a locked structure [ UNUSED AS OF NOW ]
notify_player_on_enter=false
# If true, operators will not be affected by restrictions
operators_bypass_restrictions=false
# If true, players in creative will not be affected by restrictions
creative_bypass_restrictions=true
```

### locked_structures.json
This is the file where you will be able to customize what structures are locked. Add structures that you do not want people to break things in to the "breaking" list. Add structures you do not want people placing blocks in to the "placement" list. Add structures you do not want either action to be possible to the "breaking_and_placing" list.<br>
<br>
**Default file**
```json
{
  "breaking_and_placing": [],
  "breaking": [],
  "placement": []
}
```

For example, if you want to protect a plains village, you would enter the ID of the village into one of the lists, like so:
```json
{
  "breaking_and_placing": [
    "minecraft:village_plains"
  ],
  "breaking": [],
  "placement": []
}
```
This will ensure the plains village is protected. <br>
**TIP:** To find out what ID a structure has, use the `/sb block_info` command! It will give you the ID of the structure you are currently in. Click the ID to copy to clipboard. <br>
<br>
Sometimes, you want a lot of structures to be protected. That's why we're introducing the _wildcard_! Simply use a `*` as a placeholder, to allow for more than one structure to be locked by one entry. Let's look at the village example again, but this time we will protect all villages:
```json
{
  "breaking_and_placing": [
    "minecraft:village_*"
  ],
  "breaking": [],
  "placement": []
}
```
Now, any structure ID that starts with `minecraft:village_` will be blocked. The `*` wildcard can be placed anywhere in the ID. Adding `*_desert` as a locked ID, would block any ID, from **ANY** mod that ends on `_desert`. <br>
<br>

***
If you have any questions or feature requests, you can [create an issue](https://github.com/WouterB15/StructureBlock/issues/new) or join our [Discord server](https://discord.com/invite/8z63AhuDZg).