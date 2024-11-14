# -StudyMaster

**Autor:** Elena Schwarzbach

**Version:** 1.0.0

**Prüfer:** Sonia Sinaci, Jonas Preusch, Elias Schnick, Tom Schwindl

**Change log:**  

**Distribution List:** Elena Schwarzbach, Jonas Preusch, Elias Schnick, Tom Schwindl, Sonia Sinaci

## Vorlage Use Case Schablone

|Name des Use Case| 1 | Kurze Beschreibung (Nomen + Verb) |
|:-----------------|:---:|:----------------|
| Nummer          | 1 | Nummer zur Verwaltung |
| Paket           | 2 | Teilaufgabenbereiche |
| Autor           | 1 | Wer hat erstellt und mitgearbeitet |
| Version         | 1 | Versionsnummer mit Änderungshistorie|
| Kurzbeschreibung | 1 | Beschreibung was wie erreicht werden soll |
| beteiligte Aktoren | 1 | Stakeholder |
| Fachverantwortlicher | 1 | Wer steht für Fragen zur Verfügung |
| Referenzen      | 2 | Informationen für Implementierung (Verweise auf Dokumente etc.) |
| Vorbedingungen | 2 | was muss erfüllt sein, damit der Use Case starten kann |
| Nachbedingungen | 2 | wie sieht Ergebnis aus; Ergebnisse alternativer Abläufe |
| typischer Ablauf | 2 | welche Schritte werden durchlaufen (nur gewünscht typischer Ablauf) |
| alternative Abläufe | 3 | Welche Alternativen existieren zum typischen Ablauf |
| Kritikalität | 3 | Wie wichtig ist diese Funktionalität für das Gesamtsystem |
| Verknüpfungen | 3 | Welche Zusammenhänge bestehen zu anderen Use Cases |
| funktionale Anforderungen | 4 | konkrete funktionale Anforderungen |
| nicht-funktionale Anforderungen | 4 | konkrete nicht-funktionale Anforderungen |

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
	
* #### [Aufgabenmanagement:](https://github.com/HerrFaker/sofware-engineering1/wiki/Use-Case:-Aufgabenmanagement-(1)) 
Benutzer können neue Aufgaben erstellen.
Aufgaben enthalten Titel, Beschreibung, Fälligkeitsdatum, Priorität (hoch, mittel, niedrig) und Kategorie (z.B. Hausaufgaben, Projekte). [Seite des Use Case]
	  
* #### [Aufgabenorganisation:](https://github.com/HerrFaker/sofware-engineering1/wiki/Use-Case:-Aufgabenorganisation-(2)) 
Aufgaben können nach Kategorien (z.B. Kurs, persönliche Aufgaben) und Prioritäten gefiltert werden. Benutzer können Aufgaben als erledigt markieren und gelöschte Aufgaben in einem Archiv speichern.
	
* #### Erinnerungen:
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


