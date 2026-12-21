> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/use-scratch-memory.md)

---
title: Use scratch memory index: 3
---

<a id="use-scratch-memory"></a>
# Используйте CRIPS ОЗУ

На табло перечислены четыре игрока в том порядке, в котором они присоединились. Вы хотите средний балл, но сортировка баллов на месте даст им не тех игроков. Сортируйте копию вместо этого.

```text
Player             Ada   Bob   Cal   Dee
Original scores     5     3     8     1      keep this order
Sorted copy         1     3     5     8      use once, then discard
```

Создание нового массива на куче каждый раз, когда обновления экрана оставляют еще один массив, выделенный после каждого обновления в [нулевой режим](../../concepts/memory.md).
**Запечатлить память** Это пространство, которое вы заимствуете для одного расчета. `Arena.Scratch`
Вызовите функцию, которую вы предоставляете, и вернете ее пространство царапин, когда функция вернется. Табло сохраняет свои первоначальные оценки и получает один номер обратно.

<a id="the-smallest-example"></a>
## Самый маленький пример

Для четырех баллов две средние позиции - 3 и 5. Эта выборка выбирает верхнюю среднюю оценку, 5. Он использует индекс. `4 / 2 = 2`Ищите линию, которая заполняет копию, и линию, которая сортирует ее.

<!-- sample: samples/Scratch.cs scratch -->
```csharp
int[] scores = { 5, 3, 8, 1 };
var job = new Job { Input = scores };
int median = Arena.Scratch(ref job,
    static (scoped ScratchScope scratch, scoped ref Job state) =>
    {
        // A copy to sort, so the caller's array keeps its order.
        Span<int> copy = scratch.AllocSpan<int>(state.Input.Length);
        state.Input.CopyTo(copy);
        copy.Sort();
        return copy[copy.Length / 2];
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs scratch -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The data going in, by value: a span of the caller's array. The callback
// is made once, a module-level value, as C#'s static lambda is.
let medianOf =
    ScratchFuncIn<ReadOnlySpan<int>, int>(fun scratch input ->
        // A copy to sort, so the caller's array keeps its order.
        let copy = scratch.AllocSpan<int>(input.Length)
        input.CopyTo(copy)
        copy.Sort()
        copy[copy.Length / 2])

let scores = [| 5; 3; 8; 1 |]
let median = Arena.Scratch(ReadOnlySpan<int>(scores), medianOf)
```

`median` 5, и `scores` Все еще начинается с 5: образец проверяет оба. Копия ушла один раз
`Arena.Scratch` Возвращается только `int` Возвращается.

```text
 during the lambda                       after Arena.Scratch returns

 scratch: | copy: 1 3 5 8 | free ...     scratch: | free ...             |
 scores:  5 3 8 1  (untouched)           scores:  5 3 8 1
                                         median:  5  (a plain int, kept)
```

In C#Данные проходят через `job`, небольшой `ref struct` Ваш собственный пройденный `ref`:

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/Scratch.cs state -->
```csharp
// What Arena.Scratch passes to its callback by ref: the data going in.
public ref struct Job
{
    public ReadOnlySpan<int> Input;
}
```

</div>

<div class="lang-text" data-lang="fsharp">

F# вместо этого передает данные по стоимости, `ScratchFuncIn` с а `ReadOnlySpan<int>` Вот: F# не имеет `scoped`SDK отказывается от `ref struct` Пройденное государством `ref` ([предупреждение](../../concepts/glossary.md#zero-warnings) ЗЕРО006. Обратный вызов - это значение уровня модуля, сделанное один раз, как C#'s `static` Ламбда есть.

</div>

Пропуск данных таким образом, а не через захваченную переменную, позволяет лямбде быть `static`. A
`static` лямбда выделяется один раз, при первом же ее вызове, поэтому последующие вызовы вообще ничего не выделяют.

Что вы пишете в .NETИ что вы пишете в лямбде:

```text
  .NET, inside one method              here, inside Arena.Scratch's callback
  -----------------------              -------------------------------------
  new int[n], ArrayPool.Rent(n)        scratch.AllocSpan<int>(n)
  new List<int>()                      scratch.List<int>()
  new Dictionary<int, int>()           scratch.Dict<int, int>()
  new HashSet<int>()                   scratch.HashSet<int>()
  new StringBuilder() ... ToString()   scratch.Text() ... ToArenaString(arena)
  the GC frees them later              freed when the callback returns
```

