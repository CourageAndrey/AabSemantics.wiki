[Concepts](https://github.com/CourageAndrey/AI/wiki/Concepts) can be marked with attributes. Attribute itself is just an instance of **Inventor.Semantics.IAttribute** interface. All standard attribute classes are defined within Inventor.Core.Attributes namespace. All of them are singletons ("Value" property). There is IConcept.HasAttribute<AttributeType>() extension method, which allows to check if some concept marked with certain attribute or not. List of attributes (classes):
* IsSignAttribute - marked concept can be used as sign within HasSign and HasSignValue statements
* IsValueAttribute - marked concept can be used as value within HasSignValue statements
* IsProcessAttribute - marked concept can be used as process within Process statements
* IsBooleanAttribute - marked concept is Boolean value (true or false) - check [corresponding section](https://github.com/CourageAndrey/AI/wiki/System-concepts) for more details
* IsComparisonSignAttribute - marked concept can be used as comparison sign Comparison statements
* IsSequenceSignAttribute - marked concept can be used as sequence sign within Process statements
