Many aspects of described semantic network engine are localizable:
* Names and Hints of [concepts](https://github.com/CourageAndrey/AI/wiki/Concepts) and [statements](https://github.com/CourageAndrey/AI/wiki/Statements)
* true-, false- and question-descriptions of statements
* [formatted text descriptions](https://github.com/CourageAndrey/AI/wiki/Formatted-text) of [answers](https://github.com/CourageAndrey/AI/wiki/Answers)

All interfaces, responsible for localizations, are declared within Inventor.Semantics namespace: **ILanguage** interface and its components (child interfaces). They describe different aspects of system. Their implementations can be found within AabSemantics.Localization namespace. It is possible to create custom derived Language classes (AabSemantics.SimpleWpfClient application demonstrates this approach).

It is very easy to translate all system to new language. All you need is just create XML file of suitable structure. You can find an example of such file within "AabSemantics.SimpleWpfClient\Localization" folder.