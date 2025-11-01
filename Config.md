* You can configure the mod in 3 ways: **by command, by editing the file and through the GUI**
* The configuration file is located at **(game root folder)/config/blockomorph.json** and writes data in Google **JSON** format
* Changing the config is **not available from the "Mods" tab** in forge **and from the ModMenu** in fabric
# Options
0. **Can operator modify config** - this option determines whether **operators can edit other config options from the GUI or command**, if disabled, editing is only available by changing the file, the **option itself is not visible in the gui and command**.
1. **List mode** - determines in which **access mode** the mod will work, in white list mode, black list mode, or access to block **selection by lists** is disabled.
2. **Allowed blocks** - blocks that are **not on this list will be blocked** and you will not be able to turn into them.
3. **Banned blocks** - blocks that are **in this list** will **not be available** for turning into them.
4. **Solid blocks only** - if this option is enabled, you will not have access to blocks that are considered incomplete, namely:
* _Invisible blocks_, such as barrier block, moving piston and etc.
* Blocks that are _smaller than 0.72916_ and _less than 1 full block high_
_(The block size in this case is the arithmetic mean of the lengths of 3 edges of the block along the XYZ axes. If the block is incomplete, such as stairs, then the size of the longest edge along the axis is taken.)_
5. **Disable unbreakable blocks** - **Disables** transformation into **indestructible** blocks (whose **hardness** is set to **-1**)
6. **Player die after destroy** - If enabled, the player **dies when he is broken by another player** or **dies from an explosion**/**explodes himself** when he was turned into TNT. **If not, the player loses the transformation.**
7. **Screen access** - determines which **transformation screens non-operator players** will have **access to**.
8. **Use mode** - determines how players **can interact** with **other players on RMB** if they are **turned into blocks**:
* _Disable_ - the player will **not be able to click** on the block
* _Vanilla_ - the player will be able to **click only on vanilla blocks** (with the prefix "minecraft:")
* _All_ - the player will be able to **click on any blocks**
9. **Place mode** - determines where blocks will be placed when a player holding a block right-clicks another player:
* _Disable_ - nothing will happen, the **click with the block will be ignored**
* _Out_ - the block will **try to be placed next to the player**
* _In_ - the block will be **placed in the player's internal coordinate system**, as if being fixed to it, example:
![placing block in player](https://github.com/user-attachments/assets/25230425-f589-4f44-8845-16d24633bf39)
10. **Hit Reaction** - Determines the reaction of the "block player" to a hit on him:
* _Disable_ - the **block deflects the blow**, the hand bounces back, like in Adventure Mode
* _Braking_ - **standard reaction** to impacts on a block, block cracking
* _Melee_ - when you hit a block, the **vanilla PvP system is triggered**, just like when fighting a monster
* _Projectiles_ - the block can **only be damaged by projectiles**, the reaction to a hand strike is the same as when _Disabled_
* _Full_pvp_ - **combination** of _Melee_ and _Projectiles_ modes
11. **Entity Inside** - Determines whether **block effects** will be applied when **players enter it**, such as slowing down webs, teleportation from portals, etc.
12. **Liquids In Blocks** - Determines whether the physics will be processed and the texture of the liquid **part of the FluidState block** will be rendered, i.e., for example, waterlogged, possibly lavalogged, and the like.(Disabled by default)
13. **Block Client Particles** - Determines whether **client-side block particles**, such as portal howls or fire and crackling sounds from a furnace, will be displayed

[Information about player's internal coordinate system(Technical information that is not needed by most users)](https://github.com/151chit/BlockoMorph/wiki/Internal-coordinate-system-in-the-player-(technical-information))

# /blockmorphconfig command
* This command allows you to configure the mod configuration, including the command block, the operator level is 2.
* Syntax:
#### /blockmorphconfig <option_name> <value/action>
* Examples:
1. /blockmorphconfig playerDieAfterDestroy true
2. /blockmorphconfig screenAccess ALL
3. /blockmorphconfig allowedBlocks add minecraft:acacia_button
* This command cannot change settings that are only available through manual config file editing.

# GUI
* **To open the GUI with settings, press the N button**
* The GUI is also available from operator 2 rights, provided that operators are allowed to edit the configuration
<img width="734" height="696" alt="options" src="https://github.com/user-attachments/assets/533a9ea7-759d-42c4-87f6-ca46dc3e6669" />

## File
* You change the **contents of the file** when the server is **turned off** (if it is on, the changes will be ignored and also overwritten when stopped)