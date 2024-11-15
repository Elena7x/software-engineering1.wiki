### Benutzerfreundlichkeit und intuitive Bedienung
* Die Anwendung soll eine leicht verständliche und gut strukturierte Benutzeroberfläche bieten, die speziell auf die Bedürfnisse von Studenten zugeschnitten ist.
* **Erfolgskriterium:** Die Benutzeroberfläche ist klar, intuitiv und erfordert minimale Einarbeitungszeit. Benutzer können alle wichtigen Funktionen ohne umfassende Schulung oder Anleitung nutzen.

### Zentrale Funktionen für Aufgabenorganisation
* Bereitstellung grundlegender Funktionen wie das Erstellen, Bearbeiten und Löschen von Aufgaben, das Setzen von Prioritäten und Deadlines sowie das Kategorisieren von Aufgaben.
* **Erfolgskriterium:** Die Anwendung enthält funktionale Aufgabenverwaltung, Filteroptionen nach Priorität, Deadline und Kursen, sowie eine Archivierungsfunktion für erledigte Aufgaben.

### Erinnerungen und Benachrichtigungen
* Die Anwendung soll Benachrichtigungen und Erinnerungen für anstehende Deadlines bieten, um sicherzustellen, dass Studenten rechtzeitig an ihre Aufgaben erinnert werden.
* **Erfolgskriterium:** Benutzer erhalten Erinnerungen entsprechend den von ihnen gesetzten Deadlines. Die Erinnerungsfunktion ist zuverlässig und kann an individuelle Bedürfnisse angepasst werden.

### Erweiterbarkeit und Wartbarkeit
* Das System soll so entwickelt werden, dass es leicht erweiterbar und wartbar ist, um zukünftige Funktionen oder Verbesserungen einfach implementieren zu können.
* **Erfolgskriterium:** Die Architektur der Anwendung ist modular und flexibel, sodass neue Features wie Teamaufgaben oder Kalenderintegration problemlos hinzugefügt werden können.

## Anforderungen
	
### Funktionale Anforderungen:
	
* #### [Aufgabenmanagement:](https://github.com/HerrFaker/sofware-engineering1/wiki/Use-Case:-Aufgabenmanagement-(1)) (Elena) 
Benutzer können neue Aufgaben erstellen.
Aufgaben enthalten Titel, Beschreibung, Fälligkeitsdatum, Priorität (hoch, mittel, niedrig) und Kategorie (z.B. Hausaufgaben, Projekte). [Seite des Use Case]
	  
* #### [Aufgabenorganisation:](https://github.com/HerrFaker/sofware-engineering1/wiki/Use-Case:-Aufgabenorganisation-(2)) (Sonia)
Aufgaben können nach Kategorien (z.B. Kurs, persönliche Aufgaben) und Prioritäten gefiltert werden. Benutzer können Aufgaben als erledigt markieren und gelöschte Aufgaben in einem Archiv speichern.
	
* #### Erinnerungen: (Tom)
Benutzer erhalten Erinnerungen für anstehende Aufgaben basierend auf ihrem Fälligkeitsdatum.
	  
* #### Benutzerfreundliche Oberfläche: 
Einfache und intuitive Benutzeroberfläche, die die Verwaltung von Aufgaben ermöglicht. Responsive Design.
	
### Nicht-funktionale Anforderungen:
	
* #### Zuverlässigkeit: 
Das System soll robust und zuverlässig arbeiten. 
	  
* #### Sicherheit: 
Benutzerdaten sollen sicher gespeichert werden.
	
* #### Leistung: 
Die App soll auch bei einer großen Anzahl von Aufgaben schnell und effizient arbeiten.
	
### Weitere optionale Anforderungen:
* #### Deployment 
* #### API Schnittstelle (Frontends können beliebig ausgetauscht werden)
* ### Materialmanagement: Speichern von Vorlesungsunterlagen und Links (Jonas)
 - Einträge sollen mit Unterlagen / Datein verknüpft werden können.
 - Einbettung von Bildern
* ### Lernpläne: Zeitmanagement für Prüfungen oder Semesterprojekte.
----------------------------------------
Kalenderansicht anzeigen <br>
Beschreibung: Der Benutzer möchte die Kalenderansicht aufrufen, um einen Überblick über seine Termine zu erhalten. <br>
Varianten:<br>
Tagesansicht<br>
Wochenansicht<br>
Monatsansicht<br>
Jahresansicht<br>
2. Termin erstellen<br>
Beschreibung: Der Benutzer kann einen neuen Termin oder ein Event hinzufügen.<br>
Details:<br>
Eingabe von Titel, Datum, Uhrzeit, Beschreibung und Ort.<br>
Einstellung für wiederkehrende Ereignisse (täglich, wöchentlich, monatlich, jährlich).<br>
Auswahl von Erinnerungen (Benachrichtigungen).<br>
3. Termin bearbeiten<br>
Beschreibung: Der Benutzer möchte einen bestehenden Termin ändern.<br>
Details:<br>
Ändern von Titel, Datum, Uhrzeit, Ort oder Beschreibung.<br>
Aktualisieren der Erinnerungseinstellungen.<br>
Bearbeiten von wiederkehrenden Terminen (einmalig oder alle zukünftigen Ereignisse).<br>
4. Termin löschen<br>
Beschreibung: Der Benutzer möchte einen bestehenden Termin entfernen.<br>
Details:<br>
Option, nur ein einzelnes Vorkommen oder die gesamte Serie (bei wiederkehrenden Terminen) zu löschen.<br>
Bestätigung vor dem Löschen zur Vermeidung von versehentlichen Löschungen.<br>
5. Erinnerungen und Benachrichtigungen<br>
Beschreibung: Der Benutzer erhält Erinnerungen an bevorstehende Termine.<br>
Details:<br>
Konfigurierbare Erinnerungen (z.B. 15 Minuten, 1 Stunde oder 1 Tag vorher).<br>
Pop-up-Benachrichtigungen und/oder E-Mail-Benachrichtigungen.<br>
Aufgabenverwaltung<br>
Beschreibung: Der Benutzer möchte Aufgaben oder To-Dos in seinen Kalender einfügen.<br>
Details:<br>
Hinzufügen von Aufgaben mit Fälligkeitsdatum.<br>
Markieren von Aufgaben als "erledigt".<br>
Sortieren und Filtern nach Priorität oder Datum.<br>