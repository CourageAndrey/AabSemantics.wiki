# Create custom implementations
All this engine code works with abstractions. It means, that you can easily create your own implementations of [ISemanticNetwork](https://github.com/CourageAndrey/AI/wiki/Semantic-networks), [IConcept](https://github.com/CourageAndrey/AI/wiki/Concepts), [IStatement](https://github.com/CourageAndrey/AI/wiki/Statements) and others. Also, you can subclass existing implementations and change their behavior.

# Metadata
[Repositories class](https://github.com/CourageAndrey/AI/blob/master/Code/Core/IAabSemantics/Metadata/Repositories.cs) contains metadata repositories:
* **Statements** contains definitions of all allowed statement types.
* **Questions** contains definitions of all allowed question types.
* **Attributes** contains definitions of all allowed attribute types.
* **CustomStatements** contains definitions of all used custom statement types.
Right now all repositories are not used during processing (for editing purposes only). However, metadata section is still actively improving. Please, explore all mentioned classes code, if you want to use them now.