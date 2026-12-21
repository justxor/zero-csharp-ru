> Машинный перевод · [Оригинал](../../../../docs/how-to/text/serialize-xml.md)

---
title: Turn objects into XML and back index: 8
---

<a id="turn-objects-into-xml-and-back"></a>
# Превратите объекты в XML и обратно

Магазин отправляет заказ 42 поставщику. Поставщик ожидает номер заказа внутри открывающего тега, имя клиента в его собственном элементе и отсутствие признаков внутреннего `Dirty` Как правильно понимать все три детали каждый раз, когда заказ сохраняется?

С [XmlWriter и XmlReader](read-and-write-xml.md)Вы бы обработали каждое поле в коде, который записывает и читает файл. `XmlSerializer`Вы описываете формат файла на `Order` Сам класс. Ищите
`XmlAttribute` on `Id`, равнина `Customer` поле и `XmlIgnore` on
`Dirty`Затем сравните их с выводом ниже.

В нулевом режиме генератор источника работает во время сборки.
`new XmlSerializer(typeof(T))` В программе и в письме, для `T` и всех типов `T` Пройти через
его члены, кодекс .NET Напишут для него:

```text
you write                          the generator writes (at build time)
---------                          -------------------------------------
new XmlSerializer(typeof(Order))   a writer: WriteStartElement("order"),
                                     an attribute, an element per member
                                   a reader: match each element's name,
                                     read its value, skip the rest
                                   registered under typeof(Order) before
                                     Main ([ModuleInitializer])
```

Источником является .NETs: та же программа основывается на .NETгде .NETсобственный `XmlSerializer` Только те типы, для которых создан сериализатор, и те типы, к которым их члены достигают, получают код, так что программа без `new XmlSerializer` Ничего не платит. `samples/XmlSerialization.cs` Все примеры приведены ниже. Что он пишет, что читает, и сообщения о его исключениях .NET 11's:
`scripts/xml-check` пишет случайные объекты и читает случайные документы, правильные и сломанные, с обоими.

<a id="a-class-and-its-serializer"></a>
## Класс и его серийный

Публичные поля и свойства с геттером и сеттером пишутся, в порядке их объявления, сначала полями, базовым классом перед его собственным. `System.Xml.Serialization` Выберите, что становится элементом, атрибутом или текстом элемента, и имена:

<!-- sample: samples/XmlSerialization.cs types -->
```csharp
public enum Status { Draft, Paid, [XmlEnum("sent")] Shipped }

[XmlRoot("order", Namespace = "urn:shop")]
public class Order
{
    [XmlAttribute("id")]
    public int Id;

    public string? Customer;
    public Status Status;
    public decimal Total;
    public int? Discount;

    [XmlArray("lines"), XmlArrayItem("line")]
    public List<Line> Lines = new List<Line>();

    [XmlElement("tag")]
    public string[]? Tags;

    [XmlIgnore]
    public bool Dirty;
}

public class Line
{
    [XmlAttribute]
    public string? Sku;

    [XmlAttribute]
    public int Qty;

    [XmlText]
    public string? Description;
}
```

Сериализатор выполнен с типом и пишет на `TextWriter`, a `Stream` или `XmlWriter`:

<!-- sample: samples/XmlSerialization.cs roundtrip -->
```csharp
var serializer = new XmlSerializer(typeof(Order));
var text = new StringWriter();
serializer.Serialize(text, order);
Console.WriteLine(text.ToString());

var back = (Order)serializer.Deserialize(new StringReader(text.ToString()))!;
Console.WriteLine($"{back.Customer}: {back.Lines.Count} lines, {back.Total}");
```

```text
<?xml version="1.0" encoding="utf-16"?>
<order xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" id="42" xmlns="urn:shop">
  <Customer>Ada &amp; Co.</Customer>
  <Status>sent</Status>
  <Total>19.90</Total>
  <Discount xsi:nil="true" />
  <lines>
    <line Sku="B-1" Qty="2">Notebook</line>
    <line Sku="P-7" Qty="1">Pen &lt;blue&gt;</line>
  </lines>
  <tag>gift</tag>
  <tag>express</tag>
</order>
Ada & Co.: 2 lines, 19.90
```

В чем каждый из них превратился:

```text
[XmlRoot("order", Namespace)]   the root's name, and the namespace of
                                everything in it
[XmlAttribute("id")]            id="42" on the element
string, decimal                 <Customer>, <Total>: numbers as XmlConvert
                                writes them, so in any culture the same
enum + [XmlEnum("sent")]        <Status>sent</Status>: the name, not 2
int? holding null               <Discount xsi:nil="true" />
[XmlArray] + [XmlArrayItem]     <lines> around one <line> per item
[XmlElement] on an array        one <tag> per item, nothing around them
[XmlText]                       the element's text: >Notebook<
[XmlIgnore]                     left out
```

