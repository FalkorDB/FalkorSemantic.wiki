# Dependency Graph

     Independent (can start immediately):
       #1  TriG parser
       #2  RDF/XML parser
       #3  RDF-star support
       #5  RDFa parser
       #6  JSON-LD remote contexts
       #7  SPARQL UNION
       #8  SPARQL CONSTRUCT
       #10 SPARQL HAVING
       #11 SPARQL FROM/FROM NAMED
       #14 Vocabulary + Schema Store
       #18 Blank node skolemization
       #19 Reification handling

     Dependent:
       #4  N3 parser            → depends on #3 (RDF-star)
       #9  SPARQL DESCRIBE      → depends on #8 (CONSTRUCT)
       #12 SPARQL UPDATE        → depends on #8 (CONSTRUCT)
       #13 SPARQL SERVICE       → depends on #6 (HTTP client)
       #15 RDFS inference       → depends on #14 (schema store)
       #16 OWL reasoning        → depends on #15 (RDFS inference)
       #17 SHACL validation     → depends on #14 (schema store)

     Suggested Priority Order

     Phase A — High Impact, Low-Medium Complexity:
     #1 (TriG), #7 (UNION), #8 (CONSTRUCT), #10 (HAVING), #14 (Schema Store)

     Phase B — High Impact, Medium Complexity:
     #2 (RDF/XML), #9 (DESCRIBE), #11 (FROM/FROM NAMED), #18 (Skolemization)

     Phase C — Medium Impact, Medium-High Complexity:
     #3 (RDF-star), #15 (RDFS), #17 (SHACL), #12 (UPDATE), #19 (Reification)

     Phase D — Lower Priority or High Complexity:
     #4 (N3), #5 (RDFa), #6 (JSON-LD remote), #16 (OWL), #13 (SERVICE)