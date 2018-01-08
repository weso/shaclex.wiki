The [Schema](https://github.com/labra/shaclex/tree/master/modules/schema) module defines a generic module for RDF validation. The main features are:

* [Schema](https://github.com/labra/shaclex/blob/master/modules/schema/src/main/scala/es/weso/schema/Schema.scala): defines an abstract class to represent a Schema. A Schema has a method `validate` that can be invoked to validate RDF data with some validation trigger to obtain a result.
* [Result](https://github.com/labra/shaclex/blob/master/modules/schema/src/main/scala/es/weso/schema/Result.scala) represents the result of validation. 
* [ValidationTrigger](https://github.com/labra/shaclex/blob/master/modules/schema/src/main/scala/es/weso/schema/ValidationTrigger.scala) declares how to trigger validation. There are two main ways: using Shape maps (proposed by ShEx) and using target declarations (proposed by SHACL). 
However, those two invocation methods are independent from the validation language and can be combined. For example, it is possible to validate using the ShEx validator and target declarations, or using the SHACL validator and using shape maps.
* [ShExSchema](https://github.com/labra/shaclex/blob/master/modules/schema/src/main/scala/es/weso/schema/ShExSchema.scala) declares a Schema instance based on the ShEx validator.
* [ShaclexSchema](https://github.com/labra/shaclex/blob/master/modules/schema/src/main/scala/es/weso/schema/ShaclexSchema.scala) declares a Schema instance based on the SHACL validator.

 