> Машинный перевод · [Оригинал](../../../../docs/how-to/system/use-streams.md)

---
title: Use streams index: 3
---

<a id="use-streams"></a>
# Используйте потоки

Файл содержит `0123456789`.Вам нужно заменить цифры 4 и 5 тире, оставив остальные на месте.Чтение и переписывание всего файла сработало бы на десять байтов.Что, если файл будет десять гигабайт?

A **поток** Поток файлов также сохраняет позицию, место, где начинается следующее чтение или запись. Здесь мы можем перейти прямо к двум байтам, которые мы хотим изменить.

```text
Position     0 1 2 3 4 5 6 7 8 9
Before       0 1 2 3 4 5 6 7 8 9
Write at 4           - -
After        0 1 2 3 - - 6 7 8 9
```

Использовать `System.IO` для `FileStream` и `MemoryStream`Для небольших файлов, которые вы хотите в полном объеме, [Одного звонка может быть достаточно](read-and-write-files.md).

<a id="a-stream-over-a-file"></a>
## Поток над файлом

Настройка `const string Name = "streams.tmp";` in C# or `let Name = "streams.tmp"` in F#. `FileMode.Create` Тот же поток записывает десять цифр, перезаписывает две из них и считывает первые шесть байтов обратно.

<!-- sample: samples/Streams.cs file-stream -->
```csharp
// A FileStream writes through its buffer, and seeks, reads and
// writes in the same file.
using (var file = new FileStream(Name, FileMode.Create))
{
    file.Write("0123456789"u8);
    file.Position = 4;
    file.Write("--"u8);
    file.Seek(0, SeekOrigin.Begin);
    Span<byte> start = stackalloc byte[6];
    file.ReadExactly(start); // "0123--"
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Streams.fs file-stream -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A FileStream writes through its buffer, and seeks, reads and writes in the
// same file.
let start: byte[] = Array.zeroCreate 6
do
    use file = new FileStream(Name, FileMode.Create)
    file.Write(ReadOnlySpan<byte>("0123456789"B))
    file.Position <- 4L
    file.Write(ReadOnlySpan<byte>("--"B))
    file.Seek(0L, SeekOrigin.Begin) |> ignore
    file.ReadExactly(Span<byte>(start)) // "0123--"
```

Двухбайтное письмо покидает позицию в 6. Прочтение оттуда начиналось бы с `6` Осталось всего четыре байта. `Seek(0, SeekOrigin.Begin)` Вернемся к началу, так что `ReadExactly` Можно получить все шесть байтов, `0123--`Файл все еще хранится `0123--6789`.

A `FileStream` Открывает файл с a `FileMode` и `FileAccess`как в .NETС струнным путем, `File.OpenRead(path)` и
`File.Create(path)` И один возвращай.

<a id="what-to-do-differently-from-net"></a>
## Что делать иначе от .NET

Большинство потоковых кодов работает так, как это происходит .NETВот те места, где этого не происходит:

