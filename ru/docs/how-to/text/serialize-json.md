> Машинный перевод · [Оригинал](../../../../docs/how-to/text/serialize-json.md)

---
title: Turn objects into JSON and back index: 6
---

<a id="turn-objects-into-json-and-back"></a>
# Превратите объекты в JSON и обратно

Сохраните профиль Ады, закройте программу и загрузите ее снова.
`Person` с тем же именем, возрастом и настройками. Запись данных объекта
Как называется Джон **сериализация**Если мы вернем его в новый объект, то
**десериализация**.

Зачем создавать код для этого? `Email` собственностью, то есть не забывать менять писателя и читателя. C#Вы можете перечислить
`Person` Один раз и у нас есть сборка, которая производит и то, и другое. **контекст**
Сериализатор дает инструкции для каждого типа. Zero Этот режим требует контекста, даже если вы позволяете [отражение](../libraries/use-reflection.md).

Для F#, [Продолжить путешествие в том же направлении с Thoth.Json](#in-f).

| .NET"Путь" | Здесь |
|---|---|
| `JsonSerializer.Serialize(value)`который использует рефлексию | no |
| `JsonSerializer` с а `[JsonSerializable]` контекст (поколение источников) | Да, на этой странице |
| `Utf8JsonWriter`, `Utf8JsonReader`Токен в то время | Да. [Читать и писать JSON](read-and-write-json.md) |
| `JsonDocument`, `JsonElement`, `JsonNode`Документ, хранящийся в памяти | Да. [Используйте JSON документы](use-json-documents.md) |
| F#: `JsonSerializer`ФШарп.SystemTextJson | Thoth.Json вместо этого [In F#](#in-f)) |

То же самое C# Источник может использовать .NETГенератор, когда строишь .NET.

<a id="an-object-to-json-and-back"></a>
## Возражение против Джона и обратно

Любой класс или структура с общественным имуществом будет делать:

<!-- sample: samples/JsonSerialization.cs person -->
```csharp
public class Person
{
    public string? Name { get; set; }
    public int Age { get; set; }
    public string? Email { get; set; }
    public bool Active { get; set; } = true;
}
```

Далее: контекст: пустое `partial` Класс, полученный из `JsonSerializerContext`С помощью a
`[JsonSerializable]` Для каждого типа в этом списке указаны все типы, которые использует образец;
Ваши потребности только `Person`:

<!-- sample: samples/JsonSerialization.cs context -->
```csharp
[JsonSerializable(typeof(Person))]
[JsonSerializable(typeof(Employee))]
[JsonSerializable(typeof(Settings))]
[JsonSerializable(typeof(Shape))]
[JsonSerializable(typeof(Book))]
[JsonSerializable(typeof(Numbers))]
[JsonSerializable(typeof(Inventory))]
[JsonSerializable(typeof(List<Person>))]
[JsonSerializable(typeof(int))]
[JsonSerializable(typeof(string))]
internal partial class AppJson : JsonSerializerContext
{
}
```

Генератор заполняет класс свойством на тип, названным в его честь (`Person`,
`ListPerson` для `List<Person>`, `PointArray`, `DictionaryStringInt32`, `NullableInt32`).
`JsonSerializer` берёт это имущество:

<!-- sample: samples/JsonSerialization.cs roundtrip -->
```csharp
var ada = new Person { Name = "Ada", Age = 36 };
string json = JsonSerializer.Serialize(ada, AppJson.Default.Person);
Show("person", json);
Person? back = JsonSerializer.Deserialize(json, AppJson.Default.Person);
Show("back", Describe(back));
```

`Show` напечатать ярлык и текст, и `Describe` отпечатки a `Person`Члены программы печатают:

```text
person: {"Name":"Ada","Age":36,"Email":null,"Active":true}
back: Person Ada, 36, (null), True
```

Обратите внимание, что код устанавливается только `Name` и `Age`Но четыре поля совершили кругосветное путешествие. `Email` Начался как нуль и набор инициализатора `Active` Проверьте эти дефолты, а также значения, которые вы предоставили.

Десериализация текста `null` Дает нуль. `SerializeToUtf8Bytes` UTF-8 байтов вместо строки, и `Deserialize` Прочитал их обратно.

Что пишет генератор, пока программа построена:

```text
you write                          the generator writes (at build time)
---------                          -------------------------------------
[JsonSerializable(typeof(Person))] AppJson.Default        the context
partial class AppJson              AppJson.Default.Person  JsonTypeInfo<Person>
  : JsonSerializerContext { }        Write: WriteStartObject, "Name", ...
                                     Read:  match each name, read its value
```

