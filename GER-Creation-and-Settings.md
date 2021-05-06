# Erstellen
Um ein Lagersystem zu erstellen fängt man zuerst mit den Befehl **/ash distributionchest create &lt;Name&gt;** an. Dies versetzt den Spieler in den Zustand um eine Verteilerkiste zu erstellen. Nun klickt man mit Shift + Rechtsklick auf die gewünschte Kiste. Im Chat sollte man nun angezeigt bekommen haben, das die Kiste erfolgreich als Verteilerkiste registriert wurde. Nach der Erstellung der Verteilerkiste befindet sich der Spieler in dem Modus zur Erstellung von Lagerkisten für diese Verteilerkiste. Dazu hat der Spieler nun 3 Möglichkeiten.

## Lagerkiste ohne Item in der Hand erstellen
Wenn man die gewünschte zukünftige Lagerkiste mit Shift + Rechtsklick ohne ein Item in der Hand anklickt, so öffnet sich ein leeres Menü. Dieses Menü ist das ItemFilterSet der Lagerkiste, welches bestimmt, nach welchen Items diese Lagerkiste in Zukunft filtern soll.

## Lagerkiste mit dem Item "Kiste" in der Hand erstellen
Wenn man die gewünschte zukünftige Lagerkiste mit Shift + Rechtsklick mit dem Item **Kiste** in der Hand anklickt, so öffnet sich kein Menü, stattdessen werden die Items, welche sich in der zukünftigen Lagerkiste befinden als Filter benuzt.

## Lagerkisten mit dem Item "Redstonekiste" in der Hand erstellen
Wenn man die gewünschte zukünftige Lagerkiste mit Shift + Rechtsklick mit dem Item **Redstonekiste** in der Hand anklickt, so öffnet sich kein Menü, stattdessen werden wird der vorausgewählt ItemFilterSet des Spieler als Filter der Kiste genommen. Das ist hilfreich, wenn man schneller Kisten mit den gleichen Filter machen möchte.

## Ende der Erstellung
Wenn man alle Kisten erstellt hat, welche man erstellen wollte so kann man mit **/ash cancel** alle Vorgänge abrechen.

## Wiederaufnahme der Erstellung
Sollte man an irgendeinem Punkt ein bestehendes Lagersystem erweiteren wollen, so kann man die Verteilerkiste auswählen, durch Befehl oder durch Shift + Rechtsklick mit einem Faß auf den Block.<br>
Nun gibt man den Befehl **/ash storagechest create** ein. Nun befindet man sich wieder in dem Erstellungsmodus um Lagerkisten für die Verteilerkiste zu erstellen.

# Settings
Um Einstellungen am Lagersystem zu verändern, so kann man all dies über die Menüs der Verteilerkiste bzw. der Lagerkisten machen. Zum öffnen des Menüs nutzt man die Vereinfachte Handhabung oder den Befehl **/ash [distributionchest/storagechest] openoption [ID/Name]**.
<br>Verteilerkisten wie Lagerkisten haben eine Basis- und eine Experteneinstellung. (Für welche auch eine Permission benötigt wird). Um zwischen diesen hin und herzuwechseln muss man in der linken oberen Ecke den Button anklicken.

# Verteilerkiste
## Kistenname
Der Kistenname verändert nur den Namen, jedoch ist es eine gute Identifikationsmöglichkeit.

## Automatische Verteilung
Sollte in der Config die Automatisch Verteilung eingeschaltet sein, kann hiermit eingestellt werden, dass die Kiste automatisch ihren Inhalt verteilt.
Dieser Zyklus wird dynamisch berechnet und ist immer unterschiedlich lang. Die Daten dazu können mit **/ash automaticdistribution** eingesehen werden.

## Mitglieder
Spieler welche Mitglieder auf der Verteilerkiste sind, haben alle Zugriffsrechte auch auf dessen Lagerkisten. Einzig abbauen, können sie die Kisten nicht.

## Zufällige Verteilung
Ist ein Tool die eigentlich geordneten Lagerkisten in eine Zufällige Reihenfolge zu bringen. Auch machen sie die Verteilung zufällig und hält sich dementsprechend nicht an den ItemFilterSets der Lagerkiste. (Für Dropevents geeignet)

## Prioritätszahl
Ein Lagersystem ordnet normalerweise seine Lagerkisten vor der Verteilung nach bestimmten Merkmalen. Einer dieser Merkmale ist die Prioritätszahl.
Sie bestimmt wie und ob die Lagerkiste in der Verteilung berücksichtigt wird. Mehr dazu in den nachfolgenden Punkten. Die Prioritätszahl kann von +2 Milliarden bis -2 Milliarden gehen.