<a id="nothing-can-be-kept-by-mistake"></a>
## Ничто не может быть сохранено по ошибке.

<div class="lang-text" data-lang="csharp">

The `scratch` параметром является a `ref struct` Пройденный как `scoped`Так C#Правила побега применяются ко всему, что он выдает. Каждый из них - ошибка компиляции, а не болтающийся указатель:

- Возвращение с лямбды или с лямбды,
- поместить его в состояние, в поле или в статический,
- передавать `scratch` возражать против самого себя.

Уходить `scoped` не открывает выход, так как лямбда, которая могла бы просочиться, больше не соответствует делегату. `unsafe` Он нужен где угодно.

</div>

<div class="lang-text" data-lang="fsharp">

In F#Сфера действия - это a `ref struct` И тоже, и F#Правила для них держат все, что он выдает в обратном вызове.

- Закрытие, захватывающее пролет,
- поле, ячейка реф или значение уровня модуля, удерживающее одну,
- Возвращение обратного звонка.

F# не имеет `scoped`Именно поэтому бланк бе-реф государства отказывается от `ref struct` состояние (ZERO006); формы по стоимости являются F# использования.

</div>

Один случай находится за пределами компилятора, и программа проверяет его, пока он работает вместо этого: см.
[Неуместные звонки](#nested-calls).

<a id="pass-data-in-and-out"></a>
## Пропускать данные в и из

Есть два пути в и один выход:

| | Как | Используйте его для |
|---|---|---|
| Входить и выходить | Государство, пройденное `ref`Как правило, небольшой `ref struct` И в ваших руках, которые могут быть | данные, которые читает лямбда, и изменения; F# использует форму побочной стоимости |
| In | вход, передаваемый по стоимости | данные, которые только входят, или пролет, который заполняет лямбда |
| Выйти | Возвратная стоимость лямбды | результат: число, структура или что-то, скопированное на вашу арену. |

Средняя выше используется состояние. Когда данные только входят, или это пролет, который заполняет лямбда, передайте его по значению. Ламбда получает копию, и копия пролета все еще указывает на ваши предметы:

<!-- sample: samples/Scratch.cs input -->
```csharp
// An input passed by value: the callback gets a copy of the span,
// which points at the same items, so it can fill them.
Span<int> squares = stackalloc int[4];
Arena.Scratch(squares,
    static (scoped ScratchScope scratch, Span<int> output) =>
    {
        ScratchList<int> work = scratch.List<int>();
        for (int i = 1; i <= output.Length; i++)
            work.Add(i * i);
        work.AsSpan().CopyTo(output);
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs input -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// An input passed by value: the callback gets a copy of the span, which
// points at the same items, so it can fill them.
let squaresInto =
    ScratchActionIn<Span<int>>(fun scratch output ->
        let work = scratch.List<int>()
        for i in 1 .. output.Length do
            work.Add(i * i)
        work.AsSpan().CopyTo(output))

let squares: int[] = Array.zeroCreate 4
Arena.Scratch(Span<int>(squares), squaresInto)
```

После этого `squares` 1, 4, 9 и 16. Временный список исчез.

`Arena.Scratch` ← Называет гнездо: лямбда может назвать метод, который использует `Arena.Scratch` И тоже.

**Проверяем код царапин.** Метод, отмеченный `[NoAlloc]` Можно предупредить делегата
Созданный для `static` Даже с кэшированным делегатом SDK не может выполнить звонок через него. [Проверьте разогретый звонок](test-memory-usage.md#catch-an-accidental-heap-allocation) внутри обратного вызова, переведите царапину на
[отмеченный цикл](check-a-method-never-allocates.md#arenas-scopes-and-collections)
И заканчивайте использовать его до того, как обратный звонок вернется.

<a id="lists-text-and-dictionaries"></a>
## Списки, текст и словари

Кроме пролетов, `scratch` создает списки и тексты, которые растут по мере необходимости; `ScratchList<T>` и
`ScratchText`Они такие. `ref struct`И так же, поэтому те же правила держат их внутри лямбды.

Чтобы сохранить что-то, скопируйте это в [арена](../../concepts/glossary.md#arena) Это память, которую ты освобождаешь. `ToArenaString(arena)`:

<!-- sample: samples/Scratch.cs lists -->
```csharp
// Lists and text from the scope grow as needed and go away with the
// rest of the scratch memory. The string to keep is copied out into
// an arena of yours.
Arena keep = Arena.Create(4096);
string? report = Arena.Scratch(ref keep,
    static (scoped ScratchScope scratch, scoped ref Arena target) =>
    {
        ScratchList<int> evens = scratch.List<int>(4);
        for (int i = 18; i >= 0; i -= 2)
            evens.Add(i);
        evens.AsSpan().Sort();

        ScratchText text = scratch.Text();
        text.Append($"{evens.Count} evens:");
        foreach (int even in evens)
            text.Append($" {even}");
        return text.ToArenaString(target);
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs lists -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Lists and text from the scope grow as needed and go away with the rest
// of the scratch memory. The string to keep is copied out into an arena of
// yours.
let evensReport =
    ScratchFuncIn<Arena, string>(fun scratch target ->
        let evens = scratch.List<int>(4)
        for i in 18 .. -2 .. 0 do
            evens.Add(i)
        evens.AsSpan().Sort()

        let text = scratch.Text()
        text.Append(evens.Count)
        text.Append(" evens:")
        for even in evens do
            text.Append(' ')
            text.Append(even)
        text.ToArenaString(target))

let keep = Arena.Create(4096un)
let report = Arena.Scratch(keep, evensReport)
```

`report` is `10 evens: 0 2 4 6 8 10 12 14 16 18`Список и текст исчезли; строка
в `keep`.

`scratch.Dict<TKey, TValue>()` и `scratch.HashSet<T>()` Словарь и набор для
Они сравнивают ключи как `Dict` и `ArenaHashSet` Вот словарь, который подсчитывает кости, и выпускается только самый распространенный коктейль:

<!-- sample: samples/Scratch.cs dict -->
```csharp
// Count each roll in a dictionary that goes away with the scratch
// memory; only the most common roll comes out.
int[] rolls = { 3, 6, 3, 1, 6, 3 };
var dice = new Job { Input = rolls };
int mostCommon = Arena.Scratch(ref dice,
    static (scoped ScratchScope scratch, scoped ref Job state) =>
    {
        ScratchDict<int, int> counts = scratch.Dict<int, int>();
        int best = 0, bestCount = 0;
        foreach (int roll in state.Input)
        {
            counts.TryGet(roll, out int count);
            counts.Set(roll, ++count);
            if (count > bestCount)
                (best, bestCount) = (roll, count);
        }
        return best;
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs dict -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Count each roll in a dictionary that goes away with the scratch memory;
// only the most common roll comes out.
let mostCommonOf =
    ScratchFuncIn<ReadOnlySpan<int>, int>(fun scratch rolls ->
        let counts = scratch.Dict<int, int>()
        let mutable best = 0
        let mutable bestCount = 0
        for roll in rolls do
            let mutable count = 0
            counts.TryGet(roll, &count) |> ignore
            count <- count + 1
            counts.Set(roll, count) |> ignore
            if count > bestCount then
                best <- roll
                bestCount <- count
        best)

let rolls = [| 3; 6; 3; 1; 6; 3 |]
let mostCommon = Arena.Scratch(ReadOnlySpan<int>(rolls), mostCommonOf)
```

`mostCommon` 3.

<a id="keep-a-whole-collection"></a>
### Сохранить целую коллекцию

`Clone(arena)` копирует коллекцию царапин на вашу арену, чтобы сохранить после лямбды.
Только память копии приходит с вашей арены; царапина идет как обычно.

| Коллекция Scratch | `Clone(arena)` давать |
|---|---|
| `ScratchList<T>` | `ArenaList<T>` |
| `ScratchDict<TKey, TValue>` | `Dict<TKey, TValue>` |
| `ScratchHashSet<T>` | `ArenaHashSet<T>` |
| `ScratchText` | использовать `ToArenaString(arena)` для струны |

<!-- sample: samples/Scratch.cs dict-clone -->
```csharp
// Clone copies a scratch dictionary into an arena of yours, to keep
// after the callback.
Arena results = Arena.Create(4096);
Dict<int, int> kept = Arena.Scratch(ref results,
    static (scoped ScratchScope scratch, scoped ref Arena target) =>
    {
        ScratchDict<int, int> squares = scratch.Dict<int, int>(4);
        for (int i = 0; i < 100; i++)
            squares.Set(i, i * i);
        squares.Remove(50);
        return squares.Clone(target);
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs dict-clone -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Clone copies a scratch dictionary into an arena of yours, to keep after
// the callback.
let squaresTable =
    ScratchFuncIn<Arena, Dict<int, int>>(fun scratch target ->
        let table = scratch.Dict<int, int>(4)
        for i in 0 .. 99 do
            table.Set(i, i * i) |> ignore
        table.Remove(50) |> ignore
        table.Clone(target))

let results = Arena.Create(4096un)
let kept = Arena.Scratch(results, squaresTable)
```

`kept` В ней 99 ключей: 9 карт на 81, 50 отсутствует.

Список выходит таким же образом:

<!-- sample: samples/Scratch.cs list-clone -->
```csharp
// Clone copies a scratch list into an arena of yours: the items
// to keep, without the scratch list's spare room.
ArenaList<int> squaresKept = Arena.Scratch(ref keep,
    static (scoped ScratchScope scratch, scoped ref Arena target) =>
    {
        ScratchList<int> squares = scratch.List<int>();
        for (int i = 1; i <= 5; i++)
            squares.Add(i * i);
        return squares.Clone(target);
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs list-clone -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Clone copies a scratch list into an arena of yours: the items to keep,
// without the scratch list's spare room.
let squaresList =
    ScratchFuncIn<Arena, ArenaList<int>>(fun scratch target ->
        let squares = scratch.List<int>()
        for i in 1 .. 5 do
            squares.Add(i * i)
        squares.Clone(target))

let keptList = Arena.Scratch(results, squaresList)
```

Бассейны тоже имеют форму царапины, `scratch.Pool<T>()`; см.
[Удалить предметы один за другим](remove-items-one-by-one.md#keep-a-result-from-scratch-memory).

<a id="your-own-lists-are-safe-during-the-call"></a>
## Ваши списки безопасны во время звонка

Память скрейча происходит с царапинной арены нити, а не с одной из ваших.
`ArenaList` Ваша, которая растет во время лямбды, растет на своей собственной арене, и царапина
Уход памяти не трогает его:

<!-- sample: samples/Scratch.cs growing -->
```csharp
// A list of yours that grows during the callback grows in its own
// arena, so the scratch memory going away doesn't touch it.
Arena arena = Arena.Create(4096);
Arena.DebugChecks = true;
var growing = new Growing { Items = ArenaList<int>.Create(arena, 4) };
Arena.Scratch(ref growing,
    static (scoped ScratchScope scratch, scoped ref Growing state) =>
    {
        Span<int> temp = scratch.AllocSpan<int>(100);
        for (int i = 0; i < temp.Length; i++)
            state.Items.Add(i);
    });
Check("your list is intact",
    growing.Items.Count == 100 && growing.Items.Get(99) == 99);
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs growing -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A list of yours that grows during the callback grows in its own arena,
// so the scratch memory going away doesn't touch it. An ArenaList is a handle:
// the callback's copy adds to the same list.
let fillList =
    ScratchActionIn<ArenaList<int>>(fun scratch items ->
        let temp = scratch.AllocSpan<int>(100)
        for i in 0 .. temp.Length - 1 do
            items.Add(i) |> ignore)

let yours = Arena.Create(4096un)
let growing = ArenaList<int>.Create(yours, 4)
Arena.Scratch(growing, fillList)
check "your list is intact" (growing.Count = 100 && growing.Get(99) = 99)
```

(`Check` и `check` являются собственные помощники теста образца:
[Opaque() и Check()](../../concepts/glossary.md#opaque-and-check).)

В этом и заключается отличие от освобождения части собственной арены. `Restore` or `OpenScope`Список, сделанный до отметки, которая растет после того, как она теряет свою новую память
([Восстановить опасность](../../concepts/memory.md#the-restore-hazard)).

<a id="nested-calls"></a>
## Неуместные звонки

Одно правило выходит за рамки компилятора. `ref` В гнезде `Arena.Scratch` может переносить внешний `scratch` Все, что они там выделили, будет освобождено с помощью внутренней памяти вызова, поэтому они выделяют только тогда, когда их собственная лямбда является самой внутренней.

Внутри вложенного вызова внешние все еще можно прочитать и написать. Что останавливает программу:

| Внешний объект, используемый внутри вложенного вызова | допускается | Остановить программу |
|---|---|---|
| `ScratchScope` | | Любое выделение |
| `ScratchList<T>`, `ScratchRefList<T>` | чтение, изменение предмета | `Add`, `AddRange` |
| `ScratchText` | читать, `Remove`, `Replace` из одного `char` | `Append`, `Insert`, `Replace` с текстом |
| `ScratchDict` | Чтение, изменение значения ключа, который находится там | Добавление нового ключа |
| `ScratchHashSet` | читать | Добавление нового элемента |
| `ScratchPool` | | `Add` |

В сообщении названы, например, произошедшее:

```text
Arena.Scratch: a ScratchList added to inside a nested Arena.Scratch
```

A [Коллекция собственных](#types-of-your-own) построенный на `ScratchList` Получите эту чек из списка, который он содержит.

<a id="types-of-your-own"></a>
## Типы собственных

Сделайте тип простой структурой, если он не должен содержать пролет, или список царапин, или текст. `ref struct`, которые не могут быть включены в массивы, списки, поля классов или лямбда.

Что? `scratch` Может выдать то, что компилятор может следовать: пролеты, refs и `ref struct`С. Тип вашего собственного работает с ним в одной из двух форм.

**Структура с неуправляемыми полями** (числа, энумы, другие подобные структуры) происходят от
`scratch.Alloc<T>()` Используется через `ref` возвращается:

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/Scratch.cs own-struct -->
```csharp
// Only unmanaged fields, so the scope can allocate one.
public struct Particle
{
    public float X;
    public float Y;
    public float Speed;
}
```

</div>

В отличие от `stackalloc`, что память не на стеке. Его размер может быть определен во время выполнения и быть таким большим, как позволяет машина. Помощник, вызванный из лямбды, может выделить его и вернуть, так как он остается действительным до тех пор, пока лямбда не вернется:

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/Scratch.cs spawn -->
```csharp
// Scratch memory isn't on the stack: a helper can allocate it and hand it
// back, and it lives until the callback that called the helper returns.
static Span<Particle> Spawn(ScratchScope scratch, int count)
    => scratch.AllocSpan<Particle>(count);
```

</div>

**A `ref struct` изготовленные из кусочков** (пролеты, `ScratchList`, `ScratchText`) является обычным
Местные заполненные `scratch`Создайте свою собственную коллекцию таким же образом, на `ScratchList` или сквозняк из `scratch`Он получает те же гарантии без `unsafe`, включая вложенную проверку вызова, которую содержит список:

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/Scratch.cs own-collection -->
```csharp
// A collection of your own for scratch memory: a ref struct built on a
// ScratchList, so the compiler keeps it inside the callback too, and the
// list's own checks cover it in nested calls.
public ref struct ScratchStack<T> where T : unmanaged
{
    ScratchList<T> _items;

    public ScratchStack(ScratchScope scratch) => _items = scratch.List<T>();

    public int Count => _items.Count;

    public void Push(T item) => _items.Add(item);

    public T Pop()
    {
        int last = _items.Count - 1;
        T top = _items[last]; // an empty stack stops the program here
        _items.RemoveAt(last);
        return top;
    }
}
```

</div>

<div class="lang-text" data-lang="fsharp">

In F#, структура с только неуправляемыми полями исходит из области таким же образом, через a byref (`let particle = &scratch.Alloc<Particle>()`), а собственные списки области служат в качестве стека:

</div>

<!-- sample: samples/Scratch.cs own-types -->
```csharp
int popped = Arena.Scratch(static (scoped ScratchScope scratch) =>
{
    // An unmanaged struct comes from the scope, used through a ref.
    ref Particle particle = ref scratch.Alloc<Particle>();
    particle.Speed = 2;

    // A ref struct of scratch pieces is an ordinary local.
    var stack = new ScratchStack<int>(scratch);
    for (int i = 1; i <= 3; i++)
        stack.Push(i * (int)particle.Speed);
    return stack.Pop() * 10 + stack.Count;
});
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs own-types -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Only unmanaged fields, so the scope can allocate one.
[<Struct>]
type Particle =
    val mutable X: float32
    val mutable Y: float32
    val mutable Speed: float32

let speeds =
    ScratchFunc<int>(fun scratch ->
        // An unmanaged struct comes from the scope, used through a byref.
        let particle = &scratch.Alloc<Particle>()
        particle.Speed <- 2.0f
        let stack = scratch.List<int>()
        for i in 1 .. 3 do
            stack.Add(i * int particle.Speed) |> ignore
        let top = stack[stack.Count - 1]
        stack.RemoveAt(stack.Count - 1) |> ignore
        top * 10 + stack.Count)

let popped = Arena.Scratch(speeds)
```

`popped` 62: верхняя часть стека составляет 6, а 2 предмета остаются.

<a id="what-cant-come-from-scratch-memory"></a>
### Что не может прийти из памяти с нуля

- **Класс**или строение, удерживающее `string`, массив или любая другая ссылка. ссылка может
  копировать где угодно (статическое, поле другого объекта, возвращаемое значение), поэтому ничего не может быть скопировано.
  Убедитесь, что он исчез, когда лямбда вернется.
- **An `ArenaList<T>` сделанные на арене, которая `ref struct` Держит.** Ничего не связывает, что арена
  лямбда.
- **Объекты, код которых вы не писали, создаются с помощью `new`.**

Для них используйте [объектная область](../../concepts/glossary.md#object-scope) и его `unsafe` Обещание: см. [Беги обычным .NET Код на арене](run-dotnet-code-in-an-arena.md).

<a id="where-scratch-memory-comes-from"></a>

<a id="use-memory-of-your-own"></a>
## Используйте память о себе

По умолчанию память царапин поступает с арены царапин резьбы, которая берет больше от malloc, когда лямбда нуждается в большем ([Размеры и пределы](#sizes-and-limits)Для одного звонка он может исходить из памяти, которую вы ему даете. Есть два способа:

| Звони. | Где находится память | `unsafe`? |
|---|---|---|
| `Arena.Scratch(Span<byte> buffer, ...)` | Ваш буфер | да |
| `Arena.ScratchOnStack(int size, ...)` | on `ScratchOnStack`Собственный стек каркас | no |

В любом случае, ничего не происходит от Маллока, и память стоит на царапине нити, пока лямбда не вернется, `Scratch` Включает в себя лямбду, которой нужно больше, чем броскам. `OutOfMemoryException`- Без меня.
[`Catch.Run`](../../concepts/glossary.md#catch.run) В ожидании, программа заканчивается этим.
сообщение:

```text
Arena "scratch buffer":
Arena: out of memory (its buffer is full)
```

<a id="a-buffer-of-yours"></a>
### Ваш буферный буфер

Пройти `Span<byte>` Сначала:

<!-- sample: samples/Scratch.cs buffer -->
```csharp
// Memory of yours instead of the thread's scratch arena, for one
// call and the Scratch calls nested in it: no malloc, and a fixed
// size (needing more than the buffer holds stops the program).
Span<byte> memory = stackalloc byte[2048];
int total;
// SAFETY: nothing else uses memory until the call returns.
unsafe
{
    total = Arena.Scratch(memory,
        static (scoped ScratchScope scratch) =>
        {
            Span<int> numbers = scratch.AllocSpan<int>(100);
            for (int i = 0; i < numbers.Length; i++)
                numbers[i] = i;
            int sum = 0;
            foreach (int n in numbers)
                sum += n;
            return sum;
        });
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs buffer -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Memory of yours instead of the thread's scratch arena, for one call and
// the Scratch calls nested in it: no malloc, and a fixed size (needing more
// than the buffer holds stops the program).
let sumOfHundred =
    ScratchFunc<int>(fun scratch ->
        let numbers = scratch.AllocSpan<int>(100)
        for i in 0 .. numbers.Length - 1 do
            numbers[i] <- i
        let mutable sum = 0
        for n in numbers do
            sum <- sum + n
        sum)

[<Safety "nothing else uses memory until the call returns">]
let sumInBuffer (memory: byte[]) =
    Arena.Scratch(Span<byte>(memory), sumOfHundred)

let total = sumInBuffer (Array.zeroCreate 2048)
```

`total` 4950.

Звонок был `unsafe` Потому что арена держит свою бухгалтерию в буфере. Ничто не может читать или писать буфер, пока лямбда не вернется, лямбда не включена, так что не передайте его буферу как его состояние или вход. Компилятор все еще сохраняет все `scratch` Выделение внутри лямбды
([Безопасные и безопасные комментарии](../../concepts/glossary.md#unsafe-and-safety-comments)).

A `scratch` Объект извне такой вызов все же может выделиться внутри него: его память находится на другой арене, которую вызов не освобождает.

<a id="on-the-stack-without-unsafe"></a>
### На стеке, без небезопасных

`Arena.ScratchOnStack` Делает то же самое без `unsafe`Он принимает размер и ставит буфер на
Собственный стек каркас, где ничего кроме `scratch` Может до него добраться:

<!-- sample: samples/Scratch.cs on-stack -->
```csharp
// The same in memory on ScratchOnStack's own stack frame: safe,
// since nothing but the scope sees it.
int sumOfSquares = Arena.ScratchOnStack(1024,
    static (scoped ScratchScope scratch) =>
    {
        ScratchList<int> items = scratch.List<int>(8);
        for (int i = 1; i <= 10; i++)
            items.Add(i * i);
        int sum = 0;
        foreach (int item in items)
            sum += item;
        return sum;
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs on-stack -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The same in memory on ScratchOnStack's own stack frame: safe, since
// nothing but the scope sees it.
let squaresSum =
    ScratchFunc<int>(fun scratch ->
        let items = scratch.List<int>(8)
        for i in 1 .. 10 do
            items.Add(i * i)
        let mutable sum = 0
        for item in items do
            sum <- sum + item
        sum)

let sumOfSquares = Arena.ScratchOnStack(1024, squaresSum)
```

`sumOfSquares` 385.

Память выходит из нити или [волокно](../../concepts/glossary.md#fiber)Стек, так что держите размер хорошо под этим:

| Где? | Стек волокна |
|---|---|
| по умолчанию | 256 КБ |
| ДОС | 32 КБ |
| микроконтроллер | 4 КБ |
| a C64 | 2 КБ |

<a id="sizes-and-limits"></a>
## Размеры и пределы

Каждая нить и каждое волокно создают свою собственную царапину на своей первой арене. `Scratch` Вызовите и сохраните первый блок до его окончания:

| Где? | Первый блок |
|---|---|
| по умолчанию | 16 КБ |
| микроконтроллер или C64 | 2 КБ |

Ламбда, которой нужно больше, получает его от Маллока и возвращает, когда он возвращается каждый раз.

| настройка | Что он делает |
|---|---|
| `Arena.ScratchSize` | Размер первого блока. Больше, так что большие лямбды перестают называться маллок; меньше, где много волокон каждый нуждается в немного. |
| `Arena.ScratchMaxCapacity` | Как далеко может вырасти лямбда, которой нужно больше бросков `OutOfMemoryException`0, по умолчанию, означает отсутствие предела. Устанавливается на то же самое, что и `ScratchSize`Это делает каждую царапину одним блоком, который никогда больше не вызывает Маллок. |

Оба относятся к царапинам, сделанным после этого, поэтому поставьте их на первое место в `Main`:

<!-- sample: samples/Guards.cs scratch-limit -->
```csharp
// First thing in Main, before anything calls Arena.Scratch:
Arena.ScratchSize = 1024;         // a scratch arena's first block,
Arena.ScratchMaxCapacity = 1024;  // and the most it may grow to

Arena.Scratch(static (scoped ScratchScope scratch) =>
{
    scratch.AllocSpan<byte>(600);  // fits
    scratch.AllocSpan<byte>(600);  // past the limit
});
```

Второе распределение бросок. `Catch.Run` В ожидании, программа заканчивается:

```text
Arena "scratch":
Arena: out of memory (it reached its maxCapacity)
```

[Тестирование памяти](test-memory-usage.md) Больше бюджетов, как этот.

<a id="see-also"></a>
## См. также

- [Память без ГК](../../concepts/memory.md)Для того, когда использовать память скретч и когда
  Собственная арена.
- [Держите веревку](keep-a-string.md)Для копирования текста.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- `Arena.Scratch` И коллекционеры в ней `lib/Scratch.cs`Примеры на этой странице
  изгонять из `samples/Scratch.cs`, `samples/Memory.fs` и `samples/Guards.cs`.
- `tests/must-not-compile/` держится один C# программа на выход из лямбды, и `test.sh` проверка
  Компилятор отказывается от каждого.
- `sdk/test/fixtures/fs-must-not-compile/` держится один F# Программа на выход, и тесты SDK
  Убедитесь, что стройка отказывает каждому.
- Случаи вложенного вызова `scratch-outer-*`, `scratch-dict-outer`, `scratch-set-outer` и
  `scratch-pool-outer` in `samples/Guards.cs`; `tests/expected/Guards.fail` У них есть свои сообщения.
