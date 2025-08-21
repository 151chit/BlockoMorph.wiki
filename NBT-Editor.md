# NBT Editor
* You can configure NBT in GUI in 2 ways: type it manually in the text input field, or edit it in the form of "parameter tiles".
<img width="796" height="621" alt="nbt_edit" src="https://github.com/user-attachments/assets/8d98e01d-c84d-4105-a455-1c75afc0e22c" />

### General information about the tags:
* **NBT(Named Binary Tag) is a tree structure of data recording** (similar to recording folders and files on a hard drive), tags that carry information, at the moment in the game there are only 2: "**String(text) tag**" and "**Number tag**"
* A numeric tag can be:
1. **Integer** (**blue** in gui)
2. **Floating point**(double(**green**)/float(**yellow**)) (The difference between double and float is how much numeric data they can hold without losing value when doing math (you usually don't need to know this, you just need to find out what tag the block should have))
3. **Long**(An integer value that can store large numbers.)(**cyan** in gui)
4. **Short**(An integer value that can store small numbers.)(**purple** in gui)
5. **Byte**(An integer value that can store less than short(-128 to 127)) (**red** in gui)
* The rest of the tags are "folder" tags that store other tags, currently there are:
1. **Compound Tag**(Folder Tag)(This type of tag stores other tags that are bound to text keys.)(**brown** in gui)
2. **List Tag** (**orange** in gui)
3. **Numeric List Tag**(This is a type of list tag to store only one type of number, they are: integer, byte and long)(the color in the gui is determined by the color of the stored number)
* More details from tags: [Nbt Format](https://minecraft.wiki/w/NBT_format)
### General information about editor:
* The editor allows you to delete, create, edit tags, and also "open" tag "folders", thereby viewing their contents, the "path" formed as a result of "opening" tags will be displayed at the top of the window with tiles, there will also be a button with an arrow to return to the parent tag.
* The **"Add" button** with a plus sign allows you to add a tag to the currently open tag list, in the "Name" field you must enter a **string name for the Compound tag** and an **index (sequence number) of the element for the list tag** (the tag will be added in BEFORE the elements with the selected number)
* The tag displayed in the GUI when you click the NBT button in the block editor is **received from the server only when you open the GUI** and is not updated. **To update it, click the "Update tag" button** with a blue rounded arrow.
* When entering a tag with incorrect syntax, the panel with "tiles" will be blocked and will offer to restore the tag to its previous state, and the error will be displayed in red text under the GUI
* If the edited tag is not accepted by the block entity (for example, if the created tag is not allowed, the tag is not deleted or not editable), then the GUI will display information about this at the bottom in red text (error details are available only on 1.20.1 and on 1.21.8+), red text at the bottom does not always mean that the tag is not saved, but in most cases it is, so click the "Update tag" button to be sure after entering the tag
### Interpretive display of tags
* **Some tag usage patterns are well known**, such as a boolean tag with a switch - which is actually a byte tag with a value of 1 for true and 0 for false, although the tag can take on other values, so the **system will automatically analyze** the tag structure to **display them in the most appropriate form for the user**.
* If for some reason the system made a mistake (which happens very rarely) and the tag is presented incorrectly, you can click on the small red cross in the corner of the tag to show the real tag.