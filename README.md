# Grafi semantik i njohurive për një universitet

Detyrë në lëndën Teknologjitë Semantike. Qëllimi është të modelohen me RDF marrëdhëniet mes studentëve, profesorëve, lëndëve, fakulteteve dhe universiteteve. RDFS përcakton skemën e grafit. Të dy skedarët përdorin sintaksën Turtle.

## Hierarkia e klasave

- `Person` përfaqëson një person. Nënklasat e saj janë `Student` dhe `Professor`.
- `Course` përfaqëson një lëndë, `Faculty` një fakultet dhe `University` një universitet. Modeli nuk përcakton nënklasa për këto tri klasa.

## Vetitë

| Vetia | Domeni (`rdfs:domain`) | Vargu (`rdfs:range`) | Kuptimi |
|---|---|---|---|
| `hasName` | `rdfs:Resource` | `xsd:string` | Emri i burimit |
| `enrolledIn` | `Student` | `Course` | Lënda ku është regjistruar studenti |
| `teaches` | `Professor` | `Course` | Lënda që jep profesori |
| `studiesAt` | `Student` | `Faculty` | Fakulteti ku studion studenti |
| `worksAt` | `Professor` | `Faculty` | Fakulteti ku punon profesori |
| `offeredBy` | `Course` | `Faculty` | Fakulteti që ofron lëndën |
| `partOf` | `Faculty` | `University` | Universiteti të cilit i përket fakulteti |

Në RDFS, domeni dhe vargu lejojnë të nxjerrim përfundime për tipin e subjektit dhe të objektit. Vetia `hasName` ka domenin `rdfs:Resource` sepse edhe lëndët dhe institucionet kanë emra.

## Si lexohet shembulli

[Skema](ontology.ttl) përcakton klasat dhe vetitë. [Të dhënat](data.ttl) përmbajnë 16 treshe RDF për pesë instanca. Çdo treshe ka një subjekt, një predikat dhe një objekt.

```turtle
uni:Arta uni:enrolledIn uni:SemanticWeb .
```

Arta është regjistruar në lëndën Semantic Web. Nga domeni i `enrolledIn` mund të nxjerrim se Arta është e tipit `Student`. Meqë `Student` është nënklasë e `Person`, rrjedh se Arta është edhe e tipit `Person`.

[Diagramet Mermaid](knowledge-graph.md) paraqesin hierarkinë dhe lidhjet mes instancave. Projekti nuk kërkon instalimin e programeve shtesë.
