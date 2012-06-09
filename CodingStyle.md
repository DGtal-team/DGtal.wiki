DGtal CodingStyle rules


# Syntaxic rules

* methods/variable/classes in CamelCase: (e.g.  BreadthFirstVisitor, myImage, ...)
* Types start with capital letters ( e.g. DigitalSurface, Value, ...)
* Concepts classes start with a "C" (e.g. CInteger, CSpace, ...)
* Variable members are prefixed by "my" (e.g.  myImage, myParameter)
* method/function parameter are prefixed by "a"

      `void superFunction(const Value & aParameter);`

 
# Other rules

* class member accessors/mutators
 * accessors are usually not prefixed by "get" is is name by the class member
 * if the accessor needs some computations, it is prefixed by "get"

      `Value parameter()` (if a `Value myParamter` exists)

      `Value getParemeter()` (there is "computation")

 * Setter methods are prefixed by "set"

      `anImage.setValue (...)`


