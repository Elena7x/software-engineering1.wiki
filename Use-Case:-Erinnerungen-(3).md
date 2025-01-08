**Autor:**  <br>
**Version:** 1.0.0 <br>
**Prüfer:** Elena Schwarzbach, Jonas Preusch, Elias Schnick, Tom Schwindl, Sascha Wanninger <br>
**Change log:**  <br>

**Distribution List:** Elena Schwarzbach, Jonas Preusch, Elias Schnick, Tom Schwindl, Sonia Sinaci, Sascha Wanninger

|Name des Use Case| 1 | Erinnerungen |
|:-----------------|:---:|:----------------|
| Nummer          | 1 | 3 |
| Paket           | 2 | - |
| Autor           | 1 | Tom Schwindl |
| Version         | 1 | 1.0.0 14.11.2024 |
| Kurzbeschreibung | 1 | Es sollen Erinnerungen mithilfe der Angabe eines Datums (DD.MM.YYYY) sowie einer Uhrzeit (HH:MM:SS) und einem optionalen Text erstellt werden können. Diese Erinnerungen sollen zur angegebenen Zeit eine push-notification erstellen. |
| beteiligte Aktoren | 1 | Student (Startet Use Case durch Auswahl der Funktion "Erinnerung erstellen") |
| Fachverantwortlicher | 1 | Tom Schwindl |
| Referenzen      | 2 | - |
| Vorbedingungen | 2 | Die Anwendung ist installiert und gestartet |
| Nachbedingungen | 2 | - |
| typischer Ablauf | 2 | 1. Nutzer wählt die Funktion "Erinnerung erstellen" aus <br> 2. Nutzer gibt die notwendigen Informationen an <br> 3. Nutzer speichert die Erinnerung |
| alternative Abläufe | 3 | 1. Der Nutzer lässt beim anlegen einer Aufgabe automatisch eine Erinnerung für das Fälligkeitsdatum dieser erstellen. <br> 2. Der Nutzer kann das erstellen einer Erinnerung, ohne diese zu speichern, abbrechen |
| Kritikalität | 3 | sehr niedrig, die Anwendung ist ohne diese Funktion problemlos nutzbar. |
| Verknüpfungen | 3 | Aufgabenmanagement muss vorhanden sein (1) |
| funktionale Anforderungen | 4 | Erinnerung erstellen <br> Erinnerung löschen <br> (Erinnerung bei Aufgabenerstellung automatisch erstellen) |
| nicht-funktionale Anforderungen | 4 | Intuitiv bedienbare Oberfläche |


## Aktivitätsdiagramme
### typischer Ablauf
![Erinnerungen drawio](https://github.com/user-attachments/assets/c00c0bd0-6a0f-44e5-9721-7584f1ce05ea)
# nicht-funktionale Anforderungen
## Intuitiv bedienbare Oberfläche
Die Benutzeroberfläche soll auf die notwendigen Eingabefelder beschränkt sein und mit einfachen Beschriftungen Missverständnisse und Eingabefehler minimieren.
- #### Rationale
Erinnerungen helfen dem Nutzer dabei einen Überblick über seine Aufgaben zu behalten und müssen daher schnell und einfach zu erstellen und verwalten sein.
- #### Fit Criterion
Das Erstellen einer Erinnerung soll mit lediglich 2 notwendigen Eingaben abgeschlossen sein.
# funktionale Anforderungen
## F.3.1 Erinnerung erstellen
- #### Rationale
- #### Fit Criterion

## F.3.2 Erinnerung löschen
- #### Rationale
- #### Fit Criterion