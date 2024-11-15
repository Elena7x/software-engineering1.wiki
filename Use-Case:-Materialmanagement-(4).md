|Name des Use Case| 1 | Verknüpfung von Aufgaben mit Materialien |
|:-----------------|:---:|:----------------|
| Nummer          | 1 | 4 |
| Paket           | 2 | - |
| Autor           | 1 | Jonas Preusch |
| Version         | 1 | 1.0.0 14.11.2024 |
| Kurzbeschreibung | 1 | Aufgaben sollen Links zu (Vorlesungs-) Material ermöglichen (bspw. Bilder, Notizen, Formelsammlungen,...)  |
| beteiligte Aktoren | 1 | Student (Angabe des Dateipfades ergibt Link dort hin) |
| Fachverantwortlicher | 1 | Jonas Preusch |
| Referenzen      | 2 | Use Case 1 (Aufgabenmanagement) |
| Vorbedingungen | 2 | Aufgabe erstellt und Datei zur Verlinkung existiert |
| Nachbedingungen | 2 | Link führt zur gewünschten Datei; Link kann beliebig editiert werden |
| typischer Ablauf | 2 | 1. Nutzer bearbeitet eine bestehende oder neue Aufgabe <br> 2. Nutzer gibt den Dateipfad <br> 3. Link wurde erstellt |
| alternative Abläufe | 3 | - |
| Kritikalität | 3 | niedrig |

| Verknüpfungen | 3 | [Aufgabenmanagement](https://github.com/HerrFaker/sofware-engineering1/wiki/Use-Case:-Aufgabenmanagement-(1)) |
| funktionale Anforderungen | 4 | Link erstellen <br> Link bearbeiten <br> Link folgen / Datei öffnen |
| nicht-funktionale Anforderungen | 4 | - |


## Aktivitätsdiagramme
### typischer Ablauf

# Anforderungen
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