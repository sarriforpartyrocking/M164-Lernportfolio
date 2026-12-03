
### **1. Identifying Relationship (identifizierende Beziehung)**

- Der **Foreign Key (FK)** ist gleichzeitig ein Teil des **Primary Keys (PK)** der Child-Tabelle.
    
- Das Kind ist ohne den übergeordneten Datensatz nicht eindeutig identifizierbar.
    
- Die Beziehung ist stark und abhängig.
    
- Entspricht in UML der **Komposition**.
    

**Beispiel:** Ein Raum gehört zu einem Gebäude. Die Raum-ID setzt sich aus der Gebäude-ID und der Raum-Nummer zusammen.

### **2. Non-Identifying Relationship (nicht-identifizierende Beziehung)**

- Der **Foreign Key (FK)** ist kein Bestandteil des **Primary Keys (PK)** der Child-Tabelle.
    
- Der Datensatz kann unabhängig identifiziert werden.
    
- Die Beziehung kann geändert werden, ohne dass sich die Identität des Datensatzes ändert.
    
- Entspricht in UML der **Aggregation** (vereinfacht).


### **Wichtigster Unterschied**

|Identifying|Non-Identifying|
|---|---|
|FK ist Teil des PK|FK ist nicht Teil des PK|
|Kind ist abhängig|Kind ist unabhängig identifizierbar|
|Starke Abhängigkeit|Schwächere Abhängigkeit|
|UML: Komposition|UML: Aggregation|

## Faustregel
Sobald die Kind-Entität (die Entität auf die verwiesen wird) ohne die Mutter-Entität existieren kann, ist es eine NON-identifying relationship.


# 2. Suchen Sie ein eigenes Beispiel, wo es Sinn macht, eine "Identifying" Beziehung zu verwenden.

### Eigenes Beispiel:
Identifying:
- ID und Person
- Geburtsurkunde und Person
- Gebäude Raum
- Buch und Kapitel
- Bestellung und Position
- Auto und Räder

Non-identifying:
- Hund und Besitzer
- Chef und Mitarbeiter


# 4. Verwenden Sie ein KI-Chatbot, um Anwendungsfälle von Indetifiying Relationship zu finden 

Der Unterschied zwischen einer **identifizierenden Beziehung** und einer **is****_****a-Beziehung** liegt darin, was sie zwischen den Entitäten beschreiben.

### **1. Identifizierende Beziehung (Identifying Relationship)**

- Beschreibt eine Abhängigkeit zwischen zwei Entitäten.
    
- Der Fremdschlüssel (FK) ist Bestandteil des Primärschlüssels (PK) der untergeordneten Tabelle.
    
- Die untergeordnete Entität kann ohne die übergeordnete nicht eindeutig identifiziert werden.
    

**Beispiel:** Ein Raum gehört zu einem Gebäude. Die Gebäude-ID ist Teil der Raum-ID.

### **2. is_a-Beziehung**

- Beschreibt eine Vererbung bzw. Spezialisierung zwischen Entitätstypen.
    
- Ein spezieller Entitätstyp ist gleichzeitig eine Art des allgemeinen Entitätstyps.
    
- Gemeinsame Attribute werden im allgemeinen Entitätstyp gespeichert.
    

**Beispiel:** Ein Fahrer ist eine Person. Der Fahrer übernimmt die gemeinsamen Attribute der Person, besitzt aber zusätzlich eigene Attribute.

### **3. Die wichtigsten Unterschiede**

|Identifizierende Beziehung|is_a-Beziehung|
|---|---|
|Beschreibt Abhängigkeit|Beschreibt Vererbung|
|FK ist Teil des PK|FK verweist auf den allgemeinen Entitätstyp|
|Beispiel: Raum – Gebäude|Beispiel: Fahrer – Person|
|UML: Komposition (häufig)|UML: Vererbung|

**Merksatz:**

- **Identifying:** Ohne das übergeordnete Objekt kann das untergeordnete nicht eindeutig identifiziert werden.
    
- **is****_****a:** Ein Objekt ist eine spezielle Art eines anderen Objekttyps.