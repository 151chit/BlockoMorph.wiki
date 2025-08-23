* **The player's internal coordinate system** functions as a "**mini-world**", supporting **block placement**, **interactions** with them, **redstone mechanisms** and most block functions as if they were actually standing in the world.
* The area available for placement is **limited to a 14x31x14 cube** along XYZ, where **0 0 0 is the player's position**.
* To ensure this functionality, **each server player is assigned a unique id upon registration** (first login to the server), called **PlayerSection**, which contains an **XZ chunk position** , **assigned randomly** in the range from **0 to 1,875,000**.
* **PlayerSection** chunks are located at coordinates in the world starting **from 60,000,000 to 120,000,000 blocks by X**, and they **do not carry blocks** in themselves, but **only serve as a "redirect" to blocks in the player** for the internal systems of Minecraft, which ensures compatibility with mod blocks, each section carries **an area of ​​32x32 blocks**.
* Based on the PlayerSection assigned to the player, a **blockpos link is calculated**, pointing to a block in the player using the formula:
1. X = 60.000.000 + PlayerSection(X) * 32 + (local block X in player coordinate system) + 15
2. Y = 64 + (local block Y in player coordinate system)
3. Z = PlayerSection(Z) * 32 + (local block Z in player coordinate system) + 15
4. and this makes it possible to use, for example: **/setblock X Y Z stone** which would be equivalent to **/blockmorph stone**
* PlayerSection is written to disk in the world in the directory **(world folder)/data/blockomorph.dat** in **NBT** format, where each player **profile UUID corresponds to a PlayerSection** in **encrypted** form.
* **!!!  In case of any problems with the mod, it is recommended to delete this file /\\, then restart the server/logout and enter the single world**
* PlayerSection is encoded into a file from 2 integer XZ values ​​into one integer value (namely Java Long), and at the moment I have not found a publicly available decoder for this type of data, for decoding you need a tool something like "Long ChunkPos Decoder"
* To **automatically edit blocks** on a transformed player (for example, with a command block), you need to transform the player into a block, and then **read its blockpos** (this can be seen **in F3 in creative mode "Targeted Block:"**, as well **as when typing commands like /setblock, /fill**, etc.), after which it can be used for commands, for example /clone.
<img width="480" height="320" alt="coords" src="https://github.com/user-attachments/assets/270cb647-33ae-44bf-bc53-738a4b8d2abf" />

* The state "**Whether the player is transformed**" is determined by the **central block at 0 0 0**, namely, **if it is air, then the player will be a human** regardless of the state of other blocks in the coordinate system.
* **When doing /blockmorph or morphing from GUI, all blocks in the internal system will be deleted.**