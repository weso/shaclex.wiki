# Architecture of the system

The system is decomposed in the following modules:

* [srdf](https://github.com/labra/shaclex/tree/master/modules/srdf): Simple RDF interface. It provides a minimal RDF interface that is used in the project. The SHACLex library only uses the functions provided by this interface, so it would be possible to use the library with any implementation of it.
* [srdfJena](https://github.com/labra/shaclex/tree/master/modules/srdfJena): Jena implementation of the simple RDF interface that the library uses. 
* [shex](https://github.com/labra/shaclex/tree/master/modules/shex): ShEx library
* [shacl](https://github.com/labra/shaclex/tree/master/modules/shacl): SHACL library
* [shapeMaps](https://github.com/labra/shaclex/tree/master/modules/shapeMaps): ShapeMaps implementation
* [validating](https://github.com/labra/shaclex/tree/master/modules/validating): Validating library using cats
* [typing](https://github.com/labra/shaclex/tree/master/modules/typing): Typing library. A `typing` is a generic shape map.
* [converter](https://github.com/labra/shaclex/tree/master/modules/converter): Converter between ShEx and SHACL
* [manifest](https://github.com/labra/shaclex/tree/master/modules/manifest): Manifest files parser
* [depGraphs](https://github.com/labra/shaclex/tree/master/modules/depGraphs): Generic dependency graphs library (can be used to detect negation constraint requirement with negative cycles in dependency graphs).
* [utils](https://github.com/labra/shaclex/tree/master/modules/utils): Some common utilities
* [schema](https://github.com/labra/shaclex/tree/master/modules/schema): Generic Schema based validator interface
* [server](https://github.com/labra/shaclex/tree/master/modules/server): Implements a web server validator based on http4s
* [shaclex](https://github.com/labra/shaclex): Main module


