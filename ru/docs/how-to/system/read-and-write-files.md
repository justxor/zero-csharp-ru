> Машинный перевод · [Оригинал](../../../../docs/how-to/system/read-and-write-files.md)

---
title: Read and write files index: 1
---

<a id="read-and-write-files"></a>
# Читать и писать файлы

Нужно сохранить два сообщения и прочитать их обратно как две отдельные строки. Две легкие ошибки могут испортить результат. Вторая запись может заменить весь файл. Приложение может соединить сообщения в одну строку, если первая не имеет окончания строки.

<a id="a-whole-file-at-once"></a>
## Целый файл сразу

В одном [новый Zero проект](../../get-started/install-with-dotnet.md)заменить `Program.cs` or `Program.fs` С этой программой. `dotnet run` в каталоге, где вы можете создать `messages.txt`. **Каждый из них заменяет этот файл.** Видишь? [Целевые файлы поддержки](#on-each-target).

<!-- sample: sdk/test/fixtures/temporarydocs/Messages.cs write -->
```csharp
using System;

const string Path = "messages.txt";
File.WriteAllText(Path, "naïve café\n");
File.AppendAllText(Path, "snow ☃ and a clef 𝄞\n");
foreach (string line in File.ReadAllLines(Path))
    Console.WriteLine(line);
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Messages.fs write -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
open System

let Name = "messages.txt"
File.WriteAllText(Name, "naïve café\n")
File.AppendAllText(Name, "snow ☃ and a clef 𝄞\n")
for line in File.ReadAllLines(Name) do
    Console.WriteLine(line)
```

Открыть `messages.txt` И сравните это с терминалом. Оба показывают две линии.

```text
naïve café
snow ☃ and a clef 𝄞
```

`WriteAllText` Начинаем запись. `AppendAllText` Добавить второй
Сообщение. Каждое. `\n` Означает окончание линии. `ReadAllLines` Прочитывает весь файл в массив до начала цикла, затем цикл печатает каждую строку.

<details class="lesson">
<summary>Что делать, если вы удалили первый <code>\n</code>?</summary>

Файл по-прежнему содержит оба сообщения. Читателю теперь видна всего одна строка, начиная с `naïve cafésnow`Добавление текста добавляет именно те символы, которые вы предоставляете. Он не вставляет разделитель для вас.

</details>

Для одной строки, включая окончания строки, используйте `ReadAllText`Для оригинальных байтов используйте `ReadAllBytes`. `WriteAllText` и `AppendAllText` Возьмите струну или `ReadOnlySpan<char>`. `WriteAllBytes` принимает `byte[]` или
`ReadOnlySpan<byte>`. `File.Exists` Тесты для файла и `File.Delete`
Удалите его.

Текст читается и пишется как .NET's `File` Делает это:

- Текст UTF-8 на диске и UTF-16 в строке, как и в случае с диском. `Console` и
  [`In`](../../concepts/glossary.md#out-and-in).
- Считывание принимает UTF-8, если файл не начинается с отметки байт-заказа для UTF-16 или UTF-32.
  .NET's `StreamReader` Знак не является частью текста.
- Байты, которые не являются UTF-8, читаются как U+FFFD, заменяющий символ, как они делают с UTF-8. `In`.
- `ReadAllLines` Окончание строки в `\n`, `\r` or `\r\n`.
- Текст пишется как UTF-8 без отметки.

Чтобы понять байты двоичного файла, `BinaryPrimitives` Числа из них в байтовом порядке: `BinaryPrimitives.ReadUInt32LittleEndian(header[4..])` (см.
[Бинарные форматы](../../concepts/what-works.md#binary-formats-hex-and-base64)).

<a id="where-the-strings-and-arrays-live"></a>
## Где живут струны и массивы

Для файла настроек, который вы читаете один раз при запуске, сохраняйте обычный
`ReadAllText` Звонок. Zero струна остается на куче по умолчанию
Чтение файла каждую секунду оставляло новую строку на каждом прочтении.

**Можно ли поместить чтение внутрь `Temporary.Open()`?** Нативный SDK в настоящее время
доклады [`ZERO036`](../memory/temporary-scopes.md#when-the-sdk-refuses-a-scope) для `File.ReadAllText`, `ReadAllLines` и `ReadAllBytes`Даже если вы вернете только длину, то проверяемая не сможет проверить эти звонки, а обычный блок вокруг прочитанного не сможет восстановить результат.

| Что тебе нужно | Как читать его |
|---|---|
| Один файл в стартапе | Используйте все файлы выше. |
| Просто счет или результат поиска из большого файла | [Читать в кусках](#an-open-file) и повторно использовать один буфер. |
| Свежий экземпляр всех строк на каждой перезагрузке | Открыть [объектная область](../memory/run-dotnet-code-in-an-arena.md) для чтения и использования строк. Закройте его перед следующей перезагрузкой. |
| Текст или байты в хранилище, которым вы уже управляете | Перенесите эту арену в `TryReadAllText` or `TryReadAllBytes`Выпустить хранилище после последнего использования. |

Для отдельного расчета текста, который вы уже прочитали, используйте
[временный охват](../../concepts/strings.md#use-a-string-for-one-iteration)
когда SDK может проверить работу. Он восстанавливает новые строки, сделанные во время вычисления. Содержимое входного файла по-прежнему принадлежит абоненту.

<a id="if-the-file-isnt-there"></a>
## Если файл отсутствует

Когда полный файл не работает, он бросает то, что .NET бросок, с .NETСообщения:

| Исключение | Когда |
|---|---|
| `FileNotFoundException` | Файла там нет |
| `DirectoryNotFoundException` | Каталог на пути не существует |
| `UnauthorizedAccessException` | Программа не может использовать файл, или это каталог. |
| `IOException` | что-либо еще |

на родном языке Zero Бросок завершает программу, если только [`Catch.Run`](../errors/recover-from-errors.md) Если достаточно простого "да" или "нет", то `Try` Методы возврата `false` О неудаче. `TryReadAllText` Также возвращается `false` Если арена не может удержать результат.

Предварительный просмотр файла показывает, сколько текста содержит файл. Файл может исчезнуть между перечислением каталога и открытием файла. Возвращение `-1` для неудавшегося чтения, чтобы вы могли отличить его от пустого файла, который имеет длину `0`.

Добавьте этот код в конец первой программы и запустите его снова. Выберите имя для второго файла, которого нет в вашем каталоге.

<!-- sample: sdk/test/fixtures/temporarydocs/Messages.cs read -->
```csharp
static int MessageLength(string path)
{
    Arena arena = Arena.Create(4096);
    int length = File.TryReadAllText(arena, path, out var text)
        ? text.Length
        : -1;
    // SAFETY: only the length leaves this function.
    unsafe { arena.Destroy(); }
    return length;
}

Console.WriteLine(MessageLength(Path));
Console.WriteLine(MessageLength("missing.txt"));
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Messages.fs read -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
[<Safety "Only the length leaves this function">]
let messageLength (path: string) =
    let arena = Arena.Create(4096un)
    let length =
        match File.TryReadAllText(arena, path) with
        | true, text -> text.Length
        | false, _ -> -1
    arena.Destroy()
    length

Console.WriteLine(messageLength Name)
Console.WriteLine(messageLength "missing.txt")
```

После двух сообщений вы должны увидеть еще две строки.

```text
32
-1
```

Почему 32? `Length` Подсчитывает кодовые единицы UTF-16, включая обе новые линии. Музыкальный ключик берет две единицы. Первая линия занимает 11 единиц, включая новую линию, а вторая занимает 21. Удалите первую новую линию из записи и первое число падает до 31.

**Зачем арена для номера?** `TryReadAllText` принимает `Arena`
аргументы в пользу той струны, которую он создает. `Temporary.Open()` возвращает область и не раскрывает арену. Прочитайте длину перед вызовом `Destroy`Звонящий может напечатать это целое число после того, как строка исчезнет.

Для многих файлов вы можете создать арену один раз и
[сбросить](../../concepts/glossary.md#reset-and-destroy) между чтениями.
`TryReadAllBytes` - Вернуть пролет над байтами арены.
`unsafe` потому что пролет может пережить хранение.
[Когда что-то идет не так](#when-something-goes-wrong) Если вам нужно
Узнайте, почему звонок не удался.

<a id="list-a-directory"></a>
## Перечислить каталог

Для файлового пикапа, который должен держать все пути, `Directory.GetFiles` и `GetDirectories` - Списки возвратных массивов. `logs` может включать
`logs/today.txt`Об этом сообщает SDK `ZERO036` Для этих двух
Звонки внутри `Temporary.Open()`.

Если вам нужен только счет, [Пройтись по каталогу один раз](work-with-paths-and-directories.md#list-a-directory) с `Directory.Enumerate`Он использует буфер для каждой записи, читайте имя, прежде чем продвигаться, копируйте только те имена, которые вы хотите сохранить.

<a id="copy-move-and-look-at-a-file"></a>
## Копировать, перемещать и смотреть на файл

В следующих примерах используется отдельный каталог. Начните с файла с именем
`dirs.tmp/notes.txt` содержащий `notes\n` Пустая папка с именем
`dirs.tmp/logs`После двух звонков оригинал и `logs/moved.txt`
Оба должны содержать одинаковые шесть байтов. `copy.txt` - Надо было уходить.

`File.Copy` копирует байты файла, и `File.Move` Перемещает или переименовывает.
Это уже там, если ты не пройдешь `overwrite: true`:

<!-- sample: samples/Directories.cs copy-move -->
```csharp
// Copy and Move refuse to replace a file unless told to overwrite.
File.Copy("dirs.tmp/notes.txt", "dirs.tmp/copy.txt");
File.Move("dirs.tmp/copy.txt", "dirs.tmp/logs/moved.txt");
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs copy-move -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Copy and Move refuse to replace a file unless told to overwrite.
File.Copy("dirs.tmp/notes.txt", "dirs.tmp/copy.txt")
File.Move("dirs.tmp/copy.txt", "dirs.tmp/logs/moved.txt")
```

`Move` Между файловыми системами, где переименование не может идти, он копирует файл и
Затем удаляет оригинал. Перегрузки пролета возвращают `FileError`
([ниже](#when-something-goes-wrong)).

Построить а `FileInfo` Чтобы проверить размер файла или время последней записи:

<!-- sample: samples/Directories.cs info -->
```csharp
var info = new FileInfo("dirs.tmp/notes.txt");
long bytes = info.Length;
DateTime written = info.LastWriteTimeUtc;
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs info -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let info = FileInfo("dirs.tmp/notes.txt")
let bytes = info.Length
let written = info.LastWriteTimeUtc
```

- `Exists` является ложным для отсутствующего файла и читает его `Length` бросать `FileNotFoundException`.
- A `FileInfo` Сохраняет то, что прочитал в первый раз. `Refresh()` Узнать изменения после
  Это.
- Для снимка без выделения объекта, `File.GetInfo(path, out FileStatus status)` возврат
  a `FileError` и заполняет `Length`, `IsDirectory` и `LastWriteUnixMilliseconds`.
- Метаданные, `Copy` и `Move` Работать там, где работают каталоги ()[На каждую цель](#on-each-target)).

<a id="an-open-file"></a>
## Открытый файл

Файл, слишком большой, чтобы читать сразу, читается и записывается по частям.
`File.Create` Вернуть чтение/запись `FileStream` и `File.OpenRead` Только для чтения.
`File.OpenAppend` В конце открывается только запись. `using` in C# or `use` in F# закрываться
Поток и выпишите его буфер; [Используйте потоки](use-streams.md) Показывает как.

Используйте одноразовый тестовый файл. Этот пример перезаписывает `messages.txt` используя `Path` or `Name` из первой программы.

Для легкой ручки пройдите пролет вместо струны. `File` Handle делится открытым файлом с каждой копией. `Read` Заполняет пролет, который вы предоставляете, поэтому большой файл можно читать по частям, не выделяя:

<!-- sample: samples/Files.cs open -->
```csharp
File file = File.Create(Path.AsSpan());
if (!file.IsOpen)
    return;
file.Write("0123456789");
file.Write("abcdef"u8);
Console.WriteLine($"Wrote {file.Length} bytes");

file.Seek(4);
file.Write("--");
unsafe { file.Close(); } // SAFETY: file isn't used after this.

File input = File.OpenRead(Path.AsSpan());
Span<byte> chunk = stackalloc byte[6];
int count;
while ((count = input.Read(chunk)) > 0)
    Console.WriteLine($"{count} bytes at {input.Position - count}");
unsafe { input.Close(); } // SAFETY: input isn't used after this.
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs open -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A file is a handle to close: [<Safety>] says why nothing uses it after.
[<Safety "file isn't used after Close">]
let writeDigits () =
    let file = File.Create(Name.AsSpan())
    if file.IsOpen then
        file.Write("0123456789") |> ignore
        file.Write(ReadOnlySpan<byte>("abcdef"B)) |> ignore
        printfn "Wrote %d bytes" file.Length
        file.Seek(4L) |> ignore
        file.Write("--") |> ignore
        file.Close()

[<Safety "input isn't used after Close">]
let readInChunks () =
    let input = File.OpenRead(Name.AsSpan())
    let chunk: byte[] = Array.zeroCreate 6
    let mutable count = input.Read(Span<byte>(chunk))
    while count > 0 do
        printfn "%d bytes at %d" count (input.Position - int64 count)
        count <- input.Read(Span<byte>(chunk))
    input.Close()

writeDigits ()
readInChunks ()
```

Это отпечатки:

```text
Wrote 16 bytes
6 bytes at 0
6 bytes at 6
4 bytes at 12
```

Файл теперь хранится `0123--6789abcdef`: `Seek` и второй `Write` Написал две цифры на месте.

- `Seek` переход в байтовое положение с самого начала, `Position` где читать или писать следующий
  случается и `Length` Это размер файла.
- `Write` Он принимает байты или текст, который кодируется как UTF-8.
- F# пишет `"abcdef"B` для C#'s `"abcdef"u8`и проходит `&error` где C# пишет `out error`.

Закройте каждый файл, который вы открываете: закрытие записывает то, что буферизовано, и программа может открыть только так много файлов. `Close` is `unsafe` по той же причине `Arena.Reset` Это: каждая копия ручки все еще указывает на закрытый файл. `SAFETY` В комментариях говорится, почему его нельзя использовать после
([Безопасные и безопасные комментарии](../../concepts/glossary.md#unsafe-and-safety-comments)В. F#,
тот `[<Safety "...">]` атрибут на функции говорит об этом, или сборка предупреждает (ZERO007).

<a id="without-blocking"></a>
## Без блокировки

Чтение с медленного диска или сетевого диска блокирует его поток, и с ним каждый
[волокно](../../concepts/glossary.md#fiber) (Волновое волокно является одной из многих функций)
По очереди на одной нити; библиотека `async` Методы асинхронизации не блокируют:

- `File.ReadAllBytesAsync`, `ReadAllTextAsync`, `WriteAllBytesAsync`, `WriteAllTextAsync` и
  `AppendAllTextAsync`
- `FileStream`'s `ReadAsync`, `WriteAsync`, `FlushAsync` и `DisposeAsync`

Попробуйте круглое путешествие в асинхронном методе C# или `task { ... }` in F#В. C#установленный `string name = "tasks.tmp";` и `byte[] data = "0123456789"u8.ToArray();`Оба примера заменяют `tasks.tmp`После прочтения, `back` Вы должны держать десять байтов, которые вы написали.

<!-- sample: samples/Tasks.cs files -->
```csharp
// The write and the read run on another thread; this async
// method waits, and the others run meanwhile.
await File.WriteAllBytesAsync(name, data);
byte[] back = await File.ReadAllBytesAsync(name);
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs files -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The write and the read run on another thread; this task waits, and
// the others run meanwhile.
do! File.WriteAllBytesAsync("tasks.tmp", "0123456789"B)
let! back = File.ReadAllBytesAsync("tasks.tmp")
```

Держите буфер ввода живым до окончания записи.
`Temporary.Open()` должен быть закрыт перед `await`.Байты внутри `back` есть
Для повторных считываний в одном и том же пространстве, используйте `FileStream.ReadAsync` С буфером, который вы держите до тех пор, пока не завершится каждое чтение.

Передача работы в поток ввода/вывода и обратно стоит несколько микросекунд, больше, чем чтение нескольких кэшированных KB. Таким образом, вызовы асинхронизации окупаются большими считываниями и записями, медленными дисками и сетевыми дисками, а блокирующие вызовы остаются быстрее для небольших файлов на локальном диске. `FileStream`Буфер все еще собирает маленькие чтения и записи, и им не нужна нить.

Некоторые вещи отличаются от .NET:

- **Ниток нет.** Там, где нет ниток (DOS, DOS). UEFIмикроконтроллеры, WebAssembly), звонки
  блокировать, как `Read` и `Write` Они делают это, и их задачи выполняются, когда они возвращаются.
- **По одному за раз.** A `FileStream` - Одна операция за раз, другой звонок, или `Dispose`,
  Когда один из них завершает программу.
- **Токены.** Токен проверяется, когда начинается операция. Чтение, которое уже запущено, не может быть
  остановилась.
- **Неудачи.** Файл, который нельзя открыть, бросает `IOException`которые не выполняют задание и
  Завершает программу, если `Catch.Run` Поймать его (см.)
  [Восстановление от ошибок](../errors/recover-from-errors.md#async-code)Открыть с
  `FileStream.TryOpen`или проверить `File.Exists`Где это может произойти.

<a id="when-something-goes-wrong"></a>
## Когда что-то идет не так

Каждый вид звонка сообщает о сбое по-своему:

| Звони. | О неудаче |
|---|---|
| перегрузка струн (`ReadAllText`, `Copy`, ...) | бросок, как [выше](#if-the-file-isnt-there) |
| a `Try` полный список | возвращает ложные |
| `File.Delete` с струной | Успешно, если файл уже утерян и родительский каталог существует. |
| `File.Delete` с пролетом | возвращает ложные данные, когда не может удалить файл |
| a `File` Управляйте, что не может открыть файл | `IsOpen` Ложь, `Read` возвращает 0, `Position` и `Length` Возвращение -1 |

Чтобы узнать, почему, используйте формы, которые возвращают вам `FileError`: `None`, `NotFound`, `AccessDenied`,
`AlreadyExists`, `NotEmpty`, `NotADirectory`, `IsADirectory`, `InvalidPath`, `NoSpace` or `Other`:

<!-- sample: samples/Directories.cs errors -->
```csharp
// OpenRead, Create and OpenAppend can say why they failed.
File file = File.OpenRead("dirs.tmp/none", out FileError error);
// file.IsOpen is false, and error is FileError.NotFound
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs errors -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// OpenRead, Create and OpenAppend can say why they failed.
let mutable error = FileError.None
let missing = File.OpenRead("dirs.tmp/none", &error)
// missing.IsOpen is false, and error is FileError.NotFound
```

- `OpenRead`, `Create` и `OpenAppend` взять `out FileError`.
- `OpenRead` Отказывается от каталога, который в противном случае открыла бы библиотека C. Linux и
  macOS.
- `CreateNew` Создает файл только в том случае, если имя еще не указано, поэтому никакая другая программа не может его создать.
  Между ними.
- `File.Remove` is `Delete` С одной причиной.

<a id="on-each-target"></a>
## На каждую цель

| Цель | Файлы | Справочники | Чем отличается |
|---|---|---|---|
| Linux, macOSAndroid | да | да | |
| iOS симулятор | Да, внутри симулятора | да | |
| Windows | да | да | Пути идут к системе как UTF-16, преобразованной из UTF-8, так что любое имя работает, как на Linux |
| WebAssembly | Только папки гранты Runtime | да | `dotnet run -p:ZeroTarget=wasm` Бегство в бездну с `--dir=.`, текущий каталог. Программа начинается в `/` |
| ДОС | да | no | Названия 8.3: `files.tmp`Нет. `settings.json`Файлы останавливаются на 2 ГБ |
| UEFI | на объем, который был загружен из | no | Пути начинаются в корне этого объема; `/` и `\` Обе работы |
| Pico 2, Uno R4, RISC-V | в КВС или с прикрепленным отладчиком | no | Файлы являются хостами, через [полухостинг](../../concepts/glossary.md#semihosting) |
| Pico 2 - настоящий щит | no | no | Открытие файла не удается |
| Командир X16 | да | да | На SD-карте: сразу четыре файла, асинхронных функций нет. [Постройка для Commander X16](../retro/build-for-cx16.md#files-on-the-disk) |
| C64 | no | no | Программа, которая использует `File` or `Directory` Не удается связать, поэтому вы узнаете в момент сборки |

Программа, созданная для .NET Также есть файлы ().[Что работает где](../../concepts/targets.md#what-works-where)).

Если у цели есть файлы, но нет каталогов (DOS, DOS). UEFI и микроконтроллеры:

- Директории, `File.GetInfo`, `Copy`, `Move` и `FileError` Форм пока нет.
  Программа, которая использует их, все еще строит, каждый вызов не справляется с `FileError`И список не имеет
  Записи.
- `File.Exists` Он говорит, можно ли открыть файл для чтения.
- Система не дает никаких причин для сбоя: файл, который не там бросает
  `FileNotFoundException`Все остальное `IOException`.
- Под ними нет буфера: каждый `Read` or `Write` Это один звонок в DOS, прошивку или
  хост, так что читайте и пишите большими кусочками.

Смотрите также: The [`File` ссылка](../../reference/file.html)и [Прочитать ввод](../text/read-input.md) для стандартного ввода.

<a id="how-it-works"></a>
## Как это работает

`File` Вызовы в библиотеку C `fopen`, `fread`, `fwrite`, `fseeko`, `ftello`, `fclose` и
`remove`Они являются собственными системами Linux, macOS, WindowsAndroid и WebAssemblyБиблиотека
Поставляет их на DOS, UEFI и командир X16, и на микроконтроллерах пиколибка проходит каждый звонок хосту.

Директории, `File.GetInfo`, `Copy`, `Move` и `FileError` Формы требуют больше системы:
`opendir` и `readdir64`, `mkdir`, `rmdir`, `rename`, `stat`, `getcwd` и `chdir`. LinuxЭто
Используется напрямую. macOS, WindowsAndroid и WebAssembly Библиотека переводит, где отличается библиотека C, а на Commander X16 она делает их с KERNAL.

Файл не может ждать по пути розетки, потому что система вызывает файл всегда готов, затем блокирует в чтении. Отсюда поток ввода/вывода для вызовов асинхронизации. Каждый поток, который их использует, получает один поток ввода/вывода, начатый его первым вызовом. Нить ввода/вывода выполняет задания в порядке и, когда они завершены, просыпаться `Fiber.Run` через трубу, которую он опрашивает вместе с розетками.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кэш-памятью.

- Код находится в `lib/File.cs`Беги. `sdk/test/run.sh temporary_docs` Для двух
  Примеры сообщений. `samples/Files.cs` для файловых ручек и `samples/Directories.cs`
  для копирования, перемещения, информации и ошибок.
- Функции C происходят от `dos/runtime.c`, `efi/machine.c` и `cx16/runtime.c` на DOS, UEFI
  и командир X16, на микроконтроллерах, через которые проходит пиколибк `arm/semihost.c` в
  Программа, созданная для настоящего Пико 2 (`arm/rp2350.c`) не имеет файлов.
- `mac/runtime.c`, `win/runtime.c`, `android/runtime.c` и `wasm/runtime.c` переводить
  функции каталогов, в которых их библиотека C отличается; `win/runtime.c` Также преобразует пути в
  UTF-16.
- `./run.sh --wasm` Бегство в бездну с `--dir=.`Как `dotnet run` Правда.
