> Машинный перевод · [Оригинал](../../../docs/tutorial/another-round.md)

---
title: Play another round index: 5
---

<a id="step-5-play-another-round"></a>
# Шаг 5: сыграем еще один раунд

Два игрока отвечают на одни и те же два вопроса. Мы хотим отдельный отчет для каждого и один окончательный номер. **Сколько игроков правильно ответили на все вопросы?**

Начнем с того, что [Полный шаг 4 Программа](keep-the-mistakes.md#run-locally) В вашем местном проекте. `Questions` 2 и в 2 и `Players` Код, который находится ниже, уже в файле. Предскажите, что он напечатает, прежде чем запустить его.

<a id="give-both-players-a-turn"></a>
## Поверните обоих игроков

Каждый звонок начинается с одной и той же последовательности вопросов со свежих счетчиков. Возвращается только счет. `PerfectScores` (`perfectScores` in F#Второй игрок может переписать ошибки первого игрока, потому что первый отчет уже напечатан.

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.cs play -->
```csharp
public static void Main()
{
    int first = Play();
    if (Players == 2)
    {
        int second = Play();
        int perfect = PerfectScores(first, second);
        Console.WriteLine($"Perfect scores: {perfect}");
    }
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.fs play -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
let first = play ()
if Players = 2 then
    let second = play ()
    let perfect = perfectScores first second
    printfn "Perfect scores: %d" perfect
```

<a id="give-the-calculation-a-temporary-scope"></a>
## Дайте расчету временный объем

Предположим, нам нужен стол, показывающий, сколько игроков набрали ноль, один или два. Нам нужно, чтобы он был достаточно длинным, чтобы найти одно число. Создайте его внутри.
`PerfectScores` (`perfectScores` in F#) и открыть временный
**перед** Распределение массива.

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.cs score -->
```csharp
static int PerfectScores(int first, int second)
{
    using var scope = Temporary.Open();
    var counts = new int[Questions + 1];
    counts[first] = counts[first] + 1;
    counts[second] = counts[second] + 1;
    return counts[Questions];
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Quiz.fs score -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
let perfectScores first second =
    use scope = Temporary.Open()
    let counts = Array.zeroCreate<int> (Questions + 1)
    counts[first] <- counts[first] + 1
    counts[second] <- counts[second] + 1
    counts[Questions]
```

Каждый балл представляет собой индекс от нуля до `Questions`Так что нам нужно
`Questions + 1` С двумя вопросами и счетами 1 и 2,
Стол меняется таким образом.

```text
                       score 0    score 1    score 2
Open and allocate          0          0          0
First player scores 1      0          1          0
Second player scores 2     0          1          1
Read the last slot                               1  -> return 1
Close the scope        all three slots can be reused
```

Функция возвращает номер. `using` or `use` Закрывает рамки. Zero SDK проверяет, что массив не ускользает. Возвращение самого массива оставит абонента, глядя на хранилище. Zero Уже можно повторно использовать.

Приложения охватывают только таблицу результатов. Чтение ввода, разветвление ответов и печать отчетов остаются на улице. Помещение всей игры в прицел ударит `ZERO036` Потому что проверяющий не может проверить все эти операции. [Посмотрите, что проверяет SDK](../how-to/memory/temporary-scopes.md#when-the-sdk-refuses-a-scope).

<a id="test-both-reports"></a>
## Проверить оба отчета

Беги. `dotnet run`Войди. `0`, `5`, `46` и `5`Первый игрок ошибается, второй - оба.

```text
2 questions. An empty answer skips one.
Q1: 38 + 8 = no, it's 46
Q2: 5 + 0 = right
1 of 2 right
Mistakes:
  38 + 8 = 46, not 0
2 questions. An empty answer skips one.
Q1: 38 + 8 = right
Q2: 5 + 0 = right
2 of 2 right
Perfect scores: 1
```

- Проверь, чтобы каждый звонок начинался в 2026 году.
- Повторяющаяся ошибка? `wrong` Начинается с нуля на **каждый** Звони.
- Идеальное количество ноль? Проверьте, что поиск использует слот 2.

**Попробуй галстук.** Входить `46`, `5`, `46`, `5`Оба игрока увеличивают
В том же слоте. `Perfect scores: 2` и никаких ошибок. Тогда попробуйте два несовершенных раунда.

Следующий, [Сохраняйте историю](projects.md) Счета после временного стола исчезли.
