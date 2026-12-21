> Машинный перевод · [Оригинал](../../../../docs/how-to/text/read-and-write-json.md)

---
title: Read and write JSON index: 4
---

<a id="read-and-write-json"></a>
# Читать и писать JSON

Читатель хочет знать, когда родилась Ада.

```json
{"name":"Ada","born":1815,"tags":["math","poetry"]}
```

Ищите недвижимость с названием `born`Прочтите следующий номер. Вы можете остановиться на `1815` Это все еще работает, если отправитель ставит теги первыми или распространяет запись по нескольким линиям.

A **токен** Это одна значимая часть JSON, такая как имя собственности, номер или начало массива. `Utf8JsonReader` Дает вам по одному за раз.
`Utf8JsonWriter` Ты даешь ему нить как ценность и это
Он цитирует ее, даже если сама ценность содержит цитаты.

Использовать `System.Text.Json` как в нулевом режиме, так и .NET. `samples/Json.cs` Проводит примеры и `samples/JsonErrors.cs` Для XML, см. [Читать и писать XML](read-and-write-xml.md).

Который из .NETJSON API для использования, и где каждый из них:

| In .NET | Здесь |
|---|---|
| `Utf8JsonWriter`, `Utf8JsonReader` | То же самое, на этой странице |
| `JsonDocument`, `JsonElement`, `JsonNode` | То же самое: [Используйте JSON документы](use-json-documents.md) |
| `JsonSerializer.Serialize(value)` | Требуется генерируемый `[JsonSerializable]` контекст. [Превратите объекты в JSON и обратно](serialize-json.md) |
| F#: `JsonSerializer`ФШарп.SystemTextJson | Thoth.Json, который поставляется с SDK: [Читайте и пишите JSON вместе с Thoth.Json](../fsharp/write-fsharp.md#read-and-write-json-with-thoth.json) |

Проследите за читателем через первые пять токенов. Открывающая скобка считается одной. Четвертый токен - это имя. `born` И пятое - это его ценность. Глубина говорит вам, как далеко вы находитесь внутри документа.

```text
{"name":"Ada","born":1815,"tags":["math","poetry"]}
││      │     │      │    │      ││      │       ││
││      │     │      │    │      ││      │       │└ EndObject, depth 0
││      │     │      │    │      ││      │       └ EndArray, depth 1
││      │     │      │    │      ││      └ String "poetry", depth 2
││      │     │      │    │      │└ String "math", depth 2
││      │     │      │    │      └ StartArray, depth 1
││      │     │      │    └ PropertyName "tags", depth 1
││      │     │      └ Number 1815, depth 1
││      │     └ PropertyName "born", depth 1
││      └ String "Ada", depth 1
│└ PropertyName "name", depth 1
└ StartObject, depth 0
```

Писатель называется один раз за токен, а читатель возвращает один раз за токен. `Read`Когда код хочет посмотреть на документ в своем собственном порядке, `JsonDocument` Прочитает один раз и сохранит его, и
`JsonNode` Код может измениться: см. [Используйте JSON документы](use-json-documents.md).

<a id="write"></a>
## Писать

A `Utf8JsonWriter` пишет в a `IBufferWriter<byte>`такой как a `ArrayBufferWriter<byte>`или к а
`Stream`:

<!-- sample: samples/Json.cs write -->
```csharp
var output = new ArrayBufferWriter<byte>();
using (var json = new Utf8JsonWriter(output))
{
    json.WriteStartObject();
    json.WriteString("name", "Ada");
    json.WriteNumber("born", 1815);
    json.WriteStartArray("tags");
    json.WriteStringValue("math");
    json.WriteStringValue("poetry");
    json.WriteEndArray();
    json.WriteEndObject();
} // Dispose hands the text to output
Console.WriteLine(Encoding.UTF8.GetString(output.WrittenSpan));
```

```text
{"name":"Ada","born":1815,"tags":["math","poetry"]}
```

Тексты, собранные в книге, пока `Flush`или `Dispose` В конце концов, `using`Перед этим отдайте его в руки. `output` Каждый звонок проверяет, что результат остается JSON: значение в объекте без имени собственности перед ним, конец без начала или второе значение на верхнем уровне бросает `InvalidOperationException`с .NET"Слово" - буфер писателя и его
`ArrayBufferWriter`Массивы приходят откуда бы ни пришли объекты, которые могут быть ареной.

