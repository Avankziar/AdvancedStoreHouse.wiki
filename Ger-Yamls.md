# Plugin
```
Stand 28.04.2021
main: main.java.me.avankziar.spigot.ash.AdvancedStoreHouse
name: AdvancedStoreHouse
version: 4
load: STARTUP
api-version: 1.16
description: a Storage System Plugin
author: Avankziar
softdepend: [Vault]
website: https://www.spigotmc.org/resources/advancedstorehouse.82337/
```

# Config
```
Language: ENG
Prefix: '&7[&2ASH&7] &r'
Servername: hub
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
//Damit der Server nicht automatisch noch beim Restart die Items verteilt, kann man diese hier angeben.
ServerRestartTimes:
- ~06:00
- ~12:00
//Die automatische Verteilung wird durch mehrere Faktoren berechenet. Darunter die Direkte und indirekte Pause. Damit der Server einen "Leerlauf" hat.
//Und nicht immer unter Volllast läuft.
DirectPauseValue: 12000
IndirectPauseValue: 12000
//In welchem Abstand die Kettenkisten, ihre Verteilung starten sollen.
MinimumTickPerDistributionChest: 10
//Einen Faktor um die Erstverteilung zu verschieben. Dabei wird die Anzahl der Lagerkisten geteilt durch den Faktor genommen.
WaitBeforeStartFactor: 100
//Definiert, wie viele Ticks(ein Tick = 50 ms), pro interner Verteilung gewartet werden soll, bis der nächste Schwung der Lagerkisten dran kommt.
DelayedTicks: 3
//Definiert wieviel Minimum Zeit die Kettenkisten Gesamtvorgang starten soll.
DelayChainChests: 10
//Definiert, wie viel Ticks, pro interner Verteilung, der Kettenkisten, gewartet werden soll, bis der nächste Schwung der Lagerkisten dran kommt.
DelayedChainTicks: 10
//Wieviele Kisten pro Tick in der Verteilung angesprochen wird.
ChestsPerTick: 5
//In wieviele Sekunden Abstand, die Voidkisten geleert werden soll.
VoidChestRun: 300
VoidChestsPerTick: 10
//Wieviele Kisten pro Spieler erstellt werden darf. Anmerkung könnte buggy sein.
MaximumDistributionChest: 500
MaximumStorageChestPerDistributionChest: 500
MaximumItemFilterSet: 500
//Falls eine Verteilerkiste abgebaut werden soll, werden alle anhängenden Lagerkisten auch gelöscht.
BlockBreakDistributionChestDeleteLinkedStorageChest: true
//Der Radius, inwiefern Knöpfe und Druckplatten Kisten dessen Verteilung auslösen
ButtonPlateInteractRadius: 3
//Die Anzahl an Kisten, die in eine Seite der Listen Befehle angezeigt wird.
AmountToDisplayDistributuionChestInListCommand: 25
AmountToDisplayStorageChestInListCommand: 25
//Die maximale Anzahl an Lagerkisten, die bei einem Kopiervorgang vorhanden sein dürfen.
CopyPasteMaxStorageChest: 20
//Der Defaultname beim Erstellen von Lagerkisten.
StorageChest:
  DefaultName: unnamed
Simple:
//Das Item, was man beim Erstellen von Lagerkisten in der Hand haben kann.
  Creating: AIR
  CreateDirectWithIFS: TRAPPED_CHEST
  CreateDirectWithChestContents: CHEST
//Die Items für die Vereinfachte Handhabung.
  CopyAndPaste: ENDER_CHEST
  Select: BARREL
  OpenIFSAndVisuals: BLAST_FURNACE
  OpenOptionGUI: FURNACE
  Reposition: SMOKER
  Visuals: BLAST_FURNACE
StorageChestAmountWhereShowParticles: 25
Animation:
  PerTick: 25 //Wieviele Kisten pro Tick den Effekt bekommt.
  Lenght: 10000 //Wie lange die Animation läuft
  AdditionalCooldown: 10000 //Wie lange der Additionale Cooldown ist.
  Particle:
    DistributionChest: WATER_DROP
    RandomDistributionChest: END_ROD
    StorageChest: COMPOSTER
    VoidStorageChest: FLAME
    EndStorageChest: SMOKE_LARGE
GUISound: BLOCK_ANCIENT_DEBRIS_HIT
//Die Schilder Werte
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

# Sprachen
Die Sprachdateien werde ich im Wiki nicht erklären, da es eigentlich da nix zu erklären gibt.<br>
Außer das etwa 450 Sprachen unterstützt werden aber nur Deutsch und Englisch sind von Haus aus dabei. Wenn Ihr andere Sprachen nutzt, so könnt ihr mir gerne eure Übersetztung zukommen lassen, dann pflege ich sie ein.
Hier eine bildliche Angabe, welche Sprachen unterstützt werden:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)