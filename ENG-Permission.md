# Preface
Through the Commandtree, you can roughly divide the permission into 2 categories. A permission of commands and the bypasspermissions.<br>
The permission of commands are self-explanatory. They give access to the command, thus remain only the Bypasspermission those in the course are explained.

# Tip
If you want to use several permissions for only one group, you can change the necessary permissions so that they all have the same name.
This will save you a lot of work in setting permissions.

# BypassPermission
Attention! The permissions listed here are the default permissions. But you can change every permission in the commands.yml!
Also note that certain permissions end with a "." (dot). These permissions then expect a number at the end.<br>
All permission paths in commands.yml start with "Bypass."

|path|permission|description|
|----------|----------|----------|
|Delete|ash.bypass.delete|Let you delete storage systems even if you are not the owner. Recommended only for admins.|
|ItemFilterSet|ash.bypass.itemfilterset|Let you go over the limit of ItemFilterSet to create them.|
|ItemFilterSetSelect|ash.bypass.itemfiltersetselect|Let you use an ItemFilterSet even if you are not the owner.|
|ItemFilterSetList|ash.bypass.itemfiltersetlist|Let you look through the list of the ItemFilterSet even if you are not the owner. Recommended only for admins.|
|ItemFilterSetUpdate|ash.bypass.itemfiltersetupdate|Let you set an update in the Itemfilterset even if you are not the owner. Recommended only for admins.|
|Info|ash.bypass.info|Allows you to get information in certain commands where you are not the owner or member. Recommended only for admins.|
|Select|ash.bypass.select|Allows you to select boxes with a barrel in your hand.|
|PlayerInfo|ash.bypass.playerinfo|Allows /ash playerinfo to look for other players. Recommended only for admins.|
|List|ash.bypass.list|Allows you to look at the box lists in other storage systems. Recommended only for admins.|
|Search|ash.bypass.search|Allows you to search for storage boxes with certain items in the storage system even if you are not the owner or member. Recommended only for admins.|
|Transfer|ash.bypass.transfer|Allows you to distribute a storage system to another player if you are not the owner. Recommended only for admins.|
|Random|ash.bypass.random|Allows you to set the GUI to random. Recommended for admins only.|
|Reposition|ash.bypass.reposition|Allows repositioning with a smoker in hand.|
|OpenOption|ash.bypass.openoption|Allows opening the GUI with a furnace in hand.|
|Visual|ash.bypass.visual|Allows displaying particle animations with a furnace to show what type of crate it is in the storage system.|
|Sign|ash.bypass.sign|Allows creating signs with SWITCH/DISTRIBUTE function for ASH.|
|ExpertMode|ash.bypass.expertmode|Allows viewing the expert mode of the GUIs.|
|CreateDropper|ash.bypass.createdropper|Bypass to register droppers as storage crates. Recommended for admins only.|
|CopyAndPaste|ash.bypass.copyandpaste|Allows you to copy and paste storage systems onto other boxes. (Without content)|