## Prioritätssortierung switchen
Die Prioritätssortierung bestimmt nun, ob die Lagerkisten in aufsteigender oder absteigender Prioritätszahl geordnet werden soll.<br>
Aufsteigend bedeutet, Lagerkisten mit Prioriätszahl -1 sind zuerst dran, dann kommt 0, dann 1, dann 2 und so weiter.<br>
Absteigend ist das Gegenteil, heißt, zuerst 2, dann 1, dann 0, dann -1 und so weiter.

## Prioritätstyp
Es zwei Arten, wie die Lagerkisten für die Verteilung ausgewählt werden. Einmal die Prioritätssortierung, welche schon oben erklärt wurde und einmal die Prioritätsplaztierung.
Die Plaztierung folgt keiner Sortierung mit auf- und absteigend. Sie nimmt nur die Lagerkisten, welche die gleiche Prioritätszahl haben, wie die Verteilerkiste. Dies ist für die Fälle gedacht, dass man nur Abschnitte seines Lagers ansprechen möchte. Was dann zu einer schnelleren Verteilung führt, da es nur ein möglicher Bruchteil des Lagers ist.

# Lagerkisten
## Kistenname
Der Kistenname verändert nur den Namen, jedoch ist es eine gute Identifikationsmöglichkeit.

## Endlagerkiste
Eine Endlagerkiste ist als Kiste/Kisten gedacht, um Items aufzunehmen, die nirgendwo sonst hin verteilt werden konnten.

## Voidkiste
Eine Voidkiste ist eine Mülleimerkiste. Sie löschen ihren Inhalt alle 5 Minuten (Default). Bedeutet ein interner Vorgang geht alle 5 Minuten über alle Voidkisten und löscht ihren Inhalt. ACHTUNG! In Kombination mit einer Endlagerkiste, würde man alle überschüssigen Items, welche nirgendswo hin verteilt werden konnten automatisch gelöscht.

## Prioritätszahl
Die Prioritätszahl ist das Gegenstück, der gleichen Prioritätszahl der Verteilerkiste. Siehe dazu weiter Oben.

## Option Material
Die Option Material ist eine Einstellung in der Verteilung.<br>
Dies ist als Abkürzung zu verstehen. Sollten Items mehrere Eigenschaften wie Verzauberungen, eigene Namen etc. haben, so kann man mit Option Material einfach nur das Material abgleichen. Und nur wenn dies stimmt, wird es in die Lagerkiste reinsortiert.

## Option Verzauberung
Die Option Verzauberung ist eine Einstellung in der Verteilung.<br>
Es gibt zwei Wege, wenn die Option Verzauberung aktiviert ist, so wird dann "nur" geprüft, ob das Item verzaubert ist. Und nur dann wird es verteilt. Ist es ausgeschaltet, so werden die Verzauberungen geordnet und gegeneinander abgeglichen. Nur wenn alle Verzauberungen und dessen Verzauberungslevel stimmen, wird es in die Lagerkiste reinsortiert.

## Option Haltbarkeit
Die Option Haltbarkeit ist eine Einstellung in der Verteilung.<br>
Mit dieser Option kann man eine feine Einstellung bezüglich der Haltbarkeit eines Items einstellen. Dabei stellt man entweder "kleiner als" oder "größer als" ein. Der dann eingestellt Wert als Zahl, representiert die Haltbarkeit des Items in Prozent.
Bedeutet wenn das Item eine Haltbarkeit von 60% hat und eingestellt ist "kleiner als 50", so wird das Item nicht sortiert. Das Item müsste in diesem Fall unter 50% kommen. Aka 49,99999%.

## Option Reparatur
Die Option Reparatur ist eine Einstellung in der Verteilung.<br>
Mit dieser Option kann man eine feine Einstellung bezüglich der benötigten ExpLevel für eine Reparatur eines Items einstellen. Dabei stellt man entweder "kleiner als" oder "größer als" ein. Der dann eingestellt Wert als Zahl, representiert die benötigeten Reparaturlevel des Items (am Amboss).
Bedeuetet, wenn das Item ein benötigtes Reparaturlevel von 39 hat und eingestellt ist "größer als 39", so wird das Item nicht sortiert. Das Item benötigt mindestens 40 Level. Diese Beispiel ist sehr passend für alle Survival Situationen. Denn Minecraft Vanilla erlaubt dem Survival Spieler nur bis Level 40 sein Item zu reparieren.