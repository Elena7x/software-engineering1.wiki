# -StudyMaster

**Autor:** Elena Schwarzbach <br>
**Version:** 1.1.0 <br>
**Prüfer:** Sonia Sinaci, Jonas Preusch, Sascha Wanninger <br>
**Change log:** 
- Entfernen der Teilaufgaben Erinnerung erstelle und löschen (21.01.2025) <br>
- Hinzufügen der Teilaufgaben zum Dokumentenmanagement (21.01.2025) <br>
- Berechnung der Stunden (21.01.2025) <br>

**Distribution List:** Elena Schwarzbach, Jonas Preusch,  Sonia Sinaci, Sascha Wanninger

## Function-Point-Analyse
|Teilaufgabe           | Eingabe <br> 3-4-6| Abfrage <br> 3-4-6 | Ausgabe <br> 4-5-7 | Datenbestande <br> 7-10-15 | Referenzdaten <br> 5-7-10| Summe |
|:---------------------|:-----------------:|:-------------------|:------------------:|:--------------------------:|:------------------------:|:-----:|
|Aufgaben erstellen    |          4        |                    |                    |                            |                          |   4   |
|Aufgaben bearbeiten   |          3        |          3         |                    |                            |                          |   6   |
|Aufgaben löschen      |          3        |          3         |                    |           7                |                          |   13  |
|Aufgaben speichern    |                   |                    |                    |           7                |                          |   7   |
|Filtern               |          3        |          4         |          5         |                            |                          |   12  |
|(Erinnern)            |                   |                    |          7         |                            |                          |  (7)  |
|(Dateien hochladen)   |          3        |                    |                    |           10               |                          |  (13) |
|(Datei aufrufen)      |          3        |          3         |          5         |                            |                          |  (11) |
|(Datei löschen)       |          3        |                    |                    |           10               |                          |  (13) |
|                      |                   |                    |                    |                            |                          |(86) / 42|
## Gewichtung

| **Summe ungewichteter Function-Points:** | **86 / 42** | **individueller Kommentar**                      |
|------------------------------------------|---------|--------------------------------------------------|
| Verflechtung mit anderen Anwendungssystemen (0-5) |    0  |                          |
| Dezentrale Daten, dezentrale Verarbeitung (0-5)   |    1   |                    |
| Transaktionsrate (0-5)                            |    3   |                    |
| **Verarbeitungslogik:**                           |         |                                                 |
| Rechenoperationen (0-10)                          |   1     |                          |
| Kontrollverfahren (0-5)                           |   1     |                             |
| Ausnahmeregelungen (0-10)                         |    1    |                            |
| Logik (0-5)                                       |    3    |                             |
| Wiederverwendbarkeit (0-5)                        |     1   |                       |
| Datenbestandskonvertierungen (0-5)                |     1   |                             |
| Anpassbarkeit (0-5)                               |     4   |                              |
| **Summe der Einflussfaktoren (EF):**             | **16**  |                                                 |
| **Faktor Einflussbewertung (FE) = EF / 100 + 0,7** | **0.86** |                                                 |
| **Gewichtete Function-Points**                   |         | **ungewichtete Function-Points** * FE =*73,96 / 36,12* |

**minimale Zeit:** 295h <br>
Gewichtete Function-Points * 8 = 288h --> 206h ohne Filter <br>
**maximale Zeit:** 1183h <br>
**Selbststudium (1 Semester):** 87h * 3 = 261 + ca. 35 * 3 Übungsstunden -> **366h**  <br>
Update:
144h pro Person damit alles fertig wird --> 103h ohne Filter <br>
neu berechnen --> zu wenig Zeit --> Grundfunktionen
