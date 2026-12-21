> Машинный перевод · [Оригинал](../../../docs/tutorial/print-questions.md)

---
title: Print the questions index: 1
---

<a id="step-1-print-the-questions"></a>
# Шаг 1: Распечатайте вопросы

Викторина генерирует шесть сумм и распечатывает ответы, чтобы мы могли их проверить. Если вы запустите ее дважды, будет ли второй набор вопросов отличаться? Попробуйте, прежде чем читать дальше.

<div class="wasm-runner not-prose" data-wasm-runner="../wasm/" data-exercise="QuizStep1">Проверить всю выборку локально ниже, если JavaScript Недоступен.</div>

<details class="lesson">
<summary>Проверьте свой прогноз</summary>

Вы получите те же шесть вопросов, начиная с `38 + 8`Каждый запуск запускает генератор чисел с одинаковым значением, его *семя*, что позволяет нам повторно использовать файл ответов при изменении программы.

</details>

<a id="format-the-lines"></a>
## Форматировать линии

Каждый призыв к `Next(50)` Дает число от 0 до 49. Прочитайте сначала цикл. Ищите ту часть, которая прокладывает одну цифру с пространством.

<!-- sample: samples/QuizStep1.cs main -->
```csharp
public static int Main()
{
    Console.WriteLine($"{Questions} questions:");
    for (int i = 1; i <= Questions; i++)
    {
        int a = Next(50), b = Next(50);
        // Each hole is formatted straight into the output buffer: no string is
        // built. {a,2} pads to two characters, so the columns line up.
        Console.WriteLine($"Q{i}: {a,2} + {b,2} = {a + b,3}");
    }
    return 0;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/QuizStep1.fs main -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
printfn "%d questions:" Questions
for i in 1 .. Questions do
    let a = next 50
    let b = next 50
    // %2d pads to two characters, so the columns line up.
    printfn "Q%d: %2d + %2d = %3d" i a b (a + b)
```

<div class="lang-text" data-lang="csharp">

`Console.WriteLine($"...")` Читает так, как это делает в .NETНо ни одна нить не построена. .NET, `$"..."`
Делает веревку на куче, а мусороуборщик освобождает ее позже. Zero В режиме нет мусоросборщика. Строка на обычной куче остается до выхода. `Console.WriteLine` Проводит интерполированную строку через обработчик, который форматирует каждое отверстие прямо в его выходной буфер. `{a,2}` отформатирована в буфер, набитый двумя символами, и вся строка идет в библиотеку C. `write` когда линия заканчивается (или раньше, по частям, если она не подходит для буфера 256 байт).

Дыры берут числа, `bool`, `char`, струны и пролеты, с выравниванием (`{x,5}`, `{x,-5}`) и формат (`{x:D4}`, `{x:X}`, `{price:F2}`). [Текст формата](../how-to/text/format-text.md) Перечислите их.

</div>

<div class="lang-text" data-lang="fsharp">

`printfn` Читает так, как это делает в .NETВ. .NET Он строит каждую линию как струну, а мусор — как струну.
Коллекционер освободит его позже. Zero Режим не имеет сборщика мусора, поэтому `printfn` Он выполняет свою работу во временном хранилище, которое он выпускает по возвращении. Что остается на куче, так это то, что он может хранить. F# Компилятор делает где `printfn` называется: формат, и закрытие на величину от четвертого на, около 200 байт для этих линий. Этот шаг оставляет 1,4 Кб позади, где построение каждой строки как строки оставило бы 13 Кб.

Это ничего не значит для программы, которая печатает несколько строк и заканчивается, и она складывается в одну, которая печатает в течение нескольких часов. `Console.Write`, который принимает числа, `char`s, строки и пролеты и записывает каждый прямо в выходной буфер, не оставляя ничего: `Console.Write "Q"`Тогда
`Console.Write i`и так далее, заканчивая `Console.WriteLine`. `%2d` Для двух персонажей, как
`{a,2}` делать C#, и другой `printf` Форматы тоже работают.

</div>

<a id="make-the-same-questions-every-time"></a>
## Задавайте одни и те же вопросы каждый раз

Викторина требует шесть дополнений. Они должны быть одинаковыми на каждом запуске, так что файл ответов подходит им. Небольшой генератор с фиксированным семенем дает следующее:

<!-- sample: samples/QuizStep1.cs numbers -->
```csharp
const int Questions = 6;

static uint s_seed = 2026;

// The same questions every run, so a file of answers fits them.
static int Next(int limit)
{
    s_seed = s_seed * 1103515245 + 12345;
    return (int)((s_seed >> 16) % (uint)limit);
}
```

<div class="fs-alt"></div>

<!-- sample: samples/QuizStep1.fs numbers -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
[<Literal>]
let Questions = 6

let mutable seed = 2026u

// The same questions every run, so a file of answers fits them.
let next limit =
    seed <- seed * 1103515245u + 12345u
    int ((seed >>> 16) % uint limit)
```

Семя является статическим полем в C#, и модульный уровень `let mutable` in F#Оба работают как обычно. Так же как и арифметика. В этой программе `uint` Перелив обертывается обратно к нулю и продолжает считать.

<details class="lesson" id="run-locally">
<summary>Пробег локально с полным C# or F# программа</summary>

Используйте [Проект Quiz](index.md#before-you-start) для этого шага.

Поставить [`samples/QuizStep1.cs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/QuizStep1.cs) in `Program.cs`или [`samples/QuizStep1.fs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/QuizStep1.fs) in `Program.fs`Тогда:

```bash
dotnet build
bin/Debug/zero03/Quiz
```

```text
6 questions:
Q1: 38 +  8 =  46
Q2:  5 +  0 =   5
Q3: 12 +  5 =  17
Q4:  2 + 43 =  45
Q5: 27 +  8 =  35
Q6: 38 + 36 =  74
```

Обе программы печатают одинаково. `Console` исходит из `lib/`, против которого составлен каждый нулевой проект, C# or F# (СДК несет его, и `build.sh` Использует его в хранилище. `System` Имя, как в .NET. `lib/`собственных типов, таких как `In` на следующем этапе, находятся в глобальном пространстве имен и не нуждаются в `using`.

</details>

<a id="try-a-change-on-your-machine"></a>
## Попробуйте изменить на своем компьютере

В локальном экземпляре изменить `Questions` to `2`Перед запуском запишите две суммы, которые вы ожидаете. Вы должны увидеть первые две суммы из шести вопросов. Измените их до следующего шага.

Следующий: [Читать ответы](read-answers.md).
