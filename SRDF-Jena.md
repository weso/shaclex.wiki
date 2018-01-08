Jena implemention of the [SRDF](https://github.com/labra/shaclex/wiki/srdf-module) module. 

The main features are:

* [RDFAsJenaModel](https://github.com/labra/shaclex/blob/master/modules/srdfJena/src/main/scala/es/weso/rdf/jena/RDFAsJenaModel.scala) implements SRDF as a Jena model.
* [Endpoint](https://github.com/labra/shaclex/blob/master/modules/srdfJena/src/main/scala/es/weso/rdf/jena/Endpoint.scala) implements SRDF as an Endpoint
* [RDFFromWeb](https://github.com/labra/shaclex/blob/master/modules/srdfJena/src/main/scala/es/weso/rdf/jena/RDFFromWeb.scala) implements an RDFReader by dereferencing. This feature is experimental and is not currently used in this version, it was used in the previous version.