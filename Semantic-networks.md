# General
Semantic network is represented by **Inventor.Core.ISemanticNetwork interface** and **Inventor.Core.Base.SemanticNetwork class**, which implements this interface. ISemanticNetwork interface inherits **Inventor.Core.INamed**.

# Properties
* **Name** (inherited from INamed) - displayed name of semantic network. As it is localizable, please, refer to [corresponding wiki page](https://github.com/CourageAndrey/AI/wiki/Localization).
* **Context** - context of statements, which exists within current semantic network. Context are used to ask questions, [read more](https://github.com/CourageAndrey/AI/wiki/Contexts).
* **Concepts** - collection of concepts, defined within current semantic network, [read more](https://github.com/CourageAndrey/AI/wiki/Concepts).
* **Statements** - collection of statements (relationships between concepts), defined within current semantic network, [read more](https://github.com/CourageAndrey/AI/wiki/Statements).

# Events
* **ConceptAdded** raises, when new concept is added to semantic network.
* **ConceptRemoved** raises, when some concept is removed from semantic network.
* **StatementAdded** raises, when new statement is added to semantic network.
* **StatementRemoved** raises, when some statement is removed from semantic network.