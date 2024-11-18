**Autor:**  <br>
**Version:** 1.0.0 <br>
**Prüfer:** Elena Schwarzbach, Jonas Preusch, Elias Schnick, Tom Schwindl, Sascha Wanninger <br>
**Change log:**  <br>

**Distribution List:** Elena Schwarzbach, Jonas Preusch, Elias Schnick, Tom Schwindl, Sonia Sinaci, Sascha Wanninger

|Name des Use Case| 1 | Aufgabenmanagement |
|:-----------------|:---:|:----------------|
| Nummer          | 1 | 1 |
| Paket           | 2 | - |
| Autor           | 1 | Elena Schwarzbach |
| Version         | 1 | 1.0.1 14.11.2024 <br> Umformulierung der Anforderungen nach Rupp (18.11.2024)|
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
# nicht-funktionale Anforderungen
## NF.1.1 Benutzerfreundlichkeit
Das System soll eine übersichtliche und schnell bedienbare Benutzeroberfläche bieten, um eine benutzerfreundliche Bedienung zu gewährleisten.
- #### Rationale
Studenten müssen viele Aufgaben in kurzer Zeit verwalten können, ohne sich lange in die Anwendung einarbeiten zu müssen
- #### Fit Criterion
Das Anlegen einer neuen Aufgabe darf nicht mehr als 3 Klicks benötigen

## NF.1.2 Datenintegrität
Das System muss sicherstellen, dass Aufgaben unter keinen Umständen ungewollt verloren gehen, um die Datenintegrität zu gewährleisten.
- #### Rationale
Studenten müssen sich auf die Vollständigkeit ihrer angelegten Aufgaben verlassen können, um keine Deadlines zu verpassen
- #### Fit Criterion
Bei Verwendung der Anwendung ohne Aufgaben anzulegen oder zu löschen muss die Anzahl an Aufgaben vor und nach der Verwendung identisch sein

# funktionale Anforderungen
## F.1.1 Aufgaben erstellen
Das System muss dem Nutzer ermöglichen, neue Aufgaben mit allen erforderlichen Datenfeldern anzulegen, um eine vollständige Erfassung der Aufgaben sicherzustellen.
- #### Rationale
Anforderung ist grundlegend für den Sinn der Anwendung
- #### Fit Criterion
Bei Auswahl der Funktionalität müssen 6 Datenfelder ausfüllbar sein.

## F.1.2 Aufgaben bearbeiten 
Das System muss dem Nutzer ermöglichen, die Datenfelder einer bereits vorhandenen Aufgabe zu ändern.
- #### Rationale
Die Inhalte der Datenfelder können sich mit der Zeit ändern und müssen angepasst werden können
- #### Fit Criterion
Bei Auswahl der Funktionalität müssen die 6 Datenfelder änderbar sein

## F.1.3 Aufgaben löschen 
Das System muss dem Nutzer ermöglichen, bereits vorhandene Aufgaben einschließlich aller zugehörigen Datenfelder zu löschen, um eine vollständige Entfernung von Aufgaben sicherzustellen.
- #### Rationale
Aus Gründen der Übersichtlichkeit müssen überflüssige oder durchgeführte Aufgaben entfernt werden können
- #### Fit Criterion
Nach Auswahl der Funktion muss die Anzahl der Aufgaben geringer sein, als zuvor

## F.1.4 Aufgaben speichern
Das System soll sicherstellen, dass Aufgaben nach dem Erstellen zuverlässig gespeichert werden, um eine kontinuierliche Bearbeitung und Übersicht zu ermöglichen.
- #### Rationale
Aufgaben müssen über einen längeren Zeitraum einsehbar sein, auch nach schließen der Anwendung
- #### Fit Criterion
Nach Schließen der Anwendung muss die Anzahl der Aufgaben gleich der Anzahl vor dem Schließen sein