|Name des Use Case| 1 | Aufgabenmanagement |
|:-----------------|:---:|:----------------|
| Nummer          | 1 | 1 |
| Paket           | 2 | - |
| Autor           | 1 | Elena Schwarzbach |
| Version         | 1 | 1.0.0 14.11.2024 |
| Kurzbeschreibung | 1 | Es sollen Aufgaben mit den Datenfeldern Titel, Beschreibung, Fälligkeitsdatum, Priorität (hoch, mittel, niedrig), Kategorie (z.B. Hausaufgaben, Projekte) und Material angelegt und gespeichert werden können |
| beteiligte Aktoren | 1 | Student (Startet Use Case durch Auswahl der Funktion "Aufgabe anlegen") |
| Fachverantwortlicher | 1 | Elena Schwarzbach |
| Referenzen      | 2 | - |
| Vorbedingungen | 2 | Die Anwendung ist vollständig installiert und gestartet |
| Nachbedingungen | 2 | Aufgabe und ihre Datenfelder sind gespeichert, einsehbar und änderbar |
| typischer Ablauf | 2 | 1. Nutzer wählt die Funktionalität "Aufgabe anlegen" <br> 2. Der Nutzer legt eine neue Aufgabe mit den zugehörigen Daten in den dafür vorgesehenen Feldern an <br> 3. Der Nutzer speichert die angelegte Aufgabe |
| alternative Abläufe | 3 | Der Nutzer möchte seine Eingabe abbrechen und speichert die Aufgabe nicht <br> Der Nutzer möchte ein oder mehrere Datenfelder der Aufgabe ändern <br> der Nutzer möchte eine Aufgabe löschen|
| Kritikalität | 3 | sehr hoch, System macht ohne Funktionalität keinen Sinn |
| Verknüpfungen | 3 | Vorbedingung für Aufgabenorganisation (2) |
| funktionale Anforderungen | 4 | Aufgaben erstellen <br> Aufgaben bearbeiten <br> Aufgaben löschen <br> Aufgaben speichern |
| nicht-funktionale Anforderungen | 4 | Benutzerfreundlichkeit <br> Datenintegrität |


## Aktivitätsdiagramme
### typischer Ablauf
![Aufgabe_anlegen drawio](https://github.com/user-attachments/assets/5cddc07c-1825-4e29-8d3c-1eb22957a00e)
# nicht- funktionale Anforderungen
## Benutzerfreundlichkeit
Die Benutzeroberfläche soll übersichtlich und schnell zu bedienen sein
- #### Rationale
Studenten sollen viele Aufgaben in kurzer Zeit verwalten können, ohne sich lange in die Anwendung einarbeiten zu müssen
- #### Fit Criterion
Das anlegen einer neuen Aufgabe soll nicht mehr als 3 Klicks benötigen

## Datenintegrität
Aufgaben sollen unter keinen Umständen ungewollt verloren gehen
- #### Rationale
Studenten müssen sich auf die Vollständigkeit ihrer angelegten Aufgaben verlassen können, um keine Deadlines zu verpassen
- #### Fit Criterion
Bei Verwendung der Anwendung ohne Aufgaben anzulegen oder zu löschen muss die Anzahl an Aufgaben vor und nach der Verwendung identisch sein

# funktionale Anforderungen
## Aufgaben erstellen
neue Aufgaben sollen mit allen Datenfeldern angelegt werden können
- #### Rationale
Anforderung ist grundlegend für den Sinn der Anwendung
- #### Fit Criterion
Bei Auswahl der Funktionalität können 6 Datenfelder ausgefüllt werden
## Aufgaben bearbeiten 
Die Datenfelder einer bereits vorhanden Aufgabe können geändert werden
- #### Rationale
Die Inhalte der Datenfelder können sich mit der Zeit ändern und müssen angepasst werden können
- #### Fit Criterion
Bei Auswahl der Funktionalität müssen die 6 Datenfelder änderbar sein
## Aufgaben löschen 
Bereits vorhandene Aufgaben können mit allen Datenfeldern gelöscht werden
- #### Rationale
Aus Gründen der Übersichtlichkeit müssen überflüssige oder durchgeführte Aufgaben entfernt werden können
- #### Fit Criterion
Nach Auswahl der Funktion muss die Anzahl der Aufgaben geringer sein, als zuvor
## Aufgaben speichern
Aufgaben bleiben nach dem Erstellen weiter hin sichtbar
- #### Rationale
Aufgaben müssen über einen längeren Zeitraum einsehbar sein, auch nach schließen der Anwendung
- #### Fit Criterion
Nach Schließen der Anwendung muss die Anzahl der Aufgaben gleich der Anzahl vor dem Schließen sein