Варианты устанавливают макет и как ускользают строки:

<!-- sample: samples/Json.cs options -->
```csharp
var pretty = new JsonWriterOptions { Indented = true, NewLine = "\n" };
var relaxed = new JsonWriterOptions
{
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping,
};
foreach (JsonWriterOptions options in new[] { pretty, relaxed })
{
    var text = new ArrayBufferWriter<byte>();
    using (var json = new Utf8JsonWriter(text, options))
    {
        json.WriteStartObject();
        json.WriteString("note", "say \"hi\" <b>");
        json.WriteNumber("ratio", 0.5);
        json.WriteEndObject();
    }
    Console.WriteLine(Encoding.UTF8.GetString(text.WrittenSpan));
}
```

```text
{
  "note": "say \u0022hi\u0022 \u003Cb\u003E",
  "ratio": 0.5
}
{"note":"say \"hi\" <b>","ratio":0.5}
```

Кодер по умолчанию ускользает от всего, что находится за пределами печатаемого ASCII, и символы HTML придают смысл, поэтому текст может заходить на веб-страницу как есть. `UnsafeRelaxedJsonEscaping` Избегает только того, что требуется JSON (и символов, которые будут невидимыми), которые легче читать, но не безопасно вводить в HTML. .NET пишет их: как мало цифр, как читать обратно к тому же значению
(`0.1`, `1E+20`), и a `decimal` С его масштабом (с его)`1.50`).

<a id="read"></a>
## Читать

A `Utf8JsonReader` - читает целый документ с пролета. `ref struct`, поэтому он живет на стеке и ничего не выделяет, пока он читает; `ValueSpan` Чтобы выбрать свойства, прочитайте до `PropertyName`Сравните это с `ValueTextEquals`и `Read` Еще раз о его ценности:

<!-- sample: samples/Json.cs read -->
```csharp
byte[] document = Encoding.UTF8.GetBytes(
    "{\"name\":\"Ada\",\"born\":1815,\"tags\":[\"math\",\"poetry\"]}");
var reader = new Utf8JsonReader(document);
while (reader.Read())
{
    if (reader.TokenType != JsonTokenType.PropertyName)
        continue;
    if (reader.ValueTextEquals("name"))
    {
        reader.Read();
        Console.WriteLine($"name: {reader.GetString()}");
    }
    else if (reader.ValueTextEquals("born"))
    {
        reader.Read();
        Console.WriteLine($"born: {reader.GetInt32()}");
    }
    else
    {
        reader.Skip(); // to the end of the value: here, the array
    }
}
```

```text
name: Ada
born: 1815
```

`Skip` на имя собственности переходит к его стоимости, минуя все внутри него, если это объект или объект
массив, так что петля никогда не смотрит на то, чего она не хочет. `GetString` отклоняет текст и делает строку; `ValueTextEquals` и `CopyString` Сравнивать и копировать без него.

Числом геттеров следуют .NETПравила. `GetInt32`, `GetInt64` и другие целые гетеры принимают только целые числа, которые подходят: `1.5`, `1e2` и `99999999999` (как и `int`) являются a `FormatException`и
`TryGetInt32` Вместо этого они возвращают ложные сведения. `GetDouble` Для любого числа (слишком большое — бесконечность)
и `GetDecimal` Сохраняет шкалу ()`1.50` оставаться `1.50`).

`JsonReaderOptions` позволяет читателю взять больше, чем строгий JSON: комментарии, пропущенные или возвращенные как
`Comment` токены, запятая после последнего элемента, несколько значений один за другим и предел глубины
Кроме 64-х.

<a id="guids"></a>
## Гиды

A `Guid` входит в виде строки в формате «D» и возвращается из одного с `GetGuid`как в .NET:

