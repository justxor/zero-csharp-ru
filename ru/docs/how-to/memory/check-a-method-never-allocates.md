> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/check-a-method-never-allocates.md)

---
title: Check that a method never allocates or waits index: 13
---

<a id="check-that-a-method-never-allocates-or-waits"></a>
# Убедитесь, что метод никогда не выделяет и не ждет

Игра проверяет свой самый высокий балл на каждом кадре. Ответ - это одно число. Затем кто-то меняет помощника, чтобы скопировать оценки, прежде чем смотреть на них. Ответ остается правильным, но игра начинает создавать 60 массивов в секунду.

В нулевом режиме выделяется новый массив на обычной куче.
[Тест на рост](test-memory-usage.md) После нескольких кадров.
попросить сборку предупредить вас, как только появится копия. Это полезно даже тогда, когда вы никогда не запускаете игру во время сборки.

Для обработчика прерываний ставки разные. Он может прервать другое распределение на полпути и повредить кучу, начав свое собственное.

Чтение метода не решает проблему. Обычно распределение находится внутри того, что метод называет: `ToString`В этом списке, который растет, помощник три звонит вниз.

Отметьте метод `[NoAlloc]`В нулевом режиме SDK следует за вызовами в ваш код и библиотеку. Он предупреждает, когда находит возможное выделение или вызов, которому он не может следовать. Это включает в себя выделения, которые могут быть использованы для передачи данных. [арена](#arenas-scopes-and-collections) Он будет свободен в конце кадра.
`[NoLock]`
Делает то же самое для ожидания: замок, сон или переключение на другой
[волокно](../../concepts/glossary.md#fiber).

```text
  [NoAlloc] Largest()      the method you marked
       |
       v
  Snapshot()               your own helper: the build reads it
       |
       v
  Span.ToArray()           the library: the build knows what it does
       |
       v
  new int[]                an allocation: warning ZERO027 for Largest,
                           naming these calls
```

Оба атрибута поставляются с SDK. Им не нужен пакет и нет. `using`Они ничего не меняют в программе, которая построена.

<a id="a-first-example"></a>
## Первый пример

`Largest` Похоже, что он читает только массив:

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs through-a-helper -->
```csharp
static int[] Snapshot() => s_samples.AsSpan().ToArray();

[NoAlloc]
static int Largest()
{
    int[] copy = Snapshot(); // warns
    int best = 0;
    foreach (int x in copy) if (x > best) best = x;
    return best;
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsnoalloc/Program.fs through-a-helper -->
```fsharp no-check reason="an SDK test fixture: the SDK tests build it"
let snapshot () = Array.copy samples

[<NoAlloc>]
let largest () =
    let copy = snapshot () // warns
    let mutable best = 0
    for x in copy do
        if x > best then best <- x
    best
```

`dotnet build` Это предупреждение для него. C# один:

```text
Program.cs(40,9): warning ZERO027: Program.Largest is marked [NoAlloc] and
allocates: Program.Snapshot: Span.ToArray: System.ReadOnlySpan`1::ToArray:
new ?[]. An interrupt or a signal can come in the middle of malloc, which
the allocation would corrupt. Keep it to fixed memory (static fields,
stackalloc, a RingBuffer made beforehand).
```

Прочитайте его в трех частях:

| Часть | Что там написано |
|---|---|
| `Program.cs(40,9)` | Заявление, которое призывает `Snapshot` Для выделения, генерируемого компилятором, перед первым видимым утверждением SDK использует первое доступное исходное положение |
| `Program.Snapshot: Span.ToArray: ...: new ?[]` | вызовы, которые приводят к выделению, заканчиваются тем, что выделяется (`new ?[]` Это новый массив. Первое имя - это призыв искать в методе. |
| Последние два предложения | Почему это важно в прерывании или обработчике сигналов. Для обычного метода первое предложение - это нахождение |

Решение состоит в том, чтобы прекратить делать копию:

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs in-place -->
```csharp
[NoAlloc]
static int LargestInPlace()
{
    int best = 0;
    foreach (int x in s_samples) if (x > best) best = x;
    return best;
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsnoalloc/Program.fs in-place -->
```fsharp no-check reason="an SDK test fixture: the SDK tests build it"
[<NoAlloc>]
let largestInPlace () =
    let mutable best = 0
    for x in samples do
        if x > best then best <- x
    best
```

Этот цикл не получает предупреждения. Нет предупреждения означает, что проверка не нашла никакого распределения на любом пути, который она может прочитать. [Что позволяет проверка](#what-the-check-allows) и [пределы](#limits) Скажи, что это оставляет.

<a id="what-counts-as-allocating"></a>
## Что считается выделением

Каждая из этих строк получает предупреждение:

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs first -->
```csharp
[NoAlloc]
static string Label(int frame) => "frame " + frame; // warns
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsnoalloc/Program.fs first -->
```fsharp no-check reason="an SDK test fixture: the SDK tests build it"
[<NoAlloc>]
let label (frame: int) = "frame " + string frame // warns
```

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs allocates -->
```csharp
[NoAlloc]
static void Keep(int x) => s_history.Add(x); // warns

[NoAlloc]
static void KeepInArena(ref ArenaList<int> list, int x)
    => list.Add(x); // warns

[NoAlloc]
static object Boxed(int x) => x; // warns

[NoAlloc]
static string Text(int x) => $"x = {x}"; // warns

[NoAlloc]
static int Three() => Count(1, 2, 3); // warns

static int Count(params int[] values) => values.Length;
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsnoalloc/Program.fs allocates -->
```fsharp no-check reason="an SDK test fixture: the SDK tests build it"
[<NoAlloc>]
let keep (x: int) = history.Add x // warns

[<NoAlloc>]
let boxed (x: int) = box x // warns

[<NoAlloc>]
let text (x: int) = $"x = {x}" // warns

[<NoAlloc>]
let pair (x: int) = [ x; x ] // warns
```

| Код | Как называются предупреждающие |
|---|---|
| Текст, сделанный из числа, `"frame " + frame` | `Int32.ToString` |
| `Add` на `List<T>` | `List.Add: ... new ?[]`Список, возможно, придется расширить |
| `Add` на `ArenaList<T>` | Список может инициализировать запись потока (`calloc`) или вырастить буфер |
| Значение, хранящееся как `object` | `box Int32` |
| Интерполированная строка, сохраненная как `string` | `new Object[]` in C#, `box Int32` in F# |
| Звонок с а `params` массив | `new Int32[]` |
| лямбда, использующая локальную переменную | `new Program.<>c__DisplayClass...`, объект, который содержит переменную. Этот объект сообщается без номера строки |
| An F# список | `FSharpList` |

Из таблицы следуют две вещи:

- **Проверка сообщает, что может произойти, а не что происходит в одном забеге.** `Add` Сообщается даже
  когда в списке есть место, потому что чек не знает, насколько полный список.
- **Освобождение памяти не имеет никакого значения.** Временный массив все еще считается, даже если
  Область объекта освобождает его до того, как метод вернется.

Для коллекции, которую заполняет отмеченный метод, сделайте хранилище заранее, в статическом поле: массив, написанный индексом, или `RingBuffer<T>` (в том числе и в `Hardware` Имя-пространство, чье
`TryWrite` Пройдет оба чека.

<a id="what-the-check-allows"></a>
## Что позволяет проверка

Этот метод не имеет предупреждения:

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs allowed -->
```csharp
[NoAlloc]
static int Allowed(int n)
{
    if (n < 0) return 0;
    Span<int> scratch = stackalloc int[16];
    scratch[0] = n;
    s_samples[n & 63] = scratch[0];
    Console.WriteLine($"sample {n}");
    return s_history.Count > 0 ? s_history[0] : 0;
}
```

- **`stackalloc` и пролеты.** Они используют стек или память, которая уже существует.
- **стрелки и `List<T>`сделанные заранее.** Чтение или написание элемента ничего не выделяет.
  An `ArenaList<T>` отличается ([Арены, сфера применения и коллекции](#arenas-scopes-and-collections)).
- **`Console.WriteLine($"sample {n}")` с ан `int`.** Частицы пишутся после
  сохраняя тот же текст, что и строка, как `Text` Надпись сверху. Перегрузка
  И это тоже важно. `double` Можно предупредить даже тогда, когда выход идет прямо на консоль.
- **Неявные проверки.** Заметки сборки, где отмеченный метод предполагает успешный массив
  - не может доказать, что каждый индекс действителен.
  Неудача может выделить исключение за пределами прерывания. Проверка предупреждает о
  `throw new` в вашем коде, включая исключение, встроенное в помощника.

<a id="arenas-scopes-and-collections"></a>
## Арены, сфера применения и коллекции

Рамка может выделять временные объекты, освобождать их все и заканчивать нулевым ростом кучи. Зацикленность, которая перемещает каждую частицу, может идти дальше и использовать только полученную память. Проверяйте эти два требования отдельно.

| Что вы хотите проверить | Что делать |
|---|---|
| Петля работает на существующем хранилище | Запомни петлю `[NoAlloc]` И пройди по нему. |
| Рамка не оставляет арену более полной или большей и не выделяет никаких объектов на куче. | Заверните разогретую раму в [`arena.AssertNoGrowth()`](test-memory-usage.md#check-a-repeated-operation). |
| Рама может вырастить арену, но должна удерживать объекты от кучи. | Использовать [`Arena.GuardHeapAllocations()`](test-memory-usage.md#catch-an-accidental-heap-allocation) на нити или волокне, на которой он работает. |

Здесь частицы уже живут в `ArenaList<Particle>`. `Frame` Посмотреть на них и передать их `Step`Изменения через пролет обновляют список на месте.

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs frame -->
```csharp
struct Particle { public int X, Dx; }

// The SDK checks this loop at build time.
[NoAlloc]
static void Step(Span<Particle> particles)
{
    foreach (ref Particle p in particles) p.X += p.Dx;
}

// In a test, check a frame after warming up the list.
static void Frame(Arena arena, ref ArenaList<Particle> particles)
{
    using var check = arena.AssertNoGrowth();
    Span<Particle> all;
    // SAFETY: the list and its arena stay intact until Step returns.
    unsafe { all = particles.AsSpan(); }
    Step(all);
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsnoalloc/Program.fs frame -->
```fsharp no-check reason="an SDK test fixture: the SDK tests build it"
[<Struct>]
type Particle = { mutable X: int; Dx: int }

// The SDK checks this loop at build time.
[<NoAlloc>]
let step (particles: Span<Particle>) =
    for i in 0 .. particles.Length - 1 do
        particles[i].X <- particles[i].X + particles[i].Dx

// In a test, check a frame after warming up the list.
[<Safety "the list and its arena stay intact until step returns">]
let frame (arena: Arena) (particles: byref<ArenaList<Particle>>) =
    use _ = arena.AssertNoGrowth()
    step (particles.AsSpan())
```

Если кто-то позвонит в `ToString()` Координаты внутри `Step`Следующая сборка предупреждает.
`Frame` Незамеченным, потому что даже `AsSpan()` может достичь кода, который инициализирует поток
Пока используется пролет, сохраните список нетронутым и оставьте арену открытой, не сбрасывая ее.

Когда рамка открывается [область применения](run-dotnet-code-in-an-arena.md)Поставьте чек роста
**снаружи** область действия, так что она работает после освобождения временных объектов.
проверка включает в себя выделения кучи объектов другими потоками, поэтому держите их в нерабочем состоянии во время теста. Чтобы измерить только кучу объекта по многим кадрам, сравните
[`GC.GetTotalAllocatedBytes()` До и после петли](run-dotnet-code-in-an-arena.md#or-reset-the-arena-yourself).
Этот счетчик не учитывает рост на арене.

<a id="why-a-list-read-can-warn"></a>
### Почему чтение списка может предупредить

Все эти три метода позволяют использовать ZERO027 на рабочем столе.

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs arena-marked -->
```csharp
// Reading a list that was made beforehand is reported too.
[NoAlloc]
static void StepInList(ref ArenaList<Particle> particles)
{
    for (int i = 0; i < particles.Count; i++)
    {
        Particle p = particles.Get(i); // warns
        p.X += p.Dx;
        particles.Set(i, p);
    }
}

[NoAlloc]
static int Temporary(Arena frame)
{
    Span<int> work;
    // SAFETY: work isn't used after the arena is reset.
    unsafe { work = frame.AllocSpan<int>(16); } // warns
    return work.Length;
}

[NoAlloc]
static int InScratch() // the lambda's delegate is made on first use
    => Arena.Scratch(static (scoped ScratchScope scratch) // warns
        => scratch.AllocSpan<int>(32).Length);
```

- **`StepInList`** Читать статью с `Get`Проверки отладки списка могут запросить
  Идентичность текущей нити. Настройка ее рекорда впервые может вызвать `calloc`.
  Тот же путь можно пройти от `Set`, `AsSpan`, `Clear`, `OpenScope` и
  `OpenObjectScope`Чтение `arena.Used` Проходит.
- **`Temporary`** Запросить пространство. `AllocSpan` может достигать `Arena.AddBlock` и `malloc`.
  Чек не знает, какую арену предоставил абонент, поэтому он предупреждает даже об арене.
  Подкрепляется фиксированным буфером.
- **`InScratch`** Даже с кэшированным делегатом, он создает делегата для первого использования.
  [`Arena.Scratch`](use-scratch-memory.md) Можно выделить арена царапины.
  Также не видно, что делает делегат, пройденный абонентом.
  петля, которая использует царапину.

<a id="other-library-calls"></a>
### Другие библиотечные звонки

Это результаты для сборки рабочего стола. Предупреждение может означать, что вызов библиотеки достигает кода, за которым не может следовать проверка, например, сравнитель. Он не сообщает вам, сколько байтов выделено конкретному вызову.

| Операция | Проход | предостережения |
|---|---|---|
| Прочитайте статью | Сквозь ширину, ширину или `List<T>` | `ScratchList<T>` по индексу и `Dict<int, T>.TryGet` при первом использовании, `Dictionary.TryGetValue` с возможным пользовательским сравнительным |
| Работа над пролетом `int` | `CopyTo`, `Fill`, `Clear`, `BinarySearch(3)`, `IndexOf(3)`, `SequenceEqual` | `Sort()` может инициализировать сравнитель по умолчанию при первом использовании |
| Читать строку | `==`, `Length`индексация, `IndexOf('x')`, `Contains("ab")`, `switch`, `StartsWith("ab", StringComparison.Ordinal)` | `IndexOf("ab")`, `StartsWith("ab")` с нынешней культурой, `Trim` |
| Работа с текстовыми пролетами | `StartsWith("ab")`, `IndexOf('x')`, `SequenceEqual` и `Trim` На пролете `char` | `int.TryParse` и `int.TryFormat` достичь кода, специфичного для культуры |
| Печать номер | `Console.WriteLine($"n = {n}")` для одного `int` | Печать a `double` непосредственно или в отверстие, или `ulong` непосредственно |

`Math.Sqrt`, `Math.Sin` и перегрузки в течение `TensorPrimitives.Multiply`, `Sum`, `Dot`
и `SoftMax` Проходите тоже. `Str.Format` и `StrBuilder.Append(int)` Может вырастить буфер арены. [запрос](query-data.md#check-that-a-loop-allocates-nothing) с а `static` лямбда может предупредить о делегате, созданном при первом использовании.

<a id="waiting-nolock"></a>
## Ждем: `[NoLock]`

Метод, при котором прерывание или сигнал запускается, не должен ждать блокировки. Если код, который он прервал, удерживает этот замок, ожидание никогда не заканчивается. `[NoLock]` Проверить это можно таким же образом:

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs lock -->
```csharp
[NoLock]
static void AddLocked(int x) { lock (s_gate) s_total += x; } // warns

[NoAlloc, NoLock]
static void AddAtomic(int x) => Interlocked.Add(ref s_total, x);
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsnoalloc/Program.fs lock -->
```fsharp no-check reason="an SDK test fixture: the SDK tests build it"
[<NoLock>]
let addLocked x = lock gate (fun () -> total <- total + x) // warns

[<NoAlloc; NoLock>]
let addAtomic (x: int) = Interlocked.Add(&total, x) |> ignore
```

```text
Program.cs(92,36): warning ZERO027: Program.AddLocked is marked [NoLock] and
may wait for a lock: Monitor.Enter: MonitorTable::Enter. If the code it
interrupted holds the lock, it waits forever. Use Volatile and Interlocked
instead.
```

`AddAtomic` несет оба атрибута и проходит оба чека. `Interlocked` и `Volatile`
Измените значение, не дожидаясь.

Сон и переключение на другой счет волокна, как ждет тоже:

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs waits -->
```csharp
[NoLock]
static void Pause() => Fiber.Sleep(1); // warns

[NoLock]
static void Turn() => Fiber.Yield(); // warns

[NoLock]
static void Take(SemaphoreSlim permits) => permits.Wait(); // warns
```

<a id="calls-the-check-cant-follow"></a>
## Звонки, которые не могут быть проверяемы

Когда во время выполнения звонка решает, какой код запускается, читать нечего, и чек говорит так, вместо того, чтобы гадать:

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs unseen -->
```csharp
[NoAlloc]
static int Scaled(int x) => s_scale(x); // warns

[NoAlloc]
static int ReadFrom(ISensor sensor) => sensor.Read(); // warns
```

```text
Program.cs(111,33): warning ZERO027: Program.Scaled is marked [NoAlloc] and
calls code the check can't see: Func.Invoke, whose code depends on the
object. That code may allocate or wait for a lock. Call a static method
if possible.
```

| Звонок | Предупреждение заканчивается |
|---|---|
| Через делегата | `Func.Invoke, whose code depends on the object` |
| Метод интерфейса или виртуальный | `ISensor.Read, overridable` |
| Метод параметра типа | `... on a type parameter` |
| Метод другой библиотеки | `..., whose code the check doesn't read` |

Также сообщается о вызове через указатель функции.

Проверка выполняет статический метод. Она также может решить вызов на
`List<T>.Enumerator.Dispose` В конце а `foreach` над конкретным списком.

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs seen -->
```csharp
[NoAlloc]
static void AddHistory()
{
    foreach (int x in s_history) s_total += x;
}

[NoAlloc]
static int Doubled(int x) => Twice(x);

static int Twice(int x) => x * 2;

[NoAlloc]
static void AddHistoryByIndex()
{
    for (int i = 0; i < s_history.Count; i++) s_total += s_history[i];
}
```

<a id="accept-a-call-you-have-checked"></a>
### Примите звонок, который вы проверили

Когда вы знаете, какая реализация работает, поставьте `HandlerSafe` на методе, который делает звонок. Дайте причину и точную `Type.Member` в предупреждении.

<!-- sample: sdk/test/fixtures/csnoalloc/Program.cs accepted -->
```csharp
[NoAlloc, HandlerSafe("Only Seven is passed here", "ISensor.Read")]
static int ReadSeven(ISensor sensor) => sensor.Read();
```

In F# Одинаковая маркировка является `[<HandlerSafe("Only Seven is passed here", "ISensor.Read")>]`SDK доверяет причине. Она применяется к каждому вызову с этим именем дисплея в этом методе, включая перегрузки. Используйте небольшого помощника, чтобы изолировать один звонок. Другие методы и другие звонки все еще проверяются. Чистая причина не имеет эффекта.

Марка принимает косвенный вызов или стоимость библиотеки, указанную в качестве `on first use`Например, принять `ArenaList.Get` только если запись потока готова на каждой нити, которая будет работать по методу. известное распределение, которое может повторяться, замок и
`new` в методе все еще предупреждают. Прагма компилятора не имеет эффекта, потому что SDK
Прочитал составленную программу.

<a id="turn-it-off-or-make-it-an-error"></a>
## Выключите его или сделайте ошибку

| В файле проекта | Что он делает |
|---|---|
| `<NoWarn>$(NoWarn);ZERO027</NoWarn>` | Скрывает предупреждения |
| `<ZeroHandlersCheck>false</ZeroHandlersCheck>` | не проводит проверку |
| `<WarningsAsErrors>$(WarningsAsErrors);ZERO027</WarningsAsErrors>` | не удается построить, когда отмеченный метод выделяет или ждет |

Последний ряд делает знак правилом: изменение, которое добавляет выделение к отмеченному методу, больше не строит.

Держи. `$(NoWarn);` и `$(WarningsAsErrors);` впереди: они держат то, что у SDK и проекта уже есть в этих списках. `-p:ZeroHandlersCheck=false` В командной строке выключается чек. `-p:NoWarn=ZERO027` Вместо этого он должен был заменить весь список и F# Затем проект покажет предупреждения компилятора, которые SDK скрывает.

<a id="interrupt-and-signal-handlers"></a>
## Обработчики прерываний и сигналов

Метод, переданный `Interrupts.Attach`, `Board.StartTicks` or `Pin.OnChange` Сборка проверяет каждую из них так, как будто она несет в себе оба атрибута, а вместе с ней и все, что она вызывает в программе, поэтому ничего не нуждается в маркировке.
[Строится для микроконтроллеров](../platforms/build-for-microcontrollers.md#the-led-registers-and-interrupts)
Показывает кураторов в целой программе.

Сборка следует за прямым адресом, локальным в том же базовом блоке, статическим только для чтения полем или помощником, возвращающим известный адрес. Если он не может решить адрес, он предупреждает при вложении. Отметьте самого обработчика в этом случае.

Собственный обработчик сигналов на рабочем столе (установленный с помощью `sigaction` через P/Invoke также не найден. `[NoAlloc, NoLock]`Немаркированный обработчик вообще не проверяется, и маркировка только тех методов, которые он называет, оставляет свой собственный код непроверенным.

**Не бросай в куратора.** Исключение происходит до броска.
Неудачи в библиотечных аргументах и неявные проверки также могут иметь значение.

| In | Неудачная граница или нулевая проверка | `throw new ...` |
|---|---|---|
| обработчик прерываний | собственный [`Catch.Run`](../errors/recover-from-errors.md#what-it-doesnt-catch) Получает общее исключение, в противном случае программа заканчивается. | Исключение составляет, на кучу |
| Обработчик сигналов от вашего собственного | Исключение составляет, на кучу | Исключение составляет, на кучу |

Если обработчик прервал программу в середине распределения, то это исключение может испортить кучу или повесить, вместо того, чтобы заканчивать программу своим сообщением.
`throw` В коде работает обработчик, а в обработчике сигналов тестирует индекс перед его использованием.

<a id="limits"></a>
## пределы

- **Программа проверяется на одном из пяти корпусов библиотеки.** Библиотека выделяет
  И ждут в разных местах на каждом: `lock` Ждет на мутексе Linux и держится
  Выключается на Pico 2.

  | Цель программы | Проверено на библиотеку, как построено для |
  |---|---|
  | Linux, macOSiOS, Android | десктопы |
  | Windows, UEFI | Windows |
  | Коммодор 64, командир X16 | C64, что |
  | Pico 2, Uno R4 | Микроконтроллеры |
  | WebAssembly | WebAssembly |

  DOS и RISC-V построены с помощью скриптов репозитория. Они находятся за пределами SDK.
  поддержанный `ZeroTarget` список.
- **Библиотека проверяется сразу на всех пяти.** Когда библиотека будет построена.
  Предупреждения называют цели, для которых путь.
  [родная библиотека](../libraries/build-a-native-library.md) (`NativeLib` `Shared`), который
  Он построен для одной цели, проверяется как программа.
- **Проверка программы считывает программу и библиотеку SDK.** Звонок в другую библиотеку
  Сообщается как код, который чек не читает. Отметьте этот метод в своей собственной библиотеке, где
  Библиотека проверяет это.
- **Строить для .NET не проверяются.** С `ZeroTarget=dotnet` Программа работает на .NETсобственный
  Библиотека, на стройке напечатано уведомление о пропуске.
- **Статических строителей не преследуют.**
- **Нативная функция доверена, если чек не знает ее имя.** P/Invoke of Your Own (Собственные ссылки)
  сообщается только тогда, когда он импортирует функцию, которую чек знает, чтобы выделить или подождать,
  as `malloc`, `calloc`, `realloc`, `strdup` or `mmap`Другая функция C, которая выделяет пропуски, невидима.
- **Если проверяемый не может прочитать программу или ее резюме**, строение объясняет
  Почему ZERO027 был пропущен. Следующая сборка снова пытается.
- **Не видит общего состояния.** Даже если печать от обработчика проходит проверку,
  Текст может приземлиться в середине строки, основной программой которой была печать.

<a id="check-at-run-time-as-well"></a>
## Проверяйте также время выполнения

`[NoAlloc]` Проверяет пути, которые он может прочитать во время сборки. Проверка времени выполнения измеряет, что такое
выделенный конкретный запуск, включая вызовы через делегатов и интерфейсы.

| Ты хочешь | Использовать |
|---|---|
| Предупреждение о возможном распределении | `[NoAlloc]`Эта страница |
| Растяжка кода, которая останавливает программу, если она выделяется на кучу | `GuardHeapAllocations` in [Тестирование памяти](test-memory-usage.md#catch-an-accidental-heap-allocation) |
| Проверка на рост в течение многих раундов | `AssertNoGrowth` in [Тестирование памяти](test-memory-usage.md#check-a-repeated-operation) |
| Доказательство того, что метод следует своему договору | [Доказать с контрактами](../errors/prove-with-contracts.md) |

[Проверить время сборки](../errors/check-at-build-time.md) Другие предостережения для строительства
отдает.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- атрибуты находятся в `lib/NoAlloc.cs`.0core имеет внутренние копии для собственного кода.
- `scripts/no-alloc/check.sh` проверка `lib/` и собственные отмеченные методы и обработчики Zerocore,
  и пишет резюме того, что выделяет каждый публичный метод.
  резюме, поэтому изменение того, что публичный метод выделяет изменения, что пользователи предупреждают
  примерно.
- Примеры на этой странице являются `sdk/test/fixtures/csnoalloc` и
  `sdk/test/fixtures/fsnoalloc`Тест SDK `handlers_that_allocate` Они строят их и
  Проверяет, что именно линии отмечены `// warns` Получите предупреждение.
