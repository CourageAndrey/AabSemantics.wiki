# Overview
Question is the way to ask semantic network in order to check your assumptions. Also it helps to find some knowledge, despite it is defined explicitly or implicitly (i.e. can be inferred from the available data). In code there are **AabSemantics.IQuestion** interface and classes, which implement this interface (listed below). IQuestion interface has **Ask** method, which returns [result answer](https://github.com/CourageAndrey/AI/wiki/Answers), and **Preconditions** property, which is used for more complex questions (with unreal conditions). All precondition statements are added to semantic network before question processing and removed back after question is answered.

# Existing types of questions
* **CheckStatementQuestion** - check if some Statement is true or false according to previously defined statements.
* **ComparisonQuestion** - compares two values, tries to guess sign between them (defined by Comparison statements).
* **DescribeSubjectAreaQuestion** - enumerates concepts within some subject area (defined by Group statements).
* **EnumerateAncestorsQuestion** - enumerates ancestors of some concept (defined by Is statements).
* **EnumerateDescendantsQuestion** - enumerates descendants of some concept (defined by Is statements).
* **EnumerateContainersQuestion** - enumerates containers of some concept (defined by HasPart statements).
* **EnumeratePartsQuestion** - enumerates parts of some concept (defined by HasPart statements).
* **EnumerateSignsQuestion** - enumerates signs of some concept (defined by HasSign statements).
* **FindSubjectAreaQuestion** - enumerates subject areas, included some concept (defined by Group statements).
* **GetCommonQuestion** - get equal sign values for comparable concepts.
* **GetDifferencesQuestion** - get different sign values for comparable concepts.
* **HasSignQuestion** - checks if some concept has certain sign or not (defined by HasSign statements).
* **HasSignsQuestion** - checks if some concept has signs or not (defined by HasSign statements).
* **IsPartOfQuestion** - checks if some concept is a part of another one (defined by HasPart statements).
* **IsQuestion** - checks if some concept is a descendant of another one (defined by Is statements).
* **IsSignQuestion** - checks if some concept is a sign or not (defined by concept attributes and HasSign statements).
* **IsSubjectAreaQuestion** - checks if some concept is used as subject area or not (defined by Group statements).
* **IsValueQuestion** - checks if some concept is a value or not (defined by concept attributes and HasSignValue statements).
* **ProcessesQuestion** - compares mutual sequence of two processes (defined by Processes statements).
* **SignValueQuestion** - gets the value of some sign of certain concept (defined by HasSignValue statements).
* **WhatQuestion** - describes concept according to some of its statements (Is, HasSign and HasSignValue).
* **CustomStatementQuestion** - allow to perform search across custom statements.

# Declarative form
You can also ask questions in declarative form. For example, all lines below do the same:
* var question = new HasSignQuestion(concept, sign, true); var answer = question.Ask(semanticNetwork.Context);
* var answer = semanticNetwork.Ask().IfHasSign(concept, sign);

See SubjectQuestionExtensions class [source code](https://github.com/CourageAndrey/AI/blob/master/Code/Core/AabSemantics/Questions/QuestionBuilder.cs) or [unit tests](https://github.com/CourageAndrey/AI/blob/master/Code/Tests/AabSemantics.Test/Questions/QuestionBuilderTest.cs) for more details.

# Custom questions
Feel free to add your own types of questions. There are 3 ways to do this:
* The easiest approach is to subclass **AabSemantics.Questions.Question** class (with **Process** method) and implement it using **StatementQuestionProcessor**.
* The most flexible one is to write your own **AabSemantics.IQuestion** interface implementation (with **Ask** method). It allows you to change usual logic of question processing and do absolutely everything you want.
* The compromise is to subclass **AabSemantics.Questions.Question** class (with **Process** method) and implement it with custom logic.
If you use default WPF-client, please, add your new questions to [question repository](https://github.com/CourageAndrey/AI/wiki/Extensibility).

# Asynchronous processing
After second release of NuGet package question processing is made asynchronous by default. **Ask()** method now is extension one, allowing to ask questions as before. The main way to ask now is **AskAsync()** method.