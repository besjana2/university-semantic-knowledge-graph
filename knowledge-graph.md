# Diagramet e grafit semantik

## Hierarkia e klasave

Shigjetat drejtohen nga nënklasa te klasa më e përgjithshme.

```mermaid
flowchart BT
    Student -->|rdfs:subClassOf| Person
    Professor -->|rdfs:subClassOf| Person
    Course
    Faculty
    University
```

## Grafi i njohurive

Çdo kuti tregon identifikuesin e instancës, tipin dhe emrin e saj. Shigjetat tregojnë lidhjet mes instancave.

```mermaid
flowchart TD
    A["Arta<br/>rdf:type Student<br/>hasName Arta"]
    B["Besnik<br/>rdf:type Professor<br/>hasName Besnik"]
    C["SemanticWeb<br/>rdf:type Course<br/>hasName Semantic Web"]
    F["ComputerScience<br/>rdf:type Faculty<br/>hasName Computer Science"]
    U["UniversityABC<br/>rdf:type University<br/>hasName University ABC"]
    A -->|enrolledIn| C
    B -->|teaches| C
    A -->|studiesAt| F
    B -->|worksAt| F
    C -->|offeredBy| F
    F -->|partOf| U
```
