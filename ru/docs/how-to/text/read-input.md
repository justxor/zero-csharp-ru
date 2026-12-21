> Машинный перевод · [Оригинал](../../../../docs/how-to/text/read-input.md)

---
title: Read input from the user index: 1
---

<a id="read-input-from-the-user"></a>
# Читать ввод от пользователя

Тип `Ada`Нажмите Enter, затем введите `x` Программа хочет получить полное имя, но только первую букву в следующей строке. `x` или ключом ввода после `Ada`?

```text
Input            A   d   a   [end of line]   x   [end of line]
ReadLine         |-------- consumed ------|   |
Read                                          ^
```

A **линейный конец** Это символ или пара символов, которые отделяют одну строку ввода от следующей. `ReadLine` Он поглощает окончание и оставляет его из возвращенного текста. `x`.

Мы будем использовать это поведение, чтобы поприветствовать кого-то, а затем прочесть номер. Для долгого сеанса мы будем использовать одно и то же пространство для каждой строки, чтобы программа не продолжала выделять строки.

<a id="read-a-line"></a>
## Прочитайте строку

`Console.ReadLine()` возвращает следующую строку без окончания ее строки, и `Console.Read()` тот
Следующий персонаж:

<!-- sample: samples/Keys.cs read -->
```csharp
Console.Write("Your name? ");
string? name = Console.ReadLine();
Console.WriteLine($"Hello, {name}.");
int c = Console.Read();
Console.WriteLine($"Read: {(char)c}");
```

<div class="fs-alt"></div>

<!-- sample: samples/Keys.fs read -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
Console.Write("Your name? ")
let name = Console.ReadLine()
printfn "Hello, %s." name
let c = Console.Read()
printfn "Read: %c" (char c)
```

С `Ada`Тогда `x` на следующей строке, в качестве входного, он печатает:

```text
Your name? Hello, Ada.
Read: x
```

- В конце входа, `ReadLine` возвращает нулевой и `Read` Вернуться -1, как в .NET.
- `Console.Write` Показывает подсказку сразу, до того, как программа подождет.
- Каждый `ReadLine` Делает новую строку, и ничто не освобождает её.
  Программа, которая читает строки в течение нескольких часов, должна вместо этого читать их в буфер (см.
  [Читать строки, не делая строк](#read-lines-without-making-strings)).

<a id="parse-numbers"></a>
## Парные числа

`int.Parse`, `double.TryParse` Остальное работает как в .NETОни работают на каждом целочисленном типе,
`double`, `float`, `Half` и `decimal`При каждой перегрузке:

- a `string` или `ReadOnlySpan<char>`, так что кусок буфера идет прямо в;
- a `NumberStyles`;
- an `IFormatProvider`.

По умолчанию культура является инвариантной: десятичная точка является `.` и групповой разделитель
`,`. A `NumberFormatInfo` Измените их (см. ниже).
[Форматы собственных](use-cultures-and-sort-text.md#formats-of-your-own)).

В этих отрывках, `Check(name, condition)` является помощником образца: он сообщает, имеет ли условие (см. [Проверка()](../../concepts/glossary.md#opaque-and-check)Каждый чек проходит:

<!-- sample: samples/Parsing.cs integers -->
```csharp
int answer = int.Parse("42");
Check("int.Parse", answer == 42);
Check("whitespace and a sign", int.Parse(" -17 ") == -17);
Check("thousands", int.Parse("1,234,567", NumberStyles.Number) == 1234567);
Check("hex", int.Parse("ff", NumberStyles.HexNumber) == 255);
Check("hex is the bits", sbyte.Parse("FF", NumberStyles.HexNumber) == -1);

