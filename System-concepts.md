# Overview
Static class **Inventor.Core.Concepts.SystemConcepts** contains method GetAll(), which return all concepts, which are shared between different semantic networks. Sections below describe all system concepts, returning by this method. All static classes, described below, have their own collection of all their concepts, named "All".

# Logical values
Concepts from **Inventor.Core.Concepts.LogicalValues** class represent Boolean values. List:
* True
* False

# Comparison signs
Concepts from **Inventor.Core.Concepts.ComparisonSigns** class represent signs, used in **Inventor.Core.Statements.ComparisonStatement** as comparison. List:
* IsEqualTo
* IsNotEqualTo
* IsGreaterThanOrEqualTo
* IsGreaterThan
* IsLessThanOrEqualTo
* IsLessThan

# Sequence signs
Concepts from **Inventor.Core.Concepts.SequenceSigns** class represent signs, used in **Inventor.Core.Statements.ProcessesStatement** as sequence. List:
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