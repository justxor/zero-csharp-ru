> Машинный перевод · [Оригинал](../../../docs/concepts/strings.md)

---
title: Strings without a GC index: 3
---

<a id="strings-without-a-gc"></a>
# Строки без GC

Счетчик отпечатков `n=1`Тогда `n=2`Тогда `n=3`.Необходимо ли хранить копию предыдущих строк? Терминал уже получил их. Тем не менее программа, которая строит новую строку для каждой строки на обычной куче в
[нулевой режим](glossary.md#zero-mode) Оставляет эту память выделенной.

```text
What the user sees       What the program needs after printing
n=1                      the next number
n=2                      the next number
n=3                      the next number
```

Куда идет текст, определяет, как писать код.

- **Покажите это один раз.** In C#Передавать интерполированный текст непосредственно
  `Console.WriteLine`Он может писать части, не создавая целое.
  Присвоение этого текста переменной строки сначала создает
  Строка, хотя экран выглядит одинаково.
- **Прочитайте часть.** Пролет - это вид существующих персонажей.
  Просмотр номера, пока доступен оригинальный текст.
- **Используйте строку для одного поворота петли.** Начнем с a
  [временный охват](#use-a-string-for-one-iteration). Zero может повторно использовать
  Пространство струны на следующем повороте.
- **Сохраняйте результат.** Если вычисление строит несколько строк, вы можете
  [Копия только что законченного](../how-to/memory/temporary-scopes.md#keep-a-receipt)
  Для звонящего.

<a id="what-allocates"></a>
## Что выделяет

| Код | Выделить? | Куда идет новая струна |
|---|---|---|
| `==`, `Length`, `s[i]`, `IndexOf`, `StartsWith`, `Contains`, `switch` на веревке | no | |
| `s.AsSpan(i, n)`, `s.AsSpan().Trim()`, `Split` на пролете | no | Это взгляд на `s` |
| `Console.WriteLine($"...")` | no | прямо к выходу |
| Звонок, который ничего не меняет, например, `"hi".Trim()` | no | возвращает ту же строку |
| `a + b`интерполяции, хранящейся в `string`, `string.Format`, `ToString("F2")`, `Substring`, `Split`, `Trim`, `Replace`, `ToUpper` | Когда создают текст | текущий объем или куча по умолчанию вне области |
| `Str.Format(arena, $"...")`, `Str.Concat(arena, a, b)`, F#'s `arena.Sprintf` | да | Арена, которую вы называете |

Строка на куче по умолчанию остается выделенной до тех пор, пока не выйдет нативная программа. Это хорошо работает для текста, который вы создаете один раз. F#'s `sprintf` и интерполяции также производят струны. [Текст формата](../how-to/text/format-text.md#nets-format-strings-tostring-string.format-and-tryformat) Для доступных форматов.

Чтобы найти вызовы, которые выделяются в цикле, SDK может
[Проверьте метод в момент сборки](../how-to/memory/check-a-method-never-allocates.md#other-library-calls)
с `[NoAlloc]`Он предупреждает, даже если вызов выделяет только некоторые входы, как `string.Trim()` делает или достигает кода, специфичного для культуры, за которым не может следовать проверка, как `s.StartsWith("ab")` Правда. `s.AsSpan().Trim()` и `s.AsSpan().StartsWith("ab")` Проходите.

<a id="read-through-a-span-instead"></a>
### Читать через пролет вместо

A [пролет](glossary.md#span) (`ReadOnlySpan<char>`) это представление о персонажах, которым владеет что-то другое. `s.AsSpan(i, n)` занимает место `s.Substring(i, n)`и
`Split` В каждой части, как `Range` В оригинальном тексте:

<!-- sample: samples/Strings.cs split -->
```csharp
int parts = 0;
ReadOnlySpan<char> csv = "x,y,z";
foreach (Range part in csv.Split(',')) // no allocation
    if (!csv[part].IsEmpty)
        parts++;
Check("Split count", parts == 3);
```

<div class="fs-alt"></div>

<!-- sample: samples/Strings.fs split -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let mutable parts = 0
for part in "x,y,z".Split(',') do
    parts <- parts + 1
check "Split count" (parts = 3)
```

Оба примера содержат три части. C# - Нарезает оригинальный пролет. F# Пример использования `string.Split`, который выделяет строку для каждой части. [СПАС](#spans-reading-without-allocating) Ниже перечислены то, что еще работает на пролетах.

<a id="run-ordinary-string-code-in-an-object-scope"></a>

<a id="use-a-string-for-one-iteration"></a>
### Используйте строку для одной итерации

Принтер помещает десять колонок на этикетку с фруктами. Перед печатью партии найдите этикетки, которые слишком широки. Каждая этикетка содержит название фрукта, запятую, пространство и количество. Эти этикетки используют ASCII, поэтому каждый символ занимает одну колонку.

Заменить `Program.cs` or `Program.fs` в [Zero Проект SDK](../get-started/install-with-dotnet.md) с этой программой и запускать `dotnet run`.

<!-- sample: sdk/test/fixtures/temporarydocs/Labels.cs file -->
```csharp
using System;

static int LabelLength(string fruit, string quantity)
{
    using var scope = Temporary.Open();
    string label = fruit + ", " + quantity;
    return label.Length;
}

static void CheckLabel(string fruit, string quantity)
{
    int width = LabelLength(fruit, quantity);
    if (width > 10)
        Console.WriteLine($"{fruit} needs {width} columns");
}

CheckLabel("apple", "3");
CheckLabel("pineapple", "12");
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Labels.fs file -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
open System

let labelLength (fruit: string) (quantity: string) =
    use scope = Temporary.Open()
    let label = fruit + ", " + quantity
    label.Length

let checkLabel fruit quantity =
    let width = labelLength fruit quantity
    if width > 10 then
        printfn "%s needs %d columns" fruit width

checkLabel "apple" "3"
checkLabel "pineapple" "12"
```

```text
pineapple needs 13 columns
```

`apple, 3` Он вписывается в восемь колонн. `pineapple, 12` Требуется тринадцать.
Изменение `apple` to `strawberry` И снова беги, теперь обе этикетки слишком широки.

`Temporary.Open()` Дает струне этикетки место, где можно жить до тех пор, пока
Функция возвращается. Звонящий получает ширину и все еще может использовать оригинальное название плода. Ширина - целое число, и имя существовало до вызова. В цикле по всей партии следующий вызов может повторно использовать это пространство.

Нативный SDK проверяет область при сборке. Он поддерживает конкатенацию строк и `Length` Звонки, такие как `string.Trim()` Подарить еще [`ZERO036`](../how-to/memory/temporary-scopes.md#when-the-sdk-refuses-a-scope)Если вам нужно только прочитать текст с подстрижкой, используйте `s.AsSpan().Trim()` вне сферы действия.

<a id="which-one"></a>

<a id="how-long-do-you-need-the-text"></a>
### Как долго вам нужен текст?

| Что тебе нужно? | Использовать |
|---|---|
| Прочитайте, поищите или разрежьте существующий текст | Пролет над оригинальными персонажами |
| Используйте строку для одной итерации | `Temporary.Open()` внутри петли |
| Возвращение законченной строки | [`Temporary.Run` in C# or `temporary { ... }` in F#](../how-to/memory/temporary-scopes.md#keep-a-receipt) |
| Сохраняйте много строк и выпускайте их вместе в то время, которое вы выберете. | [Явная арена](#strings-in-an-arena) |

`Temporary.Open()` Никогда не копирует ни строчки по возвращении.
`Temporary.Run` или F# Выражение живет в хранилище вызывающего.
Если абонент использует кучу по умолчанию, эти копии также накапливаются.

<a id="build-the-string-in-an-arena"></a>

Если принтер выстраивает очередь из целой партии этикеток, то ширина сама по себе не сделает. Сохраните текст до тех пор, пока не отпечатает последняя этикетка. [Струны на арене](#strings-in-an-arena) Показывает, как выпустить партию вместе.

<a id="console-formatting-straight-to-stdout"></a>

<a id="write-to-the-console-without-a-string"></a>
## Написать на консоль без струны

`Console.WriteLine($"...")` in C# Не строит ни одной нити. Каждое отверстие отформатировано прямо в струну.
Выходной буфер консоли:

<!-- sample: samples/Strings.cs table -->
```csharp
Console.WriteLine($"{"item",-8}|{"qty",5}|{"price",9}");
Console.WriteLine($"{"apple",-8}|{3,5}|{1.25,9:F2}");
Console.WriteLine($"{"melon",-8}|{12,5}|{0.5,9:F2}");
```

<div class="fs-alt"></div>

<!-- sample: samples/Strings.fs table -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
printfn "%-8s|%5s|%9s" "item" "qty" "price"
printfn "%-8s|%5d|%9.2f" "apple" 3 1.25
printfn "%-8s|%5d|%9.2f" "melon" 12 0.5
```

Оба принта:

```text
item    |  qty|    price
apple   |    3|     1.25
melon   |   12|     0.50
```

Отверстия принимают каждый тип чисел, `bool`, `char`, струны и пролеты, с дополнительным выравниванием
(`{x,8}`, `{x,-8}`) и один из .NETстроки формата (`{x:X4}`, `{x:F2}`, `{x:N0}`с) .NET's
выход. `printf`Устройства имеют одинаковую ширину: `%-8s`, `%5d`, `%9.2f`. F#'s `printf` форматы в небольшом собственном буфере, который он берет обратно по мере его возвращения
([Что делает Printf](../how-to/fsharp/write-fsharp.md#what-printf-leaves-behind)).
[Текст формата](../how-to/text/format-text.md) Охватывает детали.

Текст называется UTF-8. `Console.Write` показывает, что он имеет сразу, как в .NET.

<a id="spans-reading-without-allocating"></a>
## СПАН: чтение без выделения

`string`собственный `Trim`, `Split`, `Substring` и `Replace` Создавайте новые струны, как в .NETПролет
У версий те же названия, что и у .NET's `System.MemoryExtensions` Они отвечают с размахом над оригинальными персонажами, или `Range` в них:

| .NET код, который выделяет | Код, который не |
|---|---|
| `s.Substring(i, n)` | `s.AsSpan(i, n)` |
| `s.Trim()` | `s.AsSpan().Trim()` |
| `foreach (string p in s.Split(','))` | `foreach (Range r in s.AsSpan().Split(','))`Тогда `s.AsSpan()[r]` |
| `string[] parts = s.Split(',')` | `s.AsSpan().Split(ranges, ',')`в какой-либо `Span<Range> ranges = stackalloc Range[8]` |
| `s.ToUpperInvariant()` | `s.AsSpan().ToUpperInvariant(buffer)` (см. [Изменить дело и сравнить](#change-case-and-compare)) |
| `s.Replace('-', '+')` | `chars.Replace('-', '+')` на месте или в другом пролете |

Каждая строка превращается в `ReadOnlySpan<char>` Сам по себе, так что любой параметр пролета принимает строку. Нулевая строка действует как пустая. F# преобразует строку в пролет, где метод принимает одну, через ту же конверсию (`op_Implicit`).

`Split` и `SplitAny` входить в `Span<Range>` брать .NET's `StringSplitOptions`Другой пролет
членов, которые работают как .NET:

| Для | Члены |
|---|---|
| сравнивать | `SequenceEqual`, `SequenceCompareTo`, `StartsWith`, `EndsWith`, `CommonPrefixLength` |
| поиск | `IndexOf`, `LastIndexOf`, `Contains`, `Count` |
| Поиск любого из нескольких | `IndexOfAny`, `IndexOfAnyExcept`, `IndexOfAnyInRange`и их `LastIndexOf…` и `Contains…` формы |
| обрезка | `Trim`, `TrimStart`, `TrimEnd`с белым пространством или с заданными символами |
| Чтение в кусках | `Split`, `SplitAny`, `EnumerateLines`, `EnumerateRunes` |
| другой | `Replace`, `IsWhiteSpace` |

Поиски работают на пролетах любого типа, а не только `char`: `ReadOnlySpan<int>.Contains(7)`.
`MemoryMarshal` иметь .NET's `Cast`, `AsBytes`, `Read`, `Write`, `TryRead`, `TryWrite` и `AsRef`,
видеть байты пролета в качестве других типов на месте.

<a id="new-strings"></a>
## Новые струны

`string` иметь .NET 11 членов, которые создают новую строку: `Trim`, `TrimStart` и `TrimEnd`, `Split`,
`Replace`, `ReplaceLineEndings`, `Insert`, `Remove`, `PadLeft`, `PadRight`, `Join` и `Concat`,
С их перегрузками и .NETОтветы.

- Звонок, который ничего не меняет, возвращает саму строку и ничего не выделяет, как в случае с струной. .NET.
- Новая строка использует текущий объектный распределитель.
  [временный охват](#use-a-string-for-one-iteration), Zero вернуть его
  Когда область закрывается, на куче по умолчанию она живет до выхода программы.

Если петля просто читает части строки, попробуйте `line.AsSpan().Split(',')` or `line.AsSpan().Trim()` Во-первых, избегать создания струн.

<a id="parse-numbers-from-text"></a>
## Парсовые номера из текста

`int.Parse`, `double.TryParse` и другие цифры `Parse` и `TryParse` взять
`ReadOnlySpan<char>` И даже строку. Они читают, что .NET читается в инвариантной культуре (см.
[Прочитать ввод](../how-to/text/read-input.md#parse-numbers)Так что число можно читать без
Викторина учебника помещает напечатанную строку в буфер стека и анализирует ее кусочек:

<!-- sample: samples/QuizStep2.cs check -->
```csharp
ReadOnlySpan<char> answer = buffer.Slice(0, Math.Min(length, buffer.Length));
if (Str.TryParse(answer.Trim(), out long value) && value == a + b)
{
    right++;
    Console.WriteLine("right");
}
else
{
    Console.WriteLine($"no, it's {a + b}");
}
```

<div class="fs-alt"></div>

<!-- sample: samples/QuizStep2.fs check -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Whether the answer in the buffer is a + b. Says which, as it checks.
let check length a b =
    let answer = ReadOnlySpan<char>(buffer, 0, length)
    let mutable value = 0L
    if Str.TryParse(answer.Trim(), &value) && value = int64 (a + b) then
        printfn "right"
        true
    else
        printfn "no, it's %d" (a + b)
        false

let rec quiz i right asked =
    if i > Questions then
        right, asked
    else
        let a = next 50
        let b = next 50
        match ask i a b with
        | None -> right, asked
        | Some length ->
            let gained = if check length a b then 1 else 0
            quiz (i + 1) (right + gained) (asked + 1)
```

`Str.TryParse` Более строгий парсер для `int`, `long`, `ulong` и `double`:

- Нет окружающего пространства, так что звоните. `Trim()` во-первых, как указано выше;
- не было тысячи разделителей;
- `double` Правильно округлен.

`Str.TryParseHex` См. также: Hex, with or without `0x`.

<a id="strings-in-an-arena"></a>
## Струны на арене

`Str.Format(arena, $"...")` Форматы на арене с теми же отверстиями, что и у `Console.WriteLine`.
`Str.Concat(arena, a, b)` Оба возврата не будут иметь значения, если арена не создана или заполнена.
In F#, `arena.Sprintf "n=%d" 5` Форматы на арене: C#'s `$"..."` Рукодельец не один F# Можете позвонить.

Для текста, построенного по частям, `StrBuilder.Create(arena)` занимает место `StringBuilder`с
`Append($"...")`, `Insert`, `Remove` и `Replace`. `sb.ToArenaString()` копирует текст в a
Новая нить. `StrBuilder` это [ручка](glossary.md#handle)Копии его имеют одинаковое содержание. [Текст формата](../how-to/text/format-text.md#append-to-a-builder-strbuilder.append) показывает его в использовании.

Строка арены освобождается вместе с остальной частью арены. `Restore`, `Reset` or `Destroy`После этого его нельзя использовать. Это единственное правило, которое заменяет сборщик мусора на струны:
**Струна живет ровно столько, сколько ее арена**.

<a id="keeping-a-string-past-its-arena"></a>
## Держать веревку позади своей арены

Если все, что вам нужно, это одна строка из временного расчета, используйте
[Стрелка является результатом временного прицела](../how-to/memory/temporary-scopes.md#keep-a-receipt).
Когда вы сами управляете двумя аренами, постройте строку в более долговечную или скопируйте ее там, прежде чем выпустить первую. `Str.ToArenaString(keep, s)` или звонить `ToArenaString(keep)` на `ScratchText` or `StrBuilder`.

Для коллекций проверьте, копирует ли вставка строки свои символы.

- `RefList<string>` и `RefDict` Они должны иметь ссылки, поэтому их струны должны пережить их.
  использования их коллекцией.
- `StrDict` Каждый новый ключ копируется на свою арену.

[Держите веревку](../how-to/memory/keep-a-string.md) Пройдитесь по каждому из них с кодом.

<a id="change-case-and-compare"></a>
## Изменить дело и сравнить

Сравнение текста, набранного людьми, обычно игнорирует случай: файл, называемый `README.md` or `readme.MD`HTTP-заголовок, написанный `Content-Type` or `content-type`. .NET Это делается с `ToUpper`, `ToLower` и `StringComparison` перегрузки, и все они здесь, с .NETРезультаты:

<!-- sample: samples/Casing.cs casing -->
```csharp
Check("ToUpper", "Grüße, Ελλάδα!".ToUpper() == "GRÜßE, ΕΛΛΆΔΑ!");
Check("ToLower", "ÇAĞRI".ToLowerInvariant() == "çağri");
Check("one char to one: ß stays", "ß".ToUpperInvariant() == "ß");
Check("surrogate pairs", "𐐨".ToUpperInvariant() == "𐐀");
string done = "ALREADY";
Check("unchanged is the same string",
    ReferenceEquals(done.ToUpperInvariant(), done));
```

Кассинг карт один персонаж к одному, суррогатная пара включена, как .NET в неизменяемом режиме, так что
`ß` оставаться `ß` вместо того, чтобы стать `SS`Струна, которая не меняется, возвращается сама собой.
Это новая строка с [Обычная жизнь](#new-strings). `TextInfo.ToTitleCase` следовать .NETПравила, которые сохраняют акронимы и не начинают слово после апострофа:

<!-- sample: samples/Casing.cs title -->
```csharp
Check("title case", text.ToTitleCase("the lord of the rings")
    == "The Lord Of The Rings");
Check("acronyms stay",
    text.ToTitleCase("NASA and the ESA") == "NASA And The ESA");
Check("apostrophes", text.ToTitleCase("it's o'neil") == "It's O'neil");
```

`Equals`, `Compare`, `StartsWith`, `EndsWith`, `Contains`, `IndexOf`, `LastIndexOf` и
`GetHashCode` взять `StringComparison`и `CompareInfo` брать `CompareOptions`:

<!-- sample: samples/Casing.cs compare -->
```csharp
Check("Equals ignoring case", string.Equals("README.md", "readme.MD",
    StringComparison.OrdinalIgnoreCase));
Check("StartsWith", "Content-Type: text/html"
    .StartsWith("content-type", StringComparison.OrdinalIgnoreCase));
Check("IndexOf", "Hello World"
    .IndexOf("WORLD", StringComparison.OrdinalIgnoreCase) == 6);
Check("Contains",
    "Zero C#".Contains("c#", StringComparison.CurrentCultureIgnoreCase));
Check("Compare ignoring case", string.Compare("apple", "APPLE",
    StringComparison.InvariantCultureIgnoreCase) == 0);
// The culture compares by character code, as .NET's invariant mode.
Check("capitals first", string.Compare("Banana", "apple") < 0);
```

```text
  StringComparison                   compares
  ---------------------------------  ----------------------------------------
  Ordinal                            UTF-16 code units
  OrdinalIgnoreCase                  their upper cases
  InvariantCulture                   the same as Ordinal, as in .NET's
                                     invariant mode ("Banana" before "apple")
  CurrentCulture                     the same, until the program sets a
                                     culture; then that culture's collation
  ...IgnoreCase                      the same as OrdinalIgnoreCase, until
                                     then
```

<a id="when-you-pass-no-stringcomparison"></a>
### Когда ты не сдаешь StringComparison

Как и в .NETПерегрузки без a `StringComparison` Не все сравнивают одинаково:

| Звони. | Сравнение |
|---|---|
| `StartsWith`, `EndsWith`, `IndexOf`, `LastIndexOf` с а `string` | по текущей культуре, которая является порядковой до тех пор, пока программа не установит `CultureInfo.CurrentCulture` |
| `Contains(string)` | Обычно, всегда |
| Любые перегрузки с помощью `char` или `Rune` | Обычно, всегда |

Пассажир `StringComparison.Ordinal` Сравнивать чар по чару, независимо от культуры.

<a id="comparers-and-casing-into-a-buffer"></a>
### Сравнительные приборы и корпус в буфер

`StringComparer` дает те же сравнения, что и объекты, для сборов и сортировки:

- `new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)` находка `"KEY"` под `"Key"`.
- `list.Sort(StringComparer.Ordinal)` Сортировка по коду.
- `StringComparer.Create(culture, ignoreCase)` Сравнение с культурой.
- `StringComparer.CurrentCulture` Современная культура, которая существовала, когда она была создана, как и в
  .NETПрограмма, не задающая культуры, получает от нее неизменяемый сравнитель, а не новый объект.
  каждый раз.

Изменить дело, не выделяя, `MemoryExtensions.ToUpperInvariant` и его братья и сестры пишут в пролет, который вы проходите, и пролет перегрузки сравниваются на месте.
-1:

<!-- sample: samples/Casing.cs spans -->
```csharp
Span<char> buffer = stackalloc char[32];
ReadOnlySpan<char> word = "straße";
int length = word.ToUpperInvariant(buffer);
Check("into a buffer", buffer.Slice(0, length).SequenceEqual("STRAßE"));
Check("too small", word.ToUpperInvariant(buffer.Slice(0, 3)) == -1);
Check("span comparison",
    word.Equals("STRASSE", StringComparison.OrdinalIgnoreCase) == false
    && word.StartsWith("STR", StringComparison.OrdinalIgnoreCase));
```

`System.Text.Rune` читает, пишет, казусы и классифицирует целую кодовую точку.

<a id="characters-and-encodings"></a>
## Персонажи и кодировки

`char`Методы и `System.Text.Encoding` иметь .NETИмена и результаты. `char.IsLetter`,
`IsDigit`, `IsUpper`, `ToUpper`, `GetNumericValue`, `GetUnicodeCategory` И другие знают
Каждый персонаж, а не только АССИИ, .NET Данные Unicode 10 (Unicode 16.0):

<!-- sample: samples/Unicode.cs char-methods -->
```csharp
Check("letters in any script",
    char.IsLetter('é') && char.IsLetter('ж') && char.IsLetter('中'));
Check("digits in any script",
    char.IsDigit('٣') && char.GetNumericValue('٣') == 3);
Check("numbers that aren't digits", char.IsNumber('½') && !char.IsDigit('½')
    && char.GetNumericValue('½') == 0.5 && char.GetNumericValue('Ⅻ') == 12);
Check("case", char.ToUpper('ж') == 'Ж' && char.ToLower('Σ') == 'σ'
    && char.IsUpper('Σ'));
Check("invariant case: one char to one",
    char.ToUpper('ß') == 'ß' && char.ToUpper('ı') == 'ı');
Check("categories",
    char.GetUnicodeCategory('€') == UnicodeCategory.CurrencySymbol
    && char.IsPunctuation('¿') && char.IsSymbol('+')
    && char.IsWhiteSpace('\u00A0'));
```

<div class="fs-alt"></div>

<!-- sample: samples/Unicode.fs char-methods -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
check "letters in any script"
    (Char.IsLetter 'é' && Char.IsLetter 'ж' && Char.IsLetter '中')
check "digits in any script"
    (Char.IsDigit '٣' && Char.GetNumericValue '٣' = 3.0)
check "numbers that aren't digits"
    (Char.IsNumber '½' && not (Char.IsDigit '½')
     && Char.GetNumericValue '½' = 0.5 && Char.GetNumericValue 'Ⅻ' = 12.0)
check "case"
    (Char.ToUpper 'ж' = 'Ж' && Char.ToLower 'Σ' = 'σ' && Char.IsUpper 'Σ')
check "invariant case: one char to one"
    (Char.ToUpper 'ß' = 'ß' && Char.ToUpper 'ı' = 'ı')
check "categories"
    (Char.GetUnicodeCategory '€' = UnicodeCategory.CurrencySymbol
     && Char.IsPunctuation '¿' && Char.IsSymbol '+'
     && Char.IsWhiteSpace ' ')
```

`char.ToUpper` и `ToLower` Следуйте современной культуре (см. ниже). [Культура](#cultures)), который является
Если вы не нарисуете его, то каждый шар будет отображаться в одном шаре, как в .NET. `CharUnicodeInfo` (внутри)
`System.Globalization`) ответы для кодовых точек выше U+FFFF и
`(string s, int index)` Перегрузки читают суррогатную пару как одного персонажа.

`Encoding.UTF8`, `ASCII`, `Latin1`, `Unicode` (UTF-16), `BigEndianUnicode` и `UTF32` конвертировать
Ввод, который не подходит, становится тем, что .NET Для суррогатов U+FFFD для недействительных байтов и одиноких суррогатов `?` АСКИИ не может удержать перегрузки, которые возвращают `byte[]`,
`char[]` or `string` Выделите результат. В петле можно повторно использовать буфер с пролетом
перегрузки, чтобы избежать этих распределений.

<!-- sample: samples/Unicode.cs encoding -->
```csharp
string text = "naïve ☕ 😀";
byte[] utf8 = Encoding.UTF8.GetBytes(text); // allocated
Check("UTF-8 bytes",
    utf8.Length == 15 && Encoding.UTF8.GetString(utf8) == text);

// Into a buffer: nothing allocated.
Span<byte> buffer = stackalloc byte[64];
int written = Encoding.UTF8.GetBytes(text, buffer);
Span<char> chars = stackalloc char[64];
int read = Encoding.UTF8.GetChars(buffer.Slice(0, written), chars);
Check("into a span and back", written == 15 && read == text.Length
    && Encoding.UTF8.GetByteCount(text) == 15);

// What doesn't fit becomes '?' in ASCII, a close letter in Latin-1.
byte[] ascii = Encoding.ASCII.GetBytes("naïve");
Check("ASCII", Encoding.ASCII.GetString(ascii) == "na?ve");
byte[] latin1 = Encoding.Latin1.GetBytes("Āb");
Check("Latin-1", Encoding.Latin1.GetString(latin1) == "Ab");
```

<div class="fs-alt"></div>

<!-- sample: samples/Unicode.fs encoding -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let text = "naïve ☕ 😀"
let utf8 = Encoding.UTF8.GetBytes(text) // allocated
check "UTF-8 bytes"
    (utf8.Length = 15 && Encoding.UTF8.GetString(utf8) = text)

// Into buffers made once: the span overloads allocate nothing.
let bytes: byte[] = Array.zeroCreate 64
let chars: char[] = Array.zeroCreate 64
let written = Encoding.UTF8.GetBytes(text, Span<byte>(bytes))
let read =
    Encoding.UTF8.GetChars(
        ReadOnlySpan<byte>(bytes, 0, written), Span<char>(chars))
check "into a span and back"
    (written = 15 && read = text.Length
     && Encoding.UTF8.GetByteCount(text) = 15)

// What doesn't fit becomes '?' in ASCII, a close letter in Latin-1.
let ascii = Encoding.ASCII.GetBytes("naïve")
check "ASCII" (Encoding.ASCII.GetString(ascii) = "na?ve")
let latin1 = Encoding.Latin1.GetBytes("Āb")
check "Latin-1" (Encoding.Latin1.GetString(latin1) = "Ab")
```

Чтобы остановить недействительный вход вместо его замены, создайте кодировку с помощью
`new UTF8Encoding(false, throwOnInvalidBytes: true)` И вызовите в А
[`Catch.Run`](../how-to/errors/recover-from-errors.md)- Он ловит
`DecoderFallbackException` Недействительные байты и `EncoderFallbackException` Для одиночки
суррогатная мать. `BytesUnknown` or `CharUnknown` Рассказать, что не получилось и `Index` Дает позицию
.NET UTF-32 также поддерживает строгую декодирование и кодирование.

Пределы кодирования:

- Нет никакого `Encoder` or `Decoder` объектов, без объектов резервного копирования и других кодовых страниц.
- Когда декодер UTF-16 смотрит вперед для низкой суррогатной матери, он начинает работать. `Index` может быть один или два
  байты после начала недействительной последовательности, как в .NET.

<a id="cultures"></a>
## Культура

`CultureInfo.CurrentCulture` начинается как инвариантная культура, а не система, поэтому корпус,
`string.Compare` и форматы чисел одинаковы на каждой машине, пока программа не установит его.
80 культур из .NETсобственные данные (`de-DE`, `tr-TR`, `ja-JP` И все остальное – их число.
даты, обшивку и порядок сортировки, как .NET Программа несет их таблицы только если она просит одну. [Используйте культуры и сортируйте текст](../how-to/text/use-cultures-and-sort-text.md) показывает их, сортируя в порядке языка, и собственные форматы.

<a id="what-string-has"></a>
## Что? `string` иметь

Библиотека `string` имеет членов .NET Код использует большинство.
[ссылка на ст](../reference/str.html) Имеет полный стол .NET звонков и их коллег.

| Для | Члены |
|---|---|
| основы | `Length`, индексатор, `==`, `!=`, `+`, `Equals`, `string.Empty`, `IsNullOrEmpty`, `IsNullOrWhiteSpace`, `switch` на струнах |
| Поиск (с) `char`, `string` и `Rune` перегрузки | `Contains`, `StartsWith`, `EndsWith`, `IndexOf`, `LastIndexOf`, `IndexOfAny`, `LastIndexOfAny` |
| копировать | `CopyTo`, `TryCopyTo`, `ToCharArray` |
| Создание новой струны | смотреть [Новые струны](#new-strings) |
| чешуйчатый и сравнивающий | смотреть [Изменить дело и сравнить](#change-case-and-compare) |

Струнные буквы, статические струнные поля и статические струнные массивы работают. `a + b`, `$"..."` и
`string.Format`Видишь? [Что выделяет](#what-allocates) Где результат живет.

<a id="limits"></a>
## пределы

- **`StrBuilder` Размер.** Строитель держится в лучшем случае `int.MaxValue / 2` Кодовые единицы UTF-16.
  Для большей начальной мощности дает строителю `IsCreated == false`И не использует арены
  космос.
- **Размеры таблицы Unicode.** Таблицы символов связаны только с программами, которые их используют:
  Категории занимают около 16 КБ, корпус 1,6 КБ и числовые значения 3 КБ. `IsAsciiDigit`,
  `IsAsciiLetter` и другие методы ASCII, `IsWhiteSpace` и `IsControl` простая
  Сравнение и не нужно таблицы, которая имеет значение на Commodore 64.

<a id="how-it-works"></a>
## Как это работает

- Струнный объект — это указатель метод-таблица, длина и символы. `Str.Format` (или)
  F#'s `Sprintf`) выкладывает один в памяти арены, а затем терминатор, как буквальный.
  Вот почему струна арены работает везде, где работает струна.
- A `StrBuilder` Это ручка для заголовка на арене, она растёт на месте, пока это не станет проблемой.
  Буфер по-прежнему является новейшим распределением арены.
- Буфер строителя выложен как струнный объект, именно так `Str.Format` поворачивает
  Завершенный буфер в строку без копирования.
- `Console.WriteLine($"...")` Использует пользовательский интерполированный обработчик строк.
  забуференный, кодирует текст как UTF-8 и передает каждую строку в систему; `write()` В один звонок.
- Каждая строка преобразуется в пролет, потому что библиотека определяет `AsSpan(string)`который переключается
  on C# 14-й гласный перевод из `string` to `ReadOnlySpan<char>`.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- `lib/Str.cs`, `lib/StrBuilder.cs` и `lib/Console.cs` Добавить в основную библиотеку `string`.
  `lib/Str.cs` имеет промежуточное оперирование и `Str.Format`; `lib/SpanSearch.cs` имеет остальную часть
  `MemoryExtensions` (Перенаправлено с `…Any…` обыски, `Count`, `Replace`, `EnumerateLines` и
  другие).
- `lib/Out.cs` Это буферизованный консольный писатель.
- `scripts/text-check` Сравнение, сравнение и `Rune` с .NETнад каждой кодовой точкой
  и миллионы струн.
- Примеры на этой странице взяты из `samples/Strings.cs`, `samples/Casing.cs` и
  `samples/Unicode.cs`с F# близнецы в `samples/Strings.fs` и `samples/Unicode.fs`Программы этикеток являются
  `sdk/test/fixtures/temporarydocs/Labels.cs` и его F# Близнец.
