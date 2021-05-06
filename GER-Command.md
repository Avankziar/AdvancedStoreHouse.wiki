# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] <>> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.

# Ash Base
|Benutzung|Beschreibung|
|----------|-----------|
|**/ash [Seitenzahl]**|Infoseite für alle Befehle.|
|**/ash automaticdistributioninfo**|Zeigt alle Infos zum Automatischen Verteilen an.|
|**/ash blockinfo**|Zeigt mit shift+Rechtsklick alle Blockinfos vom Lagersystem.|
|**/ash cancel**|Bricht alle Aktionen ab.|
|**/ash convert**|Konvertiert alte Datenbankeinträge auf Build 4. Pro Server laufend.|
|**/ash cutandpaste**|Schneidet vorher ausgewählte Lagerkisten aus und fügt sie zu einer bestehenden Verteilerkiste hinzu.|
|**/ash checkunboundchest**|Checkt ob ungenutzte Verteilerkisten oder Lagerkisten ohne Verteilerkiste existieren und löscht diese.|
|**/ash distributionchest**|Zwischenbefehl.|
|**/ash distributionchest breaking**|Toggelt, ob du Verteilerkisten abbauen möchtest.|
|**/ash distributionchest chestname &lt;Name&gt;**|Setzt einen neuen Namen für die Verteilerkiste. Vorher Verteilerkiste auswählen.|
|**/ash distributionchest create &lt;Name&gt;**|Beginnt die Erstellung einer Verteilerkiste.|
|**/ash distributionchest delete**|Löscht die vorher ausgewählte Verteilerkiste. Vorher die Verteilerkiste auswählen.|
|**/ash distributionchest info [ID/Name]**|Listet alle Infos der Verteilerkiste auf.|
|**/ash distributionchest list [Seitenzahl]**|Listet alle IDs und Namen deiner Verteilerkistena auf.|
|**/ash distributionchest member &lt;Spielername&gt;**|Fügt einen Spieler der Mitgliedsliste hinzu oder entfernt ihn. Vorher Verteilerkiste auswählen.|
|**/ash distributionchest openoption [ID/Kistenname]**|Öffnet das Options Menu der Verteilerkiste.|
|**/ash distributionchest remotetriggeranimation [ID/Kistenname]**|Löst die Kistenanimationa aus der Ferne aus.|
|**/ash distributionchest select &lt;ID/Name&gt; [Spielername]**|Wählt eine Verteilerkiste aus.|
|**/ash distributionchest search [ID/Kistenname]**|Ohne Item in der Hand, wird die ausgewählte Verteilerkiste per Partikel gesucht. Mit Item in der Hand, werden alle Lagerkisten mit Partikel gesucht, welche dieses Item sortieren.|
|**/ash distributionchest switch**|Toggelt ob die Prioriäten aufsteigend oder absteigend berücksichtig werden sollen.|
|**/ash distributionchest transfer &lt;Spielername&gt;**|Überträgt den Eigentümerstatus (auch der anhängenden Lagerkisten) auf den angegebenen Spieler.|
|**/ash itemfilterset**|ZwischenBefehl.|
|**/ash itemfilterset create &lt;Name&gt;**|Erstellt ein ItemFilterSet.|
|**/ash itemfilterset delete**|Löscht das vorher ausgewähte ItemFilterSet.|
|**/ash itemfilterset list [Seitezahl] [Spielername]**|Listet ItemFilterSets auf.|
|**/ash itemfilterset name <Name>**|Setzt einen neuen Namen für den ItemFilterSet.|
|**/ash itemfilterset select <Name/ID> [Spielername]**|Wählt einen ItemFilterSet für den Zwischenspeicher aus.|
|**/ash itemfilterset update**|Öffnet einen ItemFilterSet zum Verändern.|
|**/ash mode &lt;Modus&gt;**|Versetzt dich in einen spezifischen Modus.|
|**/ash playerinfo [Spielername]**|Zeigt alle Infos von dir oder dem angegebenen Spieler an.|
|**/ash storagechest**|Zwischenbefehl|
|**/ash storagechest create**|Setzt den Spieler in den Erstellungsmodus für Lagerkisten.|
|**/ash chestname &lt;Name&gt;**|Setzt einen neuen Namen für die Lagerkiste.|
|**/ash storagechest delete**|Löscht vorher ausgewählte Lagerkiste.|
|**/ash storagechest info**|Zeigt alle Informationen zu der ausgewählten Lagerkiste an.|
|**/ash storagechest list [Seitenzahl] [Spielername]**|Listet alle LagerkistenIDs des Spielers auf.|
|**/ash storagechest openoption [ID/Kistenname]**|Öffnet das Options Menu der Lagerkiste.|
|**/ash storagechest select &lt;id&gt;**|Wählt eine Lagerkiste aus.|
|**/ash storagechest search [ID/Kistenname]**|Ohne Item in der Hand, wird die ausgewählte Lagerkistekiste per Partikel gesucht. Mit Item in der Hand, werden alle Lagerkisten (Vom gleichen Lagersystem) mit Partikel gesucht, welche dieses Item sortieren.|