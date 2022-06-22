# General
Mutation is a mechanism, which allows you to modify [semantic networks](https://github.com/CourageAndrey/AI/wiki/Semantic-networks) in real-time. It is intended to support [productions](https://en.wikipedia.org/wiki/Production_(computer_science)). It's the reason why **Production** class implements **IMutation** interface.
It is possible to use **Mutate()** extension method in order to automatically apply mutations list to semantic network.
You must define [isomorphic search pattern](https://en.wikipedia.org/wiki/Subgraph_isomorphism_problem) with mutation delegate in order to create Production. There are three of them:
* **ConceptSearchPattern** allows to perform find across [Concepts](https://github.com/CourageAndrey/AI/wiki/Concepts)
* **StatementSearchPattern** allows to perform find across [Statements](https://github.com/CourageAndrey/AI/wiki/Statements)
* **JoinSearchPattern** allows to create [SQL](https://en.wikipedia.org/wiki/SQL)-like constructions