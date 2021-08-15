There are two terms, describing corresponding classes, used to represent hypertext: **Formatted line** and **Formatted text** (which consists of many formatted lines). Both of them can work as **String.Format()** method, building result string out of defined format (**FormattedLine.Formatter** property), parameters (**FormattedLine.Parameters** property) and [language](https://github.com/CourageAndrey/AI/wiki/Localization), passed to their **GetPlainText** or **GetHtml** methods (both classes have them).

You can see result of these classes work in **Inventor.Client** application when asking questions. Result HTML, which allows navigation across defined concepts, is built with FormattedText.GetHtml() method.


***
**_Please, be warned, that these classes are legacy parts of the project. It means, that all of them can be changed at any moment._**