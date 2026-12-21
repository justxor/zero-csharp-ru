> Машинный перевод · [Оригинал](../../../../docs/how-to/text/format-text.md)

---
title: Format text index: 2
---

<a id="format-text"></a>
# Текст формата

Вы печатаете таблицу. Количества 7, 42 и 100 должны выстраиваться справа, и каждая цена должна показывать два десятичных знака. Перед тем, как выбрать формат, нарисуйте нужный текст.

```text
[    7] [3.00]
[   42] [3.14]
[  100] [3.50]
```

Скобки облегчают подсчет пространства. `{42,5}`5 резервов не менее пяти мест. Две цифры оставляют три места слева.
`{3.14159:F2}`, `F2` округляет отображаемое число до двух десятичных знаков.
Число, которое вы рассчитываете, остается прежним.

Вы можете отправить результат прямо на экран или оставить строку на потом. [петля без мусорщика](../../concepts/strings.md).

<a id="write-to-stdout-consolewrite-and-consolewriteline"></a>
## Напишите в Stdout: `Console.Write` и `Console.WriteLine`

`Console.WriteLine` Для этого нужно выбрать строку, формат строки с `{0}` дырки, интерполированная струна или
простой величины, как в .NET:

<!-- sample: samples/Keys.cs write -->
```csharp
Console.WriteLine("Hello, {0}!", "world");
Console.WriteLine($"[{42,5}] [{3.14159:F2}] [{true}]");
Console.Write(1.5m);
Console.Write(' ');
Console.Write(0.1f);
Console.Write(' ');
Console.WriteLine(ulong.MaxValue);
```

<div class="fs-alt"></div>

