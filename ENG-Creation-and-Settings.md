# Create
To create a storage system you first start with the command **/ash distributionchest create &lt;Name&gt;**. This puts the player in the state to create a distribution chest. Now you click with Shift + right click on the desired box. In the chat you should now see that the crate has been successfully registered as a distribution chest. After the creation of the distribution chest the player is in the mode for the creation of storage crates for this distribution chest. For this purpose, the player now has 3 options.

## Create storage crate without item in hand
If you Shift + right click on the desired future storage crate without an item in hand, an empty menu will open. This menu is the ItemFilterSet of the storage crate, which determines which items this storage crate should filter for in the future.

## Create storage crate with the item "crate" in hand
If you right-click on the desired future storage box with the item **box** in your hand, no menu will open, instead the items that are in the future storage box will be used as a filter.

## Create storage crates with the item "Redstone crate" in hand
If you Shift + right click on the desired future storage crate with the item **Redstone Crate** in your hand, no menu will open, instead the pre-selected ItemFilterSet of the player will be used as the filter of the crate. This is helpful if you want to make crates with the same filters faster.

## End of creation
When you have created all the crates you wanted to create, you can cancel all operations with **/ash cancel**.

## Resume the creation
If at any point you want to extend an existing storage system, you can select the distribution chest, by command or by Shift + right click with a barrel on the block.<br>
Now one enters the command **/ash storagechest create**. Now you are back in the create mode to create storage chests for the distribution chest.

# Settings
To change the settings of the storage system, you can do all this from the menus of the distribution chest or the storage boxes. To open the menu use the simplified handling or the command **/ash [distributionchest/storagechest] openoption [ID/name]**.
<br>Distribution chests like storage chests have a basic and an expert setting. (For which a permission is also required). To switch between them you should click the button in the upper left corner.

# Distribution chest
## Crate name
The crate name only changes the name, but it is a good identification option.

## Automatic distribution
If the automatic distribution is enabled in the config, you can set the crate to automatically distribute its content.
This cycle is calculated dynamically and is always different in length. The data for this can be seen with **/ash automaticdistribution**.

## Members
Players who are members of the distribution chest have all access rights to its storage crates. The only thing they can't do is dismantle the crates.

## Random distribution
Is a tool to randomize the actually ordered storage boxes. Also, they make the distribution random and accordingly does not adhere to the ItemFilterSets of the storage box. (Suitable for dropevents)

## Priority number
A storage system normally orders its storage crates according to certain characteristics before distribution. One of these characteristics is the priority number.
It determines how and if the storage box is considered in the distribution. More about this in the following points. The priority number can go from +2 billion to -2 billion.

## Switch priority sorting
The priority sorting now determines whether the storage crates should be sorted in ascending or descending priority number.<br>
Ascending means, storage boxes with priority number -1 are first, then comes 0, then 1, then 2 and so on.<br>
Descending is the opposite, means first 2, then 1, then 0, then -1 and so on.

## Priority type
There are two ways in which the storage boxes are selected for distribution. One is the priority sorting, which has already been explained above, and the other is the priority placement.
The priority sorting does not follow any sorting with ascending and descending order. It takes only the storage boxes that have the same priority number as the distribution chest. This is intended for cases when you want to address only sections of your warehouse. Which then leads to a faster distribution, since it is only a possible fraction of the warehouse.

# Storagechest
## Crate name
The crate name only changes the name, however it is a good identification option.

## Endstoragechest
A final storage crate is meant as a crate/crates to hold items that had nowhere else to be distributed.

## Voidchest
A void crate is a trash can crate. They delete their contents every 5 minutes (default). Means an internal process goes over all voidboxes every 5 minutes and deletes their contents. ATTENTION! In combination with a final storage crate, you would automatically delete all surplus items, which could not be distributed anywhere.

## Priority number
The priority number is the counterpart of the same priority number of the distribution chest. See above for more information.

## Material option
The option material is a setting in the distribution.<br>
This is to be understood as a shortcut. If items have several properties like enchantments, own names etc., you can simply match the material with Option Material. And only if this is correct, it will be sorted into the storage box.

## Enchantment option
Option Enchantment is a setting in the distribution.<br>
There are two ways, if the Enchantment option is enabled, then "only" it will be checked if the item is enchanted. And only then it will be distributed. If it is turned off, then the enchantments are sorted and matched against each other. Only if all enchantments and its enchantment level are correct, it will be sorted into the storage box.

## Durability option
The durability option is a setting in the distribution.<br>
With this option you can set a fine adjustment regarding the durability of an item. One sets either "smaller than" or "larger than". The then set value as a number, represents the durability of the item in percent.
This means that if the item has a shelf life of 60% and the setting is "less than 50", the item will not be sorted. In this case the item should be below 50%. Aka 49,99999%.

## Repair option
The Repair option is a setting in the distribution.<br>
With this option you can set a fine adjustment regarding the required ExpLevel for a repair of an item. One sets either "smaller than" or "larger than". The then set value as a number, represents the required repair levels of the item (at the anvil).
Means, if the item has a required repair level of 39 and is set to "greater than 39", the item will not be sorted. The item needs at least 40 level. This example is very suitable for all survival situations. Because Minecraft Vanilla allows the survival player to repair his item only up to level 40.