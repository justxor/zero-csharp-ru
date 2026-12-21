> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/choose-a-collection.md)

---
title: Choose a collection index: 2
---

<a id="choose-a-collection"></a>
# Выберите коллекцию

Кафе нужно держать блюда на билете, присылать билеты на кухню в порядке, и считать, сколько супов было продано.

| Что вам нужно спросить | Что оставить | Почему |
|---|---|---|
| Что такое третье блюдо? | `List<string>` | Прочитайте запись в индексе 2. |
| Какой билет был первым? | `Queue` билеты | Каждый вылет дает вам самый старый билет ожидания. |
| Сколько супов? | `Dictionary<string, int>` | Найдите счет по названию блюда. |
| Мы уже видели этот номер билета? | `HashSet<int>` | Одного ввода на отдельное число достаточно. |

Эти обычные .NET Коллекции работают в нулевом режиме. Теперь решайте **когда можно отбросить содержимое**Для списка, который вы только считаете, попробуйте
[временный охват](temporary-scopes.md)Если билеты ждут в очереди
обед заканчивается, их хранение должно продолжаться до последнего заказа. [Явный объектный диапазон](run-dotnet-code-in-an-arena.md)Если счет идет в вечерний отчет, держать их дольше. [Проверить право собственности и заимствования](check-ownership.md) Это показывает, почему в очереди все еще можно потерять посуду на билете.

Используйте **Арена коллекции** когда нужно выбрать арену в явном виде. Они хранят свои данные на арене, которую вы проходите. Вот три причины выбрать их.

- Ваша программа имеет несколько перекрывающихся жизней и один охват вокруг одного из двух.
  Слишком рано цикл освободит некоторые данные.
- Вы работаете над небольшой машиной и должны выбрать, куда идет каждый байт.
- Вы хотите искать текст без создания строки ()`StrDict`) или удалить предметы
  при защите от старых ссылок ([`Pool<T>`](remove-items-one-by-one.md)).

```text
               items       memory from              given back
List<T>        any type    where it was made        outgrown arrays at once (on
(.NET's)                   (heap, or an arena)      the heap); the list itself
                                                    never, or with its arena
ArenaList<T>   unmanaged   the arena you pass       with that arena
```

<a id="nets-collections"></a>
## .NETКоллекции

