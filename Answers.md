# Overview
Answer is the result of asking [questions](https://github.com/CourageAndrey/AI/wiki/Questions). It can contain some meaningful information or not. All types of questions can return typed answer, which contains Result. Also some of them can return empty answer (of Answer class with IsEmpty property equal to true).

# Properties
* **Description** - [localizable](https://github.com/CourageAndrey/AI/wiki/Localization) [formatted text](https://github.com/CourageAndrey/AI/wiki/Formatted-text), which describes answer in human-readable form.
* **Explanation** - collection of statements, which were found during question processing and can explain the answer.
* **IsEmpty** - Boolean flag showing is answer empty (question processing is not successful) or not (meaningful answer is found).
* **Result** - all answer types except Answer itself have this property. It is something, what corresponding question was looking for.

# Types of meaningful answers
* **BooleanAnswer** - Result is Boolean flag/variable.
* **ConceptAnswer** - Result is single concept.
* **ConceptsAnswer** - Result is collection of concepts.
* **StatementAnswer** - Result is single statement.
* **StatementsAnswer** - Result is collection of statements.