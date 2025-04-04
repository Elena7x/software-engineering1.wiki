# -StudyMaster

**Autor:** Elena Schwarzbach <br>
**Version:** 1.0.1 <br>
**Prüfer:** Sonia Sinaci, Sascha Wanninger <br>
**Change log:**  <br>
* Hinzufügen von "Technische Spezifikation" und "Qualitäts- und Sicherheitsaspekte" (04.04.2025) <br>

**Distribution List:** Elena Schwarzbach, Jonas Preusch,  Sonia Sinaci, Sascha Wanninger <br>

## Übersicht der Systemarchitektur (oder eigenes Architectural Design Document)
### Beschreibung der Hauptmodule und ihrer Interaktionen
- main.py: Startet das Programm, indem es AppController von controller.py aufruft
- Controller.py: Ruft bei Nutzeraktionen die jeweiligen Funktionen aus View.py und Model.py auf
- Model.py: Enthält die Logik der Anwendungsmöglichkeiten
- View.py: Erstellt und Updated die jeweiligen Ansichten und Listen der Aufgaben
### Diagramme: 
UML-Klassendiagramme <br>
![UML-Diagramme drawio](https://github.com/user-attachments/assets/e5c11846-268b-4680-9362-833d5b6f654d)
Sequenzdiagramme für <br> 
Erstellen einer Aufgabe  <br>
Löschen einer Aufgabe  <br>
![sequenzdiagramm_AufgabeLöschen](https://github.com/user-attachments/assets/a4550217-0462-494e-948d-0ade5849f3cd)

Bearbeiten einer Aufgabe  <br>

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

## Technische Spezifikation 
Für die Umsetzung der Anwendung wurde Python in Kombination mit dem GUI-Framework Tkinter verwendet. Zur persistenten Datenspeicherung kommt eine lokale JSON-Datei zum Einsatz. Diese Lösung ermöglicht eine einfache, dateibasierte Speicherung ohne den Einsatz externer Datenbanken. Die Anwendung ist in die Module main.py, controller.py, model.py und view.py unterteilt.

Die wichtigsten Algorithmen betreffen:
* die Verwaltung von Aufgabenobjekten (Erstellung, Bearbeitung, Löschung)
* das Speichern und Laden der Daten aus der JSON-Datei
## Qualitäts- und Sicherheitsaspekte
Um eine hohe Codequalität sicherzustellen, werden für alle Module Unit Tests durchgeführt (siehe Software-Verifikationsplan, SVP). Dies stellt sicher, dass alle Funktionen erwartungsgemäß arbeiten und Änderungen keinen unbeabsichtigten Nebeneffekt haben. <br>
Zur Erreichung von Performance- und Sicherheitszielen werden folgende Maßnahmen umgesetzt:
* Validierung aller wichtigen Nutzereingaben vor dem Speichern
* effiziente Datenverarbeitung durch gezielten Zugriff auf die JSON-Datenstruktur.

