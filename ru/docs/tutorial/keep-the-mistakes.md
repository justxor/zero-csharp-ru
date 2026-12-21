> Машинный перевод · [Оригинал](../../../docs/tutorial/keep-the-mistakes.md)

---
title: Keep the mistakes index: 4
---

<a id="step-4-keep-the-mistakes"></a>
# Шаг 4: Сохраняйте ошибки

Викторина теперь печатает отчет. `0`, `5` и `9` Для первых трех сумм, две строки которых должны быть указаны в **Ошибки**Изменить последний ответ на
`17` И снова запустить его. Должна ли первая ошибка измениться?

<div class="wasm-runner not-prose" data-wasm-runner="../wasm/" data-exercise="Quiz" data-stdin="0&#10;5&#10;9&#10;">Проверить всю выборку локально ниже, если JavaScript Недоступен.</div>

<details class="lesson">
<summary>Проверьте свой прогноз</summary>

Оба `38 + 8 = 46, not 0` и `12 + 5 = 17, not 9` Исправление третьего ответа удаляет только вторую строку. Первая строка все еще содержит `0`Даже если викторина повторно использовала входной буфер дважды.

</details>

<a id="choose-a-lifetime"></a>
## Выберите жизнь

Каждое прочитанное перезаписывает последний ответ. Отчету нужны два числа в вопросе и ответ игрока. Все три уже числа, поэтому сохраните их вместе как значение и отформатируйте строку при печати.

Можно ли вписать ошибки в [временный охват](../how-to/memory/temporary-scopes.md) Это приведет к потере первой ошибки, прежде чем мы напечатаем отчет. Оставим ошибки вне этого расчета. На шаге 5 мы будем использовать `Temporary.Open()` За столик можно сразу же выбросить.

<a id="make-room-for-six-mistakes"></a>
## Освободите место для шести ошибок

Игрок может получить не более одного неправильного ответа на вопрос. Создать один массив с таким количеством слотов. Оба языка хранят три числа непосредственно в каждом слоте.

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.cs keep -->
```csharp
struct Mistake
{
    public int A, B;
    public long Answer;
}

static readonly Mistake[] mistakes = new Mistake[Questions];
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.fs keep -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
[<Struct>]
type Mistake = { A: int; B: int; Answer: int64 }

let mistakes = Array.zeroCreate<Mistake> Questions
```

<a id="record-a-wrong-answer"></a>
## Записать неправильный ответ

Переместить викторину одного игрока в функцию, называемую `Play` in C# or `play` in F#Установите семя до 2026 года и начните счетчик с именем `wrong` В ней показано, сколько ошибок у нас есть и где написать следующую.

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.cs record -->
```csharp
else
{
    Console.WriteLine($"no, it's {a + b}");
    mistakes[wrong] = new Mistake
    {
        A = a, B = b, Answer = value
    };
    wrong++;
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.fs record -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
let remember a b answer =
    mistakes[wrong] <- { A = a; B = b; Answer = answer }
    wrong <- wrong + 1
```

<div class="lang-text" data-lang="fsharp">

Изменить `Wrong` случай `Wrong of answer: int64`Возвращение `Wrong value` из `ask`В викторине, матч `Wrong answer` Звони и позвони.
`remember a b answer` Перед тем как задать следующий вопрос.
Задайте вопрос, не записывая ошибки.

</div>

```text
Answer    Input buffer     Saved mistakes             wrong
0         [0]              [(38, 8, 0)]                   1
5         [5]              [(38, 8, 0)]                   1
9         [9]              [(38, 8, 0), (12, 5, 9)]       2
```

<a id="print-the-report"></a>
## Печать доклада

Читайте только первые `wrong` - Отформатируйте каждую строку из сохраненных номеров, верните счет, чтобы абонент мог использовать его на следующем шаге.

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.cs report -->
```csharp
Console.WriteLine($"{right} of {asked} right");
if (wrong > 0)
    Console.WriteLine("Mistakes:");
for (int i = 0; i < wrong; i++)
{
    Mistake m = mistakes[i];
    Console.Write($"  {m.A} + {m.B} = {m.A + m.B}");
    Console.WriteLine($", not {m.Answer}");
}
return right;
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.fs report -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
printfn "%d of %d right" right asked
if wrong > 0 then printfn "Mistakes:"
for i in 0 .. wrong - 1 do
    let m = mistakes[i]
    printfn "  %d + %d = %d, not %d" m.A m.B (m.A + m.B) m.Answer
right
```

<details class="lesson">
<summary>Что будет, если следующий игрок все сделает правильно?</summary>

Следующий звонок начинается с `wrong` Даже если массив все еще содержит старые номера, в отчете не будет слотов. Первая новая ошибка перезапишет слот ноль.

</details>

<details class="lesson" id="run-locally">
<summary>Пробег локально с полным C# or F# программа</summary>

Используйте [Проект Quiz](index.md#before-you-start) для этого шага.

Копировать полное [C# файл](https://github.com/OnurGumus/zero-csharp/blob/master/sdk/test/fixtures/temporarydocs/Quiz.cs) or [F# файл](https://github.com/OnurGumus/zero-csharp/blob/master/sdk/test/fixtures/temporarydocs/Quiz.fs) вводить `Program.cs` or `Program.fs`Уходи. `Players` в 1. Файл включает в себя двухпользовательский расчет для следующего шага. Постройте и попробуйте ответы шага 3.

```bash
dotnet build
printf 'abc\n  46 \n\xc3\xa9\xf0\x9f\x98\x80\n\xff\xc3(\n7\n1234567890123456789012345678901234567890\n17\r\n\n35' \
  | bin/Debug/zero03/Quiz
```

In PowerShellВместо этого используйте файл ответов ([Прежде чем начать](index.md#before-you-start)).

Результат заканчивается списком:

```text
3 of 5 right
Mistakes:
  5 + 0 = 5, not 7
```

</details>

<a id="play-again"></a>
## Играть снова

[Играть еще один раунд](another-round.md) в том же процессе и в том же
временный диапазон для подсчета идеальных баллов.
