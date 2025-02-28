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
- Task <br>
![Task](https://github.com/user-attachments/assets/9798ff9b-be20-4b4e-b780-2143817142c7) <br>
- StudymasterPlaner <br> 
![StudyMasterPlanner](https://github.com/user-attachments/assets/98917eab-153b-4d87-868e-d7b581d123b6) <br>
- StudymasterPlannerView <br> 
- CalendarView <br>  
- AppContoller <br> 
- ListView <br>

Sequenzdiagramme für <br> 
Erstellen einer Aufgabe (User → View → Controller → Model → Speichern → UI aktualisiert) <br>
Löschen einer Aufgabe (User → View → Controller → Model → Entfernen → UI aktualisiert) <br>
Bearbeiten einer Aufgabe (User → View → Controller → Model → Änderungen speichern) <br>
Filtern oder Sortieren von Aufgaben (User → View → Controller → Model → UI aktualisiert) <br>
Speichern & Laden von Daten (z. B. App-Start → Daten aus JSON/SQLite laden → View aktualisieren)

Komponentenübersicht <br>
Hauptkomponenten der Anwendung <br>
model.py (Datenverwaltung) <br>
view.py (Benutzeroberfläche mit Tkinter) <br>
controller.py (Steuerlogik zwischen View und Model) <br>
main.py (Startpunkt der Anwendung)

Kommunikation zwischen den Komponenten <br>
View sendet Nutzeraktionen an Controller <br>
Controller verarbeitet diese und ruft Model-Funktionen auf <br>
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