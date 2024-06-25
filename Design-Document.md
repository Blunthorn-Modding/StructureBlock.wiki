StructureBlock is a Mod for Minecraft 1.20.X, which is designed to block the breaking of blocks within Structures. 

## Goal
StructureBlock should be able to block breaking and placement of blocks within a structures bounding boxes.
The locking of a structure can be defined in two ways - Total lock and partial lock: 
* Total lock stops the breaking and placement of all blocks within a structure. Can be set seperatly
* Partial Lock stops the breaking and placement of defined blocks within a strcutre. It should be possible to decide if all placement should be possible, or only certain blocks, while still being able to define specific blocks that can be broken. 

To determine if a sturcture should be locked and how three options are availble:
1. A config file for mod-pack authors where the id's of structures can be listed for each breaking and placement. 
2. A Datapack for a certain structure/structure mod that allows the partial lock defining for a structure.
3. An Option for Structure mod/datapack authors to add a json file that defines the locking for each of their structures, as well as one or more files for partial lock config. 

If a structure is locked the players should be made aware of it with two ways:
1. If a player tries to breaks a block in a locked structure, they get a message telling them that the block is part of a locked structure.
2. If a player enters a structure/comes near one, they get notified that they enter a structure that is breaking/placement protected (with the option to say: "Following blocks can be broken..." in chat (part of config))


There should be an option to unlock a structure at a certain location. The condition for unlocking a structure needs to be defined in the partial lock config. 

## config.json 
<br>`structure-bounding-box: narrow/expanded      //determine the size of the bounding box`</br>
<br>`utilize-modpack-config: true/false           //decide if the modpack config file should be used`</br>
<br>`utilize-mod-configs: true/false              //decide if the locking information from a structure mod should be used, if available`</br>
<br>`notify-player-on-breaking: true/false        //decide if the player get's notified of a locked structure when breaking a block`</br>
<br>`notify-player-on-entering: true/false        //decide if the player get's notified of a locked structure when getting near a structure`</br>
<br>`allow-structure-unlock: true/false           //decide if structure can be unlocked after condition X is met`</br>

## locked_structures.json
<br>`breaking_and_placement: {}`</br>
<br>`breaking: {}`</br>
<br>`placement:{}`</br>


## MVP