Не исключена строка или объект, который является нулевым; нулевое значение записывается с `xsi:nil`И так все, что обозначено `[XmlElement(IsNullable = true)]`. `[XmlType]` Назовите класс, в котором он является элементом списка (`<item>` вместо того, чтобы `<Item>`) и дает элементам ее членов собственное пространство имен.

Члены могут быть `bool`целые числа, `float`, `double`, `decimal`, `char` (в виде его числа), `string`- Нумерация.`[Flags]` те, как их имена с пробелами между ними, нулевыми значениями, другими общественными классами и структурами, одномерными массивами и `List<T>`Классу нужен публичный конструктор без параметров.
`List<T>` Имущество, в котором только геттер, заполняется при чтении, как и на .NET.

<a id="namespaces-and-writer-settings"></a>
## Пространства имен и настройки сценариста

Корень получает декларации `xsi` и `xsd` если только имя не является собственным именем;
`XmlSerializerNamespaces` При этом он дает префикс пространству имен и `XmlWriter` Решает планировку:

<!-- sample: samples/XmlSerialization.cs namespaces -->
```csharp
var namespaces = new XmlSerializerNamespaces();
namespaces.Add("s", "urn:shop");
var settings = new XmlWriterSettings
{
    Indent = true,
    OmitXmlDeclaration = true,
};
var compact = new StringBuilder();
using (XmlWriter writer = XmlWriter.Create(compact, settings))
    serializer.Serialize(writer, order, namespaces);
Console.WriteLine(compact.ToString());
```

```text
<s:order id="42" xmlns:s="urn:shop">
  <s:Customer>Ada &amp; Co.</s:Customer>
  <s:Status>sent</s:Status>
  <s:Total>19.90</s:Total>
  <s:Discount p2:nil="true" xmlns:p2="http://www.w3.org/2001/XMLSchema-instance" />
  <s:lines>
    <s:line Sku="B-1" Qty="2">Notebook</s:line>
    <s:line Sku="P-7" Qty="1">Pen &lt;blue&gt;</s:line>
  </s:lines>
  <s:tag>gift</s:tag>
  <s:tag>express</s:tag>
</s:order>
```

`namespaces.Add("", "")` Один лишь обычный способ вообще не иметь никаких деклараций.
`new XmlSerializer(typeof(Line), "urn:lines")` Помещает элементы типа без пространства имен своего
В этом случае, если написать в `Stream` UTF-8 без байтового знака заказа.

<a id="reading"></a>
## читать

Чтение прощает в путях .NETs: члены в любом порядке, элементы и атрибуты, которые класс не пропустил, член, который не упоминается в документе, оставлен как конструктор сделал это:

<!-- sample: samples/XmlSerialization.cs lenient -->
```csharp
string loose = """
    <order xmlns="urn:shop" id="7" unknown="1"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <Total>5</Total>
      <Notes>not a member</Notes>
      <Customer>Bob</Customer>
      <Discount xsi:nil="true" />
    </order>
    """;
var read = (Order)serializer.Deserialize(new StringReader(loose))!;
Console.WriteLine($"{read.Id} {read.Customer} {read.Total} {(int)read.Status}");
```

```text
7 Bob 5 0
```

