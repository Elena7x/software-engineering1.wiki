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
- UML-Klassendiagramme zu AppContoller, Task, StudymasterPlaner, StudymasterPlannerView, CalendarView und ListView
- Sequenzdiagramme für <br> Erstellen einer Aufgabe (User → View → Controller → Model → Speichern → UI aktualisiert)
Löschen einer Aufgabe (User → View → Controller → Model → Entfernen → UI aktualisiert) <br>
Bearbeiten einer Aufgabe (User → View → Controller → Model → Änderungen speichern) <br>
Filtern oder Sortieren von Aufgaben (User → View → Controller → Model → UI aktualisiert) <br>
Speichern & Laden von Daten (z. B. App-Start → Daten aus JSON/SQLite laden → View aktualisieren)
- Komponentenübersicht <br>
Was gehört in eine Komponentenübersicht?
Hauptkomponenten der Anwendung

In deinem Fall sind das:
model.py (Datenverwaltung)
view.py (Benutzeroberfläche mit Tkinter)
controller.py (Steuerlogik zwischen View und Model)
main.py (Startpunkt der Anwendung)
Kommunikation zwischen den Komponenten

Welche Dateien interagieren miteinander?
Welche Daten werden zwischen ihnen ausgetauscht?
Datenfluss innerhalb des Systems

Beispiel:
View sendet Nutzeraktionen an Controller
Controller verarbeitet diese und ruft Model-Funktionen auf
Model speichert Daten und gibt Änderungen zurück an View

## Detaillierte Beschreibung der Module
* Funktionen: Aufgaben und Verantwortlichkeiten jedes Moduls
* Schnittstellen: Eingaben, Aufgaben und Interaktionen mit anderen Modulen
* Datenmodelle: Definition von Datenstrukturen und Datenbanken
## Technische Spezifikation
* Auswahl von Technologien, Frameworks und Tools
* Beschreibung der Algorithmen, die implementiert werden
## Qualitäts- und Sicherheitsaspekte
* Maßnahmen zur Erreichung von Performance- und Sicherheitszielen
* Testkonzepte für jedes Modul