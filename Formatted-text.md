# Overview
This project works with amount of various texts of different size and structure. There are two interfaces: **AabSemantics.IText** and **AabSemantics.ITextRender**, which help to operate (and display) them.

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
**ITextRender** interface contains one method only: StringBuilder RenderText(IText, [ILanguage](https://github.com/CourageAndrey/AI/wiki/Localization)). Also, there is derived **IStructuredTextRender** interface, which allows to write structured text in [Visitor](https://en.wikipedia.org/wiki/Visitor_pattern)-like manner. Methods of this interface reflect existing **IText** implementations:
* StringBuilder Render(FormattedText, ILanguage)
* StringBuilder Render(LineBreakText, ILanguage)
* StringBuilder Render(SpaceText, ILanguage)
* StringBuilder Render(BulletsContainer, ILanguage)
* StringBuilder Render(NumberingContainer, ILanguage)
* StringBuilder Render(UnstructuredContainer, ILanguage)
* StringBuilder Render(BoldDecorator, ILanguage)
* StringBuilder Render(ItalicDecorator, ILanguage)
* StringBuilder Render(UnderlineDecorator, ILanguage)
* StringBuilder Render(StrikeoutDecorator, ILanguage)
* StringBuilder Render(SubscriptDecorator, ILanguage)
* StringBuilder Render(SuperscriptDecorator, ILanguage)
* StringBuilder Render(HeaderDecorator, ILanguage)
* StringBuilder Render(ParagraphDecorator, ILanguage)

Two existing implementations of **ITextRender** interface are **AabSemantics.Text.PlainStringTextRender** and **AabSemantics.Text.HtmlTextRender**, which both are extensible and are defined as singleton-fields within **AabSemantics.TextRender** class. **PlainStringTextRender** converts **IText** to plain readable string. **HtmlTextRender** converts **IText** to hypertext string, which can be viewed within any web browser.