**Autor:**  <br>
**Version:** 1.0.0 <br>
**Prüfer:** Elena Schwarzbach, Jonas Preusch, Elias Schnick, Tom Schwindl, Sascha Wanninger <br>
**Change log:**  <br>

**Distribution List:** Elena Schwarzbach, Jonas Preusch, Elias Schnick, Tom Schwindl, Sonia Sinaci, Sascha Wanninger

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
| typischer Ablauf | 2 | 1. Nutzer bearbeitet eine bestehende oder neue Aufgabe <br> 2. Nutzer gibt den Dateipfad an <br> 3. Link wurde erstellt |
| alternative Abläufe | 3 | Automatischer Dateipfad über Auswahl durch seperates Datei-Auswahl Fenster (Pop-Up) |
| Kritikalität | 3 | medium |
| Verknüpfungen | 3 | [Aufgabenmanagement](https://github.com/HerrFaker/sofware-engineering1/wiki/Use-Case:-Aufgabenmanagement-(1)) |
| funktionale Anforderungen | 4 | Link erstellen <br> Link bearbeiten <br> Link folgen / Datei öffnen |
| nicht-funktionale Anforderungen | 4 | - |


## Aktivitätsdiagramme
### typischer Ablauf
![image](https://github.com/user-attachments/assets/467c7a76-4faf-46e2-93e8-74771989d9b7)

# Anforderungen
## Benutzerfreundlichkeit
Es soll schnell und einfach sein, eine Verknüpfung zu schaffen
- #### Rationale
 Nutzer sollen nicht von ihrer eigentlichen Bearbeitung abelenkt werden.
- #### Fit Criterion
 Automatisches Erstellen von Links bei Auswahl über ein Datei-Picker Screen. 