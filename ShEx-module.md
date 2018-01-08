The [ShEx module](https://github.com/labra/shaclex/tree/master/modules/shex) implements a [ShEx](http://shex.io/) validator. 

The language grammar is processed by ANTLR and is defined in [ShExDoc.g4](https://github.com/labra/shaclex/blob/master/modules/shex/src/main/antlr4/ShExDoc.g4)

The module is itself decomposed in the following modules:
* The ShEx abstract syntax is defined in [shex](https://github.com/labra/shaclex/blob/master/modules/shex/src/main/scala/es/weso/shex/shex.scala)
* [implicits](https://github.com/labra/shaclex/tree/master/modules/shex/src/main/scala/es/weso/shex/implicits) defines implicit encoders/decoders to Json from the abstract syntax.
* [compact](https://github.com/labra/shaclex/tree/master/modules/shex/src/main/scala/es/weso/shex/compact) contains definitions related with ShEx Compact syntax. It uses ANTLR to generate an syntax tree which is visited and converted to the ShEx abstract syntax. 
* [ShExR](https://github.com/labra/shaclex/tree/master/modules/shex/src/main/scala/es/weso/shex/shexR) contains conversion to/from ShEx abstract syntax and RDF.
* [validator](https://github.com/labra/shaclex/tree/master/modules/shex/src/main/scala/es/weso/shex/validator) defines the validation semantics using monads.
 