| On .NET | Здесь |
|---|---|
| A `catch` Блокировка обрабатывает файл, который не откроется | Бросок завершает программу, если только [`Catch.Run`](../errors/recover-from-errors.md) Ждем этого. Откройте с [`TryOpen`](#files) где ожидается провал |
| An `Append` Stream может перезаписать то, что он добавил | Его записи всегда идут в конец файла, где бы они ни находились. `Seek` Пошел.[Файлы](#files)) |
| `StreamReader` читать любую кодировку | В нем говорится только о UTF-8 (...)[Текст](#text)) |
| `BufferedStream` Добавить буфер | Нет никаких: `FileStream` Имеет собственный буфер |

И всегда располагать `FileStream`с `using` Его чтение и запись проходят через буфер, а удаление - это то, что записывает остальную часть этого буфера и закрывает файл:

```text
 log.Write("one\n")          buffer: one\n          file on disk: (empty)
 log.Write("two\n")          buffer: one\ntwo\n     file on disk: (empty)
 end of using (Dispose)      buffer written out    file on disk: one\ntwo\n
```

Что еще находится в буфере, записывается при удалении потока, а не иначе:

- Поток, который никогда не утилизируется, теряет все, что еще находится в его буфере.
- Когда `Catch.Run` Закрывает файлы, открытые внутри после броска, не записывает, что
  Их потоки все еще удерживаются.
- `Flush` выписывает буфер без закрытия, как в .NET.

<a id="any-stream"></a>
## Любой поток

`Stream` Это абстрактный класс, как в .NETФункция, которая выполняется одним из них, работает со всеми:

<!-- sample: samples/Streams.cs any-stream -->
```csharp
// Code that takes a Stream works with any of them.
static long CountBytes(Stream stream)
{
    Span<byte> chunk = stackalloc byte[64];
    long total = 0;
    int n;
    while ((n = stream.Read(chunk)) > 0)
        total += n;
    return total;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Streams.fs any-stream -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Code that takes a Stream works with any of them.
let chunk: byte[] = Array.zeroCreate 64

let countBytes (stream: Stream) =
    let mutable total = 0L
    let mutable n = stream.Read(Span<byte>(chunk))
    while n > 0 do
        total <- total + int64 n
        n <- stream.Read(Span<byte>(chunk))
    total
```

- `Read` Заполняет пролет и возвращает, сколько байтов пришло, или 0 в конце.
- `ReadExactly` и `ReadAtLeast` Продолжайте читать, пока не наберетесь достаточного количества.
- `Write`, `ReadByte`, `WriteByte`, `Seek`, `Position`, `Length`, `CopyTo` и `Flush` работать как в
  .NET.
- `Stream.Null` Ничего не читает и выкидывает записи.
- Проверить `CanRead`, `CanWrite` и `CanSeek` перед звонком, который поток может не поддержать: что
  .NET В этом случае программа будет распространяться на все, если только `Catch.Run` Он ждет этого.

Чтобы написать свой собственный поток, переопределите `byte[]` `Read` и `Write` и остальные абстрактные члены. Формы пролета проходят через них, если вы не переопределите их тоже.

<a id="in-memory"></a>
## В память

A `MemoryStream` Растет, как написано:

<!-- sample: samples/Streams.cs memory -->
```csharp
// A MemoryStream grows as it's written; Position moves through it.
var memory = new MemoryStream();
memory.Write("hello, "u8);
memory.Write("world"u8);
memory.Position = 7;
Span<byte> word = stackalloc byte[5];
memory.ReadExactly(word); // "world"
```

<div class="fs-alt"></div>

<!-- sample: samples/Streams.fs memory -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A MemoryStream grows as it's written; Position moves through it.
let memory = new MemoryStream()
memory.Write(ReadOnlySpan<byte>("hello, "B))
memory.Write(ReadOnlySpan<byte>("world"B))
memory.Position <- 7L
let word: byte[] = Array.zeroCreate 5
memory.ReadExactly(Span<byte>(word)) // "world"
```

`ToArray` Копирует байты. `AsSpan`который .NET не имеет, смотрит на них без копирования.
`SetLength`, `Capacity`, `WriteTo` и `GetBuffer` Они тоже там.

Сделано над `byte[]` Вы его отдаете, а `MemoryStream` никогда не растет, поэтому его память не может убежать. `NotSupportedException`как в .NET- Без меня.
`Catch.Run` В ожидании, что завершит программу:

<!-- sample: samples/Streams.cs fixed -->
```csharp
// Over a byte[] you give it, a MemoryStream never grows: memory is
// bounded, and writing past the end throws NotSupportedException.
byte[] room = new byte[16];
var bounded = new MemoryStream(room);
bounded.Write("sixteen bytes!!!"u8); // exactly full
```

<div class="fs-alt"></div>

<!-- sample: samples/Streams.fs fixed -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Over a byte[] you give it, a MemoryStream never grows: memory is bounded,
// and writing past the end throws NotSupportedException.
let room: byte[] = Array.zeroCreate 16
let bounded = new MemoryStream(room)
bounded.Write(ReadOnlySpan<byte>("sixteen bytes!!!"B)) // exactly full
```

<a id="files"></a>
## Файлы

Каждый `FileMode` работает: `Open`, `Create`, `CreateNew`, `OpenOrCreate`, `Truncate` и `Append`Открыть файл, которого нет, или `CreateNew` Файл, который, бросив `IOException`как в
.NETИ это завершает программу, где ожидается провал, `TryOpen` Вернуть причину как
`FileError` Вместо этого:

<!-- sample: samples/Streams.cs modes -->
```csharp
// Append writes at the end; CreateNew won't replace a file. TryOpen
// says why a file wouldn't open, rather than ending the program.
using (var log = new FileStream(Log, FileMode.Append))
    log.Write("one\n"u8);
using (var log = new FileStream(Log, FileMode.Append))
    log.Write("two\n"u8);
bool opened = FileStream.TryOpen(Log, FileMode.CreateNew,
    FileAccess.Write, out FileStream? stream, out FileError error);
// opened is false, and error is FileError.AlreadyExists
```

<div class="fs-alt"></div>

<!-- sample: samples/Streams.fs modes -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Append writes at the end; CreateNew won't replace a file. TryOpen says why
// a file wouldn't open, rather than ending the program.
do
    use log = new FileStream(Log, FileMode.Append)
    log.Write(ReadOnlySpan<byte>("one\n"B))
do
    use log = new FileStream(Log, FileMode.Append)
    log.Write(ReadOnlySpan<byte>("two\n"B))
let opened, _, error =
    FileStream.TryOpen(Log, FileMode.CreateNew, FileAccess.Write)
// opened is false, and error is FileError.AlreadyExists
```

После этого файл журнала содержит `one` и `two`Один на линию.

An `Append` Поток начинается в конце файла и может искать оттуда, хотя и не обратно по тому, что файл уже содержал. Его записи всегда идут до конца, где бы они ни находились. `Seek` поехали; .NET"s" переписывал то, что прикреплял сам поток.

Буфер:

- Чтение и запись проходят через буфер 4096 байт или любой другой размер, который вы проходите. `bufferSize`
  (0 или 1 для всех).
- Чтение или запись больше, чем буфер, пропускает его и идет прямо к файлу.
- Буфер — это собственный байтовый массив потока; буферизация библиотеки C отключена.

Пределы:

- На DOS, UEFI и микроконтроллеры, которые `FileError` Разум всегда `Other`.
- `FileShare` Это принято, но никакая система здесь не обеспечивает его.
- `FileStream.SetLength` Его еще нет.

<a id="memory-from-an-arena"></a>
## Память с арены

Поток имеет два срока службы. Отправляя его смывается буферизованная запись и закрывает файл. Zero, объект потока и его байтовый массив по-прежнему занимают память. Если вы пишете много записей в один и тот же файл, откройте один поток и повторно используйте его.

Для партии короткоживущих потоков приведенный ниже пример измеряет, сколько из 16 КБ арены использует поток с буфером 8 КБ. Нативная временная шашка не может проверить, что происходит. `FileStream` Конструктор.
`AllocateObjectsHere()` позволяет образцу осмотреть арену после
Поток закрывается. Хранилище остается выделенным до тех пор, пока арена не будет сброшена или разрушена.

<!-- sample: samples/Streams.cs arena -->
```csharp
// Inside an arena's AllocateObjectsHere scope a stream, and its
// buffer, come from the arena. Dispose the stream before the arena
// goes: what's still buffered is written then.
Arena arena = Arena.Create(16 * 1024);
nuint before = arena.Used;
unsafe
{
    // SAFETY: the stream is disposed before the arena is destroyed.
    using (arena.AllocateObjectsHere())
    using (var file = new FileStream(Name, FileMode.Create,
        FileAccess.Write, FileShare.None, bufferSize: 8192))
    {
        file.Write("from the arena"u8);
    }
}
nuint used = arena.Used - before; // over 8192: the buffer
unsafe { arena.Destroy(); } // SAFETY: nothing from it is used after this
```

<div class="fs-alt"></div>

<!-- sample: samples/Streams.fs arena -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Inside an arena's object scope a stream, and its buffer, come from the
// arena. Dispose the stream before the arena goes: what's still buffered is
// written then.
let streams = Arena.Create(16un * 1024un)

[<Safety "the stream is disposed before the scope closes">]
let writeFromArena () =
    use _ = streams.AllocateObjectsHere()
    use file =
        new FileStream(
            Name, FileMode.Create, FileAccess.Write, FileShare.None, 8192)
    file.Write(ReadOnlySpan<byte>("from the arena"B))

let before = streams.Used
writeFromArena ()
let used = streams.Used - before // over 8192: the buffer
```

Утилизируйте поток до того, как арена будет сброшена или уничтожена. После этого память потока исчезнет, как и память любого объекта на арене. Поскольку буфер является собственным потоком и ни один код C не удерживает его, неупорядоченный поток только теряет свои неписаные байты; он не может ничего испортить.

<a id="text"></a>
## Текст

`StreamReader` и `StreamWriter` читать и писать тексты по любому `Stream`как в .NET: `ReadLine`,
`ReadToEnd`, `WriteLine`, `AutoFlush`Удалите (или смыть) автора перед тем, как читать то, что он написал:

```csharp no-sample
var stream = new MemoryStream();
using (var writer = new StreamWriter(stream, leaveOpen: true))
    writer.WriteLine("hello");
stream.Position = 0;
using var reader = new StreamReader(stream);
string? line = reader.ReadLine();   // "hello"
```

- Читатель читает только UTF-8 и пропускает отметку заказа UTF-8 в начале.
- Писатель пишет UTF-8 без отметки по умолчанию, как .NETЕсли кодировать, то он пишет в
  кодирование, начиная с отметки кодирования, как на .NET: `Encoding.UTF8` пишет
  байты `EF BB BF` Во-первых, и `Encoding.Unicode` Об этом пишет UTF-16.

Стандартные потоки программы тоже таковы (см. [Стартовые программы](start-programs.md)).

<a id="async-methods"></a>
## Методы асинхронизации

`Stream` иметь .NET's `ReadAsync`, `WriteAsync`, `FlushAsync`, `CopyToAsync`, `ReadExactlyAsync`,
`ReadAtLeastAsync` и `DisposeAsync`Так `await using` код, написанный для .NET Как они работают.
Ждать зависит от потока:

| поток | Как ждет асинхронный звонок |
|---|---|
| `FileStream` | Чтение или запись проходит по другой нити, а другая [волокна](../../concepts/glossary.md#fiber) И задачи выполняются в это время (см.). [Читать и писать файлы](read-and-write-files.md#without-blocking)) |
| `MemoryStream` | Ждать нечего, поэтому они заканчивают сразу |
| Труба - это поток | В волокне ожидание позволяет другим волокнам работать |
| `NetworkStream` | В ожидании ничего не блокируется (см. [Используйте сеть](../network/use-the-network.md#async-methods)) |

Подкласс может переопределить `ReadAsync(Memory<byte>, CancellationToken)` и
`WriteAsync(ReadOnlyMemory<byte>, CancellationToken)` И те, которые действительно ждут.

<a id="between-fibers"></a>
## Между волокнами

`Pipe.AsStream` (см. [Прогоняй зеленые нити](../concurrency/use-fibers.md)) поворачивает трубу между
волокно в a `Stream`Вот, `Read` Он ждет байтов и позволяет другим волокнам работать в то же время.

<a id="what-isnt-here"></a>
## Чего здесь нет

- **`catch` блоки:** Бросок завершает программу, если только
  [`Catch.Run`](../errors/recover-from-errors.md) Он ждет, и это закрывает файлы.
  Они открылись внутри, не выписывая, что их потоки все еще держали. `CanRead`, `CanWrite`
  и `CanSeek`и открывать файлы с `TryOpen`где ожидается провал.
- **`BufferedStream`:** `FileStream` Имеет собственный буфер.
- **`FileStream.SetLength`:** Пока нет.

См. также: [Читать и писать файлы](read-and-write-files.md)и тот
[`Stream`](../../reference/stream.html) Ссылка.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой. `lib/Streams.cs`Для читателей и писателей в `lib/TextStreams.cs`и `samples/Streams.cs` На этой странице приведены все примеры, кроме текстового.
