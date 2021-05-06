# Note
If you change the language, please delete all files except config.yml. Then restart. This will guarantee that no errors will occur.

# Plugin
```
state 28.04.2021
main: main.java.me.avankziar.spigot.ash.AdvancedStoreHouse
name: AdvancedStoreHouse
version: 4
load: STARTUP
api version: 1.16
description: a Storage System Plugin
author: Avankziar
softdepend: [Vault]
website: https://www.spigotmc.org/resources/advancedstorehouse.82337/
```

# Config
```
Language: ENG
prefix: '&7[&2ASH&7] &r'
Server name: hub
Mysql:
  Status: false
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: databasename
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
  TableNameI: ashPluginUser
  TableNameII: ashDistributionChest
  TableNameIII: ashStorageChest
  TableNameIV: ashItemFilterSet
  TableNameV: ashTransferLog
  TableNameVI: ashCrossServerTransfer
IsAutomaticDistribution: false
//To prevent the server from automatically distributing items on restart, you can specify them here.
ServerRestartTimes:
- ~06:00
- ~12:00
//The automatic distribution is calculated by several factors. Among them the Direct and Indirect Pause. So that the server has an "idle time".
//And not always running under full load.
DirectPauseValue: 12000
IndirectPauseValue: 12000
//In which interval the chain boxes, should start their distribution.
MinimumTickPerDistributionChest: 10
//One factor to shift the initial distribution. This takes the number of storage crates divided by the factor.
WaitBeforeStartFactor: 100
//Defines how many ticks(one tick = 50 ms), per internal distribution, to wait until the next batch of storage crates comes along.
DelayedTicks: 3
//Defines how much minimum time the chain crates total operation should start.
DelayChainChests: 10
//Defines how many ticks, per internal distribution, of chain boxes to wait for the next batch of storage boxes to come on.
DelayedChainTicks: 10
//How many chests are addressed per tick in the distribution.
ChestsPerTick: 5
//How many seconds apart, the void chests should be emptied.
VoidChestRun: 300
VoidChestsPerTick: 10
//If a distribution chest is to be cleared, all attached storage chests will be cleared as well.
BlockBreakDistributionChestDeleteLinkedStorageChest: true
//The radius in which buttons and pressure plates crates trigger its distribution
ButtonPlateInteractRadius: 3
//The number of boxes that will be displayed in one page of the list commands.
AmountToDisplayDistributuionChestInListCommand: 25
AmountToDisplayStorageChestInListCommand: 25
//The maximum number of storage boxes that may be present during a copy operation.
CopyPasteMaxStorageChest: 20
//The default name when creating storage chests.
StorageChest:
  DefaultName: unnamed
Simple:
//The item to hold when creating storage chests.
  Creating: AIR
  CreateDirectWithIFS: TRAPPED_CHEST
  CreateDirectWithChestContents: CHEST
//The items for simplified handling.
  CopyAndPaste: ENDER_CHEST
  Select: BARREL
  OpenIFSAndVisuals: BLAST_FURNACE
  OpenOptionGUI: FURNACE
  Reposition: SMOKER
  Visuals: BLAST_FURNACE
StorageChestAmountWhereShowParticles: 25
Animation:
  PerTick: 25 //How many boxes per tick gets the effect.
  Lenght: 10000 //How long the animation will last
  AdditionalCooldown: 10000 //How long the additional cooldown is.
  Particle:
    DistributionChest: WATER_DROP
    RandomDistributionChest: END_ROD
    StorageChest: COMPOSTER
    VoidStorageChest: FLAME
    EndStorageChest: SMOKE_LARGE
GUISound: BLOCK_ANCIENT_DEBRIS_HIT
//The sign values
SIGN:
  Identifier: '[ASH]'
  SWITCH: SWITCH
  DISTRIBUTE: DISTRIBUTE
GuiList:
- DC_MAIN
- DC_NUMPAD
- SC_MAIN
- SC_PRIORITY_NUMPAD
- SC_DURABILITY_NUMPAD
- SC_REPAIR_NUMPAD
```

# languages
I will not explain the language files in the wiki, because there is actually nothing to explain.<br>
Except that about 450 languages are supported but only German and English are included by default. If you use other languages, so you can send me your translation, then I maintain them.
Here a pictorial indication, which languages are supported:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)