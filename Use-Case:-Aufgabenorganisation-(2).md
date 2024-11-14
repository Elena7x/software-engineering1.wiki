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
| funktionale Anforderungen | 4 | - Der Benutzer soll den Status einer Aufgabe ändern können (z. B. "Offen", "In Bearbeitung", "Erledigt") <br> - Der Benutzer soll Aufgaben verschiedenen Kategorien zuordnen können (z. B. Arbeit, Privat, Einkäufe) wobei jede Kategorie eine andere Farbe besitzt. <br> - Der Benutzer soll die Priorität einer Aufgabe festlegen können (z. B. Hoch, Mittel, Niedrig) <br> - Alle erstellten, bearbeiteten und gelöschten Aufgaben sollen automatisch gespeichert werden |
| nicht-funktionale Anforderungen | 4 | - Die Benutzeroberfläche soll intuitiv und leicht verständlich sein. <br> - Die Reaktionszeit beim Erstellen und Bearbeiten von Aufgaben soll weniger als 1 Sekunde betragen. |

## Aktivitätsdiagramme
![Aufgabenorganisation drawio (2)](https://github.com/user-attachments/assets/931e8134-893a-447c-9c2c-d5decb1f852f)



## Anforderungen
### Anforderungstext
- Der Benutzer soll die Möglichkeit haben, Aufgaben in der Kalender-Anwendung zu verwalten, um eine effektive Aufgabenorganisation zu ermöglichen.
- Die Aufgabenorganisation soll dem Benutzer ermöglichen, Aufgaben zu planen indem diese farblich gruppiert werden, Fristen festzulegen und den Fortschritt zu überwachen.

### Rationale
- Effizienz und Produktivität: Benutzer können ihre täglichen und langfristigen Aufgaben besser organisieren. 
- Flexibilität: da das Anpassen ermöglicht ist können Veränderungen der Kategorien oder der Dringlichkeit flexibel angepasst werden. 

### Fit Criterion
- Die Anwendung soll mindestens 5 verschiedene Kategorien und 3 Prioritätsstufen mit verschiedenen Farben unterstützen
