# Preface
All commands and command related permissions are changeable! All what follows are the default settings!<br>
<b>Tip: If only one permission should be forgiven for a permission group, to make everything a bit easier, you can set this in commands.yml for all commands. So you save work. Just drag the yml over to the other servers.</b>

# Meaning of characters
Commands always use characters to describe states. Here follows therefore a list to the understanding.
* [] = argument is optional
* <> = argument must be used
* [<> <> []] = argument row is optional, however if used argument 1 and 2 are obligatory, argument 3 is further optional
* <[] <>> [] [] = argument array is mandatory, however if 2 arguments are specified, the 1 argument is no longer optional.

# Ash Base
|usage|description|
|----------|-----------|
|**/ash [page number]**|Info page for all commands.|
|**/ash automaticdistributioninfo**|Displays all info about automatic distribution.|
|**/ash blockinfo**|Shows all block info from the storage system with shift+rightclick.|
|**/ash cancel**|Cancels all actions.|
|**/ash convert**|Converts old database entries to build 4. per server running.|
|**/ash cutandpaste**|Cuts previously selected storage chests and adds them to an existing distribution chest.|
|**/ash checkunboundchest**|Checks if unused distribution chests or storage chests without a distribution chest exist and deletes them.|
|**/ash distributionchest**|Intermediate command.|
|**/ash distributionchest breaking**|Toggles if you want to break distribution chests.|
|**/ash distributionchest chestname &lt;Name&gt;**|Sets a new name for the distribution chest. Select distribution chest beforehand.
|**/ash distributionchest create &lt;Name&gt;**|Starts the creation of a distribution chest.|
|**/ash distributionchest delete**|Deletes the previously selected distribution chest. Previously select the distribution chest.
|**/ash distributionchest info [ID/Name]**|Lists all the distribution chest info.|
|**/ash distributionchest list [page number]**|Lists all IDs and names of your distribution boxesa.
|**/ash distributionchest member &lt;player name&gt;**|Adds or removes a player from the member list. Select distribution chest beforehand.
|**/ash distributionchest openoption [ID/boxname]**|Opens the options menu of the distribution chest.
|**/ash distributionchest remoteriggeranimation [ID/boxname]**|Remotely triggers the box animationa .
|**/ash distributionchest select &lt;ID/Name&gt; [player name]**|Select a distribution chest.|
|**/ash distributionchest search [ID/boxname]**|With no item in hand, the selected distribution chest is searched by particle. With item in hand, all storage crates with particles sorting this item will be searched for.||
|**/ash distributionchest switch**|Toggles whether the priorities should be considered ascending or descending.
|**/ash distributionchest transfer &lt;playername&gt;**|Transfers the owner status (also of the attached storage boxes) to the specified player.|
|**/ash itemfilterset**|IntermediateCommand.|
|**/ash itemfilterset create &lt;Name&gt;**|Creates an ItemFilterSet.|
|**/ash itemfilterset delete**|Deletes the previously selected ItemFilterSet.|
|**/ash itemfilterset list [page number] [player name]**|Lists ItemFilterSets.|
|**/ash itemfilterset name <name>**|Sets a new name for the ItemFilterSet.|
|**/ash itemfilterset select <name/ID> [player name]**|Selects an ItemFilterSet to cache.|
|**/ash itemfilterset update**|Opens an ItemFilterSet to modify.|
|**/ash mode &lt;mode&gt;**|Sets you to a specific mode.|
|**/ash playerinfo [player name]**|Displays all info from you or the specified player.|
|**/ash storagechest**|Intermediate command|
|**/ash storagechest create**|Sets the player into storagechest creation mode.|
|**/ash chestname &lt;name&gt;**|Sets a new name for the storagechest.|
|**/ash storagechest delete**|Deletes previously selected storage crate.|
|**/ash storagechest info**|Displays all information about the selected storage crate.|
|**/ash storagechest list [page number] [player name]**|Lists all storageboxIDs of the player.|
|**/ash storagechest openoption [ID/box name]**|Opens the options menu of the storage box.|
|**/ash storagechest select &lt;id&gt;**|Select a storage crate.|
|**/ash storagechest search [ID/boxname]**|Without item in hand, the selected storagebox will be searched by particle. With item in hand, all storage crates (From the same storage system) are searched by particle sorting this item.
*** Translated with www.DeepL.com/Translator (free version) ***