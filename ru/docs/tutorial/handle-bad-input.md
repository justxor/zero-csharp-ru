> Машинный перевод · [Оригинал](../../../docs/tutorial/handle-bad-input.md)

---
title: Handle bad input index: 3
---

<a id="step-3-handle-bad-input"></a>
# Шаг 3: обработайте плохой вход

Дайте викторине точно такие же строки, как и в [шаг 2](read-answers.md)На этот раз он снова задает после опечатки сколько вопросов будет считать? Запустите его, а затем удалите только слово `seven`Оставляя пустую линию между числами.

<div class="wasm-runner not-prose" data-wasm-runner="../wasm/" data-exercise="QuizStep3" data-stdin="46&#10;seven&#10;5&#10;">Проверить всю выборку локально ниже, если JavaScript Недоступен.</div>

<details class="lesson">
<summary>Проверьте свой прогноз</summary>

С `seven`Вопрос 2, вопрос о повторном прохождении викторины. `5` Правильно отвечает на
**2 из 2**Пустая строка пропускает вопрос 2 и считает его заданным. `5`
Теперь ответьте на вопрос 3, чтобы получить **1 из 3**Пустая линия и конец входа означают разные вещи.

</details>

<a id="decide-when-to-advance"></a>
## Решите, когда продвигаться

Шаг 2 рассматривает все, что не является правильным числом, как неправильный ответ, включая опечатку. Этот шаг задает снова вместо этого и позволяет пустому ответу пропустить вопрос. C#Тело вопроса становится петлей, которая заканчивается, когда ответ был рассмотрен. F#, `ask` называет себя, пока ответ не станет одним, который викторина может считать, и говорит, что это было:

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

Три случая являются новыми:

- **Слишком долго.** `In.ReadLine` возвращает полную длину линии, даже если буфер не может ее удерживать, и
  Пропустите остальную часть строки, так что следующее чтение начинается на следующей строке. `length > buffer.Length` Как это
  Возврат длины вместо отказа позволяет абоненту решить: здесь, спросите снова.
- **Пусто.** После `Trim()`Пустой пролет означает, что ответ был пустым: пропустите вопрос.
- **Не номер.** `Str.TryParse` В ответ он говорит ложно, а сообщение приводит ответ.

<div class="lang-text" data-lang="csharp">

В сообщении цитируется ответ с `{answer}`Пролет может быть дырой в `$"..."`, так что текст переходит от буфера ввода к буферу вывода без строки между ними.

`goto Done` Обе петли остаются в конце входа. C#'s `goto` Это так же не модно, как и всегда, но это
Самый простой выход из двух петлей.

</div>

<div class="lang-text" data-lang="fsharp">

Пролет не может быть `printf` аргумент, поэтому сообщение цитирует `answer.ToString()`Новая строка с символами пролета, как в .NETОн остается на куче, что хорошо для странного плохого ответа; `Console.Write` Он берет сам пролет, когда программа не должна ничего оставлять.

F# не имеет `continue` or `goto`: `ask` Он призывает себя спросить снова и `quiz` останавливается на `EndOfInput`которые оставляют оба петли одновременно.

</div>

<a id="try-a-line-that-wont-fit"></a>
## Попробуйте линию, которая не подходит

Замените все ответы выше этими двумя строками. Буфер содержит 32 символа. Дойдут ли какие-либо цифры из первой строки до следующего вопроса?

```text
1234567890123456789012345678901234567890
46
```

<details class="lesson">
<summary>Проверьте длину и прочитайте следующее</summary>

Первое чтение возвращает 40, сохраняет 32 символа и потребляет всю строку. `46` Вопрос 1. так что счет **1 из 1**Если вы только проверили сохраненный префикс, вы можете принять номер, который пользователь никогда не вводил.

</details>

<details class="lesson" id="run-locally">
<summary>Пробег локально с полным C# or F# программа</summary>

Используйте [Проект Quiz](index.md#before-you-start) для этого шага.

Поставить [`samples/QuizStep3.cs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/QuizStep3.cs) in `Program.cs`или [`samples/QuizStep3.fs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/QuizStep3.fs) in `Program.fs`, построить и дать ему неудобные ответы: пространства вокруг числа, смайлики, байты, которые не являются UTF-8, 40-символьная линия, а также Windows Окончание строки и пустая строка:

```bash
dotnet build
printf 'abc\n  46 \n\xc3\xa9\xf0\x9f\x98\x80\n\xff\xc3(\n7\n1234567890123456789012345678901234567890\n17\r\n\n35' \
  | bin/Debug/zero03/Quiz
```

In PowerShellВместо этого используйте файл ответов ([Прежде чем начать](index.md#before-you-start)).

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
```

Недействительные байты вышли как `�`, символ замены Unicode: `In` Программа декодирует UTF-8 и заменяет то, что не может декодировать, поэтому никогда не видит сломанного символа. `"é😀"` Войдет в состав UTF-8, станет UTF-16 `char`s в пролете и вернулся как UTF-8 `Console`.

</details>

Следующий: [Сохраняйте ошибки](keep-the-mistakes.md).
