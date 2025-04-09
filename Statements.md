# General
Statement is represented by **AabSemantics.IStatement interface** and bunch of classes (listed below), which implement this interface. IStatement interface inherits **AabSemantics.IKnowledge** (which inherits **AabSemantics.INamed** and **AabSemantics.IIdentifiable**).

# Properties
* **ID** (inherited from IIdentifiable) - unique identifier of statement.
* **Name** (inherited from INamed) - displayed name of statement. As it is localizable, please, refer to [corresponding wiki page](https://github.com/CourageAndrey/AI/wiki/Localization). Unlike [concepts](https://github.com/CourageAndrey/AI/wiki/Concepts), Name and Hint of statements are not editable. However, it is possible to create your own implementation of IStatement interface with editable names.
* **Hint** - explanation or tooltip, attached to statement.
* **Context** - context, which statements belongs to. See [corresponding wiki page](https://github.com/CourageAndrey/AI/wiki/Contexts) in order to understand how contexts work.

# Methods
* **GetChildConcepts** - enumerate all concepts, used within this statement (or connected by it).
* **DescribeTrue** - return [formatted line](https://github.com/CourageAndrey/AI/wiki/Formatted-text) of this statement.
* **DescribeFalse** - return [formatted line](https://github.com/CourageAndrey/AI/wiki/Formatted-text) of negated form of this statement.
* **DescribeQuestion** - return [formatted line](https://github.com/CourageAndrey/AI/wiki/Formatted-text) of question, checking for this statement.
* **CheckUnique** - checks across statements in order to ensure that there are no duplications.

# Types
* **HasPartStatement** - defines "W has part P" or "W consists of P" relationships between concepts.
* **GroupStatement** - defines "subject area A includes C concept" relationships.
* **HasSignStatement** - defines "C has S sign" relationships.
* **IsStatement** - defines "D is A" relationships.
* **SignValueStatement** - defines "S sign value of C is V" relationships.
* **ComparisonStatement** - defines some kind of equation between two values.
* **ProcessesStatement** - defines some kind of sequence between two processes.
* **CustomStatement** - allows to define any untyped statement connecting many different concepts.

# Declarative (subject-driven) form
You can also declare statements in subject-form. For example, all lines below do the same:
* var newStatement = new IsStatement(descendant, ancestor); semanticNetwork.Statements.Add(newStatement);
* var newStatement = semanticNetwork.DeclareThat(descendant).IsDescendantOf(ancestor);
* var newStatement = semanticNetwork.DeclareThat(ancestor).IsAncestorOf(descendant);

See SubjectStatementExtensions class [source code](https://github.com/CourageAndrey/AI/blob/master/Code/Core/AabSemantics/Statements/StatementBuilder.cs) or [unit tests](https://github.com/CourageAndrey/AI/blob/master/Code/Tests/AabSemantics.Test/Statements/StatementBuilderTest.cs) for more details.

# Custom statement classes
If you use default WPF-client, please, add your new statements to [statement repository](https://github.com/CourageAndrey/AI/wiki/Extensibility).