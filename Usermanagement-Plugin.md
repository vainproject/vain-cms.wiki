Für dieses Plugin wird eine API für das FusionCMS benötigt.
Das Plugin ist nur erreichbar für Teamler mit einer Leadposition, T-Leads und Admins

Diverses

Für alle Vorgänge:
- Eine Rückmeldung über die erfolgreiche Bearbeitung des Auftrags/ der Eingabe soll erscheinen
- Die Bereichsleads sollen jeweils nur die Ränge sehen können, die sie auch verwalten

Künftige Features:
- Urlaubsvertretung ernennen (falls alle Leads eines Bereiches inaktiv sind, kann die Verwaltung auf einen anderen Bereichslead übertragen werden)
- Teamrang AD (nur von AD wählbar)
- Teamrang T-Lead (von T-Lead beantragbar, von AD zu bestätigen oder komplett auszuführen)

_________________________________________________________________

Initiales Menü/Fenster:
Bei Auswahl des Plugins gibt es 3 bzw. 4 Auswahlmöglichkeiten:
- Teamler generieren
- Teamler befördern/degradieren
- Teamler entfernen
- Anträge ansehen/bearbeiten (nur T-Lead und Admin)

______________________________________________________________

Teamler generieren:
Eine neue Seite öffnet sich mit 3 bzw. 5 Feldern:
- Teamname (Prüfung nach Namens-Kollisionen!)
- Teambereich (Dropdown-Menü: Dev/GM/Mod/Design/Tester/PvP-Manager) <-- NUR T-Lead oder Admin
- Zuständigkeit Expansion wählen (Dropdown: TBC/WotLk/Cata ggf: HP oder leer) <-- NUR T-Lead oder Admin
- eMailadresse
- TS Identität


Effekt FusionCMS:
- Über die FusionAPI wird ein User erzeugt und eine normale Bestätigungsmail wird gesendet
- Die Trial-Rolle für den entsprechenden Teambereich wird gesetzt
- Ein Randompasswort wird via Mail gesendet

Effekt LogonDB:
- Ein Ingameaccount wird nach folgendem Schema erstellt: %bereich%-%teamname%
- Mögliche Bereichprefixes: dev/gm/mod/gfx/tester/pvp
- Das GM-Level wird gesetzt und die Mailadresse wird eingetragen
- Passwort identisch mit dem von FusionCMS

Effekt LDAP:
- Über die LDAP-API wird ein User in der entsprechenden Abteilung generiert
- employeeType = trial ; mail=%mail% ; cn=%teamname% %teamname% ; sn=%teamname%
- pw = FusionCMS-PW mit Flag zum Neusetzen beim ersten Login

Effekt OTRS (falls HP-GM, TBC-GM oder Cata-GM):
- Über die OTRS-API wird ein Agent erzeugt
- Dem Agent wird die entsprechende Gruppe/Rolle zugewiesen

Effekt Redmine (falls Tester, Developer, PvP-Manager)
- Über die Redmine-API wird dem User die entsprechende Gruppe zugewiesen

Effekt EQDKP:
- Der User wird erzeugt und über einen SQL-Command die Rechte gesetzt
- PW identisch mit FusionCMS
- Charakter wird erzeugt (Klasse identisch mit Abteilung)
- Charakter und User werden verknüpft

Effekt Teamspeak:
- Der Teamler kommt in die entsprechende Servergruppe im TS
____________________________________________________________________________
 
Teamler befördern/degradieren:

Neue Seite wird aufgerufen:
- Name des Teamlers eingeben
- Radiobox: Trial/Full/Lead

Bei der Beförderung zum Lead wird keine Aktion ausgeführt. Die Anfrage hierzu muss von einem Teamlead getätigt oder bestätigt werden.

Effekt FusionCMS:
- Die Rolle für den entsprechenden Teambereich wird gesetzt: Trial, Full oder Lead

Effekt LogonDB:
- Das GM-Level wird gesetzt

Effekt LDAP:
- employeeType = trial, full oder lead

Effekt OTRS (falls WotLk-GM oder neuer Dev-Lead):
- Über die OTRS-API wird ein Agent erzeugt
- Dem Agent wird die entsprechende Gruppe/Rolle zugewiesen
- Bei Degradierung von einem Lead wird der OTRS-Agent gelockt!

Effekt Redmine (falls FullGM oder neuer Tester/Dev/PvP-Lead)
- Über die Redmine-API wird dem User die entsprechende Gruppe zugewiesen
- Der neue Bereichslead wird zum Manager des Projekts ernannt (?)

Effekt EQDKP:
- Charakter-Level wird editiert
- Falls ein neuer Bereichslead werden via SQL-Command neue Rechte gesetzt

Effekt Teamspeak (bei neuen Bereichsleads):
- Servergruppe „Leader wird zugewiesen“ oder auch entfernt bei Degradierung

_______________________________________________________________________

Teamler entfernen:

Neue Seite wird aufgerufen mit einem Feld für den Namen des Teamlers und einer RadioBox:
- Teamler Austritt
- Teamler entfernen
- VIP beantragen (nicht möglich, wenn das Target noch Trial ist)

Bei Antrag auf VIP muss ebenfalls eine Bestätigung von einem T-Lead erfolgen

Effekt FusionCMS:
- Die entsprechende Rolle wird gesetzt
o Member, wenn Teamler gekickt wurde
o Ex-Teamler, wenn er ausgetreten ist oder VIP-Antrag abgelehnt wurde
o VIP, falls VIP-Antrag bestätigt wurde

Effekt LogonDB:
- Das GM-Level wird auf 0 gesetzt
- Der Account wird gelockt

Effekt LDAP:
- Bei Austritt/Entfernung wird der Benutzer-Eintrag gelöscht
- Bei VIP wird der User in die VIP-Abteilung verschoben (employee-Type wird entfernt)

Effekt OTRS (falls HP-GM, TBC-GM oder Cata-GM):
- Dem Agent werden alle Gruppenzugehörigkeiten entfernt und er wird blockiert

Effekt Redmine:
- über die Redmine-API wird dem User die normale Nutzergruppe zugewiesen

Effekt EQDKP:
- Der User und der Charakter werden entfernt

Effekt Teamspeak:
- Der ehem.Teamler kommt in die default/VIP Servergruppe im TS

____________________________________________________________________________

Anträge ansehen/bearbeiten:

Nur für Teamleads und Administratoren sichtbar.

Eine Tabelle wird angezeigt mit 5 Spalten:
- Name des Teamlers
- Bisheriger Rang
- Beantragter Rang (Lead oder VIP)
- Genehmigen (Auswahlbox)
- Ablehnen (Auswahlbox)