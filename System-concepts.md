# Overview
There are three classes of system concepts. Class [AabSemantics.Test.SystemConcepts](https://github.com/CourageAndrey/AI/blob/master/Code/Tests/AabSemantics.Test/SystemConcepts.cs) contains method GetAll(), which return all of them. Sections below describe all system concepts, returning by this method. All static classes, described below, have their own collection of all their concepts, named "All".

# Logical values
Concepts from [Inventor.Semantics.Modules.Boolean.Concepts.LogicalValues](https://github.com/CourageAndrey/AI/blob/master/Code/Core/AabSemantics/Modules/Boolean/Concepts/LogicalValues.cs) class represent Boolean values. List:
* True
* False

# Comparison signs
Concepts from [AabSemantics.Modules.Mathematics.Concepts.ComparisonSigns](https://github.com/CourageAndrey/AI/blob/master/Code/Modules/AabSemantics.Modules.Mathematics/Concepts/ComparisonSigns.cs) class represent signs, used in **AabSemantics.Modules.Mathematics.Statements.ComparisonStatement** as comparison. List:
* IsEqualTo
* IsNotEqualTo
* IsGreaterThanOrEqualTo
* IsGreaterThan
* IsLessThanOrEqualTo
* IsLessThan

# Sequence signs
Concepts from [AabSemantics.Modules.Processes.Concepts.SequenceSigns](https://github.com/CourageAndrey/AI/blob/master/Code/Modules/AabSemantics.Modules.Processes/Concepts/SequenceSigns.cs) class represent signs, used in **AabSemantics.Modules.Processes.Statements.ProcessesStatement** as sequence. List:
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