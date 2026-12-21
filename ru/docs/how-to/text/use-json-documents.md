> Машинный перевод · [Оригинал](../../../../docs/how-to/text/use-json-documents.md)

---
title: Use JSON documents index: 5
---

<a id="use-json-documents"></a>
# Используйте JSON документы

Вы рисуете профиль для Ады. Заголовок нуждается в ее имени, боковая панель нуждается в ее бирках, а нижний колонтитул нуждается в ее имени.
[только для читателей](read-and-write-json.md)Ты уже прошел
Название к тому времени, когда вы достигнете нижнего колонтитула.

Если многим частям экрана нужны разные поля, сохраните документ и позвольте каждой части попросить свое.

- **Покажи профиль.** Парс один раз с `JsonDocument`. A `JsonElement`
  Позволяет вам найти ценность в этом документе. `System.Text.Json`.
- **Редактировать профиль.** Если пользователь может добавить тег и сохранить результат,
  использовать `JsonNode`Это дает вам дерево, которое вы можете изменить.
  `System.Text.Json.Nodes`.

`samples/JsonDocuments.cs` и `samples/JsonNodes.cs` Запустите все примеры ниже. Текст, который не является JSON
бросать `JsonException`Как и у читателя (см. ниже).
[Текст, который не является JSON](read-and-write-json.md#text-that-isnt-json)).

<a id="look-at-a-whole-document-jsondocument"></a>
## Посмотрите на целый документ: JsonDocument

Как мы можем найти имя Ады во второй раз? `JsonDocument` Хранит байты и записи, где каждая часть начинается и заканчивается. `JsonElement` идентифицирует строку в этом индексе. `name` свойство от строки 1 до строки 2 ниже.

```text
{"name":"Ada","tags":["math","poetry"]}
row 0  StartObject   2 properties, ends at row 8  <- RootElement
row 1  PropertyName  "name"
row 2  String        "Ada"                        <- GetProperty("name")
row 3  PropertyName  "tags"
row 4  StartArray    2 elements, ends at row 7    <- GetProperty("tags")
row 5  String        "math"                       <- GetProperty("tags")[0]
row 6  String        "poetry"
row 7  EndArray
row 8  EndObject
```

Поиск недвижимости проходит по строкам; строка или число читается из байтов только тогда, когда их просят.

<!-- sample: samples/JsonDocuments.cs parse -->
```csharp
string text = """
    {
      "name": "Ada",
      "born": 1815,
      "ratio": 0.5,
      "poet": false,
      "tags": ["math", "poetry"],
      "parents": { "father": "Byron", "mother": null }
    }
    """;
using JsonDocument document = JsonDocument.Parse(text);
JsonElement root = document.RootElement;
Console.WriteLine(root.GetProperty("name").GetString());
Console.WriteLine(root.GetProperty("born").GetInt32() + 1);
Console.WriteLine(root.GetProperty("tags")[1].GetString());
JsonElement parents = root.GetProperty("parents");
Console.WriteLine(parents.GetProperty("father").GetString());
```

```text
Ada
1816
poetry
Byron
```

`EnumerateObject` и `EnumerateArray` Пройти через свойства объекта или элементы массива в
приказом и `ValueKind` Скажите, что такое каждое значение:

<!-- sample: samples/JsonDocuments.cs kind -->
```csharp
static string Kind(JsonElement value) => value.ValueKind switch
{
    JsonValueKind.Object => "object",
    JsonValueKind.Array => $"array of {value.GetArrayLength()}",
    JsonValueKind.String => $"string \"{value.GetString()}\"",
    JsonValueKind.Number => $"number {value.GetRawText()}",
    JsonValueKind.True or JsonValueKind.False => "bool",
    _ => "null",
};
```

<!-- sample: samples/JsonDocuments.cs walk -->
```csharp
foreach (JsonProperty property in root.EnumerateObject())
    Console.WriteLine($"{property.Name}: {Kind(property.Value)}");
```

```text
name: string "Ada"
born: number 1815
ratio: number 0.5
poet: bool
tags: array of 2
parents: object
```

`GetProperty` бросать `KeyNotFoundException` для имени, которого нет у объекта, и числа, которые получают
бросать `FormatException` для числа, которое не подходит; `Try` Формы возвращаются ложными:

<!-- sample: samples/JsonDocuments.cs try -->
```csharp
if (root.TryGetProperty("died", out JsonElement died))
    Console.WriteLine($"died {died.GetInt32()}");
else
    Console.WriteLine("no date of death");
bool small = root.GetProperty("born").TryGetByte(out byte _);
Console.WriteLine($"born fits a byte: {small}");
```

```text
no date of death
born fits a byte: False
```

Ценность может быть записана снова с помощью `Utf8JsonWriter`который излагает свой собственный путь:

<!-- sample: samples/JsonDocuments.cs write -->
```csharp
var output = new ArrayBufferWriter<byte>();
using (var writer = new Utf8JsonWriter(output))
    parents.WriteTo(writer);
Console.WriteLine(Encoding.UTF8.GetString(output.WrittenSpan));
```

```text
{"father":"Byron","mother":null}
```

`GetRawText` придает тексту значение именно так, как оно есть в документе, и элемент только хорош
Если документ: после `Dispose`Используя его, бросает `ObjectDisposedException`. `Clone` Составляет копию, имеющую собственный документ:

<!-- sample: samples/JsonDocuments.cs clone -->
```csharp
JsonElement kept;
using (JsonDocument temporary = JsonDocument.Parse("[1, {\"a\": [2, 3]}]"))
    kept = temporary.RootElement[1].Clone();
Console.WriteLine(kept.GetProperty("a")[1].GetInt32());
```

```text
3
```

`JsonElement.DeepEquals` Сравнивает два значения по тому, что они означают, а не по тому, как они написаны: числа по
величина`10` is `1e1`), струны после их побегов, предметы, независимо от порядка их свойств:

