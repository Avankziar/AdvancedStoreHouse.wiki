# Vorwort
Durch den Commandtree kann man die Permission grob in 2 Kategorien unterteilen. Einem Permission von Befehlen und die Bypasspermissions.<br>
Die Permission von Befehlen sind selbst erklärend. Sie geben Zugang zum Befehl, somit verbleiben nur noch die Bypasspermission die im Verlauf erklärt werden.

# Tipp
Falls man mehrere Permissions für nur eine Gruppe verwenden möchte, kann man nötigen Permission so ändern, dass sie alle gleich heißen.
Somit spart man sich viel Arbeit beim Permission setzten.

# BypassPermission
Achtung! Die Permission, welche hier aufgelistet werden, sind die Standartpermission. Bedenkt, man kann aber jede Permission in der commands.yml verändern!
Bedenkt auch, dass Bestimmte Permission mit einem "." (Punkt) enden. Diese Permission erwarten dann am Ende eine Zahl.<br>
Alle Permissionpfade in der commands.yml starten mit "Bypass."

|Pfad|Permission|Beschreibung|
|----------|----------|----------|
|Delete|ash.bypass.delete|Lässt Lagersysteme löschen obwohl man nicht der Eigentümer ist. Empfohlen nur für Admins.|
|ItemFilterSet|ash.bypass.itemfilterset|Lässt einen über das Limit von ItemFilterSet gehen um diese zu erstellen.|
|ItemFilterSetSelect|ash.bypass.itemfiltersetselect|Lasst ein ItemFilterSet nutzten obwohl man nicht der Eigentümer ist.|
|ItemFilterSetList|ash.bypass.itemfiltersetlist|Lässt die Liste vom ItemFilterSet durschschauen, auch wenn man nicht der Eigentümer ist. Empfohlen nur für Admins.|
|ItemFilterSetUpdate|ash.bypass.itemfiltersetupdate|Lässt im Itemfilterset ein Update setzten, auch wenn man nicht der Eigentümer ist. Empfohlen nur für Admins.|
|Info|ash.bypass.info|Erlaubt Information in bestimmten Befehlen zu erhalten, wo man nicht Eigentümer oder Mitglied ist. Empfohlen nur für Admins.|
|Select|ash.bypass.select|Erlaubt mit einem Fass in der Hand Kisten auszuwählen.|
|PlayerInfo|ash.bypass.playerinfo|Erlaubt /ash playerinfo, für andere Spieler nachzuschauen. Empfohlen nur für Admins.|
|List|ash.bypass.list|Erlaubt in anderen Lagersystemen die Kistenlisten einzusehen. Empfohlen nur für Admins.|
|Search|ash.bypass.search|Erlaubt in Lagersystem nach Lagerkisten mit bestimmten Items zu suchen auch wenn man nicht der Eigentümer oder Mitglied ist. Empfohlen nur für Admins.|
|Transfer|ash.bypass.transfer|Erlaubt ein Lagersystem an einen Anderen Spieler zu verteilen wenn man nicht der Owner ist. Empfohlen nur für Admins.|
|Random|ash.bypass.random|Erlaubt die Einstellung in der Gui Random. Empfohlen nur für Admins.|
|Reposition|ash.bypass.reposition|Erlaubt die Repositionierung mit einem Räucherofen in der Hand.|
|OpenOption|ash.bypass.openoption|Erlaubt das Öfnen des Guis mit einem Ofen in der Hand.|
|Visual|ash.bypass.visual|Erlaubt die Anzeige von Partikelanimationen mit einem Schmelzofen um zu zeigen, welche Art von Kiste es sich im Lagersystem handelt.|
|Sign|ash.bypass.sign|Erlaubt die Erstellung von Schilder mit SWITCH/DISTRIBUTE Funktion für ASH.|
|ExpertModus|ash.bypass.expertmodus|Erlaubt die Einsicht auf den ExpertenModus der Guis.|
|CreateDropper|ash.bypass.createdropper|Bypass um Dropper als Lagerkisten zu registrieren. Nur für Admin empfohlen.|
|CopyAndPaste|ash.bypass.copyandpaste|Erlaubt das kopieren und einfügen von Lagersystem auf andere Kisten. (Ohne Inhalt)|