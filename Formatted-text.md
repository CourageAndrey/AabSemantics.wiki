# Overview
This project works with amount of various texts of different size and structure. There are two interfaces: **Inventor.Semantics.IText** and **Inventor.Semantics.ITextRepresenter**, which help to operate (and display) them.

# Texts
**IText** interface itself is intended to represent some part of structured hypertext. It has single method IDictionary<String, IKnowledge> GetParameters() method and two derived interfaces: **ITextContainer** (with IList<IText> Items property) and **ITextDecorator** (with IText InnerText property). **IText** interface has many Append-extensions, allowing to combine different text primitives with each other. Existing IText implementations are described below.

Base abstract classes:
* TextBase
* TextContainerBase
* TextDecoratorBase

Primitives:
* FormattedText
* LineBreakText
* SpaceText

Text decorators:
* BoldDecorator
* HeaderDecorator
* ItalicDecorator
* ParagraphDecorator
* StrikeoutDecorator
* SubscriptDecorator
* SuperscriptDecorator
* UnderlineDecorator

Items containers:
* BulletsContainer
* NumberingContainer
* UnstructuredContainer

# Text representors
**ITextRepresenter** interface contains one method only: StringBuilder RepresentText(IText, [ILanguage](https://github.com/CourageAndrey/AI/wiki/Localization)). Also, there is derived **IStructuredTextRepresenter** interface, which allows to write structured text in [Visitor](https://en.wikipedia.org/wiki/Visitor_pattern)-like manner. Methods of this interface reflect existing **IText** implementations:
* StringBuilder Represent(FormattedText, ILanguage)
* StringBuilder Represent(LineBreakText, ILanguage)
* StringBuilder Represent(SpaceText, ILanguage)
* StringBuilder Represent(BulletsContainer, ILanguage)
* StringBuilder Represent(NumberingContainer, ILanguage)
* StringBuilder Represent(UnstructuredContainer, ILanguage)
* StringBuilder Represent(BoldDecorator, ILanguage)
* StringBuilder Represent(ItalicDecorator, ILanguage)
* StringBuilder Represent(UnderlineDecorator, ILanguage)
* StringBuilder Represent(StrikeoutDecorator, ILanguage)
* StringBuilder Represent(SubscriptDecorator, ILanguage)
* StringBuilder Represent(SuperscriptDecorator, ILanguage)
* StringBuilder Represent(HeaderDecorator, ILanguage)
* StringBuilder Represent(ParagraphDecorator, ILanguage)

Two existing implementations of **ITextRepresenter** interface are **Inventor.Semantics.Text.PlainStringTextRepresenter** and **Inventor.Semantics.Text.HtmlTextRepresenter**, which both are extensible and are defined as singleton-fields within **Inventor.Semantics.TextRepresenters** class. **PlainStringTextRepresenter** converts **IText** to plain readable string. **HtmlTextRepresenter** converts **IText** to hypertext string, which can be viewed within any web browser.