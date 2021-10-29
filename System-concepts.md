# Overview
There are three classes of system concepts. Class [Inventor.Semantics.Test.SystemConcepts](https://github.com/CourageAndrey/AI/blob/master/Code/Tests/Inventor.Semantics.Test/SystemConcepts.cs) contains method GetAll(), which return all of them. Sections below describe all system concepts, returning by this method. All static classes, described below, have their own collection of all their concepts, named "All".

# Logical values
Concepts from [Inventor.Semantics.Modules.Boolean.Concepts.LogicalValues](https://github.com/CourageAndrey/AI/blob/master/Code/Core/Inventor.Semantics/Modules/Boolean/Concepts/LogicalValues.cs) class represent Boolean values. List:
* True
* False

# Comparison signs
Concepts from [Inventor.Semantics.Mathematics.Concepts.ComparisonSigns](https://github.com/CourageAndrey/AI/blob/master/Code/Modules/Inventor.Semantics.Mathematics/Concepts/ComparisonSigns.cs) class represent signs, used in **Inventor.Semantics.Mathematics.Statements.ComparisonStatement** as comparison. List:
* IsEqualTo
* IsNotEqualTo
* IsGreaterThanOrEqualTo
* IsGreaterThan
* IsLessThanOrEqualTo
* IsLessThan

# Sequence signs
Concepts from [Inventor.Semantics.Processes.Concepts.SequenceSigns](https://github.com/CourageAndrey/AI/blob/master/Code/Modules/Inventor.Semantics.Processes/Concepts/SequenceSigns.cs) class represent signs, used in **Inventor.Semantics.Processes.Statements.ProcessesStatement** as sequence. List:
* StartsAfterOtherStarted,
* StartsWhenOtherStarted,
* StartsBeforeOtherStarted
* FinishesAfterOtherStarted
* FinishesWhenOtherStarted
* FinishesBeforeOtherStarted
* StartsAfterOtherFinished
* StartsWhenOtherFinished
* StartsBeforeOtherFinished
* FinishesAfterOtherFinished
* FinishesWhenOtherFinished
* FinishesBeforeOtherFinished
* Causes
* IsCausedBy
* SimultaneousWith