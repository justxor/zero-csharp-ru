> Машинный перевод · [Оригинал](../../../docs/from-dotnet/port-a-dotnet-program.md)

---
title: Port a .NET program index: 3
---

<a id="port-a-net-program"></a>
# Порт .NET программа

У тебя есть C# or F# Программа, которая работает на .NETИ вы хотите, чтобы он ворвался
[нулевой режим](../concepts/zero-mode.md): как один нативный файл, без .NET Время выполнения.
Три вещи меняются: ничто не освобождает объекты для вас, `catch` блоки не работают, и звонки на `System.Reflection` Большинство работ в порту - это поиск мест, где это важно.

Эта страница проходит через порт одной небольшой программы, в порядке решения задач:

1. Заставить проект строить,
2. Заменить то, чего не существует
3. Обработка ошибок без ошибок `catch`,
4. Остановите утечку там, где она имеет значение,
5. мера.

После этого появляются ошибки сборки, которые вы, скорее всего, увидите, и способ портировать большее приложение по одной части за раз, пока оно продолжает работать. .NET.

Прежде чем начать, [Проверить совместимость](check-compatibility.md) Он дает вам список файлов, которые требуют внимания, не касаясь проекта. [Ваш первый порт](first-port.md) Взгляд на одну и ту же программу со стороны кода, с более подробной информацией о том, почему каждое изменение работает.

<a id="the-program"></a>
## Программа

Счетчик слов читает текстовый файл, подсчитывает слова в `Dictionary` и напечатает три наиболее распространенных. Это обычное дело. .NET Ничего в нем не было написано для нулевого режима.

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

Если файл отсутствует, то .NET Версия сообщает об этом и продолжает:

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

