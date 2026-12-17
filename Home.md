# 🏌️ Eclectic Golf Manager – Bedienungsanleitung

Willkommen im offiziellen Wiki des **Eclectic Golf Managers**! Diese Web-Applikation ermöglicht die vollständige Verwaltung von Eclectic-Golfturnierserien – von der Rundenerfassung auf dem Platz bis hin zu detaillierten Statistiken, Excel-Berichten und Echtzeit-Cloud-Synchronisation.

---

## 📑 Inhaltsverzeichnis
1. [Was ist ein Eclectic-Turnier?](#1-was-ist-ein-eclectic-turnier)
2. [Erste Schritte & Turnier-Setup](#2-erste-schritte--turnier-setup)
3. [Spieler verwalten](#3-spieler-verwalten)
4. [Runden eintragen & bearbeiten](#4-runden-eintragen--bearbeiten)
5. [Auswertungen & Analysen](#5-auswertungen--analysen)
6. [Datensicherung, Import & Export](#6-datensicherung-import--export)
7. [CSV-Import: Aufbau & Beispieldatei](#7-csv-import-aufbau--beispieldatei)
8. [Sicherheitsfunktionen & Admin-PIN](#8-sicherheitsfunktionen--admin-pin)
9. [Mobile Nutzung & Offline-Modus (PWA)](#9-mobile-nutzung--offline-modus-pwa)

---

## 1. Was ist ein Eclectic-Turnier?
Bei einer **Eclectic-Turnierserie** spielen die Teilnehmer über einen festgelegten Zeitraum (z. B. eine Saison) beliebig viele Runden auf demselben Golfplatz. 
* Für die Gesamtwertung wird **pro Loch jeweils das beste Einzelergebnis** gewertet, das ein Spieler im Laufe der Turnierserie erzielt hat.
* Aus allen 18 Bestwerten entsteht so die persönliche „Traumrunde“ des Spielers.

### Wertungsmodi
Oben rechts in der Kopfzeile kann jederzeit zwischen zwei Wertungsmodi gewechselt werden:
* **Klassisch Brutto (Schläge):** Es zählen die tatsächlich benötigten Schläge pro Loch (niedrigster Wert gewinnt).
* **Stableford Netto (Punkte):** Es zählen die erspielten Stableford-Punkte unter Berücksichtigung des tagesaktuellen Handicaps (HCPI) und des Loch-Vorgabenschlüssels (höchster Wert gewinnt).

---

## 2. Erste Schritte & Turnier-Setup

### Turniere & Saisons wechseln oder anlegen
* **Wechseln:** Oben rechts über das Auswahlfeld **🏆 Aktives Turnier / Saison** kann zwischen verschiedenen Turnierserien umgeschaltet werden.
* **Neu anlegen:** Im Tab **🏆 Saisons & Turniere** einen Namen vergeben (z. B. *Sommer-Eclectic 2026*) und auf **Turnier erstellen** klicken. Jedes Turnier verwaltet seine eigenen Runden und sein eigenes Platz-Setup.

### Platz-Setup konfigurieren
Damit Stableford-Punkte und Score-Farben (Birdie, Par, Bogey) exakt berechnet werden, muss der Platz einmalig konfiguriert werden:
1. Wechsle in den Tab **⚙️ Platz-Setup (PAR/HCPI)**.
2. Trage für **Loch 1–9** und **Loch 10–18** jeweils die **PAR-Vorgabe** (3 bis 6) sowie den **HCPI-Schwierigkeitsindex** (1 bis 18) ein.
3. Klicke auf **Platz-Layout speichern**.

---

## 3. Spieler verwalten
Die Spielerverwaltung befindet sich in der linken Seitenleiste (auf Smartphones über den Button **☰ Menü** oben links erreichbar):
* **Spieler hinzufügen:** Namen in das Feld *„Neuen Spieler hinzufügen“* eingeben und bestätigen.
* **Aktiven Spieler wählen:** Ein Klick auf einen Namen in der Liste aktiviert diesen Spieler. Alle neuen Runden und die Einzel-Matrix beziehen sich immer auf den aktiv markierten Spieler. Die Badge (`X Rds`) zeigt die Anzahl der gespielten Runden im aktuellen Turnier an.
* **Spieler löschen:** Über das Papierkorb-Symbol (`🗑️`) neben dem Namen kann ein einzelner Spieler nach Sicherheitsabfrage entfernt werden.

---

## 4. Runden eintragen & bearbeiten

### Neue Runde erfassen
1. Wähle links den gewünschten Spieler aus und wechsle in den Tab **📝 Runde eintragen**.
2. Prüfe das **Spieldatum** (deutsches Format `DD.MM.YYYY`, z. B. `15.08.2026`) und das **Tages-Handicap (HCPI)**.
3. Gib die Schläge für **Loch 1–9** (Front Nine) und/oder **Loch 10–18** (Back Nine) ein. Es können auch reine 9-Loch-Runden oder Teilrunden gespeichert werden.
4. Klicke auf **Runde für aktiven Spieler speichern**.

### ⚡ Schnell-Eingabe (Mobile & Desktop)
Unterhalb der Live-Summenanzeige befindet sich eine Schnellwahl-Leiste:
* Mit den Tasten **`-1`**, **`PAR`**, **`+1`** und **`+2`** wird der entsprechende Score relativ zum Loch-PAR eingetragen und der Cursor springt automatisch zum nächsten Loch.
* Auf Smartphones bleibt die Bildschirmtastatur standardmäßig ausgeblendet, um eine schnelle Einhand-Bedienung zu ermöglichen. Über **`⌨️ Tastatur: Aus/Ein`** kann die Zifferntastatur bei Bedarf aktiviert werden.

### Runden bearbeiten oder löschen
Wechsle in den Tab **📊 Einzel-Matrix**. Ganz unten in der Tabelle **Absolvierte Rundenhistorie** kannst du jede Runde über **✏️ Bearbeiten** erneut in das Eingabeformular laden oder über **🗑️ Löschen** entfernen.

---

## 5. Auswertungen & Analysen

Die App bietet verschiedene Ansichten für den Turniervergleich:
* **🏆 Gruppen-Leaderboard:** Zeigt die aktuelle Rangliste aller Spieler (wahlweise Loch 1–9, Loch 10–18 oder Gesamt 18 Löcher). Ein Hover/Tipp auf ein Bestwert-Feld zeigt Datum und Handicap der jeweiligen Runde an.
* **📋 Einzelergebnisse:** Tabellarische Übersicht aller gespielten Runden. Filterbar nach **Spieler**, **Spieldatum** sowie sortierbar nach Datum, Brutto-Schlägen oder Netto-Punkten.
* **📊 Einzel-Matrix:** Detaillierte Score-Matrix des aktuell gewählten Spielers inkl. **4 interaktiven Verlaufsdiagrammen** (Ergebnis-Trend, HCPI-Verlauf, Trefferquote nach Kategorien, Ø Score nach Par-Typ).
* **🎯 Sonderwertungen:** Kürt automatisch die beste Brutto- und Netto-Tagesrunde, den *Birdie- & Eagle-König*, die *größte Einzelloch-Verbesserung* sowie das *Eclectic-Potenzial* gegenüber Platz-PAR.
* **📈 Meistverbesserter Spieler:** Berechnet die Handicap-Entwicklung nach der offiziellen USGA-Formel `(Start-HCPI + 12) / (End-HCPI + 12)`.
* **⛳ Loch-Analyse:** Sortiert alle 18 Löcher nach ihrer tatsächlichen Schwierigkeit (durchschnittliche Schläge über/unter PAR aller Teilnehmer).

### Farblegende der Scores
| Farbe | Brutto-Wertung | Netto-Wertung (Stableford) |
| :--- | :--- | :--- |
| 🟨 **Gelb** | Eagle oder besser (-2) | 4+ Punkte |
| 🟦 **Blau** | Birdie (-1) | 3 Punkte |
| ⬜ **Grau** | Par (0) | 2 Punkte |
| 🟧 **Orange** | Bogey (+1) | 1 Punkt |
| 🟥 **Rot** | Double Bogey oder schlechter (+2) | 0 Punkte |

---

## 6. Datensicherung, Import & Export
In der Seitenleiste unter **💾 Daten & Exporte** stehen verschiedene Werkzeuge bereit:
* **Drucken / PDF (`🖨️`):** Oben rechts in der Kopfzeile erzeugt ein Klick ein für **DIN A4 Querformat** optimiertes Drucklayout ohne störende Menüs.
* **Excel-Exporte (`📗`):** Exportiert entweder die aktuelle *Bestenliste* oder alle *Einzelergebnisse* als formatierte `.xlsx`-Datei inklusive Farbcodierung.
* **JSON-Backup (`💾` / `📂`):** Sichert den kompletten Datenbankzustand (alle Turniere, Spieler und Runden) lokal als `.json`-Datei oder stellt diesen wieder her.
* **CSV-Import (`📥`):** Importiert Rundenergebnisse aus Excel/CSV direkt in das aktuell ausgewählte Turnier (siehe Kapitel 7).

---

## 7. CSV-Import: Aufbau & Beispieldatei

Über **📥 CSV-Ergebnisse importieren** lassen sich mehrere Runden gleichzeitig einlesen. Die Datei kann mit Semikolon (`;`, Standard in deutschem Excel) oder Komma (`,`) getrennt sein und muss in **UTF-8** gespeichert werden.

### Pflichtspalten
Die Kopfzeile (1. Zeile) muss folgende Spalten enthalten (Groß-/Kleinschreibung ist egal):

| Spaltenname | Beschreibung | Erlaubte Werte / Format |
| :--- | :--- | :--- |
| `Datum` (oder `Date`) | Spieldatum der Runde | `DD.MM.YYYY` (z. B. `15.08.2026`) oder `YYYY-MM-DD` |
| `Spielername` (oder `Spieler`, `Name`) | Name des Golfers | Text (existiert der Spieler noch nicht, wird er automatisch neu angelegt) |
| `HCP` (oder `HCPI`, `Handicap`) | Tages-Handicap | Zahl mit Punkt oder Komma (z. B. `24,5` oder `24.5`) |
| `Nine` (oder `Line`, `Front`, `Back`) | Gibt an, welche 9 Löcher in dieser Zeile stehen | `Front` / `Frontline` / `1-9` **oder** `Back` / `Backline` / `10-18` |
| `L1` bis `L9` (bzw. `L10` bis `L18`) | Schlaganzahl pro Loch | Ganzzahlen von `1` bis `15` (leere Zellen werden ignoriert) |

> **💡 Hinweis zur Zusammenführung:** Wenn ein Spieler am selben Datum eine Zeile für `Front` und eine zweite Zeile für `Back` in der CSV hat, führt die App beide Hälften automatisch zu einer vollständigen **18-Loch-Runde** zusammen!

### Beispiel A: 9-Loch-Format (Kompakt mit `L1` bis `L9`)
Dieses Format eignet sich ideal, wenn jede Zeile eine 9-Loch-Hälfte abbildet. Bei `Back` werden die Spalten `L1`–`L9` automatisch auf die Löcher 10–18 übertragen:

```csv
Datum;Spielername;HCP;Line;L1;L2;L3;L4;L5;L6;L7;L8;L9
15.08.2026;Max Mustermann;28,4;Front;5;4;3;6;5;5;4;5;6
15.08.2026;Max Mustermann;28,4;Back;5;4;5;6;4;5;3;5;5
16.08.2026;Erika Musterfrau;19,0;Front;4;4;3;5;4;4;3;4;5
```

### Beispiel B: Volles 18-Loch-Spaltenformat (`L1` bis `L18`)
Alternativ können auch alle 18 Lochspalten nebeneinander stehen:

```csv
Datum;Spielername;HCP;Line;L1;L2;L3;L4;L5;L6;L7;L8;L9;L10;L11;L12;L13;L14;L15;L16;L17;L18
20.08.2026;Max Mustermann;27,8;Front;5;4;3;5;4;5;3;4;5;;;;;;;;;
20.08.2026;Max Mustermann;27,8;Back;;;;;;;;;;4;3;4;6;4;4;3;5;4
```

### Umwandeln der PDF-Ergebnisliste 
* Excel öffnen
*  falls im Menüband der Eintrag _**Daten**_ fehlt , Menüband anpassen.
*  Excel Import via **Daten**
*  Nach der Übernahme die überflüssigen Spalten löschen.
*  Neue Spalten Datum, Nine einfügen
   Die Reihenfolge der Spalten ist egal

*  **Datum** Spieltag im Format TT.MM.JJJJ.  Z,B. 12.4.2026
*  **Nine** Definiert die Löcherreihenfolge 
*  **Wichtig** Die Spielernamen dürfen keine (,  KOMMA) enthalten.
   <br> Die Kommas löschen, z.B. per _**Ersetzen**_ Befehl , durch nichts. 
        Die Kommas beenden die Eingabe im Spielerfeld.
   z.B. Prim, Werner wird als Prim eingelesen.
*  **Datei** als csv Speichern.
*  **CSV Ergebnisliste**  einlesen.
*  kontrollieren
* **Import** Turnierergebnis  

* Neue Spieler werden automatisch eingetragen
* Falls der Spielername bereits gespeichert ist, wird nur der neue Turniertag eingetragen



## Ergebnisliste einlesen ###
_Vor dem Einspeichern die vorhandenen Daten via Backup sichern. JSON_




---

## 8. Sicherheitsfunktionen & Admin-PIN
Um versehentliches Löschen wichtiger Turnierdaten zu verhindern, sind kritische Aktionen (z. B. *Turnier löschen*, *Alle Runden löschen*, *Alle Spieler löschen*) durch einen **Admin-PIN** geschützt:
* Beim ersten Aufruf einer geschützten Löschaktion wirst du aufgefordert, einen mindestens 4-stelligen PIN festzulegen.
* Dieser PIN wird lokal in deinem Browser gespeichert und bei zukünftigen kritischen Aktionen abgefragt.

---

## 9. Mobile Nutzung & Offline-Modus (PWA)
Der Eclectic Golf Manager ist als **Progressive Web App (PWA)** konzipiert:
* **App-Installation:** Über das Browser-Menü auf iOS (*„Zum Home-Bildschirm“*) oder Android (*„App installieren“*) lässt sich die Anwendung wie eine native App auf dem Smartphone ablegen.
* **Echtzeit-Sync & Offline-Fähigkeit:** Änderungen werden lokal zwischengespeichert und automatisch mit der Cloud-Datenbank (Firebase Firestore) synchronisiert, sobald eine Internetverbindung besteht. Der Statuspunkt neben dem aktiven Spielernamen zeigt an, ob die Verbindung aktiv ist (🟢 Online / 🔴 Offline).
