* Transformation into a block can be done in 2 ways: with the /blockmorph command and using the GUI
* To turn off the transformation, select air.
# /blockmorph
* This command allows you to turn into blocks without going through the GUI, and is available with level 2 operator rights.
* Syntax: 
#### /blockmorph block[properties]{nbt} (players(optional))
#### /blockmorph blockpos (players(optional))
* Examples:
1. /blockmorph stone
2. /blockmorph oak_door[open=true]
3. /blockmorph minecraft:oak_sign{back_text:{messages:["123","","",""]}}
4. /blockmorph somemode:super_block @a[tag=!admin]
5. /blockmorph ~ ~-1 ~ 
6. /blockmorph 34 64 5 @p
* This command also bypasses the restriction on the player turning while he is turned into TNT and has activated his fuse.
# GUI
* **You can open the GUI with the Y button.**
* All blocks are sorted based on items tabs in the same order as in the creative inventory.
* The search tab contains all blocks from the registry (all possible game blocks, including other mods and technical blocks)
* All technical/unsortable blocks are automatically placed at the end of the operator tab. (blocks such as: portal to nether, floor sign version for wall, liquids, etc.)
* The button with Steve's face on it allows you to demask (it actually uses the transformation into air)
* When you turn into TNT, you will also have a button with a fuse, when you press it, your fuse will light up, and the transformation using the GUI will be blocked
<img width="979" height="897" alt="main" src="https://github.com/user-attachments/assets/9124a91e-d198-4519-89f3-759acd5bf615"/>