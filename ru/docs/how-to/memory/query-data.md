> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/query-data.md)

---
title: Query data without allocating index: 6
---

<a id="query-data-without-allocating"></a>
# Данные запроса без выделения

Предположим, что следующему кадру диаграммы нужна сумма квадратов четных показаний. У вас восемь показаний. Вам нужно одно число.

```text
Readings                 5   3   8   1   9   2   7   4
Keep the even ones               8           2       4
Square each                     64           4      16
Add them                        64 + 4 + 16 = 84
```

Мы можем обрабатывать одно чтение за раз. Когда мы достигнем 8, добавьте 64 к общей сумме и двигайтесь дальше. Нет необходимости хранить любой из средних рядов.

Обычный запрос LINQ работает в [нулевой режим](../../concepts/glossary.md#zero-mode) из SDK 0.22.0. Он может создавать небольшие объекты для отслеживания шагов. В петле без мусоросборщика эти объекты складываются. `AsQuery()` Мы также поймем, почему сортировка и группировка все еще нуждаются в хранении.

<a id="write-a-query"></a>
## Написать запрос

Начать с `AsQuery()` и операторы цепей, как в LINQ. `numbers` Это массив
`{ 5, 3, 8, 1, 9, 2, 7, 4 }`:

<!-- sample: samples/Queries.cs operators -->
```csharp
// Operators chain like LINQ's. `static` lambdas are allocated once,
// the first time they run, and reused after that.
int evenSquares = numbers.AsQuery()
                         .Where(static x => x % 2 == 0)
                         .Select(static x => x * x)
                         .Sum();
int big = numbers.AsQuery().Where(static x => x > 4).Count();
```

`evenSquares` 84 (64 + 4 + 16) и `big` 4, как это делает LINQ.

Каждый оператор возвращает небольшую структуру, которая обертывает предыдущую, поэтому весь запрос представляет собой одно значение в стеке. `Sum`, `Count` или `foreach` Ничего не выделяется на его строительство или эксплуатацию.

Марк Лямбдас `static`Компилятор выделяет лямбду, которая ничего не захватывает один раз, когда она запускается в первый раз, и повторно использует ее после этого. `static` Убедитесь, что он остается таким: лямбда, которая захватывает локальный по ошибке, становится ошибкой компиляции вместо утечки.

Операторы отвечают как .NET's do, ярлыки включали:

- Над пролетом, списком или `Seq.Range`, `Count` Знает ответ, не читая статьи, `Skip`
  Прыжки вместо чтения и `ToList` Он делает свой список правильного размера сразу. `Skip` и
  `Take` Оставь себе.
- Ламбда бежит столько раз, сколько .NET: `Select`Селекционер работает для каждого элемента `Count`
  Счет, но не для предметов `Skip` Перепрыгивай.
- `Sum` Вещи или струны, которые `OverflowException` когда сумма не соответствует, как на .NET.

<a id="sort-and-group-the-results-need-a-place"></a>
### Сортировка и группа: результаты требуют места

Сортировка и группировка не могут работать по одному предмету за раз, поэтому эти операторы держат предметы где-то. Без мусоросборщика вы говорите, где: они берут
[арена](../../concepts/glossary.md#arena)блок памяти, который вы освобождаете сразу.
`GroupBy` Здесь строят свои группы:

<!-- sample: samples/Queries.cs group-by -->
```csharp
ArenaList<Group<int, Order>> byCustomer =
    s_orders.GroupBy(arena, static o => o.Customer);
foreach (Group<int, Order> group in byCustomer.AsQuery())
{
    int sum = group.Items.AsQuery().Select(static o => o.Amount).Sum();
    Console.WriteLine($"customer {group.Key}: total {sum}, "
        + $"count {group.Items.Count}");
}
```

```text
customer 7: total 420, count 2
customer 3: total 250, count 2
customer 5: total 75, count 1
```

Здесь `arena` был сделан с `Arena.Create(1024)`На остальной части этой страницы указано, какие операторы нуждаются в арене и как ее освободить: [Сохраняйте результаты](#keep-the-results) и
[Операторы, использующие арены](#operators-that-use-an-arena).

<a id="from-linq-to-seq"></a>
## От линков до `Seq`

Операторы запросов библиотеки называются `Seq`Эта таблица отображает LINQ на них:

| Линк | Здесь |
|---|---|
| `using System.Linq;` | Сохраните его или нет: библиотека ссылается; начните каждый запрос с `AsQuery()` |
| `xs.Where(f).Select(g)` | `xs.AsQuery().Where(f).Select(g)`; Марк лямбдас `static` |
| лямбда, которая захватывает `limit` | `Where(limit, static (l, x) => x > l)`или а [структура](#make-a-query-as-fast-as-a-loop) |
| `Count`, `LongCount`, `Sum`, `Min`, `Max`, `Average`, `MinBy`, `MaxBy`, `Any`, `All`, `Aggregate` | одинаковые имена |
| `Take`, `Skip` | то же самое |
| `First`, `FirstOrDefault` | `TryFirst(out item)` |
| `ToList()`, `ToDictionary`, `ToHashSet`, `ToLookup` | То же самое, с первой ареной: `ToList(arena)`Для неуправляемых предметов |
| `OrderBy`, `Order`, `Distinct`, `DistinctBy`, `GroupBy`, `CountBy`, `AggregateBy`, `Join`, `GroupJoin` | То же самое, с первой ареной. |
| `ThenBy`, `ThenByDescending` | То же самое, без арены: они используют `OrderBy`'s |
| `new { o.Id, o.Name }` | а трость: `(o.Id, o.Name)` |
| `AsParallel()` (ПЛИНК) | `AsQuery().AsParallel()`Для `Sum`, `Count`, `Min` и `Max` |
| `Single`, `Last`, `ElementAt`, `ToArray`, `SelectMany`, `Zip`, `Concat`, `Reverse`, `Contains`, `SequenceEqual`, `TakeWhile`, `SkipWhile`, `Chunk`, `Union`, `Intersect`, `Except`, `OfType`, `Cast` | не входить `Seq`Использование `System.Linq`s, написать цикл или использовать методы пролета (`span.Contains(x)`, `span.Reverse()`, `SequenceEqual`) |

`System.Linq` и `AsQuery()` Живите бок о бок, в нулевом режиме и на
[.NET цель](../../concepts/glossary.md#zerotargetdotnet) Как и раньше: `orders.Where(...)` is
LINQ's и выделяет, `orders.AsQuery().Where(...)` Это библиотека, а не она. В нулевом режиме LINQ `Enumerable` SDK (System SDK) — включительно .NET Это .NETСобственные.

Почему `System.Linq` распределяет: каждый оператор делает итератор, каждая лямбда, которая захватывает переменную, делает закрытие, и `ToList` Без мусорщика ничего из этого не возвращается само по себе. `AsQuery()` Если вы сохраните версию LINQ, временная шашка не сможет следовать за итераторами. [Явный объектный диапазон](run-dotnet-code-in-an-arena.md) Завершить чтение до закрытия области, потому что LINQ может отложить работу до перечня.

<a id="keep-the-results"></a>
## Сохраняйте результаты

Запрос читает его источник, когда он работает, и не может быть сохранен в поле. Чтобы сохранить то, что он нашел, скопируйте его в список на арене с `ToList(arena)`Он возвращает несозданный список, если на арене заканчивается память.

<a id="group-items-by-a-key"></a>
## Групповые элементы по ключу

`GroupBy` Нужно увидеть каждый предмет, прежде чем он сможет вернуть группу, поэтому он занимает арену, как
`ToList`и создает там группы (в том числе и группы). [пример выше](#sort-and-group-the-results-need-a-place)):

- возвращает обратно `ArenaList` of `Group<TKey, T>`Каждый из них a `Key` и `Items` У него есть.
- Группы приходят в порядке, ключи сначала появляются, и элементы каждой группы сохраняют свой порядок.
- Перезагрузка арены освобождает их всех.
- Ключи и предметы должны быть неуправляемыми, как в случае с `ArenaList` и `Dict`.
- Ключи сравниваются с `Dict` Сравнивайте их, что является .NET's `Dictionary` Правда.

`AsQuery()` превращается в `ArenaList`Здесь элементы каждой группы, в запрос.

<a id="operators-that-use-an-arena"></a>
## Операторы, использующие арены

`Where`, `Select` и `Sum` смотреть на один предмет за раз и ничего не хранить, поэтому запрос на них может
Пробежать тысячу раз в цикле без использования какой-либо памяти. Сортировка, группировка, удаление дубликатов и присоединение не могут работать таким образом:

- `OrderBy` Нужно увидеть каждый предмет, прежде чем он сможет дать первый.
- `Distinct` Нужно помнить о предметах, которые он видел.
- `Join` группирует внутренние элементы по ключу, прежде чем он прочитает внешние.

Эти операторы берут арену и сохраняют там то, что им нужно. Они бывают двух видов, которые по-разному работают с памятью:

| Добрый | Операторы | Когда требуется память | Из памяти |
|---|---|---|---|
| Часть запроса | `OrderBy`, `ThenBy`, `Order`, `Distinct`, `DistinctBy`, `Join`, `GroupJoin` | Каждый раз, когда запрос запускается | бросать `OutOfMemoryException` |
| Заканчивает запрос | `GroupBy`, `CountBy`, `AggregateBy`, `ToLookup`, `ToHashSet`, `ToDictionary`, `ToList` | Один раз, потом и там | возвращает результат, который не был создан |

<a id="operators-that-are-part-of-a-query"></a>
### Операторы, которые являются частью запроса

Они запоминают, когда запускается запрос, каждый раз заново. Запрос, который запускается дважды (два)
`foreach` петли, или `Sum` и затем `Count`) копирует свои статьи дважды, поэтому второй забег дает
Тот же ответ, что и первый.

Ничто не возвращает эту память, кроме арены. Петля, которая запускает такой запрос, продолжает заполнять арену, пока бег не бросает вызов. `OutOfMemoryException`Дайте запросу собственную арену и сбросьте его после каждого запуска, как только ничего из него все еще используется:

<!-- sample: samples/Queries.cs sort-in-loop -->
```csharp
Arena sorting = Arena.Create(1024);
int top = 0;
for (int round = 0; round < 1000; round++)
{
    // Each run copies the items into the arena: reset it after.
    top += s_sales.AsQuery()
        .OrderByDescending(sorting, static o => o.Amount)
        .Take(1).Select(static o => o.Amount).Sum();
    unsafe { sorting.Reset(); } // SAFETY: nothing from it is kept
}
```

После петли арена ничего не держит. `Reset` is `unsafe` Потому что все, что еще указывает на арену, указывает на освобожденную память.
([Перезагрузить и уничтожить](../../concepts/glossary.md#reset-and-destroy)).

Когда только первые несколько предметов в порядке, поставьте `Take` после того, как `OrderBy` (или после его окончания) `ThenBy`С. Как и раньше .NETЗатем запрос сохраняет только то, что много в порядке, вместо того, чтобы сортировать их все. Он по-прежнему копирует элементы и вычисляет ключ для каждого, но
`OrderByDescending(arena, ...).Take(3)` Более 500 позиций сортируют три позиции, а не 500. `Select`
Между ними скрывается `Take` Из этого вида, так что выберите после приема.

<a id="operators-that-end-a-query"></a>
### Операторы, которые заканчивают запрос

Они запускают запрос один раз, там и тогда, и возвращают то, что они построили, на арене. Чтение этого результата снова не строит его снова.

Если арена заканчивается, пока они ее строят, они не бросают: результат не создается. Пустой результат и неудачный выглядят одинаково, если вы не спросите, поэтому проверьте. `IsCreated` Перед использованием перезагрузите арену, как только вы закончите с результатом, а не раньше.

<a id="use-a-value-from-outside-the-lambda"></a>
## Используйте значение извне лямбды

Лямбда, которая читает локальную переменную или параметр, захватывает её. Затем компилятор выделяет замыкание для удержания переменной каждый раз, когда запускается код, который объявляет её, и делегат с ней. В методе, называемом циклом, это каждый вызов, и ни один из них не освобождается.

Вместо этого передавайте значение как состояние. `Where` и `Select` Примите это как первый аргумент и передайте лямбде:

<!-- sample: samples/Queries.cs state -->
```csharp
// A value from outside goes in as state, not as a capture.
int above = numbers.AsQuery().Where(threshold, static (t, x) => x > t).Count();
```

С `threshold` 4, `above` 4.Для сравнения, это то, чего избегает аргумент государства:

<!-- sample: samples/Queries.cs capture-method -->
```csharp
// The trap: the lambda captures `limit`, so every call of CountAbove
// allocates a closure to hold `limit`, and a delegate, never freed.
static int CountAbove(int[] numbers, int limit)
    => numbers.AsQuery().Where(x => x > limit).Count();
```

Образец измеряет его:

<!-- sample: samples/Queries.cs capture -->
```csharp
before = GC.GetTotalAllocatedBytes();
for (int i = 0; i < 1000; i++)
    checksum += CountAbove(numbers, threshold);
long captured = GC.GetTotalAllocatedBytes() - before;
```

`captured` - не менее 16 байт на вызов, на любую цель: закрытие и делегат каждый раз.

<a id="make-a-query-as-fast-as-a-loop"></a>
## Сделайте запрос так же быстро, как и петля

Через делегата вызывается лямбда, один раз на предмет. Компилятор не может видеть внутри него, поэтому он не может сложить тест в цикл вокруг него, и в запросе по многим предметам вызовы происходят большую часть времени.

Там, где важна скорость, вместо этого запишите тест или преобразование в виде структуры. `Where` и `Select` Назовите его своим `Invoke` непосредственно, компилятор помещает это в цикл запроса, и запрос запускается так же быстро, как цикл, который вы пишете вручную:

```text
  lambdas:  Sum ── MoveNext ──▶ delegate call ──▶ x > limit     (per item)
  structs:  Sum { for each x: if (x > Limit) sum += x * x }     (one loop)
```

<!-- sample: samples/Queries.cs struct-operators -->
```csharp
// The test and the conversion as structs: the compiler puts their Invoke
// inside the query's loop, as if the loop were written by hand. A field
// holds what a lambda would capture, so nothing is allocated for it.
public struct Above : ISeqPredicate<int>
{
    public int Limit;
    public bool Invoke(int x) => x > Limit;
}

public struct Square : ISeqSelector<int, long>
{
    public long Invoke(int x) => (long)x * x;
}
```

Поля строения содержат то, что захватила бы лямбда, поэтому ценность извне не нуждается в аргументе государства и ничего не выделяется. `ref struct` Также работает и может держать пролет.

<!-- sample: samples/Queries.cs struct-query -->
```csharp
long squares = numbers.AsQuery()
                      .Where(new Above { Limit = threshold })
                      .Select<Square, long>(new())
                      .Sum();
```

`squares` 219 (25 + 64 + 81 + 49).

C# Не могу понять, что такое структура `Select` Возвращается, поэтому назовите оба типа:
`Select<Square, long>(new())`Это последует за `AsQuery()`Как и любой другой оператор, он и
Операторы лямбда смешиваются в одном запросе.

<a id="use-every-processor"></a>
## Используйте каждый процессор

Запрос на большом промежутке может выполняться на всех процессорах одновременно. `AsQuery().AsParallel()` Начинается, как у ПЛИНКА `AsParallel()`. `Where` и `Select` Записывайте только то, что нужно делать. `Sum`,
`Count`, `Min` or `Max` разрезает разрез на один кусочек на процессор, запускает запрос по каждому
кусочек на собственной нити, и объединяет ответы кусков в порядке:

```text
  span:     [ chunk 0 ][ chunk 1 ][ chunk 2 ][ chunk 3 ]
  threads:   caller     worker     worker     worker
  each:      Where -> Select -> Sum over its chunk
  answer:    ((sum 0 + sum 1) + sum 2) + sum 3
```

<!-- sample: samples/Queries.cs parallel -->
```csharp
// Each processor runs the query over a chunk of `many`; the chunks'
// sums are then added in order.
long threes = many.AsQuery().AsParallel()
                  .Where(static x => x % 3 == 0)
                  .Select(static x => (long)x * x)
                  .Sum();
```

Он ничего не выделяет. Структурные операторы и государственные формы `Where` и `Select` Работать тоже, и
`AsQuery().AsParallel().Sum()` без `Where` or `Select` Все еще суммирует каждый кусок с вектором
Инструкция.

Что нужно знать:

- **Маленькие входные данные выполняются в одном месте.** Кусок составляет не менее 2048 предметов, поэтому небольшой промежуток проходит на поверхности.
  Для каждого запроса, где нет ниток (WebAssemblyДОС, UEFI,
  C64).
- **Ламбдас бегут сразу по нескольким нитям,** Они должны читать только то, что они разделяют. `throw`
  В одном конце программы, как и в любом другом. `Parallel.For` (ПЛИНК собирает его в одном месте)
  `AggregateException`).
- **Ответы.** `Count`, `Min`, `Max` и `Sum` который дает тот же ответ, что и запрос в
  Как и в случае с PLINQ, `double` `Sum` может быть разной, и `int` `Sum` только
  Переливы по пути могут закинуть или нет, в зависимости от того, сколько кусков есть.
- **Когда он окупится.** Запускается поток для каждого запроса, поэтому он окупается от нескольких сотен.
  тысяча предметов, или меньше, когда лямбда делают больше работы. `Where`, `Select`
  и `Sum` Более десяти миллионов интов пробежали в 3-4 раза быстрее.

Коллекции, кроме пассажей, тоже работают: см.
[Что может читать параллельный запрос](#what-a-parallel-query-can-read).

<a id="use-query-syntax"></a>
## Используйте синтаксис запросов

`from`, `where` и `select` Работа, потому что компилятор ищет только методы, названные `Where` и
`Select`Начнем с `AsQuery()` Без него запрос не компилируется в нулевом режиме.
и является .NET"Линк" на .NET цель:

<!-- sample: samples/Queries.cs query-syntax -->
```csharp
// Query syntax: the compiler turns this into Where and Select calls.
// Its lambdas can't be marked static, but these capture nothing.
var largeOrders = from order in s_orders.AsQuery()
                  where order.Amount > 100
                  select order.Id;
foreach (int id in largeOrders)
    checksum += id;
```

Это дает ids 1, 3 и 5.

- Синтаксис запросов не может пометить свои лямбды `static`Так что держите их свободными от захватов.
- `orderby`, `group` и `join` не поддерживаются в синтаксисе запросов: им нужно собирать элементы
  где-то, и синтаксис не может сказать где. `GroupBy` с арены
  ([выше](#group-items-by-a-key)).

<a id="return-or-select-several-values"></a>
## Вернуть или выбрать несколько значений

Анонимные типы (Aonymous Types)`new { Name, Age }`) работа, но каждый из них является классом, поэтому запрос, который выбирает один, выделяет объект на предмет, никогда не освобождается. Тюплы выполняют ту же работу, что и структуры, без выделения. Метод может вернуть один:

<!-- sample: samples/Queries.cs tuples -->
```csharp
// A tuple return: two results without an out parameter or a new type.
static (int Count, int Total) Totals(ReadOnlySpan<Order> orders, int customer)
{
    int count = 0, total = 0;
    foreach (Order order in orders)
    {
        if (order.Customer == customer)
        {
            count++;
            total += order.Amount;
        }
    }
    return (count, total);
}
```

И запрос может выбрать тот, где LINQ будет использовать анонимный тип:

<!-- sample: samples/Queries.cs tuple-select -->
```csharp
// A tuple where LINQ would use an anonymous type.
foreach (var (customer, amount) in s_orders.AsQuery()
             .Select(static o => (o.Customer, o.Amount))
             .Where(static p => p.Amount < 100))
{
    checksum += customer * amount;
}
```

Трубочки — это структуры, поэтому они также не распределяются. Zero Режим определяет их с помощью до семи элементов.

<a id="check-that-a-loop-allocates-nothing"></a>
## Проверьте, что петля ничего не выделяет

Запрос с a `static` лямбда может вызвать
[`[NoAlloc]`](check-a-method-never-allocates.md#other-library-calls) Потому что компилятор
После разминки, чтобы отличить эту единовременную стоимость от закрытия, которое `CountAbove` Выделяется на каждый звонок.

`GC.GetTotalAllocatedBytes()` каждый байт, выделенный на данный момент `new`бокс, закрытие,
делегаты и конкатенация струн (блоки арены не учитываются). Сравните это до и после:

<!-- sample: samples/Queries.cs allocation-check -->
```csharp
Arena scratch = Arena.Create(1024);
int expected = RunQueries(numbers, threshold, scratch); // allocates the lambdas
long before = GC.GetTotalAllocatedBytes();
int checksum = 0;
for (int i = 0; i < 1000; i++)
    checksum += RunQueries(numbers, threshold, scratch);
long allocated = GC.GetTotalAllocatedBytes() - before;
```

`RunQueries` выполняет большинство запросов на этой странице (операторы, состояние, синтаксис запросов, тройки,
структур и а `GroupBy`) и сбрасывает свою арену в конце. Первый забег находится вне измерения по назначению: именно тогда компилятор выделяет `static` После этого тысячи пробегов ничего не выделяют: `allocated` 0.

<a id="details"></a>
## Подробности

<a id="where-a-query-can-start"></a>
### Где запрос может начаться

Запросы начинаются от:

- , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , `string` (своего рода) или `Seq.Range`;
- a `List<T>`, a `Dictionary` (или его) `Keys` or `Values`), a `HashSet`, a `Queue`, a `Stack` or
  a `BitArray`;
- an `ArenaList<T>` через `AsQuery()` or `AsSpan()`), a `RefList<T>`, а `ArenaQueue`, а
  `ArenaStack`, а `ArenaPriorityQueue`, а `ArenaLinkedList`, a `Dict` или `StrDict` (или их)
  `Keys` or `Values`), а `ArenaHashSet`, a `Pool` (его предметы или его `Handles`) или а
  `StrBuilder`"Велогонщики";
- a [царапина](use-scratch-memory.md) коллекция: `ScratchList`, `ScratchRefList`,
  `ScratchDict`, `ScratchHashSet`, `ScratchPool`или а `ScratchText`Заводчики.

Запрос начинается с `AsQuery()`Арена и коллекции царапин также имеют `Where`, `Select` и `AsParallel` напрямую.

Как читается каждый из них:

| Источник | Читать |
|---|---|
| Общий .NET коллекции | As .NET Они читают: меняя один, в то время как запрос по нему бежит бросает `InvalidOperationException`Как `foreach` , и селектор работает так же часто, как и на .NET. |
| `BitArray` | По индексу (его числитель будет отображать каждый бит), с ответами .NET's `bits.Cast<bool>()`Это `Where` и `Select` Это библиотека, так как .NETЛинку нужно, чтобы `Cast<bool>()` Сначала. |
| `ArenaQueue` | Старейший из первых |
| `ArenaStack` | Первый новый |
| `ArenaLinkedList` | Первый, последний |
| `Dict`, `StrDict`, `ArenaHashSet`, `Pool` | слоты / slot |
| `ArenaPriorityQueue` | элементов с их приоритетами, как `(Element, Priority)` парами в неопределенном порядке, как .NET's `UnorderedItems` делать |

Коллекции арены читаются в порядке их `foreach` отдает.

<a id="sum-min-and-max-in-vector-instructions"></a>
### Sum, Min и Max в векторных инструкциях

Надпись или список, `Sum`, `Min` и `Max` В векторных инструкциях процессора (NEON, SSE2 или AVX2) используются несколько элементов одновременно. `Sum` В тех же полосах, что и .NET И так, и так, что он переполняется там, где .NET- Правда.

Каждый переулок проверяет свою собственную общую пробега, так что общая, которая переполняется и возвращается в одну полосу, бросает, а та, которая делает это через полосы, не:

```text
  int.MaxValue, 1, 0, 0, 0, -1, 0, ... (16 items or more)

  one at a time:  MaxValue + 1  overflows            -> OverflowException
  in 4 lanes:     lane 0: MaxValue + 0 + ...  = MaxValue
                  lane 1: 1 + -1 + ...        = 0
                  lanes added: MaxValue + 0   = MaxValue   (as .NET)
```

.NET добавляет в полосы только на протяжении по меньшей мере четырех векторов: 16 интов с NEON или SSE2, 32 с
AVX2; только для длинных с AVX2. Вещи добавляются по одному за раз:

- ниже этой длины,
- после `Skip` or `Where`,
- где нет векторных инструкций (WebAssemblyDOS, C64.

<a id="what-a-parallel-query-can-read"></a>
### Что может читать параллельный запрос

| Источник | Как это разделить |
|---|---|
| пролет | в куски по индексу |
| `List<T>` | `list.AsQuery().AsParallel()` Просчитывает статьи по индексу, когда `Sum`, `Count`, `Min` or `Max` Бежит, как это делает ПЛИНК |
| `ArenaList<T>` | То же самое, от своего `AsParallel()` |
| `ArenaQueue`, `ArenaStack`, `ArenaPriorityQueue` | в куски как пролет (стек снизу вверх, приоритетная очередь в кучном порядке) |
| `BitArray` (`bits.AsQuery().AsParallel()`) | в куски по индексу, как пролет |
| `Dict`, `StrDict`, `ArenaHashSet`, `Pool` | в диапазоны его слотов, объединенных в порядке `foreach` давать |
| `ArenaLinkedList` | в диапазоны слотов его узлов, в том порядке, в котором они находятся в памяти, а не в списке |
| `Dictionary` (или его) `Keys` or `Values`), `HashSet`, `Queue`, `Stack` | может быть прочитана только через его числитель, поэтому его нельзя сократить по индексу: `AsQuery().AsParallel()`, его нити берут партии из 256 предметов из одного числителя в свою очередь, как это делает PLINQ с такой коллекцией. |

Изменение коллекции при параллельном запросе:

- **`List<T>` и перечисленные .NET коллекции:** лямбда, которая добавляет или удаляет из него
  Тем временем это ошибка, и программа останавливается с сообщением. .NET Давать за перемены
  Коллекция.
- **`ArenaList<T>`:** предмет, который лямбда добавляет во время бега, не считается. `ArenaList`
  Сохраняет свой старый буфер до тех пор, пока арена не будет сброшена, поэтому потоки все еще читают действительную память.

Для коллекций, прочитанных через числитель, какие элементы в конечном итоге вместе зависят от времени, поэтому `double` `Sum` Они могут вращаться по-разному от одного бега к другому.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

Операторы находятся в `lib/Seq.cs`В нулевом режиме, LINQ `Enumerable` является частью нулевого
(`zerocore/System/Linq`). `samples/Queries.cs` использует каждого оператора, проверяет ответы на
.NET 11 и проверяет, что тысяча прогонов ничего не выделяют; примеры на этой странице взяты из
Это.
