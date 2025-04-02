# -StudyMaster

**Autor:** Elena Schwarzbach <br>
**Version:** 1.0.0 <br>
**Prüfer:** Sonia Sinaci, Jonas Preusch, Sascha Wanninger <br>
**Change log:**  <br>
**Distribution List:** Elena Schwarzbach, Jonas Preusch,  Sonia Sinaci, Sascha Wanninger <br>

## Übersicht der Systemarchitektur (oder eigenes Architectural Design Document)
### Beschreibung der Hauptmodule und ihrer Interaktionen
- main.py: Startet das Programm, indem es AppController von controller.py aufruft
- Controller.py: Ruft bei Nutzeraktionen die jeweiligen Funktionen aus View.py und Model.py auf
- Model.py: Enthält die Logik der Anwendungsmöglichkeiten
- View.py: Erstellt und Updated die jeweiligen Ansichten und Listen der Aufgaben
### Diagramme: 
UML-Klassendiagramme <br>

Sequenzdiagramme für <br> 
Erstellen einer Aufgabe (User → View → Controller → Model → Speichern → UI aktualisiert) <br>
Löschen einer Aufgabe (User → View → Controller → Model → Entfernen → UI aktualisiert) <br>
Bearbeiten einer Aufgabe (User → View → Controller → Model → Änderungen speichern) <br>
(Filtern oder Sortieren von Aufgaben (User → View → Controller → Model → UI aktualisiert))

Komponentenübersicht- toDO <br>
Hauptkomponenten der Anwendung <br>
model.py (Datenverwaltung) <br>
view.py (Benutzeroberfläche mit Tkinter) <br>
controller.py (Steuerlogik zwischen View und Model) <br>
main.py (Startpunkt der Anwendung)

Kommunikation zwischen den Komponenten <br>
View sendet Nutzeraktionen an Controller <br>
Controller verarbeitet diese und ruft Model-Funktionen auf <br>
Model speichert Daten und gibt Änderungen zurück an View

## Detaillierte Beschreibung der Module ToDo für jedes Modul
### model.py
* Funktionen: Verwaltet Aufgaben: erstellen, löschen, bearbeiten, laden & speichern
* Schnittstellen: Die Funktionen werden vom Controller aufgerufen
* Datenmodelle: Task-Objekt, self.task als Liste, Speicherung der Aufgaben in "tasks.json"
### view.py
* Funktionen: Erstellt UI: Eingabemaske, Kalenderansicht, Aufgabenliste und Meldungen
* Schnittstellen: Übergibt Inhalte der Eingabemaske an den Controller, erhält die aktuellen Aufgaben vom Controller
* Datenmodelle: Verwendet die Eingabedaten aus den Entry-Feldern und übergibt sie als Dictionary
### controller.py
* Funktionen: Verbindung zwischen Model und View
* Schnittstellen: Wird von der View aufgerufen und nutzt Model, um die Aufgaben zu verwalten
* Datenmodelle: Empfängt und übergibt ein Dictionary mit allen Aufgaben
### main.py
* Funktionen: Initialisiert die Anwendung
* Schnittstellen: Bindet Controller und View zusammen und startet den Tkinter-Loop

## Technische Spezifikation ToDo Tkinter, Json als Datenbank...
* Auswahl von Technologien, Frameworks und Tools
* Beschreibung der Algorithmen, die implementiert werden
## Qualitäts- und Sicherheitsaspekte --> Unit tests siehe SVP
* Maßnahmen zur Erreichung von Performance- und Sicherheitszielen
* Testkonzepte für jedes Modul