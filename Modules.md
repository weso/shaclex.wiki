List of modules:
* [shex](https://github.com/labra/shaclex/wiki/ShEx-module): ShEx implementation
* [shacl](https://github.com/labra/shaclex/wiki/SHACL-module): SHACL implementation
* [srdf](https://github.com/labra/shaclex/wiki/srdf-module): Simple RDF library (generic interfaces): This module contains the only methods that are invoked when doing validation on RDF data. 
* [srdfjena](https://github.com/labra/shaclex/wiki/SRDF-Jena): Implementation of srdf based on Jena
* schema: Generic interface of an RDF validator. Both ShEx and SHACL are implementations of this interface
* typing: Typing library
* converter: Converter between ShEx to SHACL and SHACL to ShEx
* manifest: Manifest files parser and interpreter for testing
* validating: Monad that represents validating computations. There are 2 implementations: one based on [cats](http://typelevel.org/cats/) and another based on [eff-cats](http://atnos-org.github.io/eff-cats/)
* utils: Common utilities

