## Grundlagen Datenmodellierung

## **Zusammenfassung: Datenmodellierung**

**Datenmodellierung**

- Dient zur Strukturierung und Festlegung der zu verarbeitenden und zu speichernden Daten.
    
- Ist eine Phase der Datenbankentwicklung.
    
- Umfasst drei aufeinander aufbauende Datenmodelle:
    

### **1. Konzeptionelles Datenmodell (ERM)**

- Unabhängig von der technischen Implementierung.
    
- Bildet die fachlichen Anforderungen ab.
    
- Besteht aus:
    
    - Entitäten
        
    - Relationen (Beziehungen), z. B. 1:c, c:mc, m:mc.
        
    

### **2. Logisches Datenmodell (ERD)**

- Überführung des konzeptionellen Modells in ein logisches Datenmodell (z. B. relationales Datenmodell).
    
- Enthält:
    
    - Attribute
        
    - Primärschlüssel (PK)
        
    - Fremdschlüssel (FK)
        
    
- Beziehungen werden durch entsprechende Tabellen und Schlüssel umgesetzt.
    

### **3. Physisches Datenmodell**

- Erweiterung des logischen Datenmodells um technische Details.
    
- Enthält:
    
    - SQL-Anweisungen (DDL), z. B. `CREATE TABLE`
        
    - Indizes
        
    - Partitionierungen
        
    - Datenbankspezifische Einstellungen
        
    
- Liegt häufig als SQL-Skript vor.
    
- Kann mit einer Datenbank-Workbench generiert werden.
    

## **Modellierung in der 3. Normalform (3NF)**

- Wird hauptsächlich in operativen Systemen (z. B. ERP) verwendet.
    
- Auch im Core DWH bzw. Enterprise DWH.
    
- Ziel: Speicherung der Daten in anwendungsfreier Form.
    
- Vorteile:
    
    - Vermeidung von Datenredundanzen.
        
    - Verringerung von Anomalien.
        
    - Sicherstellung der Datenkonsistenz.
        
    - Referentielle Integrität durch Constraints.
        
    

**Merksatz:**

- **Konzeptionell:** Was wird fachlich benötigt?
    
- **Logisch:** Wie werden die Daten strukturiert?
    
- **Physisch:** Wie wird es technisch in der Datenbank umgesetzt?




# Normalform
Normalformen geben vor, wie man Daten so in Entitäten trennen kann, dass keine Redundanzen mehr bestehen

### Normalform 1
In der 1NF  darf jedes Attribut pro Tabellenzelle nur einen einzelnen, unteilbaren Wert enthalten.

### Normalform 2
In der 2NF muss jedes Nichtschlüsselattribut vom ganzen Schlüssel abhängen, nicht nur von einem Teil davon. (Einzelne Tabellen pro Entität)
### Normalform 3
In der 3NF hängt jedes Nichtschlüsselattribut direkt vom Schlüssel ab, nicht über ein anderes Nichtschlüsselattribut.