(`Status` напечатано как его число: нуль моды enums напечатать, что, где .NET"Печатать имя".
Имена должны точно совпадать, включая пространство имен: `<order>` без `urn:shop` Это другой элемент. `CanDeserialize` Сказал, что если бы `XmlReader` Это в начале корня.
`Deserialize` читать из a `TextReader`, a `Stream` или `XmlReader`и оставляет после себя `XmlReader` on
- Конец корня.

<a id="derived-types"></a>
## Производные типы

Член, набранный в качестве базового класса, может содержать производный, когда серийный процессор знает производный тип: когда `[XmlInclude]` Назовите его, или когда он является частью одного и того же графа. Элемент затем говорит, с каким типом он находится. `xsi:type`Чтение делает этот тип:

<!-- sample: samples/XmlSerialization.cs shapes -->
```csharp
[XmlInclude(typeof(Circle)), XmlInclude(typeof(Square))]
public abstract class Shape
{
    [XmlAttribute]
    public string? Color;
}

public class Circle : Shape
{
    public double Radius;
}

public class Square : Shape
{
    public double Side;
}

public class Drawing
{
    public List<Shape> Shapes = new List<Shape>();
}
```

<!-- sample: samples/XmlSerialization.cs polymorphism -->
```csharp
var drawing = new Drawing();
drawing.Shapes.Add(new Circle { Color = "red", Radius = 1.5 });
drawing.Shapes.Add(new Square { Color = "blue", Side = 2 });
var shapes = new XmlSerializer(typeof(Drawing));
string xml = Write(shapes, drawing);
Console.WriteLine(xml);
var copy = (Drawing)shapes.Deserialize(new StringReader(xml))!;
Console.WriteLine(copy.Shapes[0] is Circle c ? $"circle {c.Radius}" : "?");
```

```text
<?xml version="1.0" encoding="utf-16"?>
<Drawing xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Shapes>
    <Shape xsi:type="Circle" Color="red">
      <Radius>1.5</Radius>
    </Shape>
    <Shape xsi:type="Square" Color="blue">
      <Side>2</Side>
    </Shape>
  </Shapes>
</Drawing>
circle 1.5
```

Полученный объект, который не знает серийист, является ошибкой, как и на .NET (`The type ... was not expected. Use the XmlInclude or SoapInclude attribute ...`).

<a id="xml-that-doesnt-fit"></a>
## XML, который не подходит

Значение, которое не является числом, корневым элементом другого имени, именем энум, которого нет у типа, или текстом, который не является метательным XML. `InvalidOperationException` Это говорит о том, где, с чем пошло не так внутри него, как это было раньше. .NET"s" делает:

<!-- sample: samples/XmlSerialization.cs errors -->
```csharp
Exception? error = Catch.Run(() => serializer.Deserialize(new StringReader(
    "<order xmlns='urn:shop'>\n  <Total>cheap</Total>\n</order>")));
Console.WriteLine(error?.Message);
Console.WriteLine(error?.InnerException?.Message);
```

```text
There is an error in XML document (3, 3).
The input string 'cheap' was not in a correct format.
```

Позиция читателя, когда значение не удалось: после `<Total>cheap</Total>`На следующем бирке. `InvalidOperationException` («Была ошибка, создающая XML-документ.») вокруг числового значения, которое не имеет имени, символа, который XML не может содержать, круговой ссылки или производного типа, который не знает серийизатор.

Бросок завершает программу, если только [`Catch.Run`](../errors/recover-from-errors.md) Он ждет этого.
`XmlSerializer` использование `Catch.Run` Чтобы исправить то, что пошло не так, как .NET Попробуй/поймай.

<a id="building-it"></a>
## Построить

Генератор работает как для JSON: см. [Построить](serialize-json.md#building-it)С ним
`ZeroDotnetTypes=Net` Нечего писать, и .NETСобственный сериализатор делает работу.

Тип должен быть написан как `typeof(T)` где серийизатор сделан, а пространство имен по умолчанию - константа: генератор должен знать их, пока программа построена.
`ZERO020`И этот серийный броск `InvalidOperationException` когда он сделан, поскольку нет кода
Для него элемент, который генератор не может сериализовать, является ошибкой, которая называет его, также `ZERO020`.

F# Не имеет нулевого режима `XmlSerializer`Генератор работает от C# код,
`new XmlSerializer(typeof(T))` Звонки и ан F# Проекту нечего читать
([В одном F# проект](../libraries/generate-code-at-build-time.md#in-an-f-project) Что говорит
Генераторы могут это сделать.

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

- Тип должен быть указан как `typeof(T)`с `new XmlSerializer(typeof(T))` or
  `new XmlSerializer(typeof(T), "namespace")`других строителей (`XmlAttributeOverrides`дополнительно
  Типы, An `XmlRootAttribute`, `XmlTypeMapping`) и `XmlSerializer.FromTypes` - Их там нет.
  `Type` В нулевом режиме нет имени, поэтому исключение для типа без кода не может его назвать.
- Пока не поддерживается: `DateTime`, `TimeSpan`, `Guid`, `byte[]` и `object` члены; `XmlNode`,
  `[XmlAnyElement]`, `[XmlAnyAttribute]`, `[XmlChoiceIdentifier]`, `IXmlSerializable`;
  `[XmlElement(Order = ...)]`, `DataType` и `Form`; `[DefaultValue]`, `ShouldSerializeX()` и
  `XSpecified`; `init` и `required` члены; смешанное содержание; примитивный, строка или число как
  Генератор говорит, какой элемент он не может сделать (ZERO020), где .NET Бросок, когда серийный
  Сделано. .NETОшибки типов, от которых он отказывается (нет публичного сеттера, нет конструктора без параметров)
  Вместо этого, в момент строительства.
- No `UnknownNode`, `UnknownElement` or `UnknownAttribute` События и нет `encodingStyle`.
- `Deserialize(TextReader)` Читать Путь `XmlReader.Create` делает; .NET использует старое `XmlTextReader`
  Там, где анализируется ДТД и оставляют объекты, которых он не знает в одиночку.
  Незадекларированная сущность является ошибкой, как и в случае с `Deserialize(Stream)` на обоих.
- Типы являются публичными, а конструкторы не имеют параметров и публичны, поскольку .NET требует; .NET Также можно вызвать
  частный конструктор без параметров, который компилирует код, не может.
- возражение против `Serialize` Это не относится к типу серийных бросков. `InvalidCastException` без
  Название его типа и производный тип, который не знает сериализатор, называется только в том случае, если программа
  Объявляет.
- Не на C64, Commander X16 или микроконтроллерах: серийные устройства регистрируются
  `[ModuleInitializer]`, который не бегает там, так что сделать один бросок `InvalidOperationException`.
