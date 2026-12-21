> Машинный перевод · [Оригинал](../../../../docs/how-to/system/use-random-numbers.md)

---
title: Use random numbers index: 7
---

<a id="use-random-numbers"></a>
# Используйте случайные числа

Шестигранный кристалл никогда не катит шестерку. Прежде чем обвинять генератор, проверьте верхнюю границу. `Next(1, 6)` Остановки незадолго до 6, поэтому единственно возможный ответ - от 1 до 5. Чтобы включить 6, попросите диапазон, заканчивающийся на 7.

```csharp no-sample
int roll = Random.Shared.Next(1, 7);   // 1 to 6
```

`Next(min, max)` исключать `max`как в .NETИ все числа в этом диапазоне одинаково вероятны.
`NextDouble`, `NextSingle`, `NextInt64`, `NextBytes` и `Shuffle` работать как .NETПравда.

<a id="which-one-to-use"></a>
## Какой из них использовать

| Ты хочешь | Использовать |
|---|---|
| случайные числа, в любом месте программы | `Random.Shared` |
| генератор собственного | `new Random()` |
| одинаковые числа на каждом ходу, те, которые .NET И дай этому семени | `new Random(seed)`с одной `int` семя |
| одинаковые цифры на каждом ходу, не выделяя | `new SeededRandom(seed)`С помощью a `ulong` семя |
| ключи, токены или пароли | [`RandomNumberGenerator`](../network/use-cryptography.md#random-bytes) |

`Random.Shared` Безопасно звонить из нескольких нитей.

`Random` Это класс, поэтому следуют две вещи:

- **Присвоение его разделяет.** Вторая переменная — это тот же генератор, а не копия.
- **Каждый `new Random()` распределяет.** Держите один генератор для всего
  Если игра бросает кости каждый ход, состояние генератора требует
  Выжить от одного поворота к другому.

`new Random()` выбирает свою точку отсчета с часов и счетчика, поэтому два генератора
На доске без ходовых часов две ботинки могут производить одну и ту же последовательность.

<a id="roll-dice"></a>
## Кости для ролла

Игрок сообщает, что игра прерывается после определенного прогона роллов. Чтобы переиграть ее, сохраните стартовый номер ( *семя*) и сделайте те же звонки в том же порядке. Дополнительный ролл в середине изменяется, результат которого наступает следующим.
`SeededRandom` И они будут свидетельствовать о том, что в каждой из них есть свои значения.
Коммодор 64 на Mac. Это структура, поэтому ничего не выделяет. Генератор позади него - xoshiro256**.

<!-- sample: samples/Dice.cs dice -->
```csharp
var random = new SeededRandom(42);
Console.Write("Ten rolls:");
for (int i = 0; i < 10; i++)
    Console.Write($" {random.Next(1, 7)}");
Console.WriteLine();

// How often each face comes up in 60,000 rolls: about 10,000 each.
Span<int> counts = stackalloc int[7];
var dice = new SeededRandom(7);
for (int i = 0; i < 60_000; i++)
    counts[dice.Next(1, 7)]++;
for (int face = 1; face <= 6; face++)
    Console.WriteLine($"{face}: {counts[face]}");

Span<int> cards = stackalloc int[10];
for (int i = 0; i < cards.Length; i++)
    cards[i] = i + 1;
var shuffler = new SeededRandom(3);
shuffler.Shuffle(cards);
Console.Write("Shuffled:");
foreach (int card in cards)
    Console.Write($" {card}");
Console.WriteLine();
```

```text
Ten rolls: 1 3 5 6 6 5 5 6 5 4
1: 10094
2: 10190
3: 9784
4: 9876
5: 9953
6: 10103
Shuffled: 10 5 9 1 8 3 4 2 6 7
```

<a id="pass-a-seededrandom-to-a-method"></a>
## Пройти `SeededRandom` к методу

Потому что `SeededRandom` - это структура, копирующая его положение в последовательности. Копия и оригинал дают те же номера. Это полезно для повторения того, что будет дальше, и сюрприз, когда метод должен был продвинуть генератор вызывающего. Для этого пропустите его `ref`:

```csharp no-sample
static int Roll(ref SeededRandom random) => random.Next(1, 7);
```

`default(SeededRandom)` Это генератор с нулевым семенем.

<a id="port-an-existing-seed"></a>

<a id="coming-from-an-earlier-sdk"></a>
## Приход из более раннего SDK

У более ранних версий SDK были свои `Random`, чья `new Random(42)` Дает последовательность, которая `SeededRandom` Если программа опиралась на эти числа, измените ее на
`new SeededRandom(42)`. `new Random(42)` Теперь следуют .NETПоследовательность для этого семени, и
`default(Random)` is `null`Как и для любого класса.

Видишь? [Случайность](../../reference/random.html) и
[SeededRandom](../../reference/seeded-random.html) Ссылки.
