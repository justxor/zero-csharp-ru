> Машинный перевод · [Оригинал](../../../docs/tutorial/read-answers.md)

---
title: Read the answers index: 2
---

<a id="step-2-read-the-answers"></a>
# Шаг 2: Прочитайте ответы

Первые три ответа должны быть `46`, `5` и `17`Дай мне викторину. `46`, `seven` и
`5`Использует ли последняя строка для вопроса 2 или вопроса 3?
Предсказать счет, затем запустить его. `seven` с `5` И попробуй еще раз.

<div class="wasm-runner not-prose" data-wasm-runner="../wasm/" data-exercise="QuizStep2" data-stdin="46&#10;seven&#10;5&#10;">Проверить всю выборку локально ниже, если JavaScript Недоступен.</div>

<details class="lesson">
<summary>Проверьте свой прогноз</summary>

Оригинальные входные баллы **1 из 3**Слово `seven` Вопрос 2, так что последний `5` Ответы на вопросы 3. Замена `seven` с `5` давать **2 из 3**Вопрос 4 имеет подсказку, но не ответ. Конец ввода оставляет его вне счета.

</details>

<a id="reuse-one-buffer"></a>
## Повторно использовать один буфер

Теперь викторина задает каждый вопрос и ждет ответа. Ей нужно где-то поставить ответ.
.NET, `Console.ReadLine()` Каждый раз возвращает новую строку. Здесь эта строка никогда не будет освобождена, и
Долгосрочная программа будет расти с каждой прочитанной строкой. Вместо этого программа считывает в буфер, который она повторно использует для каждого ответа. C# Буфер на стеке. F# массив, сделанный один раз: пролет не может быть значением уровня модуля, и F#'s `stackalloc` Дает родной указатель, а не пролет:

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

<a id="ask-and-wait"></a>
## Спроси и жди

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

`Console.Write` и `printf` Напишите подсказку, не заканчивая строку, и она показывает сразу, как в
.NETЭто происходит на экране, пока программа ждет.

`In.ReadLine(buffer)` (F# проход `Span<char>(buffer)`) прочитывает одну строку в буфер и возвращает ее длину.`\n` or
`\r\n`) не включен, и вход декодируется как UTF-8. В конце входа он возвращается -1: когда
Файл ответов заканчивается, или когда вы нажимаете Ctrl-D на терминале.

<a id="check-the-answer"></a>
## Проверьте ответ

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

`buffer.Slice(0, length)` (внутри) F#, `ReadOnlySpan<char>(buffer, 0, length)`) является ответом: пролет над
Буфер, а не копия. `Trim()` возвращает более узкий отрезок, и `Str.TryParse` - Нет, это не значит, что пролет действителен только до следующего `In.ReadLine` перезаписывает буфер, что тут хорошо: ответ проверяется и забывается перед следующим вопросом.

`Math.Min` (`min` in F#) охраняет линию, длиннее буфера. `In.ReadLine` возвращает обратно
Полная длина линии, и только начало в буфере. Шаг 3 обрабатывает ее должным образом.

<div class="lang-text" data-lang="fsharp">

F# не имеет `break`Так что F# Вместо этого программные циклы рекурсией: `quiz` задавать вопросы `i` и призывает себя к следующему, неся подсчеты, пока вопросы или ввод не иссякнут. `Str.TryParse` брать `&value` для C#'s `out long value`Перегрузки различаются только по типу этого параметра, поэтому F#Обычный возврат крана не может выбрать один.

</div>


<a id="what-does-a-span-remember"></a>
## Что помнит пролет?

Предположим, вы держите двухсимвольный вид первого ответа. Следующая строка содержит
`17`Какие цифры вы увидите на старом снимке?

<details class="lesson">
<summary>Проверьте старый вид</summary>

```text
                       buffer[0]   buffer[1]
after reading 46           4           6
after reading 17           1           7
                           ^-----------^
                           same two slots
```

Он читает `17`Пролет помнит, где смотреть и сколько символов читать. `46`, сделать копию перед следующим чтением. Пока нам нужно только вспомнить, был ли ответ правильным.

</details>

<details class="lesson" id="run-locally">
<summary>Пробег локально с полным C# or F# программа</summary>

Используйте [Проект Quiz](index.md#before-you-start) для этого шага.

Поставить [`samples/QuizStep2.cs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/QuizStep2.cs) in `Program.cs`или [`samples/QuizStep2.fs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/QuizStep2.fs) in `Program.fs`Постройте и дайте ему четыре ответа:

```bash
dotnet build
printf '46\n5\nseventeen\n45\n' | bin/Debug/zero03/Quiz
```

```text
Q1: 38 + 8 = right
Q2: 5 + 0 = right
Q3: 12 + 5 = no, it's 17
Q4: 2 + 43 = right
Q5: 27 + 8 = 
(end of input)
3 of 4 right
```

С ответами из файла они не повторяются, поэтому каждый результат следует за его вопросом по одной строке. В терминале вы видите, что вы вводите.

</details>

Следующий: [Обработка плохого входа](handle-bad-input.md).
