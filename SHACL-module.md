The [SHACL module](https://github.com/labra/shaclex/tree/master/modules/shacl) contains the [SHACL](https://www.w3.org/TR/shacl/) implementation.

It contains the following modules:

* SHACL abstract syntax is defined in [this file](https://github.com/labra/shaclex/blob/master/modules/shacl/src/main/scala/es/weso/shacl/Shacl.scala). Notice that in the case of SHACL, the language doesn't define an abstract syntax, so this is our view of SHACL abstract syntax which we consider covers all SHACL constructs.
* [validator](https://github.com/labra/shaclex/tree/master/modules/shacl/src/main/scala/es/weso/shacl/validator) defines the SHACL validator
* [converter](https://github.com/labra/shaclex/tree/master/modules/shacl/src/main/scala/es/weso/shacl/converter) converts to/from SHACL abstract syntax and RDF
* [report](https://github.com/labra/shaclex/tree/master/modules/shacl/src/main/scala/es/weso/shacl/report) defines SHACL report structure. 