<!-- sample: samples/Keys.fs write -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
Console.WriteLine("Hello, {0}!", "world")
Console.WriteLine($"[{42,5}] [{3.14159:F2}] [{true}]")
Console.Write(1.5m)
Console.Write(' ')
Console.Write(0.1f)
Console.Write(' ')
Console.WriteLine(UInt64.MaxValue)
```

Он печатает:

```text
Hello, world!
[   42] [3.14] [True]
1.5 0.1 18446744073709551615
```

In C#, `Console.WriteLine($"...")` Каждое отверстие отформатировано прямо в выходной буфер, поэтому оно не стоит памяти, как бы часто оно ни работало. F#, `printf` и `printfn` Пишите прямо на выходе и не стройте ни строчки. F# компилятор делает по вызову, формат объекта, остается на куче, поэтому в цикле, который работает в течение нескольких часов, печатают куски с помощью
`Console.Write` ([Что делает струну и как ее избежать](#what-makes-a-string-and-how-to-avoid-it)).

- `Console.Write` оставляет строку открытой, как для подсказки, и показывает ее текст сразу, как в .NET.
  `Console.WriteLine` Напишите всю строку в один ход.
- `Console.Write(x)` и `Console.WriteLine(x)` без `$"..."` взять нитку, пролет, а
  `char`, a `bool`любое число или `object`, чья `ToString()` распределяет.
- `Console.WriteLine("{0,8:F2}", x)` работать через `string.Format`которые также распределяются.
- `Out`, класс библиотеки `Console` Прописывает через
  [Вне и внутри](../../concepts/glossary.md#out-and-in)Это быстрее для большого объема производства.
  `Out.Write` Хранит текст без новой строки, пока буфер не будет заполнен. `In.ReadLine` or
  `Console.ReadKey` Выписывать его перед чтением, пока `Out.Flush()`или до окончания программы
  кончается или проваливается.

<a id="holes-values-alignment-and-format"></a>
## Отверстия: значения, выравнивание и формат

Дыра принимает каждый тип чисел, `bool`, `char`После того, как значение выравнивается, `{x,8}` or `{x,-8}`и факультативный формат, `{x:F2}`или оба,
`{x,6:F1}`Чтобы выстроить стол, дайте каждой колонке ширину:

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

| Дыра | Результат | Почему |
|---|---|---|
| `{42,5}` | `   42` | Положительные ширины прокладки слева |
| `{42,-5}` | `42   ` | отрицательная ширина прокладок справа |
| `{"toolong",3}` | `toolong` | значение, которое шире ширины, не разрезается |
| `{3.5,6:F1}` | `   3.5` | выравнивание и форматирование вместе |
| `{0.1 + 0.2}` | `0.30000000000000004` | Без формата, самый короткий текст, который читается обратно как тот же двойник. |
| `{0.000001}` | `1E-06` | .NETНаучная форма, ниже 0,0001 и выше 1017 |
| `{true}` | `True` | как бы .NET |

Формат является одним из .NETстандартные форматы, такая же дыра, `ToString` и `string.Format` взять, с .NET"Существующий характер" для персонажа:

| Формат | Средства | Точность по умолчанию | Пример |
|---|---|---|---|
| `D`n | целые числа: по крайней мере n цифр; знак не считается | | `{7:D3}` is `007`, `{-7:D3}` is `-007` |
| `X`n, `x`n | целые числа: шестнадцатеричный, верхний или нижний регистр, по меньшей мере n цифр; отрицательное значение печатает комплемент двух типов на ширине типа | | `{255:X}` is `FF`, `{-1:X}` is `FFFFFFFF` |
| `B`n | целые числа: бинарные | | `{5:B8}` is `00000101` |
| `F`n | n десятичных знаков | 2 | `{3.14159:F2}` is `3.14`; `{2.5:F0}` is `2`, привязка к четной цифре |
| `N`n | n десятичных знаков, с тысячами разделителей | 2 | `{1234567.891:N2}` is `1,234,567.89` |
| `E`n | Научный, n десятичных знаков | 6 | `{1234.56:E2}` is `1.23E+003` |
| `G`n | n значащих цифр, научных, когда это короче | все цифры | |
| `P`n | умножить на 100, с ` %` | 2 | `{0.1234:P1}` is `12.3 %` |
| `C`n | Инвариантный валютный знак | 2 | `¤1,234.50`, `(¤1,234.50)` |
| `R` | Самый короткий текст, который читается обратно как то же самое значение | | |

<a id="nets-format-strings-tostring-stringformat-and-tryformat"></a>
## .NETстроки формата: `ToString`, `string.Format` и `TryFormat`

Каждое число (целые числа), `double`, `float`, `Half` и `decimal`) берет .NETСтандартные форматы строк, те, что в [стол выше](#holes-values-alignment-and-format)Результатом является
.NETs, характер для характера, в современной культуре, которая начинается как инвариантная.
Эти отрывки, `Is(text, expected)` Это помощник образца; он проверяет, что две струны равны, и каждый чек проходит:

<!-- sample: samples/Formats.cs integers -->
```csharp
int count = 1234567;
Is(count.ToString("N0"), "1,234,567");
Is(count.ToString("D9"), "001234567");
Is(255.ToString("X4"), "00FF");
Is((-1).ToString("x"), "ffffffff");
Is(5.ToString("B8"), "00000101");
```

`double`, `float` и `Half` напечатать точное двоичное значение, округленное до того, что запрашивает формат,
Без формата они печатают самый короткий текст, который читается назад, как .NET Core 3.0 и более поздние версии:

<!-- sample: samples/Formats.cs doubles -->
```csharp
double sum = 0.1 + 0.2;
Is(sum.ToString(), "0.30000000000000004");
Is(sum.ToString("F2"), "0.30");
Is(1234.5678.ToString("N2"), "1,234.57");
Is(0.1234.ToString("P1"), "12.3 %");
Is(1234.56.ToString("E2"), "1.23E+003");
// 0.125 is exact in binary: a tie, so the even digit.
Is(0.125.ToString("F2"), "0.12");
```

`decimal` и целые числа окружают связи от нуля, и `decimal` Сохраняет свои нулевые значения:

<!-- sample: samples/Formats.cs decimal -->
```csharp
decimal price = 2.675m;
Is(price.ToString("F2"), "2.68");
Is(1.50m.ToString(), "1.50");
Is(1234567.891m.ToString("N"), "1,234,567.89");
Is((-0.001m).ToString("F2"), "0.00");
```

`string.Format` и `StringBuilder.AppendFormat` брать .NET"дырки",
`{index[,alignment][:format]}`Просторный `$"..."` как строка компилируется в `string.Format`:

<!-- sample: samples/Formats.cs format -->
```csharp
string row = string.Format("[{0,5}][{0,-5}][{1,8:F2}]", 42, 3.14159);
Is(row, "[   42][42   ][    3.14]");
double celsius = 21.456;
Is($"{celsius:F1} °C", "21.5 °C");
Is($"|{255,-6:x}|{5,6:B4}|", "|ff    |  0101|");
```

`TryFormat` Он пишет в пролет, который вы не предоставляете и не выделяет ничего.
Не пишется, когда пролет слишком короткий:

<!-- sample: samples/Formats.cs tryformat -->
```csharp
Span<char> buffer = stackalloc char[16];
bool fits = 1234.5.TryFormat(buffer, out int written, "N1");
Check("TryFormat writes into the span",
    fits && buffer.Slice(0, written).SequenceEqual("1,234.5"));
