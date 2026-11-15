## Eclectic

Bei einem Eclectic werden mehrere Zählspiel-Runden gemeinsam ausgewertet und das jeweils beste Ergebnis des Spielers gewertet.

Ein Eclectic ist ein beliebtes Zählspiel, das in einem bestimmten Zeitraum über eine festgelegte Runde auf einem Platz gespielt wird. 
Unterschieden werden kann eine lochweise oder eine rundenweise Wertung der gespielten Runden. Nach mehreren möglichen Runden fließt nur das jeweils beste Ergebnis eines Spielers in seine Wertung ein.


Innerhalb einer bestimmten Frist (z.B. Mai bis September) spielen die Golfer eine begrenzte oder unbegrenzte Anzahl von Runden. Für das End-Ergebnis werden die jeweils besten Scores addiert, die der Spieler auf einem bestimmten Loch erzielt hat. 
Bei der ersten Runde wird das Ergebnis an allen 18 Löchern auf der Scorekarte notiert. Auf späteren Runden müssen nur noch die Ergebnisse notiert werden,  bei denen der Spieler ein besseres Ergebnis erzielen kann, als er es zuvor bereits erreicht hat. 
Jede Runde muss dennoch in der vorgegebenen Reihenfolge gespielt werden.

### Handicap-Relevanz


Ein Eclectic als Hauptwertung ist nicht handicaprelevant, da bei der Spielform nicht unbedingt an jeder Bahn eingelocht werden muss. Das Ergebnis eines Eclectics kann jedoch auch auf Basis verschiedener handicaprelevanter Turnier-Runden als bloße „Zusatzwertung“ zu einer Serie anderer Turniere berechnet werden. Dann bleiben diese einzelnen Turnier-Runden handicaprelevant.

## Platzlayout

Wichtig zur Berechnung der Ergebnisse


 ## Datenschnittstelle  

 ### Umwandeln der PDF-Ergebnisliste 
*  Excel öffnen
** falls im Menüband der Eintrag _**Daten**_ fehlt , Menüband anpassen.
*  Excel import via **Daten**
*  Nach der Übernahme die überflüssigen Spalten löschen.
*  Neue Spalten Datum, Nine einfügen
   Die Reihenfolge der Spalten ist egal

*  **Datum** Spieltag im Format TT.MM.JJJJ.  Z,B. 12.4.2026
*  **Nine** Definiert die Löcherreihenfolge 
*  Wichtig. Die Spielernamen dürfen keine (,  KOMMA) enthalten.
   <br> Die Kommas löschen, z.B. per _**Ersetzen**_ Befehl , durch nichts. Die Kommas beenden die Eingabe im Spielerfeld.
   z.B. Prim, Werner wird als Prim eingelesen.
*  Datei als csv abspeichern.
*  Per CSV Ergebnisliste  einlesen.
*  kontrollieren

##  Import Turnierergebnis  

* Neue Spieler werden automatisch eingetragen
* Falls der Spielername bereits gespeichert ist, wird nur der neue Turniertag eingetragen

* Import Turnierergebnis als csv-Datei

Datum	Spieler	HCP	Nine	L1	L2	L3	L4	L5	L6	L7	L8	L9	


Spalte für **Nine** kann folgende Begriffe enthalten.<br>
1. back oder front
2. backline oder frontline

* Spalte **Spieler** 
Dürfen keine Kommas enthalten.  b.B.  Prim,Werner   richtig:  Prim Werner

### ersten Neun 
Datum;Spieler;Nine;HCP;L1;L2;L3;L4;L5;L6;L7;L8;L9;<br>
***
01.10.2026;Muster Max;front;14,1;4;4;5;4;8;3;6;2;4;<br>

 ### zweiten Neun   
Datum;Spieler;Line;HCP;L10;L11;L12;L13;L14;L15;L16;L17;L18 

***

28.10.2026;Muster Max;back;14,1;6;4;4;3;4;5;5;4;4

## Ergebnisliste einlesen ###
_Vor dem Einspeichern die vorhandenen Daten via Backup sichern. JSON_

