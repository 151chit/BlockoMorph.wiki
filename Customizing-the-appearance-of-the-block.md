* **You can open the GUI with the U button.**
<img width="595" height="588" alt="block_cfg" src="https://github.com/user-attachments/assets/8f6a1e4e-54a2-41b7-8079-192666e591c4" />

## BlockState
* The **block state is usually responsible for the appearance of the block** in most cases (e.g. turning a log, opening a door, the state of a redstone lantern being lit, etc.)
* To configure the block state there is a widget in the upper right part
* This widget allows you to customize 3 block properties:
1. **Boolean**(logic) property: Click anywhere on the "tile" with the property to toggle the switch
2. **Integer**(number) property: Scroll mouse wheel to toggle property
3. **Enum**(word/string/text) property: Click on the value and select the desired option from the drop-down list
4. If another mod adds a new type of block property (which happens very rarely, almost never), then this property will be shown in a red tile with a dropdown list, just like an enum property
<img width="331" height="494" alt="blockstate" src="https://github.com/user-attachments/assets/a892fab8-675a-4098-903b-1e6d0ef1d960" />

## NBT
* **NBT is additional data for a block** (usually functional blocks like chests, signs, furnaces, etc.) that in most cases define the block's GUI data (like chest items, smelting timeout, jukebox record type, etc.), but sometimes it also defines the block's appearance, like with a sign.
* **Details on setting up block parameters related to NBT:** [NBT Editor and its usage](https://github.com/151chit/BlockoMorph/wiki/NBT-Editor)