<!-- sample: samples/JsonDocuments.cs deep -->
```csharp
using JsonDocument one = JsonDocument.Parse("{\"x\": 1, \"y\": [10, 0.5]}");
using JsonDocument two = JsonDocument.Parse("{\"y\": [1e1, 5E-1], \"x\": 1.0}");
Console.WriteLine(JsonElement.DeepEquals(one.RootElement, two.RootElement));
```

```text
True
```

`JsonDocumentOptions` пропускает комментарии и позволяет запятую после последнего пункта, и
`JsonDocument.ParseValue` получает следующее значение от читателя, который находится в середине большего
Байты и строки документа приходят откуда бы ни пришли объекты, которые могут быть ареной, так что `Dispose` Ничего не возвращает: он там, так что тот же код работает на .NETгде он возвращает объединенную память.

<a id="change-a-document-jsonnode"></a>
## Изменить документ: JsonNode

A `JsonDocument` не может быть изменено: это текст, читать. Изменить документ или создать его в коде без начальных и конечных вызовов автора, `JsonNode` разбивает его на объекты, которые можно редактировать: `JsonObject` Для каждого объекта, а `JsonArray` Для каждого из них и для каждого `JsonValue` Каждый знает своего родителя, поэтому изменение - это просто задание, и `ToJsonString` И снова дерево пишет:

<!-- sample: samples/JsonNodes.cs parse -->
```csharp
JsonNode root = JsonNode.Parse("""
    {"name": "Ada", "born": 1815, "tags": ["math"],
     "home": {"city": "London"}}
    """)!;
root["born"] = 1816;
root["tags"]!.AsArray().Add("poetry");
root["home"]!["street"] = "St James's Square";
root.AsObject().Remove("name");
root["name"] = "Ada Lovelace";
Console.WriteLine(root.ToJsonString());
```

```text
{"born":1816,"tags":["math","poetry"],"home":{"city":"London","street":"St James\u0027s Square"},"name":"Ada Lovelace"}
```

Недвижимость, которой нет, читается как нуль, а не бросание, значения преобразуются с помощью литья (или
`GetValue<T>`), и `GetPath` Скажите, где находится узел:

<!-- sample: samples/JsonNodes.cs read -->
```csharp
string? city = (string?)root["home"]!["city"];
int born = (int)root["born"]!;
int tags = root["tags"]!.AsArray().Count;
Console.WriteLine($"{city} {born} {tags}");
Console.WriteLine(root["missing"] is null);
Console.WriteLine(root["tags"]![1]!.GetPath());
Console.WriteLine(root["home"]!["street"]!.GetPath());
```

```text
London 1816 2
True
$.tags[1]
$.home.street
```

Создание документа в коде - инициализатор коллекции. `bool` становиться
`JsonValue`s сами по себе:

<!-- sample: samples/JsonNodes.cs build -->
```csharp
var book = new JsonObject
{
    ["title"] = "Dune",
    ["year"] = 1965,
    ["price"] = 9.5,
    ["tags"] = new JsonArray("sf", "classic"),
    ["sequel"] = null,
};
book["tags"]!.AsArray().Insert(0, "novel");
var indented = new JsonSerializerOptions { WriteIndented = true };
Console.WriteLine(book.ToJsonString(indented));
```

```text
{
  "title": "Dune",
  "year": 1965,
  "price": 9.5,
  "tags": [
    "novel",
    "sf",
    "classic"
  ],
  "sequel": null
}
```

У узла есть один родитель: чтобы переместить его, вынуть его первым (...)`Remove`, `RemoveAt`или копировать его вместе с
`DeepClone`. `JsonNode.DeepEquals` Сравните два дерева по тому, что они означают. `JsonElement.DeepEquals`
Парсовые узлы сохраняют текст документа до тех пор, пока он не будет изменен: парсинговый `5` конвертируется в любой тип числа, который его содержит, в то время как `JsonValue.Create(5)` держит `int` и только для того, чтобы `int`Как и прежде .NET.

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

- `JsonDocument`'s `Dispose` Ничего не освобождает (см. выше). `JsonElement.ValueEquals` с пролетом на а
  `null` ценность ложна; .NET Ответы правдивы для a `default` , который нолькор не может отличить от
  Пустой.
- `JsonNode`'s `JsonValue.Create<T>`, `Add<T>` и `ReplaceWith<T>` берите числа, струны, `bool`,
  `char`, `JsonElement` и узлов; .NET Сериализирует любой другой тип, который нуждается в отражении.
  `DateTime`, `DateTimeOffset` or `Guid` Конверсии, и нет `ParseAsync`.

`scripts/json-check` сравнивать `JsonDocument` с .NET 11 миллионов случайных документов: каждый
Ответы элементов и сообщение о каждом исключении.

См. также: [Читать и писать JSON](read-and-write-json.md)и для F#,
[Тот.Джон](../fsharp/write-fsharp.md#read-and-write-json-with-thoth.json).