<!-- sample: samples/Json.cs guids -->
```csharp
using (var json = new Utf8JsonWriter(output))
{
    json.WriteStartObject();
    json.WriteString("id", id);
    json.WriteEndObject();
}
// {"id":"ca761232-ed42-11ce-bacd-00aa0057b223"}
var reader = new Utf8JsonReader(output.WrittenSpan);
reader.Read();
reader.Read();
reader.Read();
Guid back = reader.GetGuid();
```

`GetGuid` принимает только этот формат (либо случай, избегает незавершенного), как .NET's dos: брекеты, скобки
32 цифры без броска тире `FormatException`и `TryGetGuid` говорит `false` Вместо этого.

<a id="dates"></a>
## Даты

`DateTime` и `DateTimeOffset` Введите строки ISO 8601 и вернитесь с `GetDateTime` и
`GetDateTimeOffset`как в .NET:

<!-- sample: samples/Json.cs dates -->
```csharp
using (var json = new Utf8JsonWriter(output))
{
    json.WriteStartObject();
    json.WriteString("utc",
        new DateTime(2026, 12, 1, 9, 30, 0, DateTimeKind.Utc));
    json.WriteString("istanbul", new DateTimeOffset(
        2026, 12, 1, 12, 30, 0, 500, TimeSpan.FromHours(3)));
    json.WriteEndObject();
}
// {"utc":"2026-12-01T09:30:00Z",
//  "istanbul":"2026-12-01T12:30:00.5+03:00"}
var reader = new Utf8JsonReader(output.WrittenSpan);
reader.Read();
reader.Read();
reader.Read();
DateTime utc = reader.GetDateTime();             // Kind: Utc
reader.Read();
reader.Read();
DateTimeOffset there = reader.GetDateTimeOffset(); // +03:00
```

Писатель использует формат круговой поездки «O» без крутых нулей фракции: `Z` для UTC
`DateTime`, смещение для локального или `DateTimeOffset`Ничего для кого-то другого.Читатель
Что берется за .NET"s" делает:

```text
  2026-12-01                          a date alone, at midnight
  2026-12-01T09:30                    seconds may be left out
  2026-12-01T09:30:15.123456789       up to 16 fraction digits, 7 kept
  2026-12-01T24:00                    the end of the day: the next one's 00:00
  2026-12-01T09:30Z                   UTC
  2026-12-01T09:30+03:00              an offset: hh:mm, or hh alone
  2026-12-01T09:30-02                 (not +0300: the colon is needed)
```

С `Z`, `GetDateTime` Дает UTC `DateTime`Смещением, в этот момент в местное время; ни с одним, ни с одним. `GetDateTimeOffset` - не читает дату, как местное время. `T`30 февраля, смещение за 14 часов) бросок `FormatException`и
`TryGetDateTime` говорит `false` Вместо этого.

<a id="text-that-isnt-json"></a>
## Текст, который не является JSON

Текст, который не бросает Джон `JsonException`, в котором говорится, что было не так и где, как .NETЛинии и позиции рассчитываются от 0, позиции в байтах:

<!-- sample: samples/JsonErrors.cs catch -->
```csharp
byte[] broken = Encoding.UTF8.GetBytes("[1,\n 2,\n x]");
Exception? error = Catch.Run(() =>
{
    var reader = new Utf8JsonReader(broken);
    while (reader.Read()) { }
});
if (error is JsonException json)
    Console.WriteLine(json.Message);
```

```text
'x' is an invalid start of a value. LineNumber: 2 | BytePositionInLine: 1.
```

Бросок завершает программу, если только [`Catch.Run`](../errors/recover-from-errors.md) Он ждет этого.

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

- Читатель воспринимает весь документ как один пролет, а не как один пролет. `ReadOnlySequence`И не в куски.
- У писателя нет `FlushAsync`, `DisposeAsync` or `JsonEncodedText`.
- `JavaScriptEncoder` иметь .NETДва готовых кодера, но не способ сделать другой.
- On .NETИсключением для читателя является `JsonReaderException`Внутренний тип, полученный из
  `JsonException`с тем же сообщением.

`scripts/json-check` Сравнивает читателя, писателя и `JsonDocument` с .NET 11 миллионов больше
случайные документы и звонки автора, правильные и неправильные: байты, написанные, тип каждого токена, положение и текст, прочитанные значения, ответы каждого элемента и сообщение каждого исключения.
