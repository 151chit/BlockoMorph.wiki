# /blockmorph
* This command allows you to turn into blocks without going through the GUI, and is available with level 2 operator rights.
* Syntax: 
#### /blockmorph minecraft:block[properties]{nbt} (players(optional))
* Examples:
1. /blockmorph stone
2. /blockmorph oak_door[opened=true]
3. /blockmorph minecraft:oak_sign{back_text:{messages:["123","","",""]}}
4. /blockmorph somemode:super_block @a[tag=!admin]
* This command also bypasses the restriction on the player turning while he is turned into TNT and has activated his fuse.
# /blockmorphconfig
* This command allows you to configure the mod configuration, including the command block, the operator level is also 2.
* Syntax:
#### /blockmorphconfig <option_name> <value/action>
* Examples:
1. /blockmorphconfig playerDieAfterDestroy true
2. /blockmorphconfig screenAccess ALL
3. /blockmorphconfig allowedBlocks add minecraft:acacia_button
* This command cannot change settings that are only available through manual config file editing.
