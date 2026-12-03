# **DBMS – Zusammenfassung**

## **1. Merkmale eines DBMS**

Ein **DBMS (Datenbankmanagementsystem)** ist eine Software, mit der Daten gespeichert, verwaltet, abgefragt und geschützt werden können.

|Merkmal|Erklärung|
|---|---|
|**Integrierte Datenhaltung**|Daten werden zentral und möglichst nur einmal gespeichert. Dadurch werden unnötige Duplikate vermieden.|
|**Sprache**|Mit SQL können Daten abgefragt, erstellt, geändert und gelöscht sowie Rechte verwaltet werden.|
|**Katalog**|Enthält Informationen über den Aufbau der Datenbank (Metadaten).|
|**Benutzersichten**|Verschiedene Benutzer können unterschiedliche Ausschnitte der Datenbank sehen.|
|**Konsistenzkontrolle**|Überprüft, ob die Daten korrekt und gültig sind.|
|**Datenzugriffskontrolle**|Schützt die Daten vor unberechtigtem Zugriff.|
|**Transaktionen**|Mehrere Änderungen werden als eine Einheit ausgeführt. Entweder werden alle erfolgreich übernommen oder keine.|
|**Mehrbenutzerfähigkeit**|Mehrere Benutzer können gleichzeitig auf die Datenbank zugreifen, ohne sich gegenseitig zu stören.|
|**Datensicherung**|Ermöglicht die Wiederherstellung der Daten nach Fehlern oder Abstürzen.|

### **SQL-Befehlsgruppen**

- **DQL:** Daten abfragen → `SELECT`
    
- **DDL:** Datenstruktur erstellen/verändern → `CREATE`
    
- **DML:** Daten bearbeiten → `INSERT`
    
- **DCL:** Zugriffsrechte verwalten → `GRANT`
    
- **TCL:** Transaktionen steuern → `COMMIT`
    

## **2. Vorteile eines DBMS**

- **Nutzung von Standards:** Einheitliche Namen, Formate und Strukturen für Daten.
    
- **Effizienter Datenzugriff:** Grosse Datenmengen können schnell gespeichert und abgerufen werden.
    
- **Kürzere Entwicklungszeit:** Viele Funktionen sind bereits vorhanden und müssen nicht selbst programmiert werden.
    
- **Hohe Flexibilität:** Die Datenbank kann bei neuen Anforderungen angepasst werden.
    
- **Hohe Verfügbarkeit:** Mehrere Benutzer können gleichzeitig auf die Daten zugreifen.
    
- **Wirtschaftlichkeit:** Durch die zentrale Verwaltung können Betriebs- und Verwaltungskosten gesenkt werden.
    

## **3. Nachteile eines DBMS**

- Hohe Anschaffungskosten für Hardware und Software.
    
- Ein DBMS ist eine allgemeine Software und nicht immer optimal für spezielle Anwendungen.
    
- Zusätzliche Kosten für Sicherheit, Synchronisation und Datenkontrolle.
    
- Es wird qualifiziertes Fachpersonal benötigt.
    
- Durch die zentrale Speicherung entsteht ein Risiko, wenn das System ausfällt.
    

### **Wann sind normale Dateien sinnvoller?**

- Wenn nur ein Benutzer auf die Daten zugreift.
    
- Wenn die Anwendung feste Echtzeitanforderungen hat.
    
- Wenn die Daten und die Anwendung einfach sind und sich kaum verändern.
# 2. DB-Engine-Produkte:

- ### 1. Vergleiche Sie die obige Liste mit der aktuellen DB-Ranking
- [DB-Engine Ranking](https://db-engines.com/en/ranking)
- Auffallend: Die teuersten Engines sind im Ranking nicht zwangsläufig auch ganz oben, der Preis ist also nicht wirklich ausschlaggebend.

### 2. Nehmen Sie die wichtigsten 10 DB-Engines in ein **Mindmap** auf

![[Pasted image 20261203140303.png]]