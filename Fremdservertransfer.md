Hier ist kurz beschrieben, wie das neue Charaktertransfer-Formular funktioniert und ca. abläuft.
Später werde ich hier noch weitere Dinge dokumentieren, die durch das Abschicken eines ausgefüllten Formulars getriggert werden.

### Step-by-step guide
1. Man wählt einen Zielserver (derzeit B2B oder RG-Wotlk halt) aus und einen Ziel-Account
2. Es werden nähere Angaben erforderlich zum Ursprungsserver (privat oder offiziell). 
Hier wird auch, sofern privat ausgewählt, eine Liste von Privatservern gepflegt (neue Einträge durch User jedoch nur mit Bestätigung durch berechtigten Teamler).
3. Screenshots werden hochgeladen, die belegen dass man die Anforderungen für einen Transfer erfüllt. Diese werden einzeln asynchron an den RG-Upload Service gepushed und der Hash dazu wird im Chartrans-Request im Feld "data" gespeichert.
4. Der Benutzer kann nun Informationen zu seinem neuen Charakter angeben (Klasse, Rasse, Ausrüstung etc.) - daraufhin werden die Character-Templates eingespielt (auf B2B derzeit nur ein paar kleine Queries, der Rest per Ingame-Quests)
5. Nur noch eine Art Bestätigungs-Seite, die zusammenfasst was alles ausgewählt wurde und sagt, dass der Transfer geprüft wird.
Wenn der Transfer abgeschlossen ist erhält der Nutzer eine PN im Vain.
 
Hier geht's zu Kryoliths Dokument: [Details Fremdservertransfer - Google Docs](https://docs.google.com/document/d/1yWUhMrMnD_XIyW9pRk56UCbU0tJphNUlBvQgBH7V6ho/edit#heading=h.mwtl5a4lsshk)