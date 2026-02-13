
 # Explicitly Rejected (with error messages in code)

what is wrong with this table?


| Feature                                      | Status                                     | Location          |
|----------------------------------------------|-------------------------------------------|------------------|
| RDF-star / RDF 1.2 Quoted Triples           | "RDF-star quoted triples not supported"   | Turtle parser    |
| SPARQL CONSTRUCT                             | "CONSTRUCT queries not yet supported"     | SPARQL translator|
| SPARQL DESCRIBE                              | "DESCRIBE queries not yet supported"      | SPARQL translator|
| SPARQL UNION                                 | "SPARQL UNION queries are not yet supported"| SPARQL translator|
| SPARQL SERVICE (Federated Query)            | "SERVICE clause not supported"            | SPARQL translator|
| SPARQL UPDATE (INSERT DATA, DELETE DATA, etc.) | Not in parser at all (0/10 W3C tests)  | —                |
| JSON-LD Remote Context Loading               | "Remote context loading not supported"    | JSON-LD parser   |


# Not Implemented / Missing

| Feature                             | Details                                                                 |
|------------------------------------|-------------------------------------------------------------------------|
| RDFS Inference                      | No rdfs:subClassOf, rdfs:subPropertyOf, rdfs:domain, rdfs:range reasoning |
| OWL Reasoning                       | No owl:sameAs, owl:equivalentClass, owl:inverseOf, transitive properties, etc. |
| SPARQL MINUS                        | Set difference pattern not mentioned in translator                     |
| SPARQL HAVING                        | Parsed but not extracted — has // TODO: extract HAVING clause          |
| TriG format                          | Named graph serialization format not supported                         |
| RDF/XML format                        | Classic XML-based RDF serialization not supported                      |
| N3 (Notation3)                        | Extended Turtle superset not supported                                 |
| RDFa                                  | Embedded RDF in HTML not supported                                     |
| SHACL                                 | No shape validation                                                    |
| SKOS inference                        | SKOS vocabulary parsed as plain triples, no broader/narrower reasoning |
| Named Graph operations (SPARQL)       | GRAPH pattern exists but no FROM / FROM NAMED dataset clauses          |
| Blank Node Skolemization              | No conversion of blank nodes to stable IRIs                            |


# Partial / Edge Cases

* Feature: Reification (RDF 1.1 style)

  Details: rdf:Statement/rdf:subject/rdf:predicate/rdf:object parsed as regular triples — no special semantic handling

* Feature: JSON-LD full spec

  Details: Expansion/compaction work, but remote contexts and some @id edge cases missing

* Feature: Extended year formats in dates

  Details: Only YYYY supported, not +YYYYYY or -YYYY per XSD

* Feature: Unicode escapes in Turtle

  Details: Basic \uXXXX works, but \UXXXXXXXX (8-digit) may have edge cases

  # Summary Count

  - 7 features explicitly rejected with error messages
  - 12+ features completely missing (no implementation)
  - 4 features partially implemented with known gaps

  The most impactful gaps for typical RDF workloads are: SPARQL UNION, SPARQL CONSTRUCT/DESCRIBE, RDFS/OWL inference,
  RDF/XML format support, and RDF-star.

