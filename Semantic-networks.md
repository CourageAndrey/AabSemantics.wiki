# General
Semantic network is represented by **Inventor.Core.ISemanticNetwork interface** and **Inventor.Core.Base.SemanticNetwork class**, which implements this interface. ISemanticNetwork interface inherits **Inventor.Core.INamed**.

# Properties
* **ILocalizedString Name { get; }** (inherited from INamed) - displayed name of semantic network. As it is localizable, please, refer to [corresponding wiki page](https://github.com/CourageAndrey/AI/wiki/Localization).
* **ISemanticNetworkContext Context { get; }** - context of statements, which exists within current semantic network. Context are used to ask questions, [read more](https://github.com/CourageAndrey/AI/wiki/Contexts).
* **ICollection<IConcept> Concepts { get; }** - all concepts, defined within current semantic network, [read more](https://github.com/CourageAndrey/AI/wiki/Concepts).
* **ICollection<IStatement> Statements { get; }** - all statements (relationships between concepts), defined within current semantic network, [read more](https://github.com/CourageAndrey/AI/wiki/Statements).

# Methods
* **void Save(String fileName)** saves current semantic network to XML file.

# Events
* **EventHandler<ItemEventArgs<IConcept>> ConceptAdded** raises, when new concept is added to semantic network.
* **EventHandler<ItemEventArgs<IConcept>> ConceptRemoved** raises, when some concept is removed from semantic network.
* **EventHandler<ItemEventArgs<IStatement>> StatementAdded** raises, when new statement is added to semantic network.
* **EventHandler<ItemEventArgs<IStatement>> StatementRemoved** raises, when some statement is removed from semantic network.

_Please, be warned, that "Save" method and all events are legacy parts of the project. It means, that all of them can be deleted at any moment._