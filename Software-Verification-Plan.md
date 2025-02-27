# Software Verification Plan – StudyMaster

**Autor:** Elena Schwarzbach, Sonia Sinaci  
**Version:** 1.0.0  
**Prüfer:** Jonas Preusch, Sascha Wanninger  
**Change log:**  
- 27.02.2025 – Erste Version erstellt  
- 28.02.2025 – Ergänzung der Testfälle und Verifikationsstrategie  

**Distribution List:**  
Elena Schwarzbach, Jonas Preusch, Sonia Sinaci, Sascha Wanninger  

---

## 1. Einleitung & Zielsetzung  
Ziel dieses Verifikationsplans ist es, sicherzustellen, dass die Anwendung **StudyMaster** fehlerfrei arbeitet und die definierten funktionalen sowie nicht-funktionalen Anforderungen erfüllt.  
Die Verifikation umfasst Tests, Code-Inspektionen und eine Nachverfolgbarkeit der Anforderungen.  

---

## 2. Anwendungsbereich  
Die Software StudyMaster ist eine Python-Anwendung zur Verwaltung von Termineinträgen.  
Nutzer können Termine hinzufügen, bearbeiten und löschen.  
Die Anwendung stellt sicher, dass keine Terminüberschneidungen auftreten und Benachrichtigungen rechtzeitig versendet werden.  

---

## 3. Verifikationsstrategie  
Um die Softwarequalität zu gewährleisten, werden folgende Methoden angewendet:  

- **Automatisierte Unit-Tests** für zentrale Funktionen (z. B. Termin-Erstellung, Bearbeitung, Löschung).  
- **Manuelle Integrationstests**, um das Zusammenspiel der Komponenten zu prüfen.  
- **Code-Reviews & Inspektionen** zur Sicherstellung der Code-Qualität.  
- **Systemtests**, um die Anwendung unter realen Bedingungen zu testen.  
- **Benutzerakzeptanztests (UAT)**, um sicherzustellen, dass die Anwendung den Anforderungen entspricht.  

---

## 4. Verifikationsumgebung  
Die Tests werden unter folgenden Bedingungen durchgeführt:  

- **Hardware:** Standard-Laptop mit mindestens 4 GB RAM  
- **Betriebssystem:** Windows 10/11, macOS, Linux  
- **Software:** Python 3.10+, pytest für Unit-Tests, SQLite als Datenbank  

---

## 5. Testfall-Definitionen  

| **Test-ID** | **Testfall**                   | **Erwartetes Ergebnis**                 |
|------------|--------------------------------|-----------------------------------------|
| T001       | Termin erfolgreich erstellen   | Termin wird in der Datenbank gespeichert |
| T002       | Termin mit gleichem Zeitfenster | Fehlermeldung „Terminüberschneidung“     |
| T003       | Termin löschen                 | Termin wird aus der Datenbank entfernt   |
| T004       | Termin bearbeiten              | Änderungen werden korrekt gespeichert    |
| T005       | Leeren Termin erstellen        | Fehlermeldung „Ungültige Eingabe“        |

---

## 6. Rollen & Verantwortlichkeiten  

| **Person**         | **Rolle**         | **Aufgabe**                                 |
|-------------------|-----------------|--------------------------------------------|
| Elena Schwarzbach | Entwickler      | Implementierung und Unit-Tests           |
| Jonas Preusch    | Entwickler      | Integrationstests und Code-Review        |
| Sonia Sinaci     | Prüferin        | Manuelle Tests und Testdokumentation     |
| Sascha Wanninger | Prüfer          | End-to-End-Tests und Abnahmetests        |

---

## 7. Zeitplan & Meilensteine  

| **Datum**     | **Meilenstein**                               |
|-------------|----------------------------------------------|
| 01.03.2025  | Abschluss der Implementierung der Basisfunktionen |
| 05.03.2025  | Durchführung der Unit-Tests                      |
| 08.03.2025  | Code-Review durch Prüfer                         |
| 12.03.2025  | Durchführung der Integrationstests               |
| 15.03.2025  | System- und Benutzerakzeptanztests               |
| 18.03.2025  | Abschluss der Verifikation und Freigabe         |

---

## 8. Dokumentation & Nachverfolgbarkeit  
- Alle Testergebnisse werden in **Testprotokollen** dokumentiert.  
- Fehler werden in einem **Bug-Tracking-System** (z. B. GitHub Issues) erfasst.  
- Es wird sichergestellt, dass jede funktionale Anforderung durch mindestens einen Testfall überprüft wird.  

---

🚀 **StudyMaster – Qualität durch strukturierte Verifikation!**