Полные программы являются
[FirstPort.cs](https://github.com/OnurGumus/zero-csharp/blob/master/samples/FirstPort.cs) и
[FirstPort.fs](https://github.com/OnurGumus/zero-csharp/blob/master/samples/FirstPort.fs).

<a id="step-1-make-the-project-build"></a>
## Шаг 1: Создайте проект

Файл проекта программы является обычным .NET один:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

<div class="fs-alt" data-format="xml"></div>

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <Compile Include="Program.fs" />
  </ItemGroup>
</Project>
```

Программа нулевых построена [SDK](../concepts/glossary.md#the-sdk), `ZeroCSharp.Sdk`, a NuGet пакет, который проект называет именами в первой строке. `Microsoft.NET.Sdk` to
`ZeroCSharp.Sdk/0.27.0` и бегать `dotnet build`Строение останавливается сразу:

```text
error ZERO001: A zero project's target framework is the SDK's (zero03); remove
TargetFramework from the project (it is 'net10.0'). To build for .NET as well,
use ZeroTargets (with dotnet) or TargetFrameworks zero03;net11.0.
```

SDK устанавливает саму структуру, чтобы [`zero03`](../concepts/glossary.md#zero03)Удалить
`TargetFramework`Удалить `ImplicitUsings` Ноль проекта не имеет ни одного .NETглобальный
`using` строки, поэтому каждый файл именует свои пространства имен в верхней части, как `FirstPort.cs` Правда.

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
</Project>
```

<div class="fs-alt" data-format="xml"></div>

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <Compile Include="Program.fs" />
  </ItemGroup>
</Project>
```

A C# Проект подбирает свой `*.cs` Файлы по умолчанию. F# Проект сохраняет свою `Compile` Список, в порядке зависимости с последней точкой входа.
`dotnet run` Создать программу в `bin/Debug/zero03/` и запускает его:

```text
8 different words in notes.tmp
  the    5
  on     2
  sat    2
```

Выход такой же, как и на .NET, в том числе порядок связанных слов. SDK нуждается в
.NET SDK 10.0.400 или новее. С более старой сборка останавливается с ZERO014, где указано, где
Чтобы получить новый ([Ваша первая программа](../get-started/install-with-dotnet.md)).

<a id="step-2-replace-what-doesnt-exist"></a>
## Шаг 2: Замените то, чего не существует

Слово «счетчик» не изменяется: `Dictionary`, `File.ReadAllText`, `string.Split`, LINQ и струнная интерполяция - все в библиотеке (LINQ от SDK 0.22.0 on). Многим программам не так повезло. Библиотека имеет общие `System` Типы, но не все .NET.

Недостающий API - это обычная ошибка компиляции. `typeof(int).GetProperties()` ни `Environment.WorkingSet` Существует в нулевом режиме, поэтому строка, которая использует один, не компилирует:
`Environment.WorkingSet` CS0117: «Член не найден».

Что делать, зависит от того, чего не хватает:

| Пропавший | Сделай это. |
|---|---|
| A .NET API, например, `Thread` or `HttpClient` | Посмотри на это. [Что использовать вместо](what-to-use-instead.md)Большинство из них имеют замену под тем же или похожим названием. |
| `Type.GetProperties`, `Activator.CreateInstance` | Для выбранных типов, использование [`Reflect.GetProperties<T>()` or `Reflect.GetConstructors<T>()`](../how-to/libraries/use-reflection.md). |
| `Emit`, `dynamic` | Напишите призывы или дайте [генератор источника](../how-to/libraries/generate-code-at-build-time.md) Пишите их в момент строительства. |
| ДЖОН через отражение | Используйте [Созданный контекст](../how-to/text/serialize-json.md)или явно выраженный F# Кодеры и декодеры. |
| F# `%A` | Печатайте поля с явными форматами, напрямую сопоставляйте записи и союзы. |
| Тип из a NuGet пакет или другой проект | Убедитесь, что у пакета или проекта есть `zero03` Если нет, то и этот компонент тоже портировать. |

F# Программы компилируются с меньшим FSharp.Core, который поставляется с SDK.
[F# руководство](../how-to/fsharp/write-fsharp.md) Перечислите модули, которые у него есть.

Более крупная программа может найти наибольшее отражение перед переключением SDK, публикуя с помощью SDK. NativeAOT Первое: см. [Опубликовать с NativeAOT первый](#publish-with-nativeaot-first) ниже.

<a id="step-3-handle-errors-without-catch"></a>
## Шаг 3: Устранение ошибок без улова

Программа создает и печатает нужный отчет. Теперь дайте ему недостающий файл. Запустите `try` Путь с `dotnet run -- try`Вперед. .NET тот `catch` Вместо этого программа останавливается. Вот начало программы. C# След:

```text
Unhandled exception: Could not find file '/w/missing.tmp'.
   at BflatLib_File__OpenToRead +0x90
   ...
```

То же самое `FileNotFoundException` выкинут, но в нулевом режиме `catch` Блок никогда не работает, и не работает синхронно. F# `try`/`with`Бросок завершает программу, если только
[`Catch.Run`](../concepts/glossary.md#catch.run) Он ждет этого. `Catch.Run` бежит
функция и возвращает то, что он бросил, в качестве значения или `null` Если ничего не было брошено, сопоставьте неудачу, которую вы ожидаете, и передайте другим:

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

`Catch.Run` Это для неудач, которые вы не контролируете, таких как I/O. За ошибку, которую вы ожидаете, вернитесь.
вместо того, чтобы его выбросить: `Try…` метод или значение ошибки в C#, a `Result` or `option` in F#Работает то же самое в нулевом режиме и на .NET.

Что еще меняется при броске:

- `finally` блоки и `using`/`use` между бросками и `Catch.Run` Пропущены.
  Очистка, которая должна после `Catch.Run`Файлы и розетки, открытые внутри, закрыты
  `Catch.Run`.
- Внутри F# `task { }`, `backgroundTask { }` и `async { }`Строители руля `try`/`with`
  самих себя.
- на родном языке F#, `Catch.result` дает `Result`Не существует, когда код также создан для
  .NET с `ZeroDotnetTypes=Net` (см. [ниже](#move-one-component-into-a-zero-library)), так
  Общий код использует `Catch.Run`.

[Восстановление от ошибок](../how-to/errors/recover-from-errors.md) Покрывает все остальное.

<a id="step-4-stop-the-leaks-where-they-matter"></a>
## Шаг 4: остановите утечки там, где они имеют значение

Если программа напечатает отчет один раз и выйдет, сохраните исходный код. Теперь предположим, что ему нужна персонализированная копия для каждого читателя. Файл не изменился. Подсчитайте и сортируйте слова один раз, а затем повторно используйте этот отчет.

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

Родной SDK проверяет, что временная ссылка не может пережить область. Сохранение копии в статическом поле вызовет `ZERO035`Попытка поместить весь файл считыватель и счетчик слов внутрь приведет к
`ZERO036`Проверка не может отслеживать все эти звонки.
Если каждая итерация читает отдельный файл, то измеряйте, что работает отдельно. Эта область восстанавливает только персонализированную копию.

На шее .NET Цель ГК по-прежнему владеет строками и счетчик включает их выделения. Сравните память на нативной цели.

<a id="step-5-measure"></a>
## Шаг 5: Мера

Пробежать полный C# or F# образец на нативную цель. Передайте счет копий после `--`Последняя команда пропускает незавершенную петлю, сохраняя общий отчет, приветствия и проверку длины.

```bash
dotnet run -c Release -p:ZeroAllocationReport=true -- 1000
dotnet run -c Release -p:ZeroAllocationReport=true -- 2000
dotnet run -c Release -p:ZeroAllocationReport=true -- 2000 scoped-only
```

Каждый цикл проверяет 72 символа на копию, поэтому удвоение партии увеличивает ожидаемую общую сумму с 72 000 до 144 000.
[Отчет о распределении](../how-to/memory/find-memory-leaks.md#objects-that-pile-up-on-the-heap),
Найти конкатенацию строк в первом цикле. Количество ее выделений должно удвоиться с 1000 до 2000, затем исчезнуть в прогоне только в масштабе. Словарь, построенный один раз для общего отчета, должен оставаться одинакового размера во всех трех прогонах.

Проверяйте нативную программу на цели, которые вы планируете отправить. Включите недостающий файл, достаточно итераций, чтобы показать рост и звонки через границы библиотеки.

Если метод должен работать на существующем хранилище, пометьте его.
[`[NoAlloc]`](../how-to/memory/check-a-method-never-allocates.md).
Настройка с нулевым режимом может предупредить о возможном распределении даже на пути, который пропустил ваш тест. Сохраните настройку области действия в вызывающем и измерьте этот вызывающий объект отдельно. Объект, выделенный в области, по-прежнему считается для `[NoAlloc]`.

<a id="build-errors"></a>
## Построить ошибки

| Ты видишь это | Это значит | Сделай это. |
|---|---|---|
| 001 приблизительно `TargetFramework` | SDK устанавливает рамки (...)`zero03`) себя. | Удалить `TargetFramework`Чтобы построить для .NET Также, см. [Строить для .NET](../how-to/platforms/build-for-dotnet.md). |
| 001 приблизительно `TargetFrameworks` | Фреймворки нулевого проекта `zero03` и .NET 11 или более. | Удалить старших .NET Феймворки из списка. |
| Зеро014 | The .NET SDK старше 10.0.400. | Установить новый .NET SDK; сообщение говорит, как. |
| CS0246 или CS0234: не найдено пространство типа или имени | A `using` строка отсутствует (проект с нулевым значением не имеет неявных применений), или тип отсутствует в библиотеке. | Добавить `using`Если этого типа не существует, см. [Что использовать вместо](what-to-use-instead.md). |
| CS0117 или CS1061: член не найден | Тип существует, но не этот член.`GetProperties`- заканчивается здесь. | Видишь? [Шаг 2](#step-2-replace-what-doesnt-exist). |
| F# FS0039 | Имя не определено: часто модуль меньшего размера FSharp.Core не имеет. | Видишь? [F# руководство](../how-to/fsharp/write-fsharp.md). |
| CS9360, CS9362 | Классика `unsafe` код: операция указателя или `unsafe` Используется вне `unsafe { }` Блок. | Проверь время жизни или инвариант указателя. `unsafe` блок с а `// SAFETY:` Комментарий. |
| CS9389 | An `extern` В декларации не говорится, безопасно ли ее называть. | Запомни. `safe extern` or `unsafe extern` в соответствии с его контрактом. |
| CS9377 | `unsafe` На тип не влияет в соответствии с этими правилами. | Убери его. `unsafe { }` вокруг линий, которые используют указатели. |
| F# Зеро007 | Звонок небезопасному члену без заявленной гарантии. | Объясните гарантию на функцию вызова с помощью `[<Safety "why">]`или передать обязанность своему абоненту `[<RequiresUnsafe>]`. |
| Зеро016 | The .NET Строительство не может продолжаться: проекты, построенные в разных условиях `ZeroDotnetTypes` Режимы, a C# Библиотека без библиотеки `ZeroDotnetTypes=Net`, a .NET SDK старше 11.0.100 или сборка на WindowsВ сообщении сказано, что. | Использовать `ZeroDotnetTypes=Net` В каждом проекте. Постройте .NET наполовину macOS or Linux с помощью .NET 11 SDK. |
| Зеро030 | `-r` or `RuntimeIdentifier` Это было дано. | Выберите цель с `-p:ZeroTarget=linux-x64` и так далее. |

Ошибки CS93xx являются C#Обновленные правила безопасности памяти, которые включает SDK.
[Правила безопасности памяти](../concepts/safety-rules.md#errors-from-classic-unsafe-code) объяснять
каждого. [Ноль предупреждений](../concepts/glossary.md#zero-warnings) Это сообщения SDK, в каждом из которых говорится, что он нашел и что делать.

<a id="a-larger-application-one-component-at-a-time"></a>
## Более крупное приложение, один компонент за один раз

Более крупное приложение не может перестать работать, пока вы портируете его. .NET и перемещать его по одному компоненту за раз. Начните с компонента, который можно запустить на обоих. Например, парсер должен принимать одни и те же входы и отклонять одни и те же дефектные в обеих сборках.

Сначала опубликуйте заявку с NativeAOT чтобы найти отражение и код, сгенерированный во время выполнения. Затем переместить один компонент в библиотеку, которая строит как для нулевого режима, так и для
.NETПриложение продолжает работать .NET Пока не перенесешь точку входа.

```text
  .NET program            the program as it is
       |  PublishAot: replace reflection and run-time code
       v
  NativeAOT program       still uses .NET's library and GC
       |  move a component to a library that targets zero03 and net11.0
       |  the program references it and keeps running on .NET
       v
  NativeAOT program       + zero libraries, each also checked natively
  using zero libraries
       |  move the entry point to a zero project
       v
  zero program            native on your targets, also builds for .NET
```

Каждый шаг дает вам программу, которую вы можете протестировать и выполнить. C# приложение с a C# библиотека или F# с приложением к F# Библиотека. Вы также можете смешивать языки. Справка проекта всегда называет файл проекта **библиотека**.

Этот рецепт нуждается .NET 11 или более поздней версии. `net11.0` Половина каждой библиотеки и здание, которое половина нуждается в библиотеке. .NET SDK 11.0.100 или новее. Постройте обе половины на macOS or Linux. Windows Это нативная цель, но SDK пока не может построить ее. .NET Половину (ZERO016).

<a id="publish-with-nativeaot-first"></a>
### Опубликовать с NativeAOT первый

Настройка `PublishAot` в заявке на `.csproj` or `.fsproj`Опубликовать и запустить полученный исполняемый файл. Пути ниже предполагают Apple Silicon. Linux использовать `linux-x64` or `linux-arm64` вместо `osx-arm64`.

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
</PropertyGroup>
```

```bash
dotnet publish -c Release
bin/Release/net11.0/osx-arm64/publish/MyApp
```

Используйте предупреждения об отделке (IL2xxx), чтобы найти отражение, которое зависит от членов сборки, которые могут быть удалены. Предупреждения AOT (IL3xxx) могут указывать на код, генерируемый во время выполнения. Замените генерацию динамического кода явными функциями. Для JSON используйте
[Созданный контекст](../how-to/text/serialize-json.md) или явно F# Кодеры и декодеры.

Упражняйтесь в опубликованной двоичной системе с помощью ваших тестов: `dotnet run` Обычно используется управляемая сборка. NativeAOT Публикация может оставить отражение в том, что NativeAOT может быть решена, например,
`typeof(Order).GetProperties()` in C# or `typeof<Order>.GetProperties()` in F#. Zero режим
У него нет списка участников среды выполнения. Значение нуля найдет эти вызовы.

<a id="move-one-component-into-a-zero-library"></a>
### Переместить один компонент в нулевую библиотеку

Переместите выбранные файлы из приложения в каталог братьев и сестер, называемый `Engine`Создать `Engine.csproj` or `Engine.fsproj` Вон там. F# Например, `Parser.fs` использует типы из `Model.fs`Настройте оба имени на файлы, которые вы переместили, и удалите их старые. `Compile` Записи из приложения.

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Library</OutputType>
    <TargetFrameworks>$(ZeroFramework);net11.0</TargetFrameworks>
    <ZeroDotnetTypes>Net</ZeroDotnetTypes>
  </PropertyGroup>
</Project>
```

<div class="fs-alt" data-format="xml"></div>

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Library</OutputType>
    <TargetFrameworks>$(ZeroFramework);net11.0</TargetFrameworks>
    <ZeroDotnetTypes>Net</ZeroDotnetTypes>
  </PropertyGroup>
  <ItemGroup>
    <Compile Include="Model.fs" />
    <Compile Include="Parser.fs" />
  </ItemGroup>
</Project>
```

`TargetFrameworks` Библиотека строится дважды: один раз для нулевого режима и один раз для нулевого режима. .NET 11.
[`ZeroDotnetTypes`](../concepts/glossary.md#zerodotnettypes) Выберите, что .NET Половина построена
С этим. `Net` использует .NETсобственный `Task`, ручьи и розетки, так что любые .NET применение, C# or F#- Можно использовать. .NET, F# использует стандартные FSharp.Core конструкторы. F# код, использовать
`use scope = Temporary.Open()` и `Catch.Run`- Вон там. `temporary { }`
строителя и `Catch.result` не доступны с `Net`Видишь?
[Строить для .NET](../how-to/platforms/build-for-dotnet.md#libraries).

Сохраните SDK приложения, `net11.0` и `PublishAot`Добавьте ссылку на его файл проекта.

```xml
<ItemGroup>
  <ProjectReference Include="../Engine/Engine.csproj" />
</ItemGroup>
```

<div class="fs-alt" data-format="xml"></div>

```xml
<ItemGroup>
  <ProjectReference Include="../Engine/Engine.fsproj" />
</ItemGroup>
```

Создание приложения выбирает только `net11.0`Из каталога, содержащего оба проекта, построить библиотеку непосредственно, чтобы проверить ее. `zero03` И половина тоже.

```bash
dotnet build Engine
```

Ошибки, которые вы получаете, — это те, которые [Построить ошибки](#build-errors)Затем тестируют случаи отказа и повторяют вызовы: оба могут компилироваться и все же вести себя по-разному, как на шагах 3 и 4 выше.

<a id="check-each-component-natively"></a>
### Проверьте каждый компонент нативно

Создать проект под названием `EngineCheck`В. `Program.cs` or `Program.fs`, вызов компонента с теми же входами, что и тесты приложения. Печать результата и сделать выход программы с ненулевым кодом при сбое проверки. Используйте следующий файл проекта.

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroTargets>osx-arm64;dotnet</ZeroTargets>
    <ZeroDotnetTypes>Net</ZeroDotnetTypes>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Engine/Engine.csproj" />
  </ItemGroup>
</Project>
```

<div class="fs-alt" data-format="xml"></div>

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroTargets>osx-arm64;dotnet</ZeroTargets>
    <ZeroDotnetTypes>Net</ZeroDotnetTypes>
  </PropertyGroup>
  <ItemGroup>
    <Compile Include="Program.fs" />
    <ProjectReference Include="../Engine/Engine.fsproj" />
  </ItemGroup>
</Project>
```

`ZeroTargets` строит программу для каждой цели в списке в одном `dotnet build`. `dotnet`
В списке есть та же программа, построенная как обычная. .NET программа
([Строить для .NET](../how-to/platforms/build-for-dotnet.md)От самого `EngineCheck`
каталог, построить один раз и запустить оба вывода.

```bash
dotnet build
bin/Debug/zero03/osx-arm64/EngineCheck
dotnet bin/Debug/net11.0/EngineCheck.dll
```

Они должны напечатать то же самое. Linuxиспользовать `linux-x64` or `linux-arm64` вместо
`osx-arm64`.Нативный бег - это тот, который показывает утечки и пропущенные `catch` блоки, так [измерять](#step-5-measure)Если программа имеет
Тесты, они могут называть компонент в этом проекте таким же образом.

Затем переместить следующий компонент. Компонент, который вызывает один уже перемещённый, ссылается на свою библиотеку, а программа ссылается на оба.

<a id="move-the-program-itself"></a>
### Переместить саму программу

После того, как останется только точка входа и код, который связывает компоненты вместе, переключите приложение на нулевой SDK. `PublishAot` и старое `TargetFramework`Перечислите родные цели, которые вы хотите, и держите `dotnet` для отладки и профилирования.

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroTargets>linux-x64;win-x64;osx-arm64;dotnet</ZeroTargets>
    <ZeroDotnetTypes>Net</ZeroDotnetTypes>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Engine/Engine.csproj" />
  </ItemGroup>
</Project>
```

<div class="fs-alt" data-format="xml"></div>

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroTargets>linux-x64;win-x64;osx-arm64;dotnet</ZeroTargets>
    <ZeroDotnetTypes>Net</ZeroDotnetTypes>
  </PropertyGroup>
  <ItemGroup>
    <Compile Include="Program.fs" />
    <ProjectReference Include="../Engine/Engine.fsproj" />
  </ItemGroup>
</Project>
```

Держите `ZeroDotnetTypes=Net` На протяжении всего графика проекта смешивание двух режимов дает ZERO016.
[Построение для нескольких целей](../how-to/platforms/build-for-several-targets.md) объясняет
список и [Цели](../concepts/targets.md) Цели уже позади настольных.

<a id="what-nativeaot-doesnt-check"></a>
## Что? NativeAOT не проверяет

Чистый NativeAOT Публикация не означает, что программа нулевого уровня ведет себя одинаково. Проверь их на нативных целях:

- **Обычный C# `catch` и синхронный F# `with` Руководители пропущены.** Необработанный бросок заканчивается
  Во время прыжка в `Catch.Run`Вмешиваясь `finally` блоки и выгрузки являются
  тоже пропущено[Шаг 3](#step-3-handle-errors-without-catch)).
- **Нагромные объекты вне области накапливаются.** Проверь родного
  [Отчет о распределении](../how-to/memory/find-memory-leaks.md#objects-that-pile-up-on-the-heap).
- **Броски времени выполнения, которые нуждаются в общей дисперсии, могут остановить программу.** Неявное преобразование из
  `List<string>` to `IEnumerable<object>` работать с
  [вариантная отправка](../concepts/what-works.md#casts-and-variance).
- **A `Type` У него нет печатного имени.** Использовать `typeof` и `GetType()` Только для идентичности.
- **Состояние на одну нить отличается.** В нулевом режиме [волокна](../concepts/glossary.md#fiber) из одного
  хештег поделится своим `[ThreadStatic]` Поля. .NET Каждый из них – это пряник, и с ним
  `ZeroDotnetTypes=Net` Между ними перемещаются только собственные поля библиотеки, а не компоненты.
  Тестовый код, который сохраняет состояние на одну нить в обеих сборках.

[Вещи, которые компилируются, но ведут себя по-разному](what-to-use-instead.md#things-that-compile-but-behave-differently)
Имеет весь список.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Слово «счетчик» является `samples/FirstPort.cs` и `samples/FirstPort.fs`Постройте его вместе с
  `./build.sh FirstPort`. `./run.sh FirstPort try` бежит `try`/`catch` Путь.
- `ZERO_ALLOCATION_REPORT=1 ./build.sh FirstPort` Он формируется с помощью отчета о распределении.

См. также: [Ваш первый порт](first-port.md), [Что использовать вместо](what-to-use-instead.md),
[Строить для .NET](../how-to/platforms/build-for-dotnet.md)и
[Создать многоразовую библиотеку](../how-to/libraries/create-a-library.md).