Check("TryFormat that doesn't fit writes nothing",
    !long.MinValue.TryFormat(buffer.Slice(0, 8), out written, "N0")
    && written == 0);
```

Каждая перегрузка требует `IFormatProvider`:

| поставщик | дарить |
|---|---|
| `CultureInfo.InvariantCulture` | Текст инвариантной культуры |
| Встроенная культура, такая как `CultureInfo.GetCultureInfo("de-DE")` | текст этого языка (см. [Встроенные культуры](use-cultures-and-sort-text.md#built-in-cultures)) |
| a `NumberFormatInfo` свой собственный | его разделители, знаки и узоры (см. [Форматы собственных](use-cultures-and-sort-text.md#formats-of-your-own)) |

Пользовательский формат, такой как `"0.00"` or `"#,##0"` не поддерживается и бросает `FormatException`как и непроходимые отверстия, такие как `"{0:F2"`.

Даже когда `int.TryFormat` записывает в существующий буфер без выделения, метод помечается [`[NoAlloc]`](../memory/check-a-method-never-allocates.md#other-library-calls) SDK не может следовать вызову, который просматривает формат номера культуры.

<a id="round-a-value-mathround-and-decimalround"></a>
## Круглая величина: `Math.Round` и `decimal.Round`

Формат округляет только текст. Чтобы округлить само значение, за общую сумму или цену, используйте
`Math.Round` or `decimal.Round`Они занимают несколько мест и `MidpointRounding`:

- `ToEven`, дефолт (округление банкира);
- `AwayFromZero`;
- Одно из направлений `ToZero`, `ToNegativeInfinity` и `ToPositiveInfinity`.

Как и в .NET 11, a `double` округлено от его точного двоичного значения. Так что 2.675, который `double` 2.67499999..., округление вниз. `decimal` Вмещает ровно 2.675, галстук:

<!-- sample: samples/Decimals.cs rounding -->
```csharp
// 2.675 as a double is really 2.67499999999999982236431605997...
Check("double", Math.Round(2.675, 2) == 2.67);
// As a decimal it is exactly 2.675: a tie, to the even digit.
Check("decimal tie", Math.Round(2.675m, 2) == 2.68m);
Check("decimal tie, even", Math.Round(2.665m, 2) == 2.66m);
Check("away from zero",
    Math.Round(2.665m, 2, MidpointRounding.AwayFromZero) == 2.67m);
Check("down", decimal.Round(-2.341m, 2,
    MidpointRounding.ToNegativeInfinity) == -2.35m);
Check("to an integer", Math.Round(2.5m) == 2m
    && Math.Round(2.5m, MidpointRounding.AwayFromZero) == 3m);
```

<div class="fs-alt"></div>

<!-- sample: samples/Decimals.fs rounding -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// 2.675 as a double is really 2.67499999999999982236431605997...
check "double" (Math.Round(2.675, 2) = 2.67)
// As a decimal it is exactly 2.675: a tie, to the even digit.
check "decimal tie" (Math.Round(2.675M, 2) = 2.68M)
check "decimal tie, even" (Math.Round(2.665M, 2) = 2.66M)
check "away from zero"
    (Math.Round(2.665M, 2, MidpointRounding.AwayFromZero) = 2.67M)
check "down"
    (Decimal.Round(-2.341M, 2, MidpointRounding.ToNegativeInfinity) = -2.35M)
check "to an integer"
    (Math.Round 2.5M = 2M
     && Math.Round(2.5M, MidpointRounding.AwayFromZero) = 3M)
```

Преобразование между ними также точно, как и в .NET. A `double` становится десятичной ближайшей к своему двоичному значению (до 28 мест), и `decimal` ближайший `double`. `Convert.ToInt32` и другой `Convert` методы округляют половину до четного, в то время как литый усечен:

