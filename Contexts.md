# Intention
Contexts are used by question answering mechanism for some inner reasons like prevention of infinite loops or scoped statements management. There are some context interfaces, described below:
* **IContext** - base one.
* **ISystemContext** - all (system) statements within this context do not belong to certain semantic network. It is impossible to remove such statements from semantic network.
* **ISemanticNetworkContext** - it is own context of some certain semantic network. All statements within this context belong to this semantic network and remain unchanged during question processing.
* **IQuestionProcessingContext** - this context creates every single time some question answers.
* **IQuestionProcessingContext (parametrized by question type)** - just more strictly typed version of previous one, allowing access to question of certain type.

# IContext
Defines set of useful properties:
* **Language** - language, which affects text of answers and etc.
* **Scope** - collection of statements, which have to be added to semantic network before processing of this context and removed after it.
* **Parent** - parent context (can be null).
* **ActiveContexts** - full list of contexts from this one to top-level parent.
* **Children** - collection of child contexts.
* **IsSystem** - flag is context system or not. Actually, true to ISystemContext and false to other ones.

# ISystemContext
Declares **Instantiate** method, which create child ISemanticNetworkContext for certain semantic network (when it creates).

# ISemanticNetworkContext
This interfaces declares **CreateQuestionContext** method, which creates child IQuestionProcessingContext for corresponding question. Properties:
* **SemanticNetwork** - semantic network.
* **StatementRepository** - metadata repository, which contains definitions of all allowed statement types.
* **QuestionRepository** - metadata repository, which contains definitions of all allowed question types.
* **AttributeRepository** - metadata repository, which contains definitions of all allowed attribute types.

If you want to read more about repositories, please refer to [extensibility section](https://github.com/CourageAndrey/AI/wiki/Extensibility).

# IQuestionProcessingContext
Both typed and untyped versions of this interface just provide access to **Question** property.


***
[Contexts classes unit tests](https://github.com/CourageAndrey/AI/blob/master/Code/Inventor.Test/Base/ContextsTest.cs) can reveal more details.