Только типы, имена контекста, и типы, к которым их члены достигают, получают код, так что тип ничего не сериализует ничего не стоит. `dotnet build` Запуск генератора; проект больше не нуждается (см. [Построить](#building-it)).

<a id="what-is-written-and-read"></a>
## Что пишут и читают

Пишите:

- Каждая общественная собственность с публичным геттером написана, сначала наиболее производным классом, затем
  поля, отмеченные `[JsonInclude]`.

Чтение:

- Имена точно совпадают. Имена, которых нет в классе, пропущены.
- Член JSON не упоминает, что сохраняет набор конструктора.
- Записи и классы без безпараметрического конструктора делаются с их конструктором,
  каждый параметр взят из одноимённого свойства.
- `init` и `required` Свойства работают. `required` Недостающий в джонке - это
  `JsonException`.
- Объекты, струны и списки, которые он делает, приходят откуда бы ни пришли объекты, которые могут быть одним из самых важных элементов.
  [арена](../../concepts/glossary.md#arena).

Членами могут быть:

| Добрый | Примеры |
|---|---|
| номера | каждый размер |
| другие | `bool`, `char`, `string`, нулевые значения |
| энумс | как пишется их число |
| Другие классы и структуры | записи тоже |
| коллекции | массивы, `List<T>`, `Dictionary<string, T>` |

<a id="names-order-leaving-out"></a>
## Имена, порядок, увольнение

атрибуты из `System.Text.Json.Serialization` Переименовать член, переместить его и оставить его всегда или когда он ничего не держит:

<!-- sample: samples/JsonSerialization.cs book -->
```csharp
public class Book
{
    [JsonPropertyName("book_title")]
    public string? Title { get; set; }

    [JsonPropertyOrder(-1)]
    public int Id { get; set; }

    [JsonIgnore]
    public string Secret { get; set; } = "hidden";

    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
    public string? Subtitle { get; set; }

    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingDefault)]
    public int Pages { get; set; }

    [JsonInclude]
    public double Price;

    public int Ignored;

    public string Isbn { get; private set; } = "none";

    public int Length => Title?.Length ?? 0;
}
```

A `Book` с `Id` 7, `Title` "Дюна" и `Price` 9.5 пишется как:

```text
book: {"Id":7,"book_title":"Dune","Isbn":"none","Length":4,"Price":9.5}
```

| член | Что случилось? |
|---|---|
| `Id` | Сначала двигаясь `[JsonPropertyOrder(-1)]` |
| `Title` | переименованный в `book_title` |
| `Secret` | никогда не написанный |
| `Subtitle`, `Pages` | вычеркнуто: `Subtitle` Он был нулевым и `Pages` 0 |
| `Ignored` | Поле без `[JsonInclude]` |
| `Isbn`, `Length` | Пишут, но не читают: у одного есть личный сеттер, у другого нет |

<a id="options"></a>
## Варианты

Варианты для всего контекста идут в `[JsonSourceGenerationOptions]`: camelCase или snake_case names, indentation, nulls left outs:

<!-- sample: samples/JsonSerialization.cs camel -->
```csharp
[JsonSourceGenerationOptions(
    PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase,
    WriteIndented = true,
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull)]
[JsonSerializable(typeof(Person))]
[JsonSerializable(typeof(Shape))]
internal partial class CamelJson : JsonSerializerContext
{
}
```

`ada` сверху, написанный с `CamelJson.Default.Person`:

```text
camel: {
  "name": "Ada",
  "age": 36,
  "active": true
}
```

Варианты, выбранные во время запуска программы, создают собственный контекст с генерируемым кодом и этими опциями:

<!-- sample: samples/JsonSerialization.cs runtime-options -->
```csharp
var options = new JsonSerializerOptions
{
    PropertyNameCaseInsensitive = true,
    WriteIndented = true,
    IndentSize = 4,
    AllowTrailingCommas = true,
    ReadCommentHandling = JsonCommentHandling.Skip,
};
var custom = new AppJson(options);
Show("insensitive", Describe(JsonSerializer.Deserialize(
    "{\"NAME\":\"Up\",/*c*/\"age\":5,}", custom.Person)));
Show("indented", JsonSerializer.Serialize(new Point(1, 2), custom.Point));
```

```text
insensitive: Person Up, 5, (null), True
indented: {
    "X": 1,
    "Y": 2
}
```

`new JsonSerializerOptions(JsonSerializerOptions.Web)` давать .NETВеб-дефолты: CamelCase
Имена, прочитанные без учета случая.

<a id="inside-a-larger-document"></a>
## Внутри более крупного документа

`JsonSerializer` Также пишется в `Utf8JsonWriter` Это находится в середине более крупного документа.
и считывает следующее значение из `Utf8JsonReader`Оставив это на последнем значении.
[Читать и писать JSON](read-and-write-json.md) для писателя и читателя.

<a id="json-that-doesnt-fit"></a>
## Джон, который не подходит

Значение неправильного типа, число слишком большое для его члена или текст, который не бросает JSON.
`JsonException`с .NETВ ней говорится, что было не так, и где: как путь в мир.
документ, и как линейное и байтовое положение. `X` Это струна:

<!-- sample: samples/JsonSerializationErrors.cs catch -->
```csharp
Exception? error = Catch.Run(() => JsonSerializer.Deserialize(
    "{\"Corners\":[{\"X\":1,\"Y\":2},\n {\"X\":\"3\"}]}",
    ErrorsJson.Default.Shape));
Console.WriteLine(error?.Message);
```

```text
The JSON value could not be converted to System.Int32. Path: $.Corners[1].X | LineNumber: 1 | BytePositionInLine: 9.
```

Бросок завершает программу, если только [`Catch.Run`](../errors/recover-from-errors.md)Замена этой библиотеки `try`/`catch`И ждет этого. `Catch.Run` Возвращает исключение, или нуль, когда ничего не было брошено.

<a id="in-f"></a>
## In F#

A `JsonSerializerContext` должен быть C#Генератор читает C# `partial` классов и F# Не имеет, хотя и F# Проекты запускают генераторы исходных кодов от SDK 0.22.0 на
([В одном F# проект](../libraries/generate-code-at-build-time.md#in-an-f-project)В. F#использовать
[Тот.Джон](../fsharp/write-fsharp.md#read-and-write-json-with-thoth.json)который приходит вместе с
SDK: кодеры и декодеры, записанные как функции, без отражения.

<a id="building-it"></a>
## Построить

Сериализаторы кода исходит от генераторов источника SDK: один для `JsonSerializer`и один для `XmlSerializer` (см. [Превратите объекты в XML и обратно](serialize-xml.md)SDK управляет ими как частью `dotnet build`Так что проект больше не нуждается.

| строить | Кто пишет `JsonSerializer`Код |
|---|---|
| Цель нулевого режима | Генератор SDK |
| [`ZeroTarget=dotnet`](../../concepts/glossary.md#zerotargetdotnet) | генератор SDK для серийных устройств библиотеки |
| `ZeroTarget=dotnet` с [`ZeroDotnetTypes=Net`](../../concepts/glossary.md#zerodotnettypes) | .NETсобственный генератор; .NET's `XmlSerializer` Не нуждается ни в чем |

Член генератора не может быть сериализован, это ошибка сборки, которая называет его,
[Зеро019](../../concepts/glossary.md#zero-warnings).

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

- Только источник-генерируемый способ: нет перегрузок, которые принимают `Type` или альтернативных вариантов вместо
  a `JsonTypeInfo<T>`.
- Не имеет конвертеров (не)`[JsonConverter]`полиморфизм ()`[JsonDerivedType]`), ссылка
  регулировка, или числа в строках (`JsonNumberHandling`).
- `DateTime`, `Guid` и `Uri` Члены еще не поддерживаются, и интерфейсы тоже.
  абстрактные классы или коллекции, отличные от массивов; `List<T>` и `Dictionary<string, T>`- Вон там.
  Генератор говорит, какой из элементов он не может сделать (ошибка ZERO019).
- Варианты могут быть изменены после того, как их использовал контекст. .NET бросать
  `InvalidOperationException` Вместо этого.
- класс, который `init` Свойства, которые JSON оставляет, производятся дважды: второй объект поставляет
  значения, которые его инициализаторы дают тем свойствам, которые .NET Сеты без создания одного.
  Конструктор с побочными эффектами показывает их дважды.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- `samples/JsonSerialization.cs` Все вышеперечисленные примеры и
  `samples/JsonSerializationErrors.cs` Их ожидаемый результат - это ошибки. .NET 11, с .NET's
  собственный генератор.
- Сериализатор является `lib/JsonSerializer.cs`Генераторы являются `sdk/ZeroCSharp.Json` (для
  `JsonSerializer`) и `sdk/ZeroCSharp.Xml` (для `XmlSerializer`).
- `build.sh` не может иметь беспорядочного управления ими, поэтому он сначала управляет ими сам, через
  `sdk/ZeroCSharp.Generate` на .NET SDK для каждого образца с `[JsonSerializable]` или
  `new XmlSerializer(`в `bin/gen/<Sample>.g.cs`.
