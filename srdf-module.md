The [srdf module](https://github.com/labra/shaclex/tree/master/modules/srdf) defines a generic interface of RDF which is invoked by ShEx and SHACL validators.

The main features are:
* [RDF nodes](https://github.com/labra/shaclex/tree/master/modules/srdf/src/main/scala/es/weso/rdf/nodes) declares the main kinds of RDF nodes: IRIs, literals and blank nodes.
* [RDF triples](https://github.com/labra/shaclex/tree/master/modules/srdf/src/main/scala/es/weso/rdf/triples) declares RDF triples.
* [Prefix maps](https://github.com/labra/shaclex/blob/master/modules/srdf/src/main/scala/es/weso/rdf/PrefixMap.scala) declares RDF prefix maps
* [RDFReader](https://github.com/labra/shaclex/blob/master/modules/srdf/src/main/scala/es/weso/rdf/RDFReader.scala). A trait that declares RDF readers, which can be used to query information about RDF data.
* [RDFBuilder](https://github.com/labra/shaclex/blob/master/modules/srdf/src/main/scala/es/weso/rdf/RDFBuilder.scala). A trait that declares RDF builders which can be used to add or delete content in RDF data.
* [RDFReasoner](https://github.com/labra/shaclex/blob/master/modules/srdf/src/main/scala/es/weso/rdf/RDFReasoner.scala) a trait that declares the possibility to apply inference to some RDF data. 
* [RDFParser](https://github.com/labra/shaclex/tree/master/modules/srdf/src/main/scala/es/weso/rdf/parser) declares some methods to parse RDF data
* [path](https://github.com/labra/shaclex/tree/master/modules/srdf/src/main/scala/es/weso/rdf/path). Declares SHACL paths. We added this feature to srdf because we consider them to be generic and not part of SHACL. 

