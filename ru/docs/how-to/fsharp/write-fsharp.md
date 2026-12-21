> Машинный перевод · [Оригинал](../../../../docs/how-to/fsharp/write-fsharp.md)

---
title: Write a program in F# index: 1
---

<a id="write-a-program-in-f"></a>
# Написать программу в F#

Ты знаешь F#, и вы хотите, чтобы из него вышла небольшая нативная программа: один файл, который начинается сразу, запускается без .NET установлена и строится для Windows, Linux, macOS, WebAssembly 64-й коммодор из того же источника. ZeroCSharpSdk делает это для `.fsproj`Как это делается для a C# Результатом является [нулевой режим](../../concepts/glossary.md#zero-mode) Программа без .NET Среда выполнения, JIT или сборщик мусора. [отражение](../libraries/use-reflection.md) для отдельных видов, в том числе F# Регистрационные и справочные союзы.

Большинство F# работает так, как вы знаете: записи, союзы, сопоставление шаблонов, закрытие, списки, `seq { }`, `Map`,
`Set`, `decimal`, `printf`вычисления выражений, `task`, `async` и `MailboxProcessor`Что?
Отличия происходят от пропавшего мусороуборщика, и [Память без ГК](../../concepts/memory.md) Объясняет это тем, что для C# и F# Эта страница показывает первую программу, а затем то, что работает как обычно. F#Что же здесь отличается и почему, и заканчивается
[Таблица того, что не поддерживается](#what-isnt-supported) Что говорит стройка для каждого.

В этом руководстве используется .NET Пакеты SDK ([Ваша первая программа](../../get-started/install-with-dotnet.md)Его код исходит из тестов SDK, которые строят каждую программу и проверяют, что она печатает.
.NET's F#. `task`, `async` и `MailboxProcessor` У вас есть своя страница:
[F# асинхронизация, задачи и агенты](fsharp-async-and-agents.md).

**Первый F# Программа?** Запишите проект, запустите приветствие ниже, затем
[Построить викторину в F#](../../tutorial/print-questions.html?lang=fsharp).
Если вы портируете программу, начните с [Что не поддерживается](#what-isnt-supported) и [где F# ценности уходят](#watch-the-memory).

<a id="make-a-project"></a>
<a id="write-the-program"></a>

<a id="a-first-program"></a>
## Первая программа

Создайте проект с шаблоном и `-lang F#`. `zerolib` Вместо этого библиотека:

```bash
dotnet new zero -lang F# -o Hello
dotnet new zerolib -lang F# -o Shapes
```

Файл проекта называет SDK в первой строке, и в остальном выглядит как любой другой файл. F# Проект:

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

Код верхнего уровня - это программа, как в сценарии. `Program.fs`:

<!-- sample: sdk/test/fixtures/fstoplevel/Program.fs file -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let greet name = "Hello, " + name + "!"

Out.Line(greet "top-level F#")
```

`dotnet run` Создает нативную программу и запускает ее:

```text
Hello, top-level F#!
```

`Out.Line` Это способ библиотеки написать строку, как `printfn "%s"` or `Console.WriteLine`
без создания строки для строки ([Вне и внутри](../../concepts/glossary.md#out-and-in)).
`printfn` Работает также[ниже](#print-with-printf)).

Или пометить функцию `[<EntryPoint>]`, который получает аргументы и возвращает код выхода. Типы и функции из более ранних файлов в проектной работе как обычно. Перечислите каждый файл в файле проекта, по порядку, как в любом F# Проект: `<Compile Include="Shapes.fs" />` перед `Program.fs`.

<!-- sample: sdk/test/fixtures/fsapp/Shapes.fs file -->
```fsharp no-check reason="a file of a zero project: the SDK tests build and run it"
module Shapes

type Shape =
    | Circle of radius: float
    | Rect of width: float * height: float

type Point = { X: int; Y: int }

let area shape =
    match shape with
    | Circle r -> 3.0 * r * r
    | Rect (w, h) -> w * h

let rec sum xs =
    match xs with
    | [] -> 0
    | x :: rest -> x + sum rest

let rec map f xs =
    match xs with
    | [] -> []
    | x :: rest -> f x :: map f rest
```

<!-- sample: sdk/test/fixtures/fsapp/Program.fs file -->
```fsharp no-check reason="a file of a zero project: the SDK tests build and run it"
module Program

open Shapes

[<EntryPoint>]
let main argv =
    Out.Line("args: ", int64 argv.Length)
    let tens = [ 1; 2; 3; 4 ] |> map (fun x -> x * 10)
    Out.Line("sum: ", int64 (sum tens))
    let same = { X = 1; Y = 2 } = { X = 1; Y = 2 }
    Out.Line(if same then "records equal" else "records differ")
    Out.Write "area: "
    Out.Write(area (Rect(2.0, 3.5)))
    Out.Line()
    Out.Line("F# " + "zero")
    7
```

`dotnet run -- a b` Отпечатывает это, и программа выходит с 7:

```text
args: 2
sum: 100
records equal
area: 7
F# zero
```

`Out`, `In`, `File` Остальные библиотеки находятся в том же месте, что и C#Отчеты и союзы сравнивают и
хеш по своему содержанию, как в .NET.

<a id="build-and-run-it-elsewhere"></a>
### Создавайте и запускайте его в другом месте

Создайте и запустите его как C# Проект нулевой: `dotnet build`, `dotnet run`, `dotnet publish`Одно имущество выбирает [цель](../../concepts/targets.md):

| Чтобы построить для | Добавить |
|---|---|
| Другая система | `-p:ZeroTarget=win-x64` (или) `linux-arm64`, `osx-arm64`, `c64`любой другой цели |
| Несколько целей сразу | `ZeroTargets` ([Построение для нескольких целей](../platforms/build-for-several-targets.md)) |
| .NETСобственная среда выполнения, как программа или библиотека | `ZeroTarget=dotnet` ([Строить для .NET](../platforms/build-for-dotnet.md)) |
| [WebAssembly](../web/build-for-webassembly.md) | `dotnet run -p:ZeroTarget=wasm`Wasmtime запускает модуль и передает код выхода программы. |
| A [веб-компонент](../web/make-web-components.md#custom-elements-in-c-or-f) | `ZeroTarget` устанавливать `wasm` и `ZeroWasmModule` to `page`и `dotnet build`Чтобы страница могла позвонить вам F# после того, как функции `main` возвраты, используйте SDK 0.25.0 или более поздней версии |

The F# Компилятор - это тот, который в вашем .NET SDK. Проект компилируется с собственным небольшим FSharp.Core, а не с NuGet Один.

<a id="what-works-as-in-ordinary-f"></a>
## Что работает как обычно F#

<a id="print-with-printf"></a>
### Печать с Printf

`printf`, `printfn`, `eprintfn`, `sprintf`, `failwithf` и интерполированные струны работают, с шириной,
Флаги и точность:

<!-- sample: sdk/test/fixtures/fsprintf/Program.fs basics -->
```fsharp
let name = "zero"
let n = 42
printfn "Hello, %s! %d" name n
printfn "%5d|%-5d|%05d|%+d|%x|%X|%o|%B" 42 42 42 42 255 255 8 5
printfn "%d %x %u" -7 -1 3000000000u
printfn "%f %.2f %e %g %g" 3.14159 2.5 12345.678 0.0001 1e20
printfn "%c %b %O %s" 'z' true (box 3) (string 2.5)
let s = sprintf "%s-%i" "a" -7
printfn "%s" s
printfn $"interpolated {n} and %d{n * 2} and {name}"
```

Он печатает то, что .NET's F# отпечатки:

```text
Hello, zero! 42
   42|42   |00042|+42|ff|FF|10|101
-7 ffffffff 3000000000
3.141590 2.50 1.234568e+004 0.0001 1e+20
z true 3 2.5
a--7
interpolated 42 and 84 and zero
```

`%O` звонки `ToString`Компилятор отказывается `%A` (FS0741) Даже с `ZeroReflection`
Для структурированного вывода, [Пройти значение с генерируемой формой](../libraries/walk-a-type-without-reflection.md).

Функция, которая принимает формат и передает его на должно быть `inline`, как и собственные функции printf. Затем компилятор вырабатывает аргументы при каждом вызове:

<!-- sample: sdk/test/fixtures/fsprintf/Program.fs wrapper -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// A wrapper taking the format: inline, as printf's own functions are.
let inline count format =
    Printf.ksprintf (fun (text: string) -> text.Length) format
printfn "length %d" (count "%s%s" "ab" "cd")
let inline log format =
    Printf.ksprintf (fun (text: string) -> Out.Line("log: " + text)) format
log "%d items, %s" 3 "ok"
```

```text
length 4
log: 3 items, ok
```

Что оставляет в памяти Printf Call [Что такое printf](#what-printf-leaves-behind).

<a id="use-lists-sequences-maps-and-sets"></a>
### Используйте списки, последовательности, карты и наборы

The `List`, `Array`, `Seq`, `Map`, `Set` и `String` Модули имеют функции FSharp.Core, с теми же результатами. Решетки и строки тоже являются последовательностями:

<!-- sample: sdk/test/fixtures/fscollections/Program.fs inventory -->
```fsharp
type Item = { Name: string; Price: float; Qty: int }

let items =
    [ { Name = "apple"; Price = 0.5; Qty = 10 }
      { Name = "pear"; Price = 0.75; Qty = 4 }
      { Name = "plum"; Price = 0.25; Qty = 0 } ]

let inStock = items |> List.filter (fun i -> i.Qty > 0)
let worth = inStock |> List.sumBy (fun i -> i.Price * float i.Qty)
printfn "%d in stock, worth %.2f" inStock.Length worth

let byName = items |> List.map (fun i -> i.Name, i) |> Map.ofList
printfn "%s" (String.concat ", " (Map.keys byName))
match Map.tryFind "pear" byName with
| Some pear -> printfn "pears: %d" pear.Qty
| None -> printfn "no pears"
```

```text
2 in stock, worth 8.00
apple, pear, plum
pears: 4
```

Выражения последовательностей работают, лениво, с `yield!`- Потолок, `use` и `try ... finally`Так же, как и список и массивы постижений, и диапазоны любого типа числа и диапазона. `char`:

<!-- sample: sdk/test/fixtures/fscollections/Program.fs seq -->
```fsharp
type Resource(name: string) =
    interface System.IDisposable with
        member _.Dispose() = printfn "dispose %s" name

let rec countdown n = seq {
    if n > 0 then
        yield n
        yield! countdown (n - 1) }

let numbers = seq {
    yield 1
    yield! [ 2; 3 ]
    for i in 4 .. 5 do
        yield i
    let mutable i = 6
    while i <= 7 do
        yield i
        i <- i + 1
    use r = new Resource("r")
    try
        yield 8
    finally
        printfn "finally" }
```

читать `numbers` В конце дает 1 к 8, а отпечатки `finally` и затем `dispose r` Как заканчивается последовательность. `countdown 3` Дает 3, 2, 1.

`ResizeArray` is .NET's `List<T>`Как в FSharp.Core, так и в `Dictionary` и `HashSet` изгонять из
`System.Collections.Generic`От SDK 0.22.0, `list.[i]` Читайте также: Список, с
Ошибки FSharp.Core для индекса вне диапазона.

<a id="read-and-write-json-with-thothjson"></a>
### Читайте и пишите JSON вместе с Thoth.Json

C#'s `JsonSerializer` получает код от генератора источника, который читает C# `[JsonSerializable]` контекст. F# проект может запускать генераторы источников (с SDK 0.22.0; см.
[Создавать код в момент сборки](../libraries/generate-code-at-build-time.md#in-an-f-project)), но
Который никогда не видит F# Типы, так что работать не над чем. F# Программы используют
[Тот.Джон](https://thoth-org.github.io/Thoth.Json/) Вместо этого декодеры и кодеры, написанные как
Обычные функции, без отражения. `Thoth.Json.dll` Программа относится к пакетам Thoth.Json.Core и Thoth.Json.System.Text.Json, поэтому тот же код основывается на .NET с теми, кто:

<!-- sample: sdk/test/fixtures/fsthoth/Program.fs types -->
```fsharp
open Thoth.Json.Core
open Thoth.Json.System.Text.Json

type Pos = { X: int; Y: int }

let point: Decoder<Pos> =
    Decode.object (fun get ->
        { X = get.Required.Field "x" Decode.int
          Y = get.Required.Field "y" Decode.int })

let encodePoint (p: Pos) =
    Encode.object [ "x", Encode.int p.X; "y", Encode.int p.Y ]
```

`Decode.fromString point text` давать `Ok` с учетом стоимости, или `Error` С помощью послания Таута, которое
В документе указано, где и что было не так:

<!-- sample: sdk/test/fixtures/fsthoth/Program.fs errors -->
```fsharp
match Decode.fromString point """{"x":"one"}""" with
| Ok p -> printfn "%d" p.X
| Error message -> printfn "%s" message
```

```text
The following errors were found:

Error at: `$.x`
Expecting an int but instead got: "one"

Error at: `$`
Expecting an object with a field named `y` but instead got:
{
    "x": "one"
}
```

`Encode.toString 0 (encodePoint p)` пишет `{"x":1,"y":2}`; `Encode.toString 2` отступы. декодирование
Проходит по библиотеке `JsonDocument`И шифрование пишет с его `Utf8JsonWriter`.

Использовать `Codec.guid`, `Codec.datetimeOffset` и `Codec.timespan` Читать и писать эти ценности.
`Decode.datetimeUtc` Преобразует временную метку в UTC. `Decode.datetimeLocal` следовать
[`DateTime.TryParse`](../system/work-with-dates-and-times.md#read-a-date-from-text).

Чем отличается от Thoth .NET:

- Нет никакого `Uri`, `bigint` или кодеки.
- `Decoder<'T>` Это интерфейс над библиотекой. `JsonElement` Только там, где дженерик Тота
  над каждым бэкэндом типа JSON: вызов к общему методу через интерфейс требует времени выполнения
  Поддержка нулевого режима не имеет. Программа, которая использует только функции Тота, не замечает.

<a id="write-computation-expressions"></a>
### Пишите вычисления выражения

Строители, которые пишут работу как в .NET: `let!`, `and!`, `return`, `yield`, `for`, `while`, `use`,
`try ... finally` и пользовательские операции становятся вызовами к методам вашего строителя, без отражения:

<!-- sample: sdk/test/fixtures/fsbuilders/Program.fs option-builder -->
```fsharp
type OptionBuilder() =
    member _.Bind(x, f) = match x with Some v -> f v | None -> None
    member _.Return v = Some v
    member _.ReturnFrom(o: 'T option) = o
    member _.Zero() = Some()

let option = OptionBuilder()

let digit (c: char) =
    if c >= '0' && c <= '9' then Some(int c - int '0') else None

let addDigits a b = option {
    let! x = digit a
    let! y = digit b
    return x + y }
```

`addDigits '3' '4'` is `Some 7` и `addDigits '3' 'x'` is `None`Каждый `let!` Проходит остаток
выражение `Bind` как закрытие, объект, как и любой другой: в петле, которая длится долго, откройте объектную область вокруг него ([бесплатно F# Значения с размахом арены](#free-f-values-with-an-arena-scope)).

<a id="wait-without-blocking-task-async-and-agents"></a>
### Подождите без блокировки: задача, асинхронизация и агенты

`task { }`, `async { }` и `MailboxProcessor` работать как в .NET, на волокнах библиотеки и задачах
Вместо струнного бассейна: `Async.Parallel`, `RunSynchronously`, `PostAndReply`Отмена и
`try ... with` Внутри них в том числе. [F# асинхронизация, задачи и агенты](fsharp-async-and-agents.md) шоу
Отличается от них то, что .NETИ как агент, который работает в течение нескольких дней, дает каждому сообщению свой собственный объем. `lock` И работы тоже, в библиотеке `Monitor`.

<a id="delay-a-value-with-lazy"></a>
### Отложить стоимость с ленивым

`lazy` Когда он читается впервые, он создает ценность, а затем сохраняет ее. `Force()` и `.Value` Прочитайте его и
`IsValueCreated` Он говорит, что он уже сделан:

<!-- sample: sdk/test/fixtures/fsbuilders/Program.fs lazy -->
```fsharp
let mutable made = 0

let expensive = lazy (
    made <- made + 1
    printfn "computing"
    6 * 7)

let useExpensive () =
    printfn "created: %b" expensive.IsValueCreated
    printfn "value: %d" (expensive.Force())
    printfn "again: %d, made %d time(s)" expensive.Value made
    printfn "created: %b" expensive.IsValueCreated
```

`useExpensive ()` отпечатки:

```text
created: false
computing
value: 42
again: 42, made 1 time(s)
created: true
```

Как и в .NET:

- Безопасно читать из нескольких потоков (`Parallel.For`): первое выражение, и
  Другие ждут его ценности.
- Чтение ленивой ценности изнутри собственного выражения бросает `InvalidOperationException`.
- Если выражение бросает, то позже читается повторный бросок того же исключения.

C# Программы имеют одинаковые `Lazy<T>`.

<a id="count-money-with-decimal"></a>
### Считать деньги десятичным числом

`decimal` работает как в .NETс теми же результатами: 28 цифр после точки, округление на половину до четного,
И масштаб, который он сохраняет (...)`19.99M * 3M` is `59.97`и `1.0M = 1.00M`). `%M` Отпечаток один, `%.2f` Обхватывающий:

<!-- sample: sdk/test/fixtures/fsdecimal/Program.fs decimal -->
```fsharp
let price = 19.99M
let total = price * 3M
printfn "%M %.2f %s" total total (string (total / 7M))
printfn "%M %M %M" (1M / 3M) (2M / 3M) (10M / 4M)
printfn "%M %M" (round 2.5M) (round 3.5M)
let amounts = [ 0.1M; 0.2M; 0.3M ]
printfn "%M %b" (List.sum amounts) (List.sum amounts = 0.6M)
printfn "%M" (List.average [ 1M; 2M; 4M ])
```

```text
59.97 59.97 8.567142857142857142857142857
0.3333333333333333333333333333 0.6666666666666666666666666667 2.5
2 4
0.6 true
2.3333333333333333333333333333
```

C# Нулевые программы получают то же самое `decimal`.

<a id="use-libraries"></a>
### Используйте библиотеки

An F# Программа может ссылаться на нулевые библиотеки, написанные в C# or F#С помощью a `<ProjectReference>` или пакет, как в [Создать библиотеку](../libraries/create-a-library.md):

<!-- sample: sdk/test/fixtures/fs-with-libs/App/Program.fs file -->
```fsharp no-check reason="uses zero libraries: the SDK tests build and run it"
// An F# program using a C# zero library and an F# one.
module Program

[<EntryPoint>]
let main _ =
    let stack = CsLib.IntStack(4)
    stack.Push 20
    stack.Push 22
    Out.Line("C# library: ", int64 (stack.Pop() + stack.Pop()))
    let tree = FsLib.Tree.ofList [ 5; 3; 8; 1 ]
    Out.Line("F# library: ", int64 (FsLib.Tree.sum tree))
    Out.Line(if FsLib.Tree.contains 8 tree then "found 8" else "no 8")
    0
```

Обычный NuGet Пакеты — это другое дело: они построены против .NETВремя выполнения, которого нет у программы с нулевым значением, и восстановление отказывает им (NU1202), как для C#.

<a id="use-a-type-provider"></a>
### Используйте тип провайдера

Тип провайдера работает внутри F# компилятор, на .NET, в то время как программа компилируется, так что он может читать файлы и писать типы для них, как это делает для любого F# То, что он пишет, это обычный код, который вызывает библиотеку времени выполнения провайдера, и эта библиотека заканчивается программой нулевой. Так что провайдер работает в проекте нулевой, когда его пакет имеет две вещи:

- **Библиотека времени выполнения, построенная для 003**В пакете есть `lib/zero03/` рядом с `lib/net10.0/`.
  ([ноль](../../concepts/glossary.md#zero03) Это целевая структура нулевого проекта.
  Библиотека построена с ZeroCSharpSdk, как любая библиотека с нулевым
  ([Создать библиотеку](../libraries/create-a-library.md)), из одних и тех же исходных файлов: так что это может быть
  использовать только то, что имеет нулевой режим. Сборка времени проектирования остается там, где ее держат поставщики,
  `typeproviders/fsharp41/netstandard2.0/`И компилятор находит его из любой папки.
- **Провайдер, который может читать ссылки 003.** Большинство провайдеров пишут с
  [ФШарп.TypeProviders.SDK](https://github.com/fsprojects/FSharp.TypeProviders.SDK), чья
  `ProvidedTypes.fs` Каждый провайдер сохраняет копию. Два места в этом файле нуждаются в изменении:
  - SDK предоставляет компилятору свою основную библиотеку в файле с именем `System.Runtime.dll`Пока
    assembly in it is `System.Private.CoreLib`. `ProvidedTypes.fs` finds assemblies by file name,
    so it must also find them by assembly name.
  - Генератор кода компании ищет фиксированный список операторов FSharp.Core, некоторые из которых относятся к нулю03.
    FSharp.Core doesn't have (`GetArray2D` and the other multidimensional array ones): it must
    skip those.

В обоих случаях проект называет пакет в виде `<PackageReference>` Как и все остальные, это было проверено. HtmlTypeProviderкоторые были построены и построены на macOS и LinuxСобственные тесты SDK еще не создают тип провайдера, поэтому другой провайдер может найти то, что ему нужно, что не хватает нулевого режима.

<a id="call-a-native-source"></a>
### Назовите родной источник

Когда [C или файл сборки](../libraries/write-c-and-assembly.md) иметь
`Feature="Fixture.Answer"`охранять импорт с имуществом с тем же именем переключателя.

<!-- sample: sdk/test/fixtures/fsnativefeature/Program.fs switch -->
```fsharp
open System.Diagnostics.CodeAnalysis

type Native =
    [<FeatureSwitchDefinition("Fixture.Answer")>]
    static member HasAnswer
        with [<NoCompilerInlining>] get () = false
```

Поставить `[<NoCompilerInlining>]` on `get`Без него, в `if Native.HasAnswer then answer() else 42` тот F# Компилятор может заменить всю фразу на `42` перед тем, как нативный компилятор включит переключатель. С его помощью нативный компилятор может свободно отбрасывать импорт на цели без файла. F# Выключатель Геттера можно настроить, сборка предупреждает:

```text
warning ZERO031: F# can inline the getter for 'Fixture.Answer' before the
native compiler enables it, leaving the fallback in the program. Put
[<NoCompilerInlining>] on the getter.
```

<a id="build-a-native-library"></a>
### Построить родную библиотеку

An F# библиотека с `<NativeLib>Shared</NativeLib>` Создает библиотеку, как C# один делает
([Построить родную библиотеку](../libraries/build-a-native-library.md)Отметьте каждую функцию для экспорта
`[<UnmanagedCallersOnly>]` и ан `EntryPoint`Он должен быть общедоступным и в модуле:

<!-- sample: sdk/test/fixtures/fsnativelib/Exports.fs exports -->
```fsharp no-check reason="part of a module: the SDK tests build the library and call it"
[<UnmanagedCallersOnly(EntryPoint = "nl_add")>]
let add (a: int) (b: int) = a + b

[<UnmanagedCallersOnly(EntryPoint = "nl_mul_long")>]
let mulLong (a: int64) (b: int64) = a * b

[<UnmanagedCallersOnly(EntryPoint = "nl_scale")>]
let scale (x: float) (f: float) = x * f

[<UnmanagedCallersOnly(EntryPoint = "nl_sum")>]
let sum (values: nativeptr<int>) (count: int) : int64 =
    let mutable total = 0L
    for i in 0 .. count - 1 do
        total <- total + int64 (NativePtr.get values i)
    total
```

Те же самые типы пересекают границу, что и в C#: цифры, указатели (`nativeptr<'T>`и их составных частей, которые в F# есть `[<Struct>]` Типы с `val mutable` поля:

<!-- sample: sdk/test/fixtures/fsnativelib/Exports.fs point -->
```fsharp
[<Struct>]
type Point =
    val mutable X: int
    val mutable Y: int
```

`bool` и `char` Функция, которую сборка не может экспортировать (частная, общая,
с одним из них `bool`) является ошибкой, ноль 005, которая называет его.

```text
error ZERO005: The export <entry point> (<function>) isn't public: exported
functions and the modules around them must be public.
```

<a id="watch-the-memory"></a>

<a id="what-is-different-no-garbage-collector"></a>
## Чем отличается: нет мусоросборщика

Нет мусоросборщика: память, которую выделяет программа, никогда не возвращается. F# Выделите больше, чем вы думаете:

```text
 F# code                  what it makes                 where it goes
 [ 1; 2; 3 ]              three list cells              the heap, for good
 fun x -> x + n           a closure object              the heap, for good
 Some 5, (a, b)           an option, a tuple            the heap, for good
 seq { ... }, Map.add     an enumerator, map nodes      the heap, for good
 sprintf "%d" n, a + b    a string                      the heap, for good
 [<Struct>] record/union  nothing: it's a value         the stack or its owner
```

Напишите программу так, как вы хотели бы .NET Во-первых, он работает, он никогда не освобождается. Программа, которая работает и заканчивается, как это делает инструмент командной строки, обычно может оставить его на том. Тот, который зацикливается на долгое время, игра или сервер, должен дать своей памяти всю жизнь. `[<Struct>]` Записи, союзы и кортежи не являются объектами, поэтому им ничего не нужно.

F# Получить те же три способа, что и C#и [Память без ГК](../../concepts/memory.md) Каждый из них показывает F# Столб рядом с C#:

| Путь | Что он делает | Читать |
|---|---|---|
| [Временный охват](../memory/temporary-scopes.md) | `temporary { ... }` восстанавливает обычные объекты после синхронной работы.Нативный SDK проверяет поддерживаемые виды использования. | [Считать один приказ](../memory/temporary-scopes.md#count-one-order) |
| [Арена](../../concepts/glossary.md#arena) | Блок памяти, который освобождает все, что сделано за одну жизнь сразу. `ArenaList`, `Dict` и `StrBuilder` Живите на арене, которую вы им даете. | [Арены свободны от жизни](../../concepts/memory.md#arenas-free-by-lifetime) |
| [Объектный охват](../../concepts/glossary.md#object-scope) | `OpenObjectScope` Отправляет обычные `new`И так каждый список, закрытие и опция, на арену, пока область не закроется, и освобождает его тогда. | [Обычные объекты на арене](../../concepts/memory.md#ordinary-objects-in-an-arena) |
| [Запечатлить память](../../concepts/glossary.md#scratch-memory) | Память для одного вызова, который компилятор не оставляет | [Используйте CRIPS ОЗУ](../memory/use-scratch-memory.md)и [ниже](#temporary-memory-f-checks) Для чего F# Проверить по-разному |

Что следует из этого F#Собственный: строитель, который проверяет правило объема объекта, знак F# где пишется где C# пишет `unsafe`Как F#Правила для скретч-памяти различаются, что оставляет после себя printf и что стоит больше всего на C64.

<a id="free-f-values-with-an-arena-scope"></a>
### бесплатно F# Значения с размахом арены

Начнем с [`temporary { ... }`](../memory/temporary-scopes.md) для короткого расчета. Возвращать счет или строку. Создатель копирует результат строки. Лексический `use scope = Temporary.Open()` В родном SDK не нужно создавать ни одной формы `[<Safety>]`Если компилятор оставляет отдельное закрытие корпуса, SDK отказывается от него с помощью
`ZERO036` потому что он может выделить до открытия области.
[лексическая форма](../memory/temporary-scopes.md#f-with-optimization-off)
Когда оптимизация отменяется.

Продолжайте ждать вне этих синхронных областей. `let!` в `task` петля, смотри [Повторное использование обработчика запросов](fsharp-async-and-agents.md#reuse-a-request-handler-in-a-task-loop).

Если у вас уже есть арена или вам нужен пользовательский срок службы, используйте явного строителя ниже. Его правило результата по-прежнему оставляет вас ответственными за магазины.

`arena frame { ... }` открывает объектный диапазон арены `frame` (сделано с использованием
`Arena.Create(4096un, "frame")`), освобождает его, когда тело заканчивается, и выпускает только значение, которое не может
Встаньте на арену. `return` Для этого нужно число, а `bool`, a `char`, энум или структура тех, которые копируются, или строка, которую строитель копирует с арены, прежде чем освободить ее:

<!-- sample: sdk/test/fixtures/fsmemory/Program.fs arena-builder -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// The same round with arena { }: it opens the scope and frees it at the end,
// and the compiler lets out only what can't point into the arena.
[<Safety "a round returns an int, and keeps nothing it made">]
let roundIn (n: int) =
    arena frame {
        let evens =
            [ 1 .. 100 ]
            |> List.map (fun x -> x * 2)
            |> List.filter (fun x -> x % 3 <> 0)
        return List.sum evens + n
    }

// A string made inside is copied out as the scope ends.
[<Safety "only the joined string leaves, copied out">]
let describe (n: int) =
    arena frame {
        let parts = [ for i in 1 .. n -> string i ]
        return String.concat "-" parts
    }
```

```text
 roundIn 5
   arena frame {         the scope opens
     [ 1 .. 100 ]        list cells and closures go into frame
     return sum + n      the int is copied out
   }                     the scope closes: frame's part is freed
```

Возвращение списка, записи, замыкания или структуры со строкой в нем является ошибкой компиляции (FS0041).

То, что компилятор не может видеть, это хранение чего-то, сделанного внутри, во что-то снаружи: ячейку рефлюкса, коллекцию, изменяемое поле или `let mutable` значение извне (которое компилятор сохраняет в реф-ячейке после того, как закрытие присваивает ему). `arena`Как будто `OpenObjectScope`, небезопасно звонить, и функция, использующая его, говорит, почему это правильно `[<Safety>]` ([Следующий раздел](#say-why-an-unsafe-call-is-safe)).

- Писать `arena frame { ... }` В одном месте: область открывается, когда `arena frame` оценивается и
  Если оставить это в значении и использовать его дважды, программа остановится.
- Настройка `Arena.DebugChecks <- true` во время тестирования: закрытие области, затем останавливает программу, если
  статичные точки поля на арене ([проверка отладки](../../concepts/glossary.md#debug-checks-and-page-protection)).

Агент может дать каждому сообщению один и тот же диапазон, в течение всего периода ожидания:
[Дайте каждому сообщению объем](fsharp-async-and-agents.md#give-each-message-a-scope).

<a id="say-why-an-unsafe-call-is-safe"></a>
### Почему небезопасный звонок безопасен

Когда F# Функция вызывает члена C# знаки `unsafe`Как и в случае с арены `Reset`, `Restore`,
`Destroy`, `OpenScope` и `OpenObjectScope`или какой-либо `unsafe` метод a C# Нулевая библиотека,
Строение предупреждает:

```text
Program.fs(63,19): warning ZERO007: Program.unmarked calls Arena.Reset, which is
unsafe: ...
```

`unsafe` Здесь означает «компилятор не может проверить это; абонент обещает, что это правильно».
([Безопасные и безопасные комментарии](../../concepts/glossary.md#unsafe-and-safety-comments)Прочтите
Правила безопасности (Правила безопасности) [Арена ссылка](../../reference/arena.html) Для этого нужно их пометить, а затем пометить функцию `[<Safety "...">]` и причина, по которой это использование правильно.
[Комментарий по безопасности](../../concepts/safety-rules.md#safety-comments) C# Код здесь пишется на `unsafe`
Блок, входящий в состав кода:

<!-- sample: sdk/test/fixtures/fsunsafe/Program.fs safety -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// OpenObjectScope is unsafe: nothing made inside it may be used after it.
// [<Safety>] says why this use is correct, as a SAFETY comment does in C#.
[<Safety "the round's values are summed into an int; nothing else is kept">]
let round (n: int) =
    use _ = frame.OpenObjectScope()
    [ 1 .. n ] |> List.map (fun x -> x * 2) |> List.sum
```

Функция, которая не может обещать, что сама по себе проходит долг с `[<RequiresUnsafe>]`Поэтому не стоит звонить, как `unsafe` Метод находится в C#Вместо этого стройка предупреждает о своих звонящих:

<!-- sample: sdk/test/fixtures/fsunsafe/Program.fs requires-unsafe -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// [<RequiresUnsafe>] passes the duty on instead: the function is unsafe to
// call, as an `unsafe` method is in C#, and its callers are the ones to mark.
[<RequiresUnsafe>]
let endFrame () = frame.Reset()

[<Safety "nothing from the frame is in use between frames">]
let playFrame (n: int) =
    let total = round n
    endFrame ()
    total
```

Как работают марки:

- **Знак охватывает всю функцию**с лямбдами и внутренними функциями в нем.
  функция, элемент или свойство, а не тип или модуль. `do`Он покрывает
  Код верхнего уровня файла.
- **Причина необходима.** `[<Safety "">]` Это не знак.
- **Заметная функция никогда не копируется в абонентов.** The F# Компилятор делает это с небольшими
  функции, которые помещают небезопасный вызов в функцию, которую никто не отметил. `Safety` is F#'s
  `NoCompilerInlining` атрибут с причиной, поэтому он не может идти на `inline` Функция (FS3151) A
  Маленькая функция с `[<RequiresUnsafe>]` может быть скопирован, и предупреждение для его абонента тогда имена
  Член, которого он вызывает.
- **Это предупреждение, и оно остается.** Программа строит и запускает. Предупреждение показано в каждой сборке
  до тех пор, пока функция не будет отмечена; `<WarningsAsErrors>ZERO007</WarningsAsErrors>` В рамках проекта создается
  Это ошибка, и `<NoWarn>$(NoWarn);ZERO007</NoWarn>` Выключает.

Как и в C#Марка - это утверждение: сборка проверяет, что она там, а не то, что это правда.
[Поймать ошибки арены](../memory/catch-arena-mistakes.md) Показывает, что ловит неправильный, когда программа
Бежит.

F# Функции также принимают другие знаки сборки. `[<NoAlloc>]` Функция не должна выделять и
`[<NoLock>]` что он не должен ждать замка, в своем собственном коде или во всем, что он называет; сборка предупреждает
Они для обработчиков прерываний и сигналов и помощников, которых они вызывают:
[Код, который работает в прерывании или сигнале](../errors/check-at-build-time.md#code-that-runs-in-an-interrupt-or-a-signal-zero027)
показать их в F#.

<a id="temporary-memory-f-checks"></a>
### Временная память F# проверка

`Arena.Scratch` выполняет обратный вызов с объемом для выделения и освобождает то, что он выделил, когда
Возвращение обратного звонка. F#, то, что обратный вызов работает на идет в качестве входа, переданного по стоимости:

<!-- sample: sdk/test/fixtures/fsmemory/Program.fs scratch -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// Temporary memory F# checks: nothing from the scope can leave the callback.
// The callback is made once, as a C# static lambda is, so a call allocates
// nothing. What it works on goes in as the input, by value: here a span.
let medianOf =
    ScratchFuncIn<ReadOnlySpan<int>, int>(fun scratch input ->
        // A copy to sort, so the caller's items keep their order.
        let copy = scratch.AllocSpan<int>(input.Length)
        input.CopyTo(copy)
        copy.Sort()
        copy[copy.Length / 2])

let median (values: ReadOnlySpan<int>) = Arena.Scratch(values, medianOf)

let values = [| 5; 3; 8; 1; 9 |]
// One call first: it sets up what the later calls reuse.
let firstMedian = median (ReadOnlySpan<int>(values))
let scratchBefore = GC.GetTotalAllocatedBytes()
let mutable medians = 0
for _ in 1 .. 1000 do
    medians <- medians + median (ReadOnlySpan<int>(values))
let scratchNeverFreed = GC.GetTotalAllocatedBytes() - scratchBefore
printfn "median %d, first still %d, never freed: %d bytes"
    (medians / 1000 + firstMedian - 5) values[0] scratchNeverFreed
```

После тысячи звонков он печатает:

```text
median 5, first still 5, never freed: 0 bytes
```

Пространства, списки и текст являются `ref struct`s, и F#Правила для них держат все внутри обратного вызова: закрытие не может захватить их, поле, реф-ячейка или значение уровня модуля не могут удерживать их, и результат не может быть одним. Тесты SDK проверяют, что сборка отказывается от каждого выхода.

**Позвоните один раз.** `medianOf` является значением уровня модуля, поэтому его делегат создается при
Программа начинается как C# `static` лямбда - это первый звонок. лямбда, написанная на вызове, также работает, и F# Выберите тип делегата, но каждый звонок делает нового делегата, который никогда не освобождается.

<!-- sample: sdk/test/fixtures/fsmemory/Program.fs scratch-inline -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// A lambda written at the call is a new delegate each time: 48 bytes that
// are never freed, and more if it captures something. Fine for a call or
// two; in a loop, make the callback once, or free them with an object scope.
let inlineBefore = GC.GetTotalAllocatedBytes()
let mutable lengths = 0
for _ in 1 .. 100 do
    let length = Arena.Scratch(fun scratch -> scratch.AllocSpan<int>(8).Length)
    lengths <- lengths + length
let inlineNeverFreed = GC.GetTotalAllocatedBytes() - inlineBefore
printfn "inline: %d, something never freed: %b" lengths (inlineNeverFreed > 0L)
```

```text
inline: 800, something never freed: true
```

Несколько результатов возвращаются через состояние, пройденное путем ссылки, с `&`Для этой формы необходимо, чтобы тип делегата был выписан:

<!-- sample: sdk/test/fixtures/fsmemory/Program.fs scratch-state -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// Several results come back through a state passed by reference. It can't
// be a ref struct (ZERO006), so what goes in with it is an array.
[<Struct>]
type Stats =
    { Values: int[]
      mutable Sum: int
      mutable Largest: int }

let statsOf =
    ScratchAction<Stats>(fun scratch st ->
        let sorted = scratch.AllocSpan<int>(st.Values.Length)
        Span<int>(st.Values).CopyTo(sorted)
        sorted.Sort()
        for v in sorted do
            st.Sum <- st.Sum + v
        st.Largest <- sorted[sorted.Length - 1])

let mutable stats = { Values = values; Sum = 0; Largest = 0 }
Arena.Scratch(&stats, statsOf)
printfn "sum %d, largest %d" stats.Sum stats.Largest
```

```text
sum 26, largest 9
```

Вот одно отличие от C#. C# Пусть это государство будет `ref struct` И ваши, и ваши, и ваши, `scoped` Ключевое слово останавливает обратный вызов от хранения в нем скретч-памяти. F# игнорировать `scoped`, поэтому вместо этого чека сборки: обратный вызов, чье состояние ссылки является `ref struct` (a `Span`или тип с `[<IsByRefLike>]`) является ошибкой, ZERO006, которая называет обратный вызов:

```text
error ZERO006: An Arena.Scratch callback (...) has a ref struct, ..., as its
state. F# doesn't check what the callback stores in it, so a span from the scope
could outlive the callback. ...
```

Пройти `ref struct` по значению, как указано выше, где копия не может ничего осуществить; состояние, пройденное посредством ссылки, является структурой или записью обычных значений.

В поле также представлены списки и тексты, которые растут, как в C#
([Коллекции Scratch](../memory/use-scratch-memory.md#lists-text-and-dictionaries)с F# вкладки). C#'s
`text.Append($"...")`, который форматируется непосредственно в текст, не имеет F# Исполнитель: Append The
кусочки. `sprintf` Работает, но сначала делает свою собственную строку.

<a id="what-printf-leaves-behind"></a>
### Что такое printf

Форматирование строки занимает память: значения в коробке, фрагменты текста, сама строка. .NET Сборщик мусора освобождает его после звонка. Zero Режим не имеет ни одного, поэтому printf делает это, работая на царапинной арене потока, и освобождает все это по мере возвращения вызова:

```text
printfn "%d + %d" a b
  call site (heap)       format object + closures     about 100 bytes, kept
  printf (scratch)       boxes, digits, the line      freed on return
  Out's buffer           the line's bytes             written out
```

И только то, что удерживает F# Компилятор делает так, что printf называется:

| Ценности в формате | Сдержан на куче за вызов |
|---|---|
| ни одного | 40 байт |
| до трех | около 100 байт |
| четыре | около 200 байт |
| восемьдесят восемь | около 600 байт (закрытие на величину от четвертого на) |

Построение линии как струны, как .NET В противном случае, он бы оставил около 2 Кб. `sprintf`Струна копируется с нуля, так что она живет на куче навсегда, как и следовало ожидать. `Console.Write` Ничего не оставляет, за петлю, которая печатается часами.

Струна, которую вы хотите сохранить на некоторое время, может выйти на вашу арену, которая освобождает ее от всего, что она держит. `Arena.Sprintf` форматы как `sprintf` - Да, на арену. F#'s
`Str.Format(arena, $"...")`, чья C# интерполированный обработчик строк F# Не могу использовать:

<!-- sample: sdk/test/fixtures/fsprintf-scope/Program.fs arena-sprintf -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// A string to keep: made in an arena of yours, which frees it with the
// rest of what it holds, rather than on the heap for good.
let keep = Arena.Create(4096un)
let s = keep.Sprintf "%d + %d = %d" 2 3 5
printfn "%s (%d characters, in the arena)" s s.Length
```

```text
2 + 3 = 5 (9 characters, in the arena)
```

Собственная ценность `ToString`Для `%O`, `%s` или `{x}` дырка, это ваш код, поэтому printf запускает его за пределами царапины: что он делает, идет туда, где он будет без printf, и `ToString` И это придает ему хорошую форму.

<a id="exceptions-outside-async-and-task"></a>
### Исключения вне асинхронизации и задачи

`raise` и `failwith` бросать как .NETНо снаружи `async { }` и `task { }` тот `with` часть
`try ... with` никогда не работает: увеличенное исключение заканчивает программу своим сообщением, как это было раньше. `throw` делать
C# нулевой режим[пределы](../../concepts/limits.md)). `Catch.result` выполняет функцию и возвращает то, что она подняла как `Result`вместо `try ... with`
([Поймай. Беги.](../../concepts/glossary.md#catch.run)):

<!-- sample: sdk/test/fixtures/fscatch/Program.fs result -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
match Catch.result (fun () -> download url path) with
| Ok size -> printfn "%d bytes" size
| Error (:? IOException as e) -> printfn "couldn't: %s" e.Message
| Error e -> raise e
```

- `try ... finally` и `use` После повышения программа заканчивается, если только не будет повышена зарплата.
  a `Catch.result` Он ждет его, который закрывает файлы и разъемы, открытые с помощью `use` внутри
  Это.
- Внутри `async` и `task`, `try ... with` и `finally` работать как в .NET
  ([Улавливать ошибки](fsharp-async-and-agents.md#catch-errors)).

[Восстановление от ошибок](../errors/recover-from-errors.md#in-f) Остальное есть.

<a id="build-for-the-commodore-64"></a>
### Построено для Commodore 64

An F# Проект построен для C64 как C# Один делает, с `-p:ZeroTarget=c64`
([Построено для Commodore 64](../retro/build-for-c64.md)Это гидская игра в весло и мяч, в
F#38 КБ, на 2 КБ больше, чем у C# Один, и он ничего не выделяет, пока играет. `[<Struct>]` профсоюзы держат результат каждого кадра без выделения, а частичные активные шаблоны отмечены
`[<return: Struct>]` Возвращение `voption` Вместо одного `option`, поэтому матч на них выделяет
И ничего.

C64 имеет около 50 Кбайт для программы и ее памяти, а некоторые из них имеют более высокую производительность. F# Там он стоит дороже, чем кажется:

| F# | Сколько стоит C64 | Вместо |
|---|---|---|
| Ламбда перешла на библиотечную функцию (`String.iteri (fun i c -> ...)`) | Класс закрытия: 2 КБ на одном только экране игры | A `for` Цена за петлю не стоит ничего лишнего |
| `string`, `+` На номерах и `printf` | Они приносят форматирование чисел | Писать с `Out.Write`По частям, по частям |
| сортировка | 6 Кб для чисел, 11 Кб для чисел, когда `compare` - Заказывает трубы или пластинки. Это слияние с другим массивом, и `sort` и `sortWith` Сначала скопируйте их входные данные; без сборщика мусора все они остаются выделенными. | `Array.sortInPlaceWith` Сохранить копию |
| Умение понимать (многозначность).`[| for ... |]`) | Около 2 КБ, и каждый массив, который он перерос, остается выделенным, до четырех раз результат | A `for` заполнение петли `Array.zeroCreate` не стоит ни |
| Список понимания | Около 5 КБ и по одной ячейке на единицу | То же самое `for` зацикливаться |
| Функция внутри другого, использующая свои значения | Закрытие, сделанное каждый раз, когда внешний запускается | |
| Уровень модуля `let mutable` | Статический конструктор, и каждый считывающий проверяет, что он пробежал: 2,8 КБ и 7% скорости для двух таких значений в образце языковой модели C64. | A `[<DefaultValue>] static val mutable` поле в типе имеет то же значение, что и не для запуска |

<a id="whats-missing"></a>

<a id="what-isnt-supported"></a>
## Что не поддерживается

| Что? | Что происходит | Используйте вместо |
|---|---|---|
| `%A` | Компилятор отказывается (FS0741) | `%O` (звонки) `ToString`), или распечатать поля с явными форматами |
| `try ... with` снаружи `async` и `task` | Компиляции, но увеличенное исключение завершает программу своим сообщением. | `Catch.result` ([выше](#exceptions-outside-async-and-task)) |
| `MailboxProcessor.Error`, `AggregateException`и другие различия в [F# асинхронизация, задачи и агенты](fsharp-async-and-agents.md#what-differs-from.net) | Нет, нет. | Поймать внутри петли агента |
| `asin`, `acos`, `atan`, `sinh`, `cosh` и `tanh` | Нет, остальные математические функции | `Math.Asin` и остальное |
| `dict` | Нет, нет. | .NET's `Dictionary` через `System.Collections.Generic`, `List` (`ResizeArray`), `HashSet`, `Map`, `Set`и библиотека `Dict` и `ArenaList` ([Выберите коллекцию](../memory/choose-a-collection.md)) |
| `Map` как `IDictionary` | Нет, нет. | `Map`Собственные функции |
| Звонок `Span.stackalloc` внутри `with` or `finally` управляющий | Накладывание пут `localloc` в обработчике, который является недействительным IL (ZERO015) | Свяжите пролет со своим `let` перед тем, как `try` или выделить и использовать его в отдельной неинлайновой функции; |
| боксировать с пролетом, как `span.GetType()` делать | IL недействителен, и сборка останавливается с ZERO015, а не с программой, которая не сработает, когда метод работает: `A method of the program has code the native compiler can't compile (invalid IL), ...` | |
| Отбрасывание массива массивов на другой тип массива, такой как `string[][]` to `obj[][]` | Заканчивается программа. ()`string[]` to `obj[]` работает, как в .NET.) | |
| Обычный NuGet пакет, построенный для .NET | Восстановление отказывает (NU1202) | Библиотека с нулевым числом ()[Используйте библиотеки](#use-libraries)) |
| Возврат списка, записи, закрытия или строчки с строкой в ней `arena frame { }` | Ошибка компиляции (FS0041) | Возврат числа, строчки чисел или строки |
| An `Arena.Scratch` состояние, переданное посредством ссылки, которое является `ref struct` | Ошибка ZERO006, именующая обратный звонок | Пропускай. `ref struct` по стоимости |
| `[<Safety>]` на `inline` функция | Ошибка компиляции (FS3151) | Бросить `inline` |
| Призыв к одной `unsafe` член без знака | Предупреждение ZERO007 в каждой сборке | `[<Safety "...">]` or `[<RequiresUnsafe>]` |
| Экспорт частной или общей функции, или с одной из `bool` или `char` | Ошибка ZERO005, назвав ее | Публичные функции в модуле с числами, указателями и структурами этих |
| Скриншоты из игры Facty Switch Getter F# может быть встроен | Предупреждение ZERO031 | `[<NoCompilerInlining>]` on `get` |
| C#"Интерполированные струнные обработчики"`Str.Format(arena, $"...")`, `text.Append($"...")`) | F# не может использовать их | `Arena.Sprintf`; приложить куски |
| Тот.Джсонс `Uri`, `bigint` и кодеки enum | Нет, нет. | |
| `task`, `async` и `MailboxProcessor` on WebAssembly | Не там: WebAssembly не имеет волокон | |
| Тип провайдера, у которого нет библиотеки времени выполнения 003 | Не работает в нулевом проекте | [Используйте тип провайдера](#use-a-type-provider) Говорит, что ему нужно |

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Примерами на этой странице являются тестовые проекты SDK. `sdk/test/fixtures/` (`fstoplevel`, `fsapp`,
  `fsprintf`, `fsprintf-scope`, `fscollections`, `fsthoth`, `fsbuilders`, `fsdecimal`, `fsmemory`,
  `fsunsafe`, `fscatch`, `fs-with-libs`, `fsnativefeature`, `fsnativelib`У большинства из них есть
  `expected.txt` с тем, что они печатают.
- `sdk/test/fixtures/fs-must-not-compile/` держит одну программу на выходе из скретч-вызова, и
  Тесты SDK проверяют, что сборка отказывается от каждого.
- `Thoth.Json.dll` Он сделан из источника Тота в `fsharp/thoth/`.
- Игра C64 является `samples/Paddles.fs`и языковой модели, которая измеряет `let mutable` is
  `samples/C64Llm`.
- `fsharp/README.md` Что говорит F# Библиотеки, из которых состоит и как F# Программа построена.
