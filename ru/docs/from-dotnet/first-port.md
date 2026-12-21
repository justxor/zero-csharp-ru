> Машинный перевод · [Оригинал](../../../docs/from-dotnet/first-port.md)

---
title: Your first port index: 2
---

<a id="your-first-port"></a>
# Ваш первый порт

Счетчик слов читает файл, печатает три наиболее распространенных слова и выходы. .NETСколько изменений, когда вы компилируете его для нулевого режима?

| Запускай программу | Что меняется в C# и F# |
|---|---|
| В файле, который существует | Сохранить код подсчета и сортировки. |
| Тысячу раз в одном процессе | Повторно использовать отчет. Сделайте каждую персонализированную копию в виде [временный охват](../how-to/memory/temporary-scopes.md). |
| На недостающий файл | Восстановить явно, чтобы программа могла продолжать работать. |

Выберите язык в любом примере, чтобы переключить всю страницу.
[FirstPort.cs](https://github.com/OnurGumus/zero-csharp/blob/master/samples/FirstPort.cs) и
[FirstPort.fs](https://github.com/OnurGumus/zero-csharp/blob/master/samples/FirstPort.fs).
Оба пишут один и тот же тестовый файл и проверяют общую длину персонализированных копий.
[нулевой проект](../get-started/install-with-dotnet.md) Заменить файл программы на
Соответствующий образец.

```bash
dotnet new zero -o Words
```

<div class="fs-alt" data-format="bash"></div>

```bash
dotnet new zero -lang F# -o Words
```

Использовать Zero SDK 0.27.0 или более поздний. `dotnet run` в новой директории.

<a id="step-1-build-the-net-code"></a>
## Шаг 1: Создайте .NET код

Обе версии читают весь файл, разбивают его на слова и подсчитывают ключи строчки в словаре. `TryGetValue` Дает ноль за предыдущий счет. F# может принимать обратную стоимость и `out` аргумент в качестве пары.

<!-- sample: samples/FirstPort.cs count -->
```csharp
static readonly char[] s_separators = { ' ', '\n', '\r', ',', '.' };

static Dictionary<string, int> CountWords(string path)
{
    string text = File.ReadAllText(path);
    var counts = new Dictionary<string, int>();
    foreach (string word in text.Split(s_separators,
                 StringSplitOptions.RemoveEmptyEntries))
    {
        string key = word.ToLowerInvariant();
        counts.TryGetValue(key, out int n);
        counts[key] = n + 1;
    }
    return counts;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/FirstPort.fs count -->
```fsharp no-check reason="the first_port SDK test builds and runs this program"
let separators = [| ' '; '\n'; '\r'; ','; '.' |]

let countWords (path: string) =
    let text = File.ReadAllText path
    let counts = Dictionary<string, int>()
    for word in text.Split(separators, StringSplitOptions.RemoveEmptyEntries) do
        let key = word.ToLowerInvariant()
        let _, n = counts.TryGetValue key
        counts[key] <- n + 1
    counts
```

Сортировать по нисходящему счету, затем по слову разорвать связи. C# LINQ (SDK 0.22.0 или более поздний). F# сортирует по паре с отрицательным счетом, затем берет максимум `top` входы с `Seq.truncate`.

<!-- sample: samples/FirstPort.cs report -->
```csharp
static string Report(string path, int top)
{
    Dictionary<string, int> counts = CountWords(path);
    var common = counts.OrderByDescending(p => p.Value)
                       .ThenBy(p => p.Key, StringComparer.Ordinal)
                       .Take(top);

    string report = $"{counts.Count} different words in {path}\n";
    foreach (var (word, n) in common)
        report += $"  {word,-5} {n,2}\n";
    return report;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/FirstPort.fs report -->
```fsharp no-check reason="the first_port SDK test builds and runs this program"
let report path top =
    let counts = countWords path
    let common =
        counts
        |> Seq.sortBy (fun p -> -p.Value, p.Key)
        |> Seq.truncate top

    let mutable text = sprintf "%d different words in %s\n" counts.Count path
    for p in common do
        text <- text + sprintf "  %-5s %2d\n" p.Key p.Value
    text
```

Две версии содержат один и тот же текст, включая порядок связанных слов.

<!-- sample: samples/FirstPort.cs run-once -->
```csharp
Console.Write(Report(Notes, 3));
```

<div class="fs-alt"></div>

<!-- sample: samples/FirstPort.fs run-once -->
```fsharp no-check reason="the first_port SDK test builds and runs this program"
Console.Write(report notes 3)
```

```text
8 different words in notes.tmp
  the    5
  on     2
  sat    2
```

<a id="what-stays-in-memory"></a>
### Что остается в памяти?

В нулевом режиме входной текст, слова, словарь, отсортированные записи и отчет остаются выделенными до выхода. Это включает объекты, созданные внутри LINQ или `Seq`Один звонок в C# Образец листьев о
3,5 КБ на кучу. F# Реализация выделяет разную сумму.

Для этой программы с одним выстрелом операционная система восстанавливает память на выходе. Оставьте код в покое.

<a id="step-2-free-each-round"></a>
## Шаг 2: свободный каждый раунд

Представьте, что вы отправляете один и тот же отчет 1000 читателям. Каждая копия начинается с приветствия. Чтобы проверить, сколько текста мы бы отправили, нам нужно только **длина** Мы можем оставить слово "счетчик" как есть?

<a id="find-the-repeated-allocation"></a>
### Найдите повторяющиеся распределения

Образец готовит один 64-характерный отчет и чередует два приветствия в одном из двух вариантов. `headings`, `"For Ann\n"` и `"For Ben\n"`Каждый добавляет восемь символов. Первый аргумент устанавливает `copies` как для петлей, так и для по умолчанию до 1000. F# Звонящий передает отчет как `text`.

<!-- sample: samples/FirstPort.cs loop-leaks -->
```csharp
long before = GC.GetTotalAllocatedBytes(true);
int length = 0;
for (int i = 0; i < copies; i++)
{
    string copy = headings[i % 2] + report;
    length += copy.Length;
}
long grew = GC.GetTotalAllocatedBytes(true) - before;
string growth = grew > 0 ? "every round" : "0";
Console.WriteLine($"{copies} reports: the heap grew {growth}");
```

<div class="fs-alt"></div>

<!-- sample: samples/FirstPort.fs loop-leaks -->
```fsharp no-check reason="The first_port SDK test builds and runs both programs"
let headings = [| "For Ann\n"; "For Ben\n" |]

let repeat copies (text: string) =
    let before = GC.GetTotalAllocatedBytes(true)
    let mutable length = 0
    for i in 0 .. copies - 1 do
        let copy = headings[i % 2] + text
        length <- length + copy.Length
    let grew = GC.GetTotalAllocatedBytes(true) - before
    let growth = if grew > 0L then "every round" else "0"
    printfn "%d reports: the heap grew %s" copies growth
    length
```

```text
1000 reports: the heap grew every round
```

The `true` Аргументы спрашивают .NET Если считать точно, то по умолчанию можно пропустить распределение, когда вы запустите цикл только один раз.

на родном Zero, `GC.GetTotalAllocatedBytes(true)` Каждый конкатенат создает новую строку, локальная переменная исчезает в конце итерации, но хранилище строки остается выделенным.

<a id="put-the-copy-in-a-temporary-scope"></a>
### Поместите копию во временный объем

Держите доклад, приветствия и бегите на улицу.
[`Temporary.Open()`](../how-to/memory/temporary-scopes.md) Только раньше
Образец запускает второй цикл после первого, чтобы вы могли сравнить результаты. Zero SDK 0.27.0 или более поздней версии.

<!-- sample: samples/FirstPort.cs loop-scope -->
```csharp
long before = GC.GetTotalAllocatedBytes(true);
int length = 0;
for (int i = 0; i < copies; i++)
{
    string heading = headings[i % 2];
    using var scope = Temporary.Open();
    string copy = heading + report;
    length += copy.Length;
}
long grew = GC.GetTotalAllocatedBytes(true) - before;
Console.WriteLine(
    $"{copies} reports in a scope: the heap grew {grew}");
```

<div class="fs-alt"></div>

<!-- sample: samples/FirstPort.fs loop-scope -->
```fsharp no-check reason="The first_port SDK test builds and runs both programs"
let repeatScoped copies (text: string) =
    let before = GC.GetTotalAllocatedBytes(true)
    let mutable length = 0
    for i in 0 .. copies - 1 do
        let heading = headings[i % 2]
        use scope = Temporary.Open()
        let copy = heading + text
        length <- length + copy.Length
    let grew = GC.GetTotalAllocatedBytes(true) - before
    printfn "%d reports in a scope: the heap grew %d" copies grew
    length
```

```text
1000 reports in a scope: the heap grew 0
```

Оба петли складываются в **72 000 персонажей**Второй цикл все еще делает
1000 струн. Каждая `using` or `use` заканчивается в нижней части корпуса петли,
Таким образом, следующая итерация может повторно использовать пространство предыдущей копии.

```text
Shared input     report, headings ---------------------------------->
Iteration 1      [For Ann + report] -> 72    close
Iteration 2                                  [For Ben + report] -> 72    close
Running total                          72                         144
```

**Зачем закрывать область каждый раз?** двигаться `Temporary.Open()` перед
это C# SDK заставляет нативную ветвь SDK отклонять петлю с помощью `ZERO036` До запуска программы. Представьте себе один размах вокруг цикла как сравнение на всю жизнь. Он будет сохранять все копии до конца, даже если обычный счетчик кучи останется на нуле.

Чтобы попробовать большую партию, держите область внутри петли и бегите.
`dotnet run -c Release -- 2000`Обе петли теперь проверяют на 144 000
персонажи. [Сравните отчеты о распределении](port-a-dotnet-program.md#step-5-measure) посмотреть, какие ассигнования растут вместе с пакетом.

Родной SDK проверяет, что временная ссылка не может пережить область. Сохранение копии в статическом поле вызовет `ZERO035`Попытка поместить весь файл считыватель и счетчик слов внутрь приведет к
`ZERO036`Проверка не может отслеживать все эти звонки.
Если каждая итерация читает отдельный файл, то измеряйте, что работает отдельно. Эта область восстанавливает только персонализированную копию.

На шее .NET Цель ГК по-прежнему владеет строками и счетчик включает их выделения. Сравните память на нативной цели.

<a id="step-3-recover-with-catchrun"></a>
## Шаг 3: Восстановление с помощью Catch.Run

On .NET Исходный код обрабатывает отсутствующий файл с `try/catch` or `try/with`.

<!-- sample: samples/FirstPort.cs try-catch -->
```csharp
try
{
    Console.Write(Report(Missing, 3));
}
catch (FileNotFoundException)
{
    Console.WriteLine($"no report: {Missing} isn't there");
}
```

<div class="fs-alt"></div>

<!-- sample: samples/FirstPort.fs try-catch -->
```fsharp no-check reason="the first_port SDK test builds and runs this program"
try
    Console.Write(report missing 3)
with :? FileNotFoundException ->
    printfn "no report: %s isn't there" missing
```

Родная программа поднимает тот же `FileNotFoundException`Но пропускает оба типа синхронного обработчика. Пробейте оригинальный путь с помощью `dotnet run -- try`.Народный процесс прекращается. Вот часть C# След.

```text
Unhandled exception: Could not find file '/w/missing.tmp'.
   at BflatLib_File__OpenToRead +0x90
   at BflatLib_File__ReadWhole +0x28
   at BflatLib_File__ReadAllText +0x1c
   at FirstPort_FirstPortSample_Program__CountWords +0x30
   ...
```

Использовать `Catch.Run` На обоих языках обратный звонок завершается, давая `null`Или бросает, давая исключение, чтобы соответствовать. Обработать только недостающий файл и передать другие сбои.

<!-- sample: samples/FirstPort.cs catch-run -->
```csharp
Exception? error = Catch.Run(static () =>
    Console.Write(Report(Missing, 3)));
if (error is FileNotFoundException)
    Console.WriteLine($"no report: {Missing} isn't there");
else if (error != null)
    throw error;   // not the failure we expected: pass it on
```

<div class="fs-alt"></div>

<!-- sample: samples/FirstPort.fs catch-run -->
```fsharp no-check reason="the first_port SDK test builds and runs this program"
match Catch.Run(fun () -> Console.Write(report missing 3)) with
| null -> ()
| :? FileNotFoundException -> printfn "no report: %s isn't there" missing
| error -> raise error
```

```text
no report: missing.tmp isn't there
```

Образец использует `Catch.Run` Потому что тот же источник также строит с `ZeroDotnetTypes=Net`На родном языке F# Вы можете использовать [`Catch.result`](../how-to/errors/recover-from-errors.md#in-f) чтобы получить `Result`Этот помощник живет в библиотеке нулевых печатных плат. За ожидаемую ошибку, которую вы контролируете, возвращаясь `Result` Вы работаете в обоих зданиях.

Бросок прыжков назад к `Catch.Run`Вмешательство `finally` блоки и `using` or `use` Утилизация пропущена, очистка должна быть после `Catch.Run`Файлы и розетки, открытые внутри, закрыты `Catch.Run`Внутри F# `async { }` и `task { }`Строители руля `try/with` самих себя.
[Восстановление от ошибок](../how-to/errors/recover-from-errors.md) охватывает эти случаи.

<a id="next"></a>
## Следующий

- [Порт .NET программа](port-a-dotnet-program.md)• большая программа, перемещаемая по одному компоненту в
  время, с NativeAOT Сначала.
- [Что использовать вместо](what-to-use-instead.md)Все, что вы знаете из .NETи что
  Собирает, но ведет себя по-другому.
- [Попробуйте другой временный](../how-to/memory/temporary-scopes.md) Список вместо строки.
