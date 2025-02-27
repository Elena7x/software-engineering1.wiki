**Autor:** Sonia Sinaci 

**Version:** 1.0.0  
**Prüfer:** Elena Schwarzbach, Jonas Preusch, Sascha Wanninger  
**Change log:**  
- 27.02.2025 – Erste Version erstellt  
- 28.02.2025 – Ergänzung der Qualitätssicherungsmaßnahmen  

**Distribution List:**  
Elena Schwarzbach, Jonas Preusch, Sonia Sinaci, Sascha Wanninger  

---

## 1. Einleitung & Zielsetzung  
Der Quality Assurance Plan (QAP) definiert Maßnahmen zur Qualitätssicherung während des gesamten Softwareentwicklungsprozesses.  
Ziel ist es, sicherzustellen, dass die Software zuverlässig, wartbar und benutzerfreundlich ist.  

---

## 2. Geltungsbereich  
Der QAP gilt für die gesamte Entwicklung von StudyMaster, einschließlich:  
- **Anforderungsanalyse**  
- **Design und Architektur**  
- **Implementierung**  
- **Testphase**  
- **Bereitstellung und Wartung**  

Er betrifft alle Teammitglieder, die an der Entwicklung, Verifikation und Freigabe beteiligt sind.  

---

## 3. Qualitätsziele  
Die folgenden Qualitätsziele werden verfolgt:  

 - **Funktionale Korrektheit** – Die Software erfüllt die definierten Anforderungen fehlerfrei.  
 - **Stabilität und Performance** – Das System läuft ohne Abstürze und mit akzeptabler Reaktionszeit.  
 - **Benutzerfreundlichkeit** – Eine intuitive Benutzeroberfläche und klare Fehlermeldungen.  
 - **Sicherheit** – Schutz vor Datenverlust.  
 - **Wartbarkeit** – Der Code ist verständlich und gut dokumentiert.  

---

## 4. Rollen & Verantwortlichkeiten  

| **Person**         | **Rolle**         | **Aufgabe**                                      |
|-------------------|-----------------|------------------------------------------------|
| Elena Schwarzbach | Entwickler      | Implementierung und Unit-Tests, Überprüfung der Einhaltung von Standards                  |
| Jonas Preusch    | Entwickler      | Integrationstests und Code-Review              |
| Sonia Sinaci     | Qualitätssicherung | Implementierung und Unit-Tests, Überprüfung der Einhaltung von Standards       |
| Sascha Wanninger | Test-Manager    | Durchführung der Tests             |

---

## 5. Qualitätskontrollmaßnahmen  

Zur Sicherstellung der Softwarequalität werden folgende Maßnahmen ergriffen:  

### **5.1 Code-Standards**  
- Einheitliche Namenskonventionen für Variablen und Methoden

### **5.2 Code-Review-Prozess**  
- Jeder Code wird von mindestens einer weiteren Person geprüft  
- Code-Reviews erfolgen vor dem Merge in den Hauptzweig  
- Verwendung von Pull Requests in GitHub für Änderungen  

### **5.3 Teststrategie**  
- **Unit-Tests:** Jede Hauptfunktion wird mit `pytest` getestet  
- **Integrationstests:** Sicherstellung der korrekten Zusammenarbeit von Modulen  
- **Systemtests:** Test der Software in einer realitätsnahen Umgebung  

### **5.4 Fehler-Tracking & Bug-Management**  
- Fehler werden in GitHub Issues dokumentiert  
- Jeder Fehler wird nach Schweregrad und Priorität eingestuft  

### **5.5 Dokumentation & Nachverfolgbarkeit**  
- Jede Anforderung ist mit einem Testfall verknüpft  
- Alle Änderungen am Code werden nachvollziehbar dokumentiert  
- Verwendung von Markdown-Dokumenten oder Wiki-Seiten für Anleitungen  

---

## 6. Qualitätssicherungsprozesse  

| **Prozess**            | **Beschreibung**                                      | **Verantwortlich** |
|----------------------|--------------------------------------------------|------------------|
| Code-Review         | Manuelle Prüfung von Code vor dem Merge         | Entwickler       |
| Automatisierte Tests | Testfälle mit `pytest` und `unittest`            | Entwickler       |
| Manuelle Tests      | Durchführung von Systemtests                     | Tester          |
| Performance-Tests   | Überprüfung der Antwortzeit             | Tester          |

---

## 7. Zeitplan & Meilensteine  

| **Datum**     | **Meilenstein**                                  |
|-------------|-----------------------------------------------|
| xx.03.2025  | Abschluss der Code-Implementierung           |
| xx.03.2025  | Code-Review & erste Tests                    |
| xx.03.2025  | Durchführung der Integrationstests           |
| xx.03.2025  | System- und Sicherheitsprüfung               |
| xx.03.2025  | Benutzerakzeptanztests (UAT)                 |
| xx.03.2025  | Abschluss der Qualitätssicherung & Release   |

---

## 8. Risikomanagement  

**Mögliche Risiken und Maßnahmen zur Minimierung:**  

| **Risiko**                     | **Auswirkung**                                  | **Gegenmaßnahme**                        |
|------------------------------|----------------------------------|--------------------------------|
| Unentdeckte kritische Bugs  | Systemabstürze, Datenverluste   | Automatisierte & manuelle Tests |
| Fehlende Dokumentation       | Erschwerte Wartbarkeit         | Code- und Prozessdokumentation |
| Zeitliche Verzögerungen      | Spätere 'Markteinführung'        | Agile Entwicklung mit kurzen Sprints |

---

## 9. Dokumentation & Nachverfolgbarkeit  
- **Testprotokolle** werden regelmäßig aktualisiert  
- **Code-Änderungen** werden über GitHub-Versionierung verwaltet  
- **Jeder Fehler & jede Verbesserung** wird mit einer Issue-Nummer dokumentiert  

---
