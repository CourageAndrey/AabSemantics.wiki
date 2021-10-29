# General
Concept is represented by **Inventor.Core.IConcept interface** and **Inventor.Semantics.Concepts.Concept class**, which implements this interface. IConcept interface inherits **Inventor.Semantics.IKnowledge** (which inherits **Inventor.Semantics.INamed** and **Inventor.Semantics.IIdentifiable**).

# Properties
* **ID** (inherited from IIdentifiable) - unique identifier of concept.
* **Name** (inherited from INamed) - displayed name of concept. As it is localizable, please, refer to [corresponding wiki page](https://github.com/CourageAndrey/AI/wiki/Localization).
* **Hint** - explanation or tooltip, attached to concept.
* **Attributes** - collection of concept attributes. See [corresponding section](https://github.com/CourageAndrey/AI/wiki/Attributes) for more details.

# System concepts
Some concepts belong not to certain semantic network, but are used across many of them (or all). Such concepts are system ones. They are described in [corresponding section](https://github.com/CourageAndrey/AI/wiki/System-concepts).