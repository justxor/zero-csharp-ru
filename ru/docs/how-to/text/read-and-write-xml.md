> Машинный перевод · [Оригинал](../../../../docs/how-to/text/read-and-write-xml.md)

---
title: Read and write XML index: 7
---

<a id="read-and-write-xml"></a>
# Читать и писать XML

Кормки, конфигурационные файлы, офисные документы и старые веб-сервисы говорят на XML. Написание его с перерывами конкатенации строк в начале `&` or `<` в ценности, и отделить его `IndexOf` разрывы при первом документе, выложенные иначе, или пространство имен. `lib/` иметь .NETТри способа справиться с этим, поэтому код, написанный против них, компилируется здесь и далее. .NET Как и раньше:

```text
XmlWriter    one node after another, out      a feed, a report, a SOAP request
XmlReader    one node after another, in       a large file, or picking out a few values
XDocument    the whole document as a tree     changing a document, or asking it questions
```

Превратить целые объекты в XML и обратно, без строки на элемент, см.
[Превратите объекты в XML и обратно](serialize-xml.md): `XmlSerializer`построенных на этих

`samples/XmlWriting.cs`, `samples/XmlReading.cs`, `samples/XDocuments.cs` и
`samples/XmlDocuments.cs` В каждом из них есть свой пример, и каждый из них – свой. .NETСобственный код, так что это
Что он пишет, что читает и сообщения о его исключениях .NET's: `scripts/xml-check` Все четыре сравниваются с .NET 11 случайных звонков и случайных документов, правильных и неработающих.

<a id="write"></a>
## Писать

An `XmlWriter` документу говорят, что один узел за раз избегает того, что нужно убежать, добавляет он.
`xmlns` Заявления, отступы, если их спрашивают, и проверяет, что то, что им говорят, остается хорошо сформированным:

<!-- sample: samples/XmlWriting.cs write -->
```csharp
var text = new StringBuilder();
var settings = new XmlWriterSettings { Indent = true, NewLineChars = "\n" };
using (XmlWriter xml = XmlWriter.Create(text, settings))
{
    xml.WriteStartElement("library");
    xml.WriteStartElement("book");
    xml.WriteAttributeString("id", "7");
    xml.WriteElementString("title", "Dune & Children <1>");
    xml.WriteElementString("year", "1965");
    xml.WriteEndElement();
    xml.WriteComment(" more to come ");
    xml.WriteEndElement();
}
Console.WriteLine(text);
```

```text
<?xml version="1.0" encoding="utf-16"?>
<library>
  <book id="7">
    <title>Dune &amp; Children &lt;1&gt;</title>
    <year>1965</year>
  </book>
  <!-- more to come -->
</library>
```

`XmlWriter.Create` пишет в a `StringBuilder` (В декларации говорится, что `utf-16`Как и прежде .NET), a
`TextWriter`или а `Stream` in `Settings.Encoding`UTF-8 с отметкой байта, если не указано
Второй корневой элемент, атрибут после контента, имя, которое не является именем или символом, XML не может удерживать броски, с помощью .NETБросок завершает программу, если только
[`Catch.Run`](../errors/recover-from-errors.md) Он ждет этого.

Пространства имен даны с каждым именем. Автор объявляет каждое из них там, где оно впервые используется, и составляет приставку (`p1`, `p2`...) для атрибута в пространстве имен, не имеющего ни одного объема, как .NET"s" делает:

<!-- sample: samples/XmlWriting.cs namespaces -->
```csharp
text.Clear();
var oneLine = new XmlWriterSettings { OmitXmlDeclaration = true };
using (XmlWriter xml = XmlWriter.Create(text, oneLine))
{
    xml.WriteStartElement("feed", "http://www.w3.org/2005/Atom");
    xml.WriteStartElement("m", "entry", "urn:media");
    xml.WriteAttributeString("lang", "urn:meta", "en");
    xml.WriteElementString("title", "http://www.w3.org/2005/Atom", "Hi");
    xml.WriteEndElement();
    xml.WriteEndElement();
}
Console.WriteLine(text);
```

```text
<feed xmlns="http://www.w3.org/2005/Atom"><m:entry p2:lang="en" xmlns:p2="urn:meta" xmlns:m="urn:media"><title>Hi</title></m:entry></feed>
```

<a id="read"></a>
## Читать

An `XmlReader` Идти другим путем: каждый `Read` Переносит его на следующий узел, и его свойства говорят, что это за узел. Он сохраняет только тот узел, на котором он находится, поэтому документ любого размера читает в той же памяти:

<!-- sample: samples/XmlReading.cs nodes -->
```csharp
using (XmlReader reader = XmlReader.Create(new StringReader(library)))
{
    var lines = (IXmlLineInfo)reader;
    while (reader.Read())
    {
        string indent = new string(' ', reader.Depth * 2);
        string value = reader.HasValue
            ? " = \"" + Show(reader.Value) + "\"" : "";
        string empty = reader.IsEmptyElement ? " (empty)" : "";
        string at = $"{lines.LineNumber}:{lines.LinePosition}";
        string kind = Kind(reader.NodeType);
        string name = reader.Name;
        Console.WriteLine($"{indent}{kind} {name}{value}{empty} at {at}");
        bool element = reader.NodeType == XmlNodeType.Element;
        if (element && reader.HasAttributes)
        {
            while (reader.MoveToNextAttribute())
            {
                // An attribute is one deeper than its element.
                string inner = new string(' ', reader.Depth * 2);
                string ns = reader.NamespaceURI;
                Console.WriteLine($"{inner}@{reader.LocalName} prefix " +
                    $"'{reader.Prefix}' ns '{ns}' = {reader.Value}");
            }
            reader.MoveToElement();
        }
    }
    Console.WriteLine($"EOF {reader.EOF}");
}
```

```text
XmlDeclaration xml = "version="1.0"" at 1:3
Whitespace  = "\n" at 1:22
Comment  = " the shelf " at 2:5
Whitespace  = "\n" at 2:19
Element library at 3:2
  @m prefix 'xmlns' ns 'http://www.w3.org/2000/xmlns/' = urn:media
  Whitespace  = "\n  " at 3:30
  Element book at 4:4
    @id prefix '' ns '' = 7
    @format prefix 'm' ns 'urn:media' = paper
...
```

(`Kind` превращает тип узла в его имя; нулевой режим печатает число как его номер.
ходите по каждому узлу: он переходит к элементу, читает его содержимое как тип, который он держит, и пропускает то, что он не хочет. `XmlReaderSettings` Вы можете скачать Whitespace и комментарии на сайте:

<!-- sample: samples/XmlReading.cs typed -->
```csharp
var settings = new XmlReaderSettings
{
    IgnoreWhitespace = true,
    IgnoreComments = true,
};
using (var reader = XmlReader.Create(new StringReader(library), settings))
{
    reader.ReadToFollowing("book");
    string? id = reader.GetAttribute("id");
    string? format = reader.GetAttribute("format", "urn:media");
    string? m = reader.LookupNamespace("m");
    Console.WriteLine($"book {id}, format {format}, m is {m}");
    reader.ReadStartElement("book");
    string title = reader.ReadElementContentAsString();
    int year = reader.ReadElementContentAsInt();
    decimal price = reader.ReadElementContentAsDecimal();
    bool inStock = reader.ReadElementContentAsBoolean();
    Console.WriteLine($"{title}, {year}, {price}, {inStock}");
    Console.WriteLine($"blurb: {reader.ReadElementContentAsString()}");
    Console.WriteLine($"now on {Kind(reader.NodeType)} {reader.Name}");
    reader.Skip();
    Console.WriteLine($"after Skip: {Kind(reader.NodeType)} {reader.Name}");
}
```

```text
book 7, format paper, m is urn:media
Dune & Children <1> ☺, 1965, 9.50, True
blurb: a <b>bold</b> story
now on ProcessingInstruction index
after Skip: Element m:cover
```

Читатель находит кодирование как .NET"s" делает, от знака байтового ордера или декларации: UTF-8, UTF-16 и UCS-4 в байтовом порядке и латиницей-1. Текст, который не очень хорошо сформирован, бросает `XmlException`, в сообщении которого говорится, что было не так и где, линия и позиция засчитаны из 1.

<a id="change-a-document-xdocument"></a>
## Изменить документ: XDocument

Читатель и писатель проходят через документ один раз, спереди назад. Чтобы изменить документ или задать ему вопросы в любом порядке, LINQ на XML читает его в дерево объектов:

```text
<library>                                XDocument
  <book id="1">                           └ XElement library
    <title>Dune</title>                     ├ XElement book
  </book>                                   │   ├ XAttribute id = "1"
</library>                                  │   └ XElement title
                                            │       └ XText "Dune"
                                            └ ...
```

Каждый элемент знает своего родителя, свои атрибуты и своих детей. `Elements`, `Descendants`,
`Ancestors` и другие ходят по дереву, и слепок читает значение как число или число, `bool`:

<!-- sample: samples/XDocuments.cs parse -->
```csharp
XDocument doc = XDocument.Parse("""
    <library>
      <book id="1" year="1965"><title>Dune</title></book>
      <book id="2" year="1949"><title>1984</title></book>
    </library>
    """);
foreach (XElement book in doc.Root!.Elements("book"))
{
    string title = book.Element("title")!.Value;
    int year = (int)book.Attribute("year")!;
    Console.WriteLine($"{title}: {year}");
}
```

```text
Dune: 1965
1984: 1949
```

Изменение дерева — это вопрос призыва методов на него, и `ToString` (или) `Save`) записать его заново, вложенным, если только `SaveOptions.DisableFormatting` говорит иначе:

<!-- sample: samples/XDocuments.cs change -->
```csharp
XElement? first = doc.Root!.Element("book");
first!.SetAttributeValue("year", 1966);
first.Add(new XElement("author", "Frank Herbert"));
XElement? second = null;
foreach (XElement book in doc.Root!.Elements("book"))
    if ((string?)book.Attribute("id") == "2")
        second = book;
second!.Remove();
doc.Root!.Add(new XElement("book",
    new XAttribute("id", 3),
    new XElement("title", "Emma")));
Console.WriteLine(doc);
```

```text
<library>
  <book id="1" year="1966">
    <title>Dune</title>
    <author>Frank Herbert</author>
  </book>
  <book id="3">
    <title>Emma</title>
  </book>
</library>
```

Дерево — это также самый короткий способ построения документа в коде: конструктор берет имя, затем любое сочетание атрибутов, элементов ребенка и текста. `XNamespace` Кроме того, местное имя и пространства имен объявляются, когда дерево написано:

<!-- sample: samples/XDocuments.cs build -->
```csharp
XNamespace atom = "http://www.w3.org/2005/Atom";
var feed = new XElement(atom + "feed",
    new XElement(atom + "title", "News"),
    new XElement(atom + "entry",
        new XAttribute(XNamespace.Xml + "lang", "en"),
        new XElement(atom + "title", "Hello & welcome")));
Console.WriteLine(feed.ToString(SaveOptions.DisableFormatting));
```

```text
<feed xmlns="http://www.w3.org/2005/Atom"><title>News</title><entry xml:lang="en"><title>Hello &amp; welcome</title></entry></feed>
```

`XDocument.Parse` и `Load` брать `LoadOptions.PreserveWhitespace` (сохраняйте белое пространство между
элементов) и `LoadOptions.SetLineInfo` (схема и положение каждого узла, через `IXmlLineInfo`) Элемент, добавленный где-то, когда он уже имеет родителя, копируется, как на .NETи `XNode.DeepEquals` Два дерева сравниваются по тому, что они держат. Предметы дерева и струны в нем исходят от того, откуда приходят предметы, которые могут быть ареной; имена (`XName`, `XNamespace`) хранятся в рамках всей программы, поскольку .NET Сравнивает их по ссылкам.

<a id="edit-a-document-the-dom-way-xmldocument"></a>
## Редактировать документ по DOM-способу: XmlDocument

`XmlDocument` Старое дерево, W3C DOM: узлы с `ParentNode`, `FirstChild` и
`NextSibling`, сделанные в документе (`CreateElement`, `CreateTextNode`) и поставить на место
`AppendChild`, `InsertBefore` or `RemoveChild`LINQ к XML короче для записи и запроса; выберите
`XmlDocument` для кода, написанного против него, для разметки, прочитанной прямо в узел
(`InnerXml`), или когда одни и те же узлы должны быть совместно использованы с кодом, который ожидает `XmlNode`:

<!-- sample: samples/XmlDocuments.cs load -->
```csharp
var doc = new XmlDocument();
doc.LoadXml("""
    <library>
      <book id="1" year="1965"><title>Dune</title></book>
      <book id="2" year="1949"><title>1984</title></book>
    </library>
    """);
foreach (XmlElement? book in doc.GetElementsByTagName("book"))
{
    string title = book!["title"]!.InnerText;
    Console.WriteLine($"{title}: {book.GetAttribute("year")}");
}
```

```text
Dune: 1965
1984: 1949
```

`GetElementsByTagName` возвращает список в прямом эфире: он следует за изменениями, внесенными в документ после него.
Узел принадлежит документу, который его создал, где бы он ни находился в дереве или вне его; перемещение узла в другой документ занимает `ImportNode`Который его копирует.

<!-- sample: samples/XmlDocuments.cs edit -->
```csharp
XmlElement first = (XmlElement)doc.DocumentElement!.FirstChild!;
first.SetAttribute("year", "1966");
XmlElement author = doc.CreateElement("author");
author.InnerText = "Frank Herbert";
first.AppendChild(author);
XmlNode? second = first.NextSibling;
doc.DocumentElement!.RemoveChild(second!);
XmlElement added = doc.CreateElement("book");
added.SetAttribute("id", "3");
added.InnerXml = "<title>Emma</title><note>&lt;new&gt;</note>";
doc.DocumentElement!.AppendChild(added);
Console.WriteLine(doc.OuterXml);
```

```text
<library><book id="1" year="1966"><title>Dune</title><author>Frank Herbert</author></book><book id="3"><title>Emma</title><note>&lt;new&gt;</note></book></library>
```

`OuterXml` записывает узел таким, какой он есть; `Save` пишет весь документ, вложенный, если только
`PreserveWhitespace` Набор, с XML-декларированием для кодирования автора:

<!-- sample: samples/XmlDocuments.cs save -->
```csharp
var text = new StringWriter();
doc.Save(text);
Console.WriteLine(text);
```

```text
<?xml version="1.0" encoding="utf-16"?>
<library>
  <book id="1" year="1966">
    <title>Dune</title>
    <author>Frank Herbert</author>
  </book>
  <book id="3">
    <title>Emma</title>
    <note>&lt;new&gt;</note>
  </book>
</library>
```

Элемент в пространстве имен сделан с его пространством имен URI, и автор объявляет его; имя с
`xml:` or `xmlns:` Получает свое зарезервированное пространство имен самостоятельно:

<!-- sample: samples/XmlDocuments.cs build -->
```csharp
const string atom = "http://www.w3.org/2005/Atom";
var feed = new XmlDocument();
feed.AppendChild(feed.CreateXmlDeclaration("1.0", "utf-8", null));
XmlElement root = feed.CreateElement("feed", atom);
feed.AppendChild(root);
XmlElement entry = feed.CreateElement("entry", atom);
entry.SetAttribute("xml:lang", "en");
XmlElement heading = feed.CreateElement("title", atom);
heading.AppendChild(feed.CreateTextNode("Hello & welcome"));
entry.AppendChild(heading);
root.AppendChild(entry);
Console.WriteLine(feed.OuterXml);
```

```text
<?xml version="1.0" encoding="utf-8"?><feed xmlns="http://www.w3.org/2005/Atom"><entry xml:lang="en"><title>Hello &amp; welcome</title></entry></feed>
```

`Load` и `LoadXml` читать как .NET's `XmlDocument` И это при том, что старые
`XmlTextReader`: строки внутри текста хранятся в том виде, в каком они были (`\r\n` оставаться `\r\n`), и
Пространство между элементами сбрасывается, если только `PreserveWhitespace` установлен. `Load(XmlReader)` Вместо этого он использует настройки читателя.

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

- **XmlWriter**Выход идет в a `Stream`, a `TextWriter` или `StringBuilder`Не для файла
  Персонаж, который не может быть зашифрован потоком, не записывается как ссылка на символ, как .NET
  Использует UTF-8 или UTF-16. Никаких методов асинхронизации, никаких писателей над другими писателями.
- **XmlReader**: без обработки DTD: `DtdProcessing.Parse` бросать `NotSupportedException` в
  `DOCTYPE` (`Prohibit`, дефолт, отказывается от него как от .NETи `Ignore` Пропустить его, так что нет
  Сущности, но собственные XML. `XmlResolver`Нет валидации, нет методов асинхронизации, нет `ReadValueChunk`,
  `ReadContentAsBase64` or `ReadSubtree`и нет `DateTime` ценностей.
- **XDocument**Нет `Changed` и `Changing` события, нет `XStreamingElement`Нет, XPath, нет
  `CreateReader` or `CreateWriter`, без загрузки или сохранения имени файла, и нет `DateTime`,
  `DateTimeOffset`, `TimeSpan` or `Guid` аннотации определяются по параметру их типа
  (`Annotation<T>`), а не на `Type` объект.
- **XmlDocument**Нет DTD: документ с `DOCTYPE` не загружается (`NotSupportedException`),
  и `CreateDocumentType` не читает внутреннее подмножество, поэтому не существует объявленных сущностей;
  атрибуты по умолчанию или идентификаторы (`GetElementById` Нет XPath (ответный)`SelectNodes`,
  `SelectSingleNode`), не валидация схемы, нет `XmlNodeReader`Нет `NodeInserted` и другие изменения
  события, без загрузки или сохранения имени файла. `GetElementsByTagName` Возвращение домой
  зарегистрированных в их документе до момента его удаления, где .NETМусорщик их бросает: утилизировать
  которые сделаны в петле.
- `XmlException` происходит от `Exception`; on .NET Он происходит от `SystemException`какой нолькор
  текстовый узел, элемент, атрибут или имя могут быть внесены прямо в интерполированный
  струна`$"{element}"`: они реализуют `ISpanFormattable` Здесь, где интерполяция нулевого режима
  потребности и отдавать их `ToString()`.