<!-- sample: samples/Decimals.cs conversions -->
```csharp
// A double becomes its exact value, to 28 places at most. (Not
// (decimal)1.23: the compiler converts a constant itself.)
double rate = 1.23;
Check("from double",
    (decimal)rate == 1.2299999999999999822364316060m);
Check("to double", (double)0.1m == 0.1);
Check("Convert rounds", Convert.ToInt32(2.5m) == 2
    && Convert.ToInt32(3.5m) == 4);
Check("a cast truncates", (int)3.9m == 3);
```

<div class="fs-alt"></div>

<!-- sample: samples/Decimals.fs conversions -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A double becomes its exact value, to 28 places at most.
let rate = 1.23
check "from double" (decimal rate = 1.2299999999999999822364316060M)
check "to double" (float 0.1M = 0.1)
check "Convert rounds"
    (Convert.ToInt32 2.5M = 2 && Convert.ToInt32 3.5M = 4)
check "int truncates" (int 3.9M = 3)
```

Остальная часть `decimal`Члены (-и)`Clamp`, `CopySign`, `GetBits`, `IsInteger`, `ToOACurrency` И другие тоже там, и проверяются по каждой цели.

<a id="write-to-stderr-consoleerror"></a>
## Напишите в Stderr: `Console.Error`

Результаты программы и ее жалобы - это разные вещи.
`tool > results.txt` хочет получить результаты в файле, а также предупреждение или ошибку на экране;
где они это увидят. Стандартная ошибка - это второй поток для этого, и `Console.Error` Пишите об этом, как в .NET:

<!-- sample: samples/SmallConsoleError.cs error -->
```csharp
// The program's output goes to standard output; messages about
// how it went, to standard error, which a pipe or a > leaves on
// the terminal.
Console.WriteLine("out 0: the results");
Console.Error.Write("err 0: lines skipped: ");
Console.Error.WriteLine(skipped);
```

<div class="fs-alt"></div>

<!-- sample: samples/SmallConsoleError.fs error -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The program's output goes to standard output; messages about
// how it went, to standard error, which a pipe or a > leaves on
// the terminal.
printfn "out 0: the results"
eprintfn "err 0: lines skipped: %d" skipped
```

На терминале он печатает:

```text
out 0: the results
err 0: lines skipped: 2
```

`Console.Error` это `TextWriter`Каждый `Write` и `WriteLine` Выходить сразу, как в .NET,
Сначала записывайте все, что `Out` Так что на терминале, где оба потока заканчиваются, линии выходят в том порядке, в котором их написала программа:

```text
 Out.Write("a\n")    Out's buffer: "a\n"        terminal:
 Console.Error       Out's buffer written ───►  a
   .WriteLine("b")   then "b\n" to stderr ───►  b
```

- `Console.Error.Write` принимает те же типы, что и `Console.Write`Но `$"..."` Выделяют там:
  .NET's `TextWriter` не имеет интерполированного струнного обработчика, поэтому `$"..."` Построить струну, которая
  Никогда не освобождался. Пишите по частям по одной, как было сказано выше.
- `Console.SetError(writer)` посылать `Console.Error` Где-то в другом месте.
- `Console.Out` это `TextWriter` для стандартного выпуска и `Console.OpenStandardError()` дает
  `Stream` для байтов.
- DOS и Commodore 64, которые не имеют стандартной ошибки, `Console.Error`
  На экране появляется надпись, как `Console.WriteLine` Правда.

<a id="what-makes-a-string-and-how-to-avoid-it"></a>
## Что делает струну и как ее избежать