Выбор между ними – .NET's: `List<T>` По положению, `Dictionary<TKey, TValue>` по ключу,
`HashSet<T>` Если это там, `Queue<T>` и `Stack<T>` для первого или последнего в
`BitArray` для битов ([пределы](../../concepts/limits.md) Есть несколько вещей, которые стоят того, чтобы их показать.
знать:

- **Коллекция собрана там, где она была сделана.** Сделанный на куче, он берет свои массивы из
  куча, даже когда она растет внутри предметного поля и возвращает каждый массив, который она перерастает.
  Арена, она растет на этой арене.
  [.NET Коллекции растут там, где они были сделаны.](run-dotnet-code-in-an-arena.md#net-collections-grow-where-they-were-made).
- **Чтобы не лезть на его арену,** копировать его с `Arena.CopyOut`которые копируют коллекцию и
  объекты, которые он держит ([Сохранить результат](run-dotnet-code-in-an-arena.md#keep-a-result-with-copyout)).
- **`CollectionsMarshal`** работает как в .NET: `AsSpan(list)` для составления списка,
  `GetValueRefOrAddDefault` и `GetValueRefOrNullRef` Изменить значение словаря без
  Второй взгляд. .NET, пролет или реф хороши до следующих изменений коллекции:

<!-- sample: samples/NetCollections.cs collections-marshal -->
```csharp
// A value changed in place, without a second lookup.
var wordCounts = new Dictionary<string, int>();
foreach (string word in new[] { "a", "b", "a", "c", "a" })
    CollectionsMarshal.GetValueRefOrAddDefault(wordCounts, word, out _)++;
```

- **`List<T>.Sort` Заказы равные предметы как .NET Правда,** с .NETСпэнс и арена, в которой я живу.
  Сортировка коллекций различается (см. [Сортировать и итерировать](#sort-and-iterate)).

<a id="how-the-arena-collections-differ"></a>
## Чем отличаются коллекции арены

Они берут .NETНазвания, где они могут, но они не являются заменой:

| | .NET's `List<T>` и остальное | Коллекции Арены |
|---|---|---|
| Пункты | любой тип | неуправляемые типы (числа, энумы, их структуры), за исключением `RefList` и `RefDict` (ссылки) и `StrDict` (любое значение, струнные ключи) |
| Индекс вне диапазона | `ArgumentOutOfRangeException` | `ArgumentOutOfRangeException` |
| Из памяти | `OutOfMemoryException` | `Add` ложные (или ложные) `throwOnOutOfMemory: true`) |
| `foreach` над списком | да | `RefList` Да. `ArenaList` Нет: использовать `AsSpan()` or `Get` |
| индексатор | `list[i]` | `Get(i)` и `Set(i, v)` в списках, `AsSpan()[i]` |
| Взятие из очереди или стопки | `Dequeue`, `Pop`, `Peek` Бросать, когда пусто | только `TryDequeue`, `TryPop`, `TryPeek` |
| Сортировка равных предметов | интрозорт, .NETприказ | хэп-сорт: другой порядок |
| освобожденный | никогда, или с ареной его предметного объема | С арены, которую вы прошли |

<a id="pick-an-arena-collection-by-what-you-store"></a>
## Выберите коллекцию арены по тому, что вы храните

| Ты хранишь | Найди это по | Использовать | Заметки |
|---|---|---|---|
| числа, структуры (неуправляемые) | положение | `ArenaList<T>` | `Add`, `AddRange`, `Get`, `Set`, `RemoveAt`, `Sort`, `AsSpan` |
| струны, объекты, массивы | положение | `RefList<T>` | `Add`, `Get`, `Set`, `RemoveAt`, `Sort`плюс `foreach` |
| Неуправляемые ценности | Неуправляемый ключ | `Dict<TKey, TValue>` | ключей по сравнению с .NET's `Dictionary` делать |
| Неуправляемые ценности | если он там есть | `ArenaHashSet<T>` | `Add`, `Contains`, `UnionWith`, `IntersectWith`, `ExceptWith` |
| Неуправляемые ценности | Первый в, первый в | `ArenaQueue<T>` | `Enqueue`, `TryDequeue`, `TryPeek` |
| Неуправляемые ценности | Последний в, первый в | `ArenaStack<T>` | `Push`, `TryPop`, `TryPeek` |
| Неуправляемые ценности | наименьший приоритет | `ArenaPriorityQueue<TElement, TPriority>` | двоичная куча, как .NET's |
| Любая ценность | Текст строки | `StrDict<TValue>` | ключи, скопированные на арену карты |
| струны, объекты, массивы | Неуправляемый ключ | `RefDict<TKey, TValue>` | Значения, сохраненные в качестве ссылок |
| структур, которые указывают друг на друга | Следуя по ссылке | `Ptr<T>` из `arena.New` | Связанные списки, деревья, графики; см. ниже |
| строчки, удаляемые один за другим | ручка | `Pool<T>` и `Handle<T>` | повторно использует удаленные слоты; отказывается от устаревших ручек |
| Неуправляемые ценности в порядке | ручка узла | `ArenaLinkedList<T>` | `AddFirst`, `AddLast`, `AddAfter`, `AddBefore`, `Remove`, `Find` |

`ArenaList<T>` и `Dict` принимать только неуправляемые типы, потому что они хранят предметы в памяти арены через `T*`.
Ссылка в нулевом режиме — это просто адрес (никакой сборщик мусора не перемещает или не отслеживает объекты), поэтому
`RefList` и `RefDict` Каждый магазин как `nint` в `ArenaList` or `Dict` Снизу.

<a id="create-it-in-an-arena"></a>
## Создайте его на арене

Каждая коллекция создается на арене, которую вы проходите, и растет там:

<!-- sample: samples/Collections.cs dict -->
```csharp
var scores = Dict<int, int>.Create(arena);
scores.Set(1, 100);
scores.Set(2, 250);
scores.Set(3, 175);
scores.Set(-42, 999);
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs dict -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let scores = Dict<int, int>.Create(arena)
scores.Set(1, 100) |> ignore
scores.Set(2, 250) |> ignore
scores.Set(3, 175) |> ignore
scores.Set(-42, 999) |> ignore
```

Те же правила действуют для каждой коллекции арены:

- **Ручка.** Коллекция — это один указатель на заголовок на своей арене. `var b = a` делится содержимым,
  И так же передаёт его методу: получателю `Add`s видны вызывающему.
- **`default` «Не создан» (не создан).** Чтения видят пустую коллекцию, поиски пропускают, и `Add` or `Set`
  Возвращайся ложным. `IsCreated` Скажите, что у вас есть.
- **Вне памяти возвращается ложная.** `Add`и `Set` На карте, возвращайте ложные, когда арена заполнена, если только
  Арена была создана с `throwOnOutOfMemory: true`.
- **Недействительный индекс бросков.** На одном `ArenaList` or `RefList`, `Get` и `Set` бросать
  `ArgumentOutOfRangeException`. `RemoveAt` Вместо этого возвращает ложные.
- **Освобожден с арены.** `Reset`, `Restore` or `Destroy` На арене освобождается коллекция.

предметы, удаляемые по одному за раз, `Pool<T>`, ручки и `ArenaLinkedList<T>` У вас есть своя страница:
[Удалить предметы один за другим](remove-items-one-by-one.md).

<a id="link-items-to-each-other"></a>
## Связывайте элементы друг с другом

Структура не может содержать себя, поэтому связанный список, дерево или график нуждаются в указателях между его элементами.
`arena.New(value)` копирует структуру на арену и возвращает `Ptr<T>` Для этого и a `Ptr` может быть a
поле строения указывает на:

<!-- sample: samples/Links.cs node -->
```csharp
// One item of a doubly linked list: a struct can't contain itself, but it
// can hold pointers to others of its kind.
public struct Node
{
    public int Number;
    public Ptr<Node> Prev;
    public Ptr<Node> Next;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs node -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// One item of a doubly linked list: a struct can't contain itself, but it
// can hold pointers to others of its kind.
[<Struct>]
type Node =
    val mutable Number: int
    val mutable Prev: Ptr<Node>
    val mutable Next: Ptr<Node>
    new(number, prev) = { Number = number; Prev = prev; Next = Ptr<Node>() }
```

`ptr.Value` это `ref` к пункту, читать или менять на месте, и нет `unsafe` Это необходимо.
Двойно связанный список - это обычный код, включающий в себя:

<!-- sample: samples/Links.cs chain -->
```csharp
// The list itself: its two ends, and the arena its items live in.
public struct Chain
{
    public Arena Arena;
    public Ptr<Node> First;
    public Ptr<Node> Last;

    public void AddLast(int number)
    {
        Ptr<Node> node = Arena.New(new Node { Number = number, Prev = Last });
        if (Last.IsNull)
            First = node;
        else
            Last.Value.Next = node;
        Last = node;
    }

    // Takes the node out by joining its neighbours to each other.
    public void Remove(Ptr<Node> node)
    {
        ref Node n = ref node.Value;
        if (n.Prev.IsNull)
            First = n.Next;
        else
            n.Prev.Value.Next = n.Next;
        if (n.Next.IsNull)
            Last = n.Prev;
        else
            n.Next.Value.Prev = n.Prev;
        n.Prev = default;
        n.Next = default;
    }
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs chain -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The list itself: its two ends, and the arena its items live in.
[<Struct>]
type Chain =
    val mutable Arena: Arena
    val mutable First: Ptr<Node>
    val mutable Last: Ptr<Node>
    new(arena) = { Arena = arena; First = Ptr<Node>(); Last = Ptr<Node>() }

    member this.AddLast(number: int) =
        let node = this.Arena.New(Node(number, this.Last))
        if this.Last.IsNull then this.First <- node
        else this.Last.Value.Next <- node
        this.Last <- node

    // Takes the node out by joining its neighbours to each other.
    member this.Remove(node: Ptr<Node>) =
        let n = &node.Value
        if n.Prev.IsNull then this.First <- n.Next
        else n.Prev.Value.Next <- n.Next
        if n.Next.IsNull then this.Last <- n.Prev
        else n.Next.Value.Prev <- n.Prev
```

- **`default` Это не имеет значения.** `IsNull` - рассказывает вам; `Value` на нулевой `Ptr` Прекратить программу с помощью
  `Ptr: Value of a null Ptr` Вместо того, чтобы его разбивать.
- **`==` Сравнение указателей,** Прогулка вокруг кольца может определить, когда оно вернется туда, где оно началось.
- **Все предметы живут так же долго, как арена.** Нет освобождения одного элемента: удаление узла из списка
  Отвязывает его, и память о нем идет вместе с арены.
- **Правила арены действуют.** Как и коллекция, а `Ptr` Он будет действовать до тех пор, пока его арена не будет восстановлена.
  уничтожены или восстановлены до того, как объект был изготовлен. `Arena.DebugChecks`, a `Ptr` Использовать после
  Это останавливает программу. `ref` из `Value` Держать в местном не проверяют, так что возьмите `Value` снова
  После всего, что освобождает память.

<a id="key-by-an-id-not-by-an-object"></a>
## Ключ по идентификатору, а не по объекту

`Dict` и `RefDict` ключи должны быть неуправляемыми, поэтому объект не может быть ключом там.NET's
`Dictionary<TKey, TValue>` берет один, сравнивается по ссылке, если его класс не переопределяется `Equals`).
Дайте классу `int Id` и ключ к этому: `RefDict<int, T>` Чтобы найти объект из его ид,
`Dict<int, TValue>` для данных, которые вы храните об этом.

<!-- sample: samples/Collections.cs refdict -->
```csharp
var byId = RefDict<int, string?>.Create(arena);
byId.Set(7, "seven");
byId.Set(3, Str.Format(arena, $"three is {3}"));
byId.Set(9, null);
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs refdict -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let byId = RefDict<int, string>.Create(arena)
byId.Set(7, "seven") |> ignore
byId.Set(3, arena.Sprintf "three is %d" 3) |> ignore
byId.Set(9, null) |> ignore
```

Раздать каждый идентификатор один раз и никогда не использовать его повторно. Ввод карты, оставленный для объекта, который ушел, в противном случае ответил бы за новый объект тем же идентификатором.

<a id="compare-keys-your-way"></a>
## Сравните ключи по вашему пути

`Dict` и `ArenaHashSet` Сравните ключи как .NET's `Dictionary` и `HashSet` делать, с
`EqualityComparer<T>.Default`Собственный тип `Equals(T)` Если он реализует `IEquatable<T>` (каждый
Примитивный делает это. `0.0` и `-0.0` являются одним ключом), значением числа, а в противном случае - структурным полем по полю, как .NET's `ValueType.Equals` Для этого он (поле) `Equals`, `0.0` равный `-0.0`или по собственному усмотрению `Equals(object)` и `GetHashCode` Если они у него есть, то ни один из них не коробок, кроме одного: твой строй, который перекрывает `Equals(object)` без осуществления `IEquatable<T>` получает реальный ящик другого ключа на каждом сравнении, который ничто не освобождает вне предметного поля. `IEquatable<T>` Чтобы избежать этого.

Для других правил назовите сравнителя: `Dict<TKey, TValue, TComparer>` и `ArenaHashSet<T, TComparer>` Неуправляемая структура, которая реализует `IEqualityComparer<T>`Сохраняется вместе с коллекцией, поэтому может нести состояние, а его методы называются непосредственно. `ByteEqualityComparer<T>` Сравнение байтов сырых:

<!-- sample: samples/Collections.cs modulo -->
```csharp
// A comparer with state: keys that leave the same remainder are one key.
public struct Modulo : IEqualityComparer<int>
{
    public int By;
    public bool Equals(int a, int b) => a % By == b % By;
    public int GetHashCode(int value) => value % By;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs modulo -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A comparer with state: keys that leave the same remainder are one key.
[<Struct>]
type Modulo =
    val By: int
    new(by) = { By = by }
    interface IEqualityComparer<int> with
        member m.Equals(a, b) = a % m.By = b % m.By
        member m.GetHashCode(value) = value % m.By
```

<!-- sample: samples/Collections.cs dict-comparer -->
```csharp
// As in .NET, 0.0 and -0.0 are one key; by raw bytes, they're two.
var byValue = Dict<double, int>.Create(more);
var byBytes =
    Dict<double, int, ByteEqualityComparer<double>>.Create(more);
byBytes.Set(0.0, 1);
byBytes.Set(-0.0, 2);
byValue.Set(0.0, 1);
byValue.Set(-0.0, 2);
Console.WriteLine($"By bytes: {byBytes.Count} keys; by value: {byValue.Count}");

var lastDigit =
    Dict<int, int, Modulo>.Create(more, comparer: new Modulo { By = 10 });
lastDigit.Set(13, 1);
lastDigit.Set(23, 2);  // the same key as 13
lastDigit.TryGet(3, out int atThree);
Console.WriteLine($"Modulo 10: {lastDigit.Count} key, [3] = {atThree}");
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs dict-comparer -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// As in .NET, 0.0 and -0.0 are one key; by raw bytes, they're two.
let byValue = Dict<float, int>.Create(more)
let byBytes = Dict<float, int, ByteEqualityComparer<float>>.Create(more)
byBytes.Set(0.0, 1) |> ignore
byBytes.Set(-0.0, 2) |> ignore
byValue.Set(0.0, 1) |> ignore
byValue.Set(-0.0, 2) |> ignore
printfn "By bytes: %d keys; by value: %d" byBytes.Count byValue.Count

let lastDigit = Dict<int, int, Modulo>.Create(more, comparer = Modulo(10))
lastDigit.Set(13, 1) |> ignore
lastDigit.Set(23, 2) |> ignore  // the same key as 13
let _, atThree = lastDigit.TryGet(3)
printfn "Modulo 10: %d key, [3] = %d" lastDigit.Count atThree
```

An `ArenaHashSet` это `Dict` без значений: `Add` возвращает ложный для предмета, который уже есть, и `UnionWith`, `IntersectWith` и `ExceptWith` работать как .NET's `HashSet`.

<a id="queues-stacks-and-priorities"></a>
## Очереди, стеки и приоритеты

`ArenaQueue<T>`, `ArenaStack<T>` и `ArenaPriorityQueue<TElement, TPriority>` иметь .NETИмена,
Но только лишь `Try` формы методов, которые выводят из строя один пункт: `TryDequeue`, `TryPop`, `TryPeek`Пустая коллекция - это ответ, который вы проверяете, а не исключение. Очередь повторно использует память о предметах, уже очерченных, поэтому тот, который подается так быстро, как он сливается, не продолжает расти:

<!-- sample: samples/Collections.cs queue -->
```csharp
var queue = ArenaQueue<int>.Create(more);
for (int i = 1; i <= 40; i++)
    queue.Enqueue(i);
int expected = 1;
bool inOrder = true;
for (int i = 0; i < 30; i++)   // past half: the rest move to the front
{
    queue.TryDequeue(out int item);
    inOrder &= item == expected++;
}
for (int i = 41; i <= 50; i++)
    queue.Enqueue(i);
queue.TryPeek(out int front);
while (queue.TryDequeue(out int item))
    inOrder &= item == expected++;
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs queue -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let queue = ArenaQueue<int>.Create(more)
for i in 1 .. 40 do
    queue.Enqueue(i) |> ignore
let mutable expected = 1
let mutable inOrder = true
for _ in 1 .. 30 do   // past half: the rest move to the front
    let _, item = queue.TryDequeue()
    inOrder <- inOrder && item = expected
    expected <- expected + 1
for i in 41 .. 50 do
    queue.Enqueue(i) |> ignore
let _, front = queue.TryPeek()
let mutable item = 0
while queue.TryDequeue(&item) do
    inOrder <- inOrder && item = expected
    expected <- expected + 1
```

An `ArenaPriorityQueue` Наименьшее значение имеет, прежде всего, его `IComparable<T>`или с помощью структуры сравнения, названной аргументом третьего типа (`ArenaPriorityQueue<TElement, TPriority, TComparer>`Элементы с равными приоритетами не выводятся в определенном порядке.

<a id="sort-and-iterate"></a>
## Сортировать и итерировать

- `Sort()` на `ArenaList`, a `RefList` или поверхностей, которые по своему `IComparable<T>`Как
  `Comparer<T>.Default` Делает: числа по значению, строки по коду символа (сначала — капиталы).
- `Sort(comparer)` Принимает все, что реализует `IComparer<T>`Сделайте его структурой, и тип будет
  Для него, с прямым призывом к его `Compare`лямбда (на пролете) или адрес
  статический метод ()`list.Sort(&Compare)`) также работает за счет косвенного вызова для сравнения.
- Все они - куча разных вещей: никакой дополнительной памяти, и не стабильны. `BinarySearch`
  Найдет элемент или побитовое дополнение того, куда он пойдет.
- `foreach` Работает на всех аренах, но `ArenaList` и `ArenaPriorityQueue`Карты и
  Устанавливает свои предметы в порядке .NET's `Dictionary` и `HashSet` ← Порядок, в котором они были
  После этого добавляется (кроме того, что после добавления) `Remove` - забирает место убранного предмета.
  петля безопасна; добавление не является (записи могут перемещаться на более крупный стол).
  `ArenaList`- Переверните. `Count` с `Get`или более `AsSpan()`.

<!-- sample: samples/Collections.cs descending -->
```csharp
// A comparer as a struct: Sort is compiled for it; Compare is a direct call.
public struct Descending : IComparer<int>
{
    public int Compare(int a, int b) => b.CompareTo(a);
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs descending -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A comparer as a struct: Sort is compiled for it; Compare is a direct call.
[<Struct>]
type Descending =
    interface IComparer<int> with
        member _.Compare(a, b) = b.CompareTo(a)
```

<!-- sample: samples/Collections.cs sort-comparers -->
```csharp
unsorted.Sort();                  // by int's IComparable<int>
Console.Write("Sort():     ");
PrintList(unsorted);
unsorted.Sort(new Descending());  // by a struct: an IComparer<int>
Console.Write("Descending: ");
PrintList(unsorted);

Span<int> span = values;          // spans sort in place too
span.Sort();
Console.WriteLine($"BinarySearch(19): {span.BinarySearch(19)}, "
    + $"(20) would go at {~span.BinarySearch(20)}");
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs sort-comparers -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
unsorted.Sort()                   // by int's IComparable<int>
printf "Sort():     "
printList unsorted
unsorted.Sort(Descending())       // by a struct: an IComparer<int>
printf "Descending: "
printList unsorted

// Spans sort in place too.
let search (values: int[]) =
    let span = Span<int>(values)
    span.Sort()
    printfn "BinarySearch(19): %d, (20) would go at %d"
        (span.BinarySearch(19)) (~~~(span.BinarySearch(20)))
search values
```

<a id="copy-into-another-arena"></a>
## Копировать на другую арену

`var b = a` не копирует. `Clone(target)` делает самостоятельную копию, на той же арене или другой.
Используйте его, чтобы сохранить результат в течение жизни царапины арены:

<!-- sample: samples/Collections.cs clone -->
```csharp
Arena keep = Arena.Create(4096);
StrDict<int> countsCopy = counts.Clone(keep); // keys are copied into keep too
ArenaList<int> snapshot = numbers.Clone(keep);
Dict<int, int> scoresCopy = scores.Clone(keep);
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs clone -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let keep = Arena.Create(4096un)
let countsCopy = counts.Clone(keep)   // keys are copied into keep too
let snapshot = numbers.Clone(keep)
let scoresCopy = scores.Clone(keep)
```

После этого образец меняет оригиналы, разрушает их арену и продолжает использовать клонов. `ArenaList` Достаточное количество мощностей для своих изделий.

Что такое копия клона:

| Коллекция | Скопированы на целевой арене | Поделиться с оригиналом |
|---|---|---|
| `ArenaList`, `Dict` | Для элементов, Byte for Byte | Что бы ни указывало внутри элемента, указывает на |
| `StrDict` | Записи и ключевые строки | эталонные значения |
| `RefList`, `RefDict` | ссылки | сами предметы |

Так что `RefList<string>` Клон всё ещё указывает на исходные струны.
`Str.ToArenaString(target, s)`Если их арена исчезнет.

<a id="watch-out-for"></a>
## Берегись,

- **Пойнтеры в список движения.** `GetPtr` и `AsSpan` Если же они не будут учтены, то список будет увеличен.
  `RemoveAt`И, перезапустив арену.
- **Рост оставляет старые буферы позади.** Коллекция, которая растет, расширяет свой буфер на месте, пока она находится в состоянии покоя.
  - новейшее распределение арены; в противном случае старый буфер остается до тех пор, пока арена не будет сброшена.
  переходить `Create` Избежит этого.
- **Не выращивайте старую коллекцию внутри `Save`/`Restore` или масштаб.** Новый буфер освобождается
  тот `Restore` И пока коллекция указывает на это. `Arena.DebugChecks` Поймать это - посмотреть
  [Поймать ошибки арены](catch-arena-mistakes.md).
- **Чтобы проверить петлю с `[NoAlloc]`Пройди через пролет.** Даже `Get` и `AsSpan` на
  существующий `ArenaList<T>` - может вызвать ZERO027 через отладочные чеки списка.
  В призывнике, затем [переведите его в отмеченный цикл](check-a-method-never-allocates.md#arenas-scopes-and-collections).
  Держите список нетронутым, пока цикл не вернется.

См. также: [Память без ГК](../../concepts/memory.md), а также справочные страницы для
[`ArenaList`](../../reference/list.html), [`Dict`](../../reference/dict.html),
[`ArenaHashSet`](../../reference/hashset.html), [`ArenaQueue`, `ArenaStack` и `ArenaPriorityQueue`](../../reference/queue.html),
[`RefList`](../../reference/reflist.html), [`StrDict`](../../reference/strdict.html),
[`RefDict`](../../reference/refdict.html) и [`Pool`](../../reference/pool.html).