Check("TryParse", int.TryParse("12345", out int parsed) && parsed == 12345);
Check("not a number", !int.TryParse("12a", out parsed) && parsed == 0);
Check("too large", !int.TryParse("2147483648", out parsed));
Check("null", !int.TryParse((string?)null, out parsed));
```

<div class="fs-alt"></div>

<!-- sample: samples/Parsing.fs integers -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let answer = Int32.Parse("42")
check "Int32.Parse" (answer = 42)
check "whitespace and a sign" (Int32.Parse(" -17 ") = -17)
check "thousands" (Int32.Parse("1,234,567", NumberStyles.Number) = 1234567)
check "hex" (Int32.Parse("ff", NumberStyles.HexNumber) = 255)
check "hex is the bits" (SByte.Parse("FF", NumberStyles.HexNumber) = -1y)

// TryParse's out value comes back with the result, as a pair.
check "TryParse"
    (match Int32.TryParse("12345") with
     | true, parsed -> parsed = 12345
     | false, _ -> false)
check "not a number" (Int32.TryParse("12a") = (false, 0))
check "too large" (not (fst (Int32.TryParse("2147483648"))))
check "null" (not (fst (Int32.TryParse(null: string))))
```

In F#, `Int32.TryParse("12a")` возвращает результат и значение в виде пары, `(false, 0)`Как это делает в .NET.

<a id="bad-input"></a>
### Плохой вход

| Ввод | `Parse` | `TryParse` |
|---|---|---|
| число, которое соответствует | возвращает его | возврат `true` и устанавливает ценность |
| Текст, который не является числом | бросать `FormatException` | возврат `false`значение 0 |
| число слишком большое для данного типа | бросать `OverflowException` | возврат `false`значение 0 |