на родном языке Zero, форматирование новой строки на куче по умолчанию оставляет ее там до выхода. Для вывода напишите непосредственно. Для расчета, который присоединяется к существующим строкам и считывает длину результата, начните с
[временный охват](../../concepts/strings.md#use-a-string-for-one-iteration).
SDK может проверить эту конкатенацию. Он не может проверить каждого помощника форматирования внутри области.

| Код | Делает нитку? | В петле используйте вместо |
|---|---|---|
| `Console.WriteLine($"...")`, `Console.Write($"...")` | no | |
| F#'s `printf` и `printfn` | Нет, но каждый вызов оставляет свой объект формата на куче (и закрытие на значение с четвертого на). | `Console.Write`- по частям ([учебник](../../tutorial/print-questions.md) измеряет его |
| `x.TryFormat(span, ...)` | no | |
| `x.ToString("F2")`, `string.Format(...)`, `Console.WriteLine("{0}", x)` | да | `TryFormat` в пролете, или `Str.Format` |
| `string s = $"..."`, цифры в `+` (`"n=" + 5`), F#'s `sprintf` | да | `Str.Format(arena, $"n={5}")`, F#'s `arena.Sprintf` |
| `Console.Error.WriteLine($"...")` | да | Пишите части по одной за раз |
| `sb.Append($"...")` и `sb.Append(5)` на `StringBuilder` | Да: текст сначала делается как строка, а затем копируется в виде строки. | Те же призывы к `StrBuilder`который выходит прямо на его арену |

Библиотека `$"..."` Обработчики форматируют каждое отверстие, когда компилятор посещает его, прямо в то место, куда идет текст: стад, новая строка на арене или `StrBuilder`Следующие две секции показывают последние две. [арена](../../concepts/glossary.md#arena) Это блок памяти, который освобождает все в нем сразу.

<a id="make-a-string-strformatarena-"></a>
## Сделайте струну: `Str.Format(arena, $"...")`

Викторина содержит линию для каждого неправильного ответа. Игроку нужны все эти линии вместе в конце, так что область вопроса закрывается слишком рано. Образец создает арену, названную `keep` Перед первым вопросом и форматирует каждую строку прямо в нее.

<!-- sample: samples/Quiz.cs record -->
```csharp
else
{
    Console.WriteLine($"no, it's {a + b}");
    // Kept until the end, so the string is built in `keep`, not in
    // the buffer the next answer overwrites.
    mistakes.Add(Str.Format(keep, $"  {a} + {b} = {a + b}, not {value}")!);
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Quiz.fs record -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Kept until the end, so the line is made in `keep`, not on the heap for
// good (sprintf's) or in the buffer the next answer overwrites.
let remember a b (answer: int64) =
    let line = keep.Sprintf "  %d + %d = %d, not %d" a b (a + b) answer
    mistakes.Add(line) |> ignore
```

Здесь `keep` Это арена, которая длится до окончания программы. Одна из струн, которую она хранит, напечатана в конце викторины как `  5 + 0 = 5, not 7`.

- Результатом является обычная строка, выложенная в памяти арены, поэтому она работает в любом месте.
  И так будет до тех пор, пока арена не будет восстановлена или разрушена.
- `Str.Format` возвращается нулевой, если арена не создана или заполнена.
- F# пишет `arena.Sprintf` для `Str.Format`с `sprintf`Формат. `sprintf` Сама делает
  струна, которая никогда не освобождается, как `ToString` Правда.
- Чтобы держать струну за царапинами, см. [Держите веревку](../memory/keep-a-string.md).

<a id="append-to-a-builder-strbuilderappend"></a>
## Добавить к застройщику: `StrBuilder.Append($"...")`

A `StrBuilder` занимает место `StringBuilder`Он собирает текст на своей арене в течение нескольких звонков и растет, как ему нужно. `Append` брать `$"..."` И еще:

<!-- sample: samples/Strings.cs builder-append -->
```csharp
StrBuilder sb = StrBuilder.Create(s_arena, 16);
for (int i = 0; i < 200; i++)
    sb.Append($"{i},");
Check("grows past capacity: 690 chars", sb.Length == 690);
Check("contents start", sb.AsSpan().StartsWith("0,1,2,3,"));
Check("contents end", sb.AsSpan().EndsWith("198,199,"));
```

- `Append` Возвращает ложные, если строитель не создан или арена заполнена.
- Прочитайте результат с `sb.AsSpan()` (действительно до следующего `Append`или копировать его в строку
  с `sb.ToArenaString(target)`.

Текст можно изменить там, где он есть. `StringBuilder`Имена: `Replace` (текст или шар, необязательно в пределах диапазона), `Insert`, `Remove` и индексатор:

<!-- sample: samples/Strings.cs builder-edit -->
```csharp
StrBuilder text = StrBuilder.Create(s_arena);
text.Append("the cat sat on the mat");
text.Replace("at", "og");           // "the cog sog on the mog"
text.Insert(0, "Look: ");           // "Look: the cog sog on the mog"
text.Remove(10, 4);                 // "Look: the sog on the mog"
text[6] = 'T';                      // "Look: The sog on the mog"
```

Они дают .NETРезультаты:

- `Replace` Заменить налево направо.
- Индекс вне диапазона или пустая строка для замены завершает программу, как .NET Броски.
- `Insert`и a `Replace` что делает текст длиннее, возвращает ложный, если арена заполнена,
  Оставить текст таким, каким он был.
- Текст может исходить от самого строителя, как в `sb.Insert(0, sb.AsSpan())`.
- A `ScratchText` имеют те же методы.

<a id="text-you-need-only-for-a-while"></a>
## Текст, который вам нужен только на некоторое время

Каждый `Str.Format` берёт память с арены до тех пор, пока она не будет сброшена. Создавайте текст, который вам нужен, только на некоторое время. `ScratchText` внутри `Arena.Scratch`который освобождает его, когда обратный звонок возвращается (см. [царапина памяти](../../concepts/glossary.md#scratch-memory)Копировать только результат:

<!-- sample: samples/Strings.cs scratch -->
```csharp
// Or build in scratch memory and copy only the result out: the
// draft goes when the callback returns, the copy stays in s_arena.
string? kept = Arena.Scratch(ref s_arena,
    static (scoped ScratchScope scratch, scoped ref Arena keep) =>
    {
        ScratchText draft = scratch.Text();
        for (int i = 0; i < 50; i++)
            draft.Append($"{i} ");
        return draft.ToArenaString(keep);
    });
```

Струна, которую вы только печатаете, не нуждается в арене вообще: напишите ее с помощью `Console.WriteLine`.

<a id="smaller-programs-hexof"></a>
## Меньшие программы: `Hex.Of`

На Commodore 64 дырки стоят места. Программа, дырки которой все строки и целые числа без формата, остается маленькой: библиотека печатает те же самые тексты в меньшем количестве кода. Первое отверстие с форматом (`{x:X4}`), или типа `double` or `decimal`Привлекает .NETформатирование, около 12 КБ для целых чисел и еще 14 КБ для двойных.

Для Шекса, `Hex.Of` печатает те же цифры, что и `{x:X4}` с собственной петлей, около 1,7 КБ на C64:

<!-- sample: samples/SmallBuilders.cs hex -->
```csharp
// Hex.Of(x, 4) prints what {x:X4} does, without .NET's
// formatting: a negative value at its type's width, .Lower for
// lower case, and an alignment as for any hole.
string? hex = Str.Format(arena,
    $"{Hex.Of(255, 4)}|{Hex.Of(-1)}|{Hex.Of((sbyte)-2)}|"
    + $"{Hex.Of(171).Lower}|{Hex.Of(10, 4),6}");
Check("Hex.Of", hex == "00FF|FFFFFFFF|FE|ab|  000A");
```

<a id="whats-not-supported"></a>
## Что не поддерживается

- **Нет дырок других типов.** Структура или класс в яме не компилируется, если только это не
  реализация `ISpanFormattable`Вместо этого отформатируйте его поля или назовите его `ToString()`который
  распределяет.
- **Никаких пользовательских форматов.** Без культуры и без `NumberFormatInfo` В вашем случае форматирование является
  инвариантный: `.` как десятичная точка, `,` между тысячами. Такой формат, как
  `{x:0.00}` бросать `FormatException`использовать стандартный, такой как `{x:F2}`.
- **Дыра длиннее 64 символов** (`{x:F100}`) отформатирована в собственную строку, которая
  распределяет.
- **Выходной сигнал UTF-8.** `Console` Кодирует то, что вы пишете как UTF-8, и непарную суррогатную мать.
  Становится U+FFFD.

См. также: [Строки без GC](../../concepts/strings.md), а также справочные страницы для
[`Out`](../../reference/out.html), [`Str`](../../reference/str.html) и
[`StrBuilder`](../../reference/strbuilder.html).

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- `samples/Formats.cs` проверяет результаты формата на каждой цели и
  `scripts/format-check/check-formats.sh` Сравнение форматирования с .NETболее чем миллионы
  ценностей.
- `samples/Decimals.cs` Проверка округления, конверсии и остальных `decimal`Члены группы на
  каждой цели и `scripts/decimal-fuzz/fuzz-decimal.sh` Сравните их с .NETконец
  миллионов ценностей.
- `samples/Strings.cs` и `samples/Formats.cs` Проверьте отверстие и формат примеры в
  столики. `samples/QuizStep1.cs` Для каждого номера с `{a,2}` Так что вопросы выстраиваются в линию.
- Остальные выдержки взяты из `samples/Keys.cs`, `samples/SmallConsoleError.cs`,
  `samples/Quiz.cs` и `samples/SmallBuilders.cs`.
