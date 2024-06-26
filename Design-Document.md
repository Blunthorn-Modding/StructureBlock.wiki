StructureBlock is a Mod for Minecraft 1.20.X, which is designed to block the breaking of blocks within Structures. 

## Goal
StructureBlock should be able to block breaking and placement of blocks within a structures bounding boxes.
The locking of a structure can be defined in two ways - Total lock and partial lock: 
* Total lock stops the breaking and placement of all blocks within a structure. Can be set seperatly.
* Partial Lock stops the breaking and placement of defined blocks within a structure. It should be possible to decide if all placement should be possible, or only certain blocks, while still being able to define specific blocks that can be broken. 

For determining how a structure can be locked by modpack authors:
1. A config file where the id's of structures can be listed for both breaking and placement. 
2. A datapack-like config setup that allows defining the partial lock for a structure. Can be used to block individual blocks per structure.

If a structure is locked the players should be made aware of it with two ways:
1. If a player tries to breaks a block in a locked structure, they get a message telling them that the block is part of a locked structure.
2. If a player enters a structure/comes near one, they get notified that they enter a structure that is breaking/placement protected (with the option to say: "Following blocks can be broken..." in chat (part of config))


There should be an option to unlock a structure at a certain location. The condition for unlocking a structure needs to be defined in the partial lock config, or can be unlocked via a command.

## config.json 
```yaml
use_expanded_boundingbox: true/false          #decide if the mod should use a small or large bounding box
utilize_locked_structures_config: true/false  #decide if the locked_structures config file should be used
utilize_datapack_configs: true/false          #decide if the locking information from structure datapacks should be used, if available
notify_player_on_breaking: true/false         #decide if the player get's notified of a locked structure when breaking a block
notify_player_on_entering: true/false         #decide if the player get's notified of a locked structure when getting near a structure
allow_structure_unlock: true/false            #decide if structure can be unlocked after condition X is met
operator_by_pass: true/false                  #decide if operators can bypass breaking and placement restrictions
locked_structure_interaction_message: ""      #Customize the message sent when a player performs a forbidden message in a structure
```
## locked_structures.json
```json
{
"breaking_and_placement": [],
"breaking": [],
"placement": []
}
```

## Partial Lock Datapack structure
To allow the partial locking of structures as defined above a datapack with the following structure needs to be created:

```
├── Datapack Main Folder
│   ├── data
│   │   ├── structureLock
│   │   │   ├── structures
│   │   │   │   ├── structure_example_1.json
│   │   │   │   ├── structure_example_2.json
│   │   │   │   ├── structure_example_3.json
│   ├── pack.mcmeta
│   ├── pack.png
```

### structure_example_1.json
```json
{
"block_all_breaking": true/false,
"block_all_placement": true/false,
"unlock_criteria": "",
"utilize_unlock_criteria": true/false,
"structure_discovery_message": "Lorem ipsum....",
"structure_discovery_info": "These blocks can be broken....",
"display_structure_discovery_info": true/false,
"breaking_and_placement": [],
"breaking": [],
"placement": []
}
```