Бросок завершает программу, если только [`Catch.Run`](../../concepts/glossary.md#catch.run) Ждет его (см.) [Восстановление от ошибок](../errors/recover-from-errors.md)Для ввода, использования `TryParse`Только А `NumberStyles` .NET Отказы, такие как `AllowHexSpecifier` для `double`, делает `TryParse` Бросай.

<a id="doubles-and-decimals"></a>
### Двойные и десятичные числа

`double`, `float` и `Half` правильно округлены от каждой заданной цифры, как в .NETТак что
текст `ToString` Вернемся к той же самой ценности:

<!-- sample: samples/Parsing.cs doubles -->
```csharp
double pi = double.Parse("3.14159");
Check("double.Parse", pi == 3.14159);
Check("exponent", double.Parse("6.02e23") == 6.02e23);
Check("thousands by default", double.Parse("1,000.5") == 1000.5);
Check("too large is Infinity",
    double.Parse("1e400") == double.PositiveInfinity);
Check("too small is 0", double.Parse("1e-400") == 0);
Check("symbols", double.IsNaN(double.Parse("NaN"))
    && double.Parse("-Infinity") == double.NegativeInfinity);
Check("TryParse", double.TryParse("2.5", out double half) && half == 2.5);
Check("not a number", !double.TryParse("2.5.1", out half));
```

<div class="fs-alt"></div>

<!-- sample: samples/Parsing.fs doubles -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let pi = Double.Parse("3.14159")
check "Double.Parse" (pi = 3.14159)
check "exponent" (Double.Parse("6.02e23") = 6.02e23)
check "thousands by default" (Double.Parse("1,000.5") = 1000.5)
check "too large is Infinity" (Double.Parse("1e400") = infinity)
check "too small is 0" (Double.Parse("1e-400") = 0.0)
check "symbols"
    (Double.IsNaN(Double.Parse("NaN"))
     && Double.Parse("-Infinity") = -infinity)
check "TryParse" (Double.TryParse("2.5") = (true, 2.5))
check "not a number" (not (fst (Double.TryParse("2.5.1"))))
```

`decimal.Parse` Деньги читаются как .NET"S" делает, с `NumberStyles.Number` по умолчанию:

- групповые сепараторы и следящий знак хороши;
- не является экспонентой (`NumberStyles.Float` позволяет один;
- Он сохраняет каждую данную цифру, также следя за нулями;
- Он обогнал 28-е место, наполовину до четного.

<!-- sample: samples/Parsing.cs decimals -->
```csharp
decimal price = decimal.Parse("1,234.50");
Check("decimal.Parse", price == 1234.50m);
Check("keeps the scale", price.ToString() == "1234.50");
Check("trailing sign", decimal.Parse("5-") == -5m);
Check("no exponent by default", !decimal.TryParse("1e3", out _));
Check("exponent with Float",
    decimal.Parse("1e3", NumberStyles.Float) == 1000m);
// Past 28 places, rounded half to even.
Check("rounded", decimal.Parse("0.12345678901234567890123456785")
    == 0.1234567890123456789012345678m);
Check("too large", !decimal.TryParse("1e29",
    NumberStyles.Float, null, out _));
```

<div class="fs-alt"></div>

<!-- sample: samples/Parsing.fs decimals -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let price = Decimal.Parse("1,234.50")
check "Decimal.Parse" (price = 1234.50M)
check "keeps the scale" (string price = "1234.50")
check "trailing sign" (Decimal.Parse("5-") = -5M)
check "no exponent by default" (not (fst (Decimal.TryParse("1e3"))))
check "exponent with Float"
    (Decimal.Parse("1e3", NumberStyles.Float) = 1000M)
// Past 28 places, rounded half to even.
check "rounded"
    (Decimal.Parse("0.12345678901234567890123456785") =
        0.1234567890123456789012345678M)
check "too large"
    (not (fst (Decimal.TryParse("1e29", NumberStyles.Float, null))))
```

<a id="a-stricter-parser-strtryparse"></a>
### Более строгий парсер: `Str.TryParse`

Библиотека `Str.TryParse` читать `int`, `long`, `ulong` и `double`и принимает меньше, чем
`TryParse` делает:

- Нет белого пространства вокруг номера, так что звоните. `Trim()` Сначала;
- Не было тысячи сепараторов.

`Str.TryParseHex` читает шестнадцать цифр, с дополнительными `0x`Викторина ниже использует `Str.TryParse`.

<a id="read-lines-without-making-strings"></a>
## Читать строки, не делая строк

Библиотека `In` класс (см. [Вне и внутри](../../concepts/glossary.md#out-and-in)) читать строку в а `Span<char>` Ничего не выделяется на линию, что имеет значение, когда ничто не освобождается. Остальная часть этого раздела создает цикл ответов на викторину учебника таким образом.

<a id="give-the-line-somewhere-to-go"></a>
### Дайте линии куда-нибудь, чтобы пойти

Буфера на стеке достаточно для коротких ответов:

<!-- sample: samples/QuizStep2.cs buffer -->
```csharp
// Each answer is read into this; nothing is allocated per question.
Span<char> buffer = stackalloc char[32];
int right = 0, asked = 0;
```

<div class="fs-alt"></div>

<!-- sample: samples/QuizStep2.fs buffer -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Each answer is read into this, made once: nothing is allocated per
// question. A span can't be a module-level value, so the array is.
let buffer: char[] = Array.zeroCreate 32
```

- Размер буфера - самая длинная линия, которую вы принимаете, в символах UTF-16.
  Номеров, так что 32 - это много.
- `stackalloc` Безопасный код в соответствии с обновленными правилами безопасности памяти; только отмена ссылки на указатель
  потребности `unsafe`.
- In F#Один раз сделать массив и пройти `Span<char>(buffer)`Пролет не может быть модульным уровнем
  ценностью и F#'s `stackalloc` Дает указатель.

<a id="prompt-then-read"></a>
### Быстрее, потом читайте

<!-- sample: samples/QuizStep2.cs ask -->
```csharp
// Console.Write shows the prompt at once, before the program
// waits for the answer.
Console.Write($"Q{i}: {a} + {b} = ");
int length = In.ReadLine(buffer);
if (length < 0)
{
    Console.WriteLine();
    Console.WriteLine("(end of input)");
    break;
}
asked++;
```

<div class="fs-alt"></div>

<!-- sample: samples/QuizStep2.fs ask -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The answer to one question, or None at the end of the input.
let ask i a b =
    // printf shows the prompt at once, before the program waits.
    printf "Q%d: %d + %d = " i a b
    let length = In.ReadLine(Span<char>(buffer))
    if length < 0 then
        printfn ""
        printfn "(end of input)"
        None
    else
        Some(min length buffer.Length)
```

`In.ReadLine(buffer)` Возвращает одну из трех вещей:

| Возвращаемая стоимость | значение | Буфер держит |
|---|---|---|
| `-1` | Конец ввода: Ctrl-D в терминале или конец файла | Ничего нового |
| `0` to `buffer.Length` | линия такой длины | Вся линия |
| более чем `buffer.Length` | Слишком длинная линия для буфера | Первый `buffer.Length` персонажи |

- Последняя строка без новой строки в конце все еще возвращается как строка; следующий вызов возвращается.
  `-1`.
- `Console.Write` Показывает подсказку сразу, как в .NET. `Out.Write`Быстрее для выхода
  навалом, сохраняет текст в буфере до новой линии, полного буфера или `Out.Flush()`. `In.ReadLine`
  пишет, что вычитаете, прежде чем он тоже прочитает, поэтому подсказка находится на экране, прежде чем программа ждет
  В любом случае.

<a id="handle-every-case"></a>
### Разбирайте каждый случай

Заключительный цикл викторины снова задает вопрос, когда ответ не подходит или не является числом, и позволяет пустому ответу пропустить вопрос:

<!-- sample: samples/QuizStep3.cs loop -->
```csharp
while (true)
{
    Console.Write($"Q{i}: {a} + {b} = ");
    int length = In.ReadLine(buffer);
    if (length < 0)
    {
        Console.WriteLine();
        Console.WriteLine("(end of input)");
        asked--;
        goto Done;
    }
    // A line longer than the buffer returns its full length; the
    // buffer holds only its start, so ask again.
    if (length > buffer.Length)
    {
        Console.Write($"that's {length} characters; ");
        Console.WriteLine($"answers are at most {buffer.Length}");
        continue;
    }

    ReadOnlySpan<char> answer = buffer.Slice(0, length).Trim();
    if (answer.Length == 0)
    {
        Console.WriteLine("skipped");
        break;
    }
    if (!Str.TryParse(answer, out long value))
    {
        Console.WriteLine($"\"{answer}\" isn't a number");
        continue;
    }

    if (value == a + b)
    {
        right++;
        Console.WriteLine("right");
    }
    else
    {
        Console.WriteLine($"no, it's {a + b}");
    }
    break;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/QuizStep3.fs loop -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
type Outcome =
    | Right
    | Wrong
    | Skipped
    | EndOfInput

// Asks until the answer is a number, empty, or the input ends.
let rec ask i a b =
    printf "Q%d: %d + %d = " i a b
    let length = In.ReadLine(Span<char>(buffer))
    if length < 0 then
        printfn ""
        printfn "(end of input)"
        EndOfInput
    // A line longer than the buffer returns its full length; the buffer
    // holds only its start, so ask again.
    elif length > buffer.Length then
        printf "that's %d characters; " length
        printfn "answers are at most %d" buffer.Length
        ask i a b
    else
        let answer = ReadOnlySpan<char>(buffer, 0, length).Trim()
        let mutable value = 0L
        if answer.Length = 0 then
            printfn "skipped"
            Skipped
        elif not (Str.TryParse(answer, &value)) then
            printfn "\"%s\" isn't a number" (answer.ToString())
            ask i a b
        elif value = int64 (a + b) then
            printfn "right"
            Right
        else
            printfn "no, it's %d" (a + b)
            Wrong
```

- **Слишком долго:** `In` уже прочитал и выронил остальную часть строки, поэтому следующий звонок начинается
  На новой линии, обратная стоимость - полная длина, так что вы можете сказать, как долго была линия.
- **Сама линия** is `buffer.Slice(0, length)` (`ReadOnlySpan<char>(buffer, 0, length)` in
  F#Только ломтик после проверки обоих `length < 0` и `length > buffer.Length`- В учебнике
  Шаг 2 - это `Math.Min(length, buffer.Length)` Вместо этого, который принимает начало долгого
  линия.
- **Белое пространство:** `Trim()` На пролете возвращается пролет; ничего не копируется.

Наполните файл словом, плохой UTF-8, длинной строкой, линией CRLF, пустой строкой и последней строкой без новой строки, готовая викторина печатает:

```text
6 questions. An empty answer skips one.
Q1: 38 + 8 = "abc" isn't a number
Q1: 38 + 8 = right
Q2: 5 + 0 = "é😀" isn't a number
Q2: 5 + 0 = "��(" isn't a number
Q2: 5 + 0 = no, it's 5
Q3: 12 + 5 = that's 40 characters; answers are at most 32
Q3: 12 + 5 = right
Q4: 2 + 43 = skipped
Q5: 27 + 8 = right
Q6: 38 + 36 = 
(end of input)
3 of 5 right
Mistakes:
  5 + 0 = 5, not 7
```

Ответы из файла не повторяются, поэтому каждое подсказка запускается в ответ.

<a id="what-reaches-the-program"></a>
## Что достигает программы

- **UTF-8.** Ввод декодируется как UTF-8. Недействительным байтом становится U+FFFD (`�`Характеристика
  За пределами базового многоязычного плана, такого как смайлик, требуется два `char`в буфере, так что
  2 по отношению к длине.
- **Линейные окончания.** Оба `\n` и `\r\n` Заканчивай строку, и ни одна из них не хранится.
  Windows читается так же, как и написанный на Linux.
- **Ввод из файла.** Каждая цель проходит стандартный вход через программу, построенную с помощью
  SDK читает файл, как любой другой ввод: `bin/Debug/zero03/Quiz < answers.txt`.

<a id="read-bytes-instead-of-lines"></a>
## Читать байты вместо строк

Для ввода, который не является текстом, или что вы декодируете себя, `In.Read` заполнять a `Span<byte>` с байтами по мере их поступления. Он возвращает количество, которое он туда положил, и 0 в конце ввода. Он может возвращать меньше, чем промежуток удерживает перед концом, так что цикл до тех пор, пока он не вернется 0. Это читает стандартный вход в кусочках 7 байтов:

<!-- sample: samples/Pipe.cs read -->
```csharp
Span<byte> chunk = stackalloc byte[7];
int count;
while ((count = In.Read(chunk)) > 0)
{
    for (int i = 0; i < count; i++)
        Take(chunk[i]);
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Pipe.fs read -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let chunk: byte[] = Array.zeroCreate 7
let mutable count = In.Read(Span<byte>(chunk))
while count > 0 do
    for i in 0 .. count - 1 do
        take chunk[i]
    count <- In.Read(Span<byte>(chunk))
```

`Out.WriteUtf8` пишет байты таким же образом, не кодируя их как `Console` , так что a
Программа может сидеть в трубе.

- Ничто не декодируется и не переводится на любую цель: `\r` Или же прибывает байт NUL, как он был отправлен.
- Единственное исключение – это ввод в Windows Консоль, которая передаётся `\r\n` В конце концов
  Каждая линия и так имеет свою `\r` Файл или трубка на Windows Проходит через
  нетронутым.
- `In.ReadLine` и `In.Read` Можно смешивать: `Read` Начинается с чего угодно `ReadLine` читать
  Перед линией он вернулся.

<a id="read-keys-one-at-a-time"></a>
## Читать ключи по одному за раз

`Console.ReadKey` возвращает ключ, как только он нажат, не дожидаясь Ввода, как
`ConsoleKeyInfo`Его характер, его `ConsoleKey` и его модификаторов. `ReadKey(intercept: true)`
Ключ не показывает. `Console.KeyAvailable` Он говорит, что человек ждет, не дожидаясь:

<!-- sample: samples/Keys.cs readkey -->
```csharp
while (true)
{
    ConsoleKeyInfo key = Console.ReadKey(intercept: true);
    if (key.KeyChar == 'q')
        break;
    Console.WriteLine($"key {(int)key.Key,3} char {(int)key.KeyChar,4} "
        + $"shift {Has(key, ConsoleModifiers.Shift)} "
        + $"alt {Has(key, ConsoleModifiers.Alt)} "
        + $"ctrl {Has(key, ConsoleModifiers.Control)}");
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Keys.fs readkey -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let rec readKeys () =
    let key = Console.ReadKey(true)
    if key.KeyChar <> 'q' then
        printfn "key %3d char %4d shift %d alt %d ctrl %d"
            (int key.Key) (int key.KeyChar)
            (has key ConsoleModifiers.Shift) (has key ConsoleModifiers.Alt)
            (has key ConsoleModifiers.Control)
        readKeys ()
readKeys ()
```

`Has` возвращает 1 когда ключ имеет этот модификатор. Дано Shift+Z, затем стрелка вверх, затем F1,
Печать отпечатков:

```text
key  90 char   90 shift 1 alt 0 ctrl 0
key  38 char    0 shift 0 alt 0 ctrl 0
key 112 char    0 shift 0 alt 0 ctrl 0
```

- `ReadKey` Работает на каждой цели; таблица в конце страницы говорит, как читается каждая из них.
- Стрелы, дом, конец, страница вверх и вниз, вставка, удаление и F1-F12 приходят как их `ConsoleKey`,
  Сдвиг, Альт и Контроль, где система сообщает о них.
- Когда стандартный вход не является терминалом (труба или файл), ключ является следующим символом
  Последовательность выхода терминала в нем (`ESC [ A`) также являются ключами, как и .NET Для Unix.
- В конце этого входа, `ReadKey` Завершает программу с `InvalidOperationException`.

<a id="watch-out-for"></a>
## Берегись,

- **Линия живет только до следующего прочтения.** Следующий `In.ReadLine` В тот же буфер
  Чтобы сохранить строку, скопируйте ее в строку. [арена](../../concepts/glossary.md#arena):
  `Str.ToArenaString(arena, line)`Видишь? [Держите веревку](../memory/keep-a-string.md).
- **Прочитать стандартный вход только через `In` or `Console`.** `In` читает его 256 байт за раз
  В буфере своего собственного, так что прямой `read()` Звонок в другое место будет пропускать байты `In` иметь
  Для сырых байтов, используйте `In.Read`.

<a id="how-each-target-reads-keys"></a>
## Как каждая цель читает ключи

| Цель | `ReadKey` читать | Сдвиг, Альт, Контроль |
|---|---|---|
| Linux, macOSВ терминале | терминал, поставленный в сырой режим для одного чтения | да |
| Windows | Ключевые события консоли | да |
| ДОС | ключевые события консоли; чтение с клавиатуры не тестируется (тесты подают его на вход из файла, который работает как на любой цели) | да |
| UEFI | клавиатура прошивки | no |
| Коммодор 64 | Клавишный буфер KERNAL | no |
| WebAssemblyМикроконтроллеры | Нет терминала: всегда следующий характер стандартного ввода | как последовательности выхода во входе |
| любая цель, вход из трубы или файла | Следующий символ входного | как последовательности выхода во входе |

См. также: [`In` ссылка](../../reference/in.html), [`Str` ссылка](../../reference/str.html),
[Строки без GC](../../concepts/strings.md), [Построение для DOS](../retro/build-for-dos.md),
и учебные страницы [Прочитайте ответы](../../tutorial/read-answers.md) и
[Обработка плохих входных данных](../../tutorial/handle-bad-input.md).

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- `In` is `lib/In.cs`Викторина - это `samples/Quiz.cs`построенный в `samples/QuizStep1.cs` to
  `QuizStep3.cs`; `samples/Keys.cs`, `samples/Parsing.cs` и `samples/Pipe.cs` Держите другого
  Выдержки.
- Запустите с помощью ввода из файла: `./run.sh Quiz < answers.txt`, `./run.sh --wasm Quiz < answers.txt`,
  и в DOS `./run.sh --dos Quiz < answers.txt`.
- `test.sh` кормить квиза `tests/input/Quiz.txt`Файл, который выводится выше, происходит от:
  `./run.sh Quiz < tests/input/Quiz.txt`Труба читает `tests/input/Pipe.txt`
  (`./run.sh Pipe < tests/input/Pipe.txt`), и ключи считываются с `tests/input/Keys.txt`.
- `scripts/parse-check/check-parsing.sh` Сравнение сравнительных .NETболее чем миллионы
  струны.
