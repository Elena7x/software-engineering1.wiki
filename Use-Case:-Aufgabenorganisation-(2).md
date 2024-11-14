|Name des Use Case| 1 | Aufgabenorganisation |
|:-----------------|:---:|:----------------|
| Nummer          | 1 | 2 |
| Paket           | 2 | - |
| Autor           | 1 | Sonia Sinaci |
| Version         | 1 | 1.0.0 |
| Kurzbeschreibung | 1 | Aufgaben können nach Kategorien und Prioritäten farblich gekennzeichnet werden oder als erledigt markiert werden und gelöschte/erledigte Aufgaben werden in einem Archiv gespeichert |
| beteiligte Aktoren | 1 | Projektgruppe |
| Fachverantwortlicher | 1 | Sonia Sinaci |
| Referenzen      | 2 | - |
| Vorbedingungen | 2 | Eine Aufgabe muss angelegt sein |
| Nachbedingungen | 2 | Farbliche Kennzeichnung der Aufgaben, erledigte Aufgaben verschwinden aus der Ansicht und werden im Archiv gespeichert |
| typischer Ablauf | 2 | Direkt nach dem Erstellen einer Aufgabe können Kategorien und Dringlichkeiten in einen Menü eingestellt werden |
| alternative Abläufe | 3 | Durch klicken auf einer Aufgabe bekommt man ein Menü indem man Kategorien und Dringlichkeiten anpassen oder die Aufgabe als erledigt markieren kann |
| Kritikalität | 3 | hoch |
| Verknüpfungen | 3 | Aufgabenmanagement (1) |
| funktionale Anforderungen | 4 | - Status einer Aufgabe ändern <br> - Aufgaben verschiedenen Kategorien zuordnen <br> - Priorität festlegen <br> - Automatische Speicherung |
| nicht-funktionale Anforderungen | 4 | - Die Benutzeroberfläche soll intuitiv und leicht verständlich sein. <br> - Die Reaktionszeit beim Erstellen und Bearbeiten von Aufgaben soll weniger als 1 Sekunde betragen. |

## Aktivitätsdiagramme
![Aufgabenorganisation drawio (2)](https://github.com/user-attachments/assets/931e8134-893a-447c-9c2c-d5decb1f852f)

## Anforderungen

### 1. Status Ändern 
#### Anforderungstext
Der Benutzer soll den Status einer Aufgabe ändern können  
#### Rationale
- Effizienz und Produktivität: Benutzer können ihre täglichen und langfristigen Aufgaben besser organisieren.
#### Fit Criterion
- Die Anwendung soll den Status "Offen", "In Bearbeitung" und "Erledigt" unterstützen.

### 2. Aufgaben verschiedenen Kategorien zuordnen
#### Anforderungstext
Der Benutzer soll Aufgaben verschiedenen Kategorien zuordnen und ändern können (z. B. Arbeit, Privat, Einkäufe) wobei jede Kategorie eine andere Farbe besitzt.
#### Rationale
- Effizienz und Produktivität: Benutzer können ihre täglichen und langfristigen Aufgaben besser organisieren.
- Flexibilität: da das Anpassen ermöglicht ist können Veränderungen der Kategorien oder der Dringlichkeit flexibel angepasst werden. 
#### Fit Criterion
- Die Anwendung soll mindestens 5 Kategorien mit verschiedener farblicher Kennzeichnung unterstützen.

### 3. Priorität festlegen 
#### Anforderungstext
Der Benutzer soll die Priorität einer Aufgabe festlegen und ändern können
#### Rationale
- Effizienz und Produktivität: Benutzer können ihre täglichen und langfristigen Aufgaben besser organisieren.
- Flexibilität: da das Anpassen ermöglicht ist können Veränderungen der Kategorien oder der Dringlichkeit flexibel angepasst werden. 
#### Fit Criterion
- Die Anwendung soll die Prioritäten Hoch, Mittel, Niedrig unterstützen.

### 4. Automatische Speicherung
#### Anforderungstext
Alle erstellten, bearbeiteten und gelöschten Aufgaben sollen automatisch gespeichert werden
#### Rationale
- Im falle eines Fehlers sind Daten gespeichert 
#### Fit Criterion

