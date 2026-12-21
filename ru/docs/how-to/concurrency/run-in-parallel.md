> Машинный перевод · [Оригинал](../../../../docs/how-to/concurrency/run-in-parallel.md)

---
title: Choose threads, fibers or tasks index: 1
---

<a id="choose-threads-fibers-or-tasks"></a>
# Выберите нити, волокна или задачи

Две работы за секунду. Вы можете закончить обе за одну секунду?

- Если каждая работа **Ждать ответа**Отправьте оба запроса до
  Один поток может обрабатывать оба ответа. [Асинк и ждать](use-async-and-await.md)
  и [волокна](use-fibers.md) Пусть другие работы работают во время ожидания.
- Если каждая работа **Проводит весь второй расчет**По очереди на один
  Процессор все еще занимает две секунды. Независимые вычисления могут работать на
  одновременно на двух процессорных ядрах.

Эта страница разделяет вычисления по ядрам. В нулевом режиме `Parallel.For` Запуск системных потоков для цикла. Запуск их стоит времени, поэтому измерьте реалистичный объем работы, прежде чем выбрать его по простому циклу.

<a id="spread-a-loop"></a>

<a id="run-a-loop-on-every-processor"></a>
## Запуск цикла на каждом процессоре

импорт `System.Threading.Tasks`как в .NET. `Parallel.For` Запускает цикл итераций на каждом процессоре одновременно и возвращается, когда все они сделаны:

<!-- sample: samples/Threads.cs parallel -->
```csharp
int[] values = new int[100];
ParallelLoopResult loop = Parallel.For(0, values.Length, i => values[i] = i);
int total = 0;
Parallel.ForEach(values, n => Interlocked.Add(ref total, n));
var options = new ParallelOptions { MaxDegreeOfParallelism = 1 };
Parallel.Invoke(options, () => total++, () => total += 2);
```

Первый цикл безопасен, потому что каждый рабочий пишет в другую позицию. Второй цикл имеет ловушку. Если два работника читают в общей сложности 10, один добавляет 3, а другой добавляет 5, они могут написать 13 и 15. Ни один из них не является правильным общим числом 18. `Interlocked.Add` делает каждое дополнение одной неделимой операцией, поэтому оба вклада учитываются.

Сумма от 0 до 99 составляет 4950. Последние два действия используют одного рабочего, поэтому их обычные прибавления 1 и 2 оставляют `total` 4953.
`loop.IsCompleted` Это правда.

```text
 Parallel.For(0, 100, ...) on four processors

 calling thread:  a chunk of i | the next chunk | ...
 worker 1:        a chunk of i | the next chunk | ...
 worker 2:        a chunk of i | the next chunk | ...
 worker 3:        a chunk of i | the next chunk | ...
                  every i done --> Parallel.For returns
```

- `For` принимает индексный диапазон, `ForEach` Последовательность и `Invoke` самостоятельных действий.
- Нити приходят из системы (потоки на Linux, macOS Android, Windows нити на
  Windows), и нить вызова тоже работает. `For` использует максимум 64 потока, вызывающие
  Включая нить.
- Итерации раздаются кусками из общего счетчика, поэтому нить, которая заканчивается рано
  На 8-ядерном Mac цикл неровных итераций пробежал в 6,5 раза быстрее, чем на
  простой `for`.
- `MaxDegreeOfParallelism` - количество работников, включая нить вызова.
  Одно из них позволяет двум действиям `Invoke` Обновление одной и той же переменной безопасно.
- `Parallel.ProcessorCount` Это число процессоров, по меньшей мере, 1 и не более 64.

WebAssemblyДОС, UEFI и микроконтроллеры не имеют ниток: они запускают один и тот же цикл на одной нити и дают одни и те же ответы.У Commodore 64 и X16 нет ни одного нитка. `Parallel.For` вообще
([Где он бежит](#where-it-runs)).

<a id="pass-state-instead-of-capturing-it"></a>
### Пройти состояние вместо того, чтобы захватить его

Чтобы избежать захвата переменной, дайте `For` диапазон, состояние итерации, необходимое, и
`static` лямбда, которая принимает оба:

<!-- sample: samples/Threads.cs parallel-for -->
```csharp
// Each iteration writes its own element, so no two threads touch the
// same memory. The lambda is static: what it needs comes as state.
var squares = new Squares { Results = TestData(static () => new long[2000]) };
Parallel.For(0, 2000, squares,
    static (s, i) => s.Results[i] = SlowSquare(i));
```

После этого `Results[i]` is `i * i` Для каждого `i`. `Squares` класс образца, удерживающий массив, `SlowSquare` вычисляет квадрат медленным способом, и `TestData` И делает его в одном
[арена](../../concepts/glossary.md#arena) На нитке призыва, которая `Main` уничтожать после
Все петли возвращаются.

Состояние передается, а не захватывается, поэтому вызов ничего не выделяет за лямбда, которую компилятор создает один раз. Начало потоков тоже не выделяет: работа, которую они разделяют, живет в стеке вызывающего.

<a id="details-of-foreach-and-cancellation"></a>
### Подробности `ForEach` и аннулирование

- `ForEach` Для других последовательностей одни и те же рабочие обрабатывают всю информацию.
  Один работник за один раз продвигает счетчик, принимая до 16 предметов, прежде чем выпустить
  нить, которая продвигает числитель, может меняться между партиями.
- Пройти `ParallelOptions` с а `CancellationToken` Чтобы запросить отмену.
  работников до их отмены.
- Нет перегрузок петлевого состояния, пользовательских планировщиков задач или совокупных исключений.

<a id="pick-the-tool"></a>
## Выберите инструмент

| Код | Использовать | Почему |
|---|---|---|
| Цикл над данными, каждый шаг независим, CPU-связан | [`Parallel.For`](#spread-a-loop) | Запускается на каждом процессоре и возвращается, когда все шаги сделаны. |
| Запрос по большому диапазону или коллекции | [`AsParallel()`](#run-a-query-on-every-processor) | Разрезает данные на один кусок на процессор |
| Ожидает на I/O, таймерах или другом коде (сокетах, `Task.Delay`, канал | [волокно](use-fibers.md)или [`async`/`await`](use-async-and-await.md) на них | Тысячи людей могут ждать сразу на одной нити: метод асинхронизации стоит около ста байтов, а волокно — его стек. |
| Один медленный вызов, который блокирует: библиотека C, длинные вычисления | [`Task.RunOnThread`](#run-a-blocking-call-on-another-thread) | Держит волокна работающими, пока они работают |
| Результат, который приходит на нить, которую вы не начали (обратный звонок библиотеки C) | [`ThreadCompletionSource`](#complete-a-task-from-another-thread) | Единственная задача, которую может выполнить любая нить |
| Несколько вещей, происходящих одновременно в небольшой программе (смех светодиода, чтение кнопки) | [волокно](use-fibers.md) | Они бегают везде, но WebAssemblyВ состав C64 и микроконтроллеров входят: |

Выбирая неправильный один либо тратит впустую другие процессоры или останавливает каждое волокно на нити.

<a id="share-a-result"></a>
## Делиться результатом

Итерации запускаются одновременно, поэтому они могут записывать только память, которую никакая другая итерация не касается, как выше, или не проходит через нее. `Interlocked`:

<!-- sample: samples/Threads.cs interlocked -->
```csharp
// A total that every iteration adds to needs Interlocked.
var counter = new Counter { Hits = TestData(static () => new int[1]) };
Parallel.For(0, 100000, counter,
    static (c, i) => Interlocked.Increment(ref c.Hits[0]));
```

`Hits[0]` 100000 - равнина. `c.Hits[0]++` может потерять приращения, когда две нити добавляются в
В тот же момент.

<a id="lock-shared-data"></a>
## Заблокировать общие данные

Когда итерации разделяют больше, чем счетчик, `lock` позволяет одной нити за раз в блок, как в
.NETРаботает на любом объекте через `Monitor`и так далее C# 13's `System.Threading.Lock`который
Сохраняет свое состояние и стоит меньше:

<!-- sample: samples/Threads.cs lock -->
```csharp
// A plain counter and an array filled in turn, shared by every thread of
// a Parallel.For: `lock` lets one thread at a time in.
public sealed class Shared
{
    public readonly object Gate = new();
    public readonly Lock Gate2 = new();
    public int Count;
    public int[] Items = new int[2000];
    public int Added;
}
```

<!-- sample: samples/Threads.cs lock-loop -->
```csharp
Parallel.For(0, 20000, shared, static (s, i) =>
{
    lock (s.Gate)
    {
        s.Count++;
        if (i % 10 == 0)
            s.Items[s.Added++] = i;
    }
});
```

`Count` В 20000 году, и `Items` Удерживает каждое кратное 10 раз.

- Нить, которая держит замок, может взять его снова и должна оставить его столько раз.
- `Monitor.TryEnter` и `Lock.TryEnter` Выберите тайм-аут.
- Нить, которая находит замок, вращается, пока он не освободится, поэтому держите то, что заблокировано, коротким.
- `Monitor.Wait` и `Pulse` Их там нет.

Между [волокна](use-fibers.md)Держатель - это волокно, и тот, который находит замок, дает выход, поэтому другие бегут. C# не позволяет `await` внутри `lock`Два ожидания, которые никогда не могли закончиться, останавливают программу сообщением вместо того, чтобы повесить:

| Ждать | Послание |
|---|---|
| Волокно ждет замка, его нить вынимается за пределы волокон | `lock: a fiber waits for a lock its thread took outside the fibers, which can't run again until the fibers stop` |
| Код вне волокон ждет замка, который держит одно из его волокон | `lock: code outside the fibers waits for a lock one of its thread's fibers holds, which can't run while it waits` |

<a id="what-isnt-thread-safe"></a>

<a id="dont-share-an-arena-or-a-collection-between-threads"></a>
## Не делите арену или коллекцию между нитями

An [арена](../../concepts/glossary.md#arena) Это блок памяти, который раздает кусочки спереди на спину и освобождает их все сразу. Арены и коллекции библиотеки не являются безопасными. .NET Гонка на а `List<T>` Только этот список испорчен. `ArenaList` или
`Dict` берет свою память с арены, которую разделяет остальная часть программы, так что две нити
Выращивая один раз, теряйте предметы или получайте одну и ту же память дважды, и ничего не говорит об этом.

Этот цикл добавляет один список из каждого потока:

<!-- sample: samples/Guards.cs threads-list -->
```csharp
Arena.DebugChecks = true;
Arena shared = Arena.Create(4096, "shared");
ArenaList<int> results = ArenaList<int>.Create(shared);
Parallel.For(0, 1_000_000, results, static (list, i) => list.Add(i));
```

С `Arena.DebugChecks` В этом случае программа останавливается практически сразу:

```text
Arena "shared":
Arena.DebugChecks: an ArenaList was used by two threads at once. Give each thread its own, or take a lock around it.
```

- Тот же чек ловит арену (`the arena was used by two threads at once`) и а) `Dict`
  (`a Dict was used by two threads at once`). `StrBuilder` Остальные коллекции не
  Проверено.
- Он видит две операции, которые перекрываются во времени. Передача списка из одной нити в другую, одна
  После другого - хорошо.
- Debug builds имеет проверки отладки для настольных целей
  ([Они уже включены?](../memory/catch-arena-mistakes.md#are-they-on-already)).
- Большая часть этих данных была обнаружена до запуска программы, как и предупреждение ZERO028.
  ([Арена или список, разделяемый между потоками](../errors/check-at-build-time.md#an-arena-or-list-shared-between-threads-zero028)).

Другие вещи нити не должны делиться, и чем они могут:

| Разделенные между потоками | |
|---|---|
| Арены, `ArenaList`, `Dict` и другие коллекции библиотеки | Нет: один на нить, как ниже |
| `Console` выход | Буферизованный: записывайте результаты после цикла, а не изнутри |
| `SemaphoreSlim`Задачи, `TaskCompletionSource`каналы, волокна | Нет: они принадлежат к одной нити |
| Распределение с `new`Интерфейсные звонки, `lock`, `Interlocked`, `Volatile` | Безопасно для любой нити |
| Статические конструкторы | Безопасный: первая нить, достигающая типа, запускает свой статический конструктор, а остальные ждут, пока он закончит. |

<a id="give-each-thread-its-own-arena"></a>
## Дайте каждой нити свою собственную арену

Размер в строке вызова не покрывает ассигнования на рабочих. Для краткого расчета, который SDK может проверить, откройте
[`Temporary.Open()`](../memory/temporary-scopes.md) внутри рабочего.

Здесь каждый рабочий запускает цикл и записывает сумму в общий массив. Временная шашка не может проверить цикл внутри одного объема. Образец дает каждой части свою арену и освобождает ее, когда деталь заканчивается. Каждая часть добавляет 0 до 499, поэтому каждая запись в `sums` должно быть 124 750.

<!-- sample: samples/Threads.cs arena-per-part -->
```csharp
// Arenas aren't thread-safe, so split the work into one part per
// processor and give each part an arena of its own. Inside it,
// AllocateObjectsHere sends that thread's ordinary allocations to the
// part's arena too: the setting belongs to the thread that makes it.
var sums = TestData(static () => new long[Parallel.ProcessorCount]);
var parts = new Parts { Count = sums.Length, PerPart = 500, Sums = sums };
Action<Parts, int> sumPart = static (p, part) =>
{
    Arena arena = Arena.Create(4096);
    Arena.ObjectScope objects;
    // SAFETY: nothing allocated in the part outlives it.
    unsafe { objects = arena.AllocateObjectsHere(); }
    using (objects)
    {
        long sum = 0;
        for (int i = 0; i < p.PerPart; i++)
        {
            int[] scratch = new int[8]; // goes into this part's arena
            scratch[i % 8] = i;
            sum += scratch[i % 8];
        }
        p.Sums[part] = sum;
    }
    unsafe { arena.Destroy(); } // SAFETY: see above.
};
long heapBefore = GC.GetTotalAllocatedBytes(); // after creating the lambda
Parallel.For(0, parts.Count, parts, sumPart);
long heapGrowth = GC.GetTotalAllocatedBytes() - heapBefore;
```

Сумма каждой части выводится правильно, и `heapGrowth` 0: все рабочие массивы вышли на свои арены. Каждая часть пишет только свой элемент `Sums`И результаты собираются после цикла. `unsafe` блоки и `// SAFETY:` Комментарии объясняются в
[Безопасные и безопасные комментарии](../../concepts/glossary.md#unsafe-and-safety-comments).)

<a id="give-each-thread-its-own-variable"></a>
## Дайте каждой нити свою переменную

A `[ThreadStatic]` поле имеет одну копию на поток, начиная с его значения по умолчанию на каждом из них, как в
.NET:

<!-- sample: samples/Threads.cs thread-static -->
```csharp
// Each thread has its own copy of a [ThreadStatic] field, starting at the
// default value.
public static class PerThread
{
    [ThreadStatic] public static int Index;
    [ThreadStatic] public static string? Name;
}
```

<!-- sample: samples/Threads.cs thread-static-loop -->
```csharp
// Each iteration stores its index, works, and finds it unchanged: no
// other thread writes this thread's copy. A plain static would be
// overwritten by the other threads now and then.
var clobbered = TestData(static () => new Clobbered());
Parallel.For(0, 2000, clobbered, static (c, i) =>
{
    PerThread.Index = i;
    SlowSquare(i);
    if (PerThread.Index != i)
        Interlocked.Increment(ref c.Count);
});
```

`c.Count` Остается 0.

- Копии каждой нити выделяются при первом касании нитей-статических полей типа,
  из системы, а не с арены (одна перезагрузка в противном случае освободила бы их), и освобождены
  когда кончается нить
- Статический конструктор все еще работает один раз, на какой нить попадает туда первой.
  на `[ThreadStatic]` поле устанавливает только копию этой нити, как в .NETУстановите значение, где каждый
  Вместо этого начинается струйка.

<a id="run-a-query-on-every-processor"></a>
## Запустите запрос на каждом процессоре

Запрос на большом интервале также может работать на каждом процессоре. `AsQuery().AsParallel()`Как и у ПЛИНКА `AsParallel()`:

<!-- sample: samples/Queries.cs parallel -->
```csharp
// Each processor runs the query over a chunk of `many`; the chunks'
// sums are then added in order.
long threes = many.AsQuery().AsParallel()
                  .Where(static x => x % 3 == 0)
                  .Select(static x => (long)x * x)
                  .Sum();
```

Он продолжает `Parallel.For`нити, поэтому вышеприведенные правила применяются к его лямбдам.
[Используйте каждый процессор](../memory/query-data.md#use-every-processor) Остальное есть: что
Коллекции он берет, насколько большой кусок, и когда он окупается.

<a id="run-a-blocking-call-on-another-thread"></a>
## Запустите блокирующий вызов на другой поток

`Task.Run` запускает волокно, которое делит нить с другими: длительные вычисления или медленные
C-звонок внутри останавливает каждое волокно, пока оно не вернется. `Task.RunOnThread` Запускает вызов на другой системный поток, который является тем, что .NET's `Task.Run` А пока волокна и методы асинхронизации этой нити продолжаются:

<!-- sample: samples/Tasks.cs run-on-thread -->
```csharp
// Busy for `ms` milliseconds without waiting: on a fiber this would
// stop every other fiber; on another thread it doesn't.
static int Spin(int ms)
{
    long end = Clock.Monotonic + ms * 1_000_000L;
    int turns = 0;
    while (Clock.Monotonic < end)
        turns++;
    return turns;
}

static async Task<int> SpinElsewhere()
{
    int turns = await Task.RunOnThread(() => Spin(50));
    return turns;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs run-on-thread -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Busy for ms milliseconds without waiting: on a fiber this would stop
// every other fiber; on another thread it doesn't.
let spin ms =
    let finish = Clock.Monotonic + int64 ms * 1_000_000L
    let mutable turns = 0
    while Clock.Monotonic < finish do
        turns <- turns + 1
    turns

let spinElsewhere () = task { return! Task.RunOnThread(fun () -> spin 50) }
```

```text
 this thread                              another thread
 SpinElsewhere: await RunOnThread ------> Spin(50) runs here
 other fibers and async methods run       ...
 SpinElsewhere carries on    <----------- returns turns
```

Звонок проходит одновременно с вашими волокнами, поэтому правила `Parallel.For` Примените к нему, а не волокна. Сохраните призыв самодостаточным: пройдите в то, что ему нужно, и верните результат.

- Не прикасайтесь к волокну, которое также используется, например, списки, словари, статические поля, задачи, каналы.
  или арены. `Interlocked` Для общего счётчика.
- Замки снова становятся необходимыми. C#'s `lock` между нитей и между волокнами, но
  `SemaphoreSlim` Работает только в одной нити.
- Объекты, с которыми он справляется `new` Они хорошо возвращаются, и статические конструкторы безопасны на любом из них.
  нить.
- Нити идут из бассейна на одну нить вызова. Неработающий работник принимает вызов.
  Рабочий занят, начинается новый, до 64, а после этого вызывает очередь на наименее занятых.
  работник.
- `Fiber.Run` не возвращается, пока звонки продолжаются.
- Токен проверяется при вызове; текущий вызов не может быть остановлен.

<a id="complete-a-task-from-another-thread"></a>
## Выполнить задачу из другой нити

Задание, а `TaskCompletionSource`, канал и волокно все принадлежат их нити, и ничего там не заблокировано (см. [Используйте асинхронизацию и ждите](use-async-and-await.md)Завершение простора
`TaskCompletionSource` из другой нити, такой как нить обратного вызова библиотеки C, будет повреждена
Официанты, поэтому программа остановлена:

```text
TaskCompletionSource: completed from another thread than the one that made it; use ThreadCompletionSource (lib/ThreadCompletion.cs), which any thread may complete
```

`ThreadCompletionSource` Это тот, который может быть завершен любой нитью. Сделайте это на нити волокон и
Ждем его задачи там:

<!-- sample: samples/Tasks.cs thread-completion-await -->
```csharp
s_one = new ThreadCompletionSource<int>();
StartThread(0); // calls CompleteElsewhere there
int answer = await s_one.Task;
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs thread-completion-await -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let one = ThreadCompletionSource<int>()
Task.RunOnThread(fun () -> completeElsewhere one) |> ignore
let! answer = one.Task
```

И завершайте его где угодно:

<!-- sample: samples/Tasks.cs thread-completion -->
```csharp
// Runs on another thread: completes the source made on this one.
static void CompleteElsewhere()
{
    BusyFor(20);
    s_one!.SetResult(42);
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs thread-completion -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Runs on another thread: completes the source made on this one.
let completeElsewhere (source: ThreadCompletionSource<int>) =
    spin 20 |> ignore
    source.SetResult(42)
```

`answer` 42; это F# Программа Prints `from another thread: 42`. `StartThread` Это C#
Собственный помощник образца, который запускает системную нить.

- Любой поток может вызвать `SetResult`, `SetCanceled` или их `Try` Только первый звонок
  Победа.
- Задание завершается, и его продолжения запускаются, на нити, которая сделала источник.
  Отправитель видит задачу неполной до тех пор.
- Источник, который не был завершен, сохраняет свою нить `Fiber.Run` Ждать: вот что позволяет
  Так что заполните или отмените каждый источник, который вы делаете, или программу.
  Это не кончится.

<a id="what-net-code-becomes"></a>
## Что? .NET Код становится

| .NET | Здесь |
|---|---|
| `Task.Run(work)` | Бежит `work` на новый **волокно**, на той же нити. Для другой нити, `Task.RunOnThread(work)`. |
| `new Thread(...)`, `ThreadPool.QueueUserWorkItem` | Не там. `Task.RunOnThread` Для звонка, `Parallel.For` Для петли. |
| `Parallel.For(0, n, i => results[i] = F(i))` | То же самое. Перегрузка явного состояния также принимает статическую лямбду. |
| `Parallel.ForEach`, `Parallel.Invoke`, `ParallelOptions` | Поддерживается для простых действий, с отменой и ограничением на количество работников. |
| `AsParallel` над `IEnumerable` | Использовать [`AsParallel()`](../memory/query-data.md) Сверху. |
| `Interlocked`, `Volatile` | То же самое, полное .NET 11 `Interlocked` (`And`, `Or`, `Read`Общие и справочные `Exchange` и `CompareExchange`, каждый примитивный тип) поставляется с SDK 0.22.0; 0.21.0 имеет `Add`, `Increment`, `Decrement`, `Exchange` и `CompareExchange` on `int`, `long` и `nint`. |
| `lock`, `Monitor.Enter`/`TryEnter`, `System.Threading.Lock` | То же самое, между нитями и между волокнами. `Monitor.Wait` or `Pulse`. |
| `SemaphoreSlim` | Тот же API, но для волокон и `async` Методы на одной нити: нити не могут делиться одной. |
| `System.Threading.Channels` | [Ограниченные и неограниченные каналы](use-async-and-await.md#await-a-channel) на одной нити. |
| `[ThreadStatic]` | То же самое ([выше](#give-each-thread-its-own-variable)). |
| Исключение в итерации становится `AggregateException` | Он завершает программу, на каком бы нитке она ни была. [`Catch.Run`](../../concepts/glossary.md#catch.run) Внутри итерация ловит как обычно. |

<a id="where-it-runs"></a>
## Где он бежит

| Цель | `Parallel.For` Параллельные запросы | `Task.RunOnThread`, `ThreadCompletionSource` |
|---|---|---|
| Linux, macOS, WindowsAndroid, симулятор iOS | системные потоки на каждом процессоре | Еще одна системная нить |
| WebAssembly | петля проходит по одной нити и дает одинаковые ответы | Нет: им нужны волокна, и на WebAssembly Задание, которое не является полным, не может быть выжидающим ([пределы](use-async-and-await.md#limits)) |
| DOS, микроконтроллеры | петля проходит по одной нити и дает одинаковые ответы | вызов проходит сразу, по нитке вызова; задача завершается сразу |
| UEFI | один поток: программа работает на одном процессоре, на котором ее запустила прошивка, и `Parallel.ProcessorCount` 1. | вызов проходит сразу, по нитке вызова; задача завершается сразу |
| Коммодор 64, командир X16 | `Parallel.For` не существует; параллельный запрос проходит в одном месте на нити вызова | Никаких нитей |
| .NET (`ZeroTarget=dotnet`) | нити | нити |

- На реальной плате Pico 2 второе ядро имеет собственный API.
  ([Что работает где](../../concepts/targets.md#what-works-where)).
- Проверки отладчиков видят только две нити, где есть нити.

<a id="how-it-works"></a>
## Как это работает

A `ThreadCompletionSource`Результат попадает в входящие данные нити, которая и послужила источником. `Fiber.Run` Коротко проверяет этот почтовый ящик перед блокировкой. Иначе первый результат в партии пробуждает нить через трубу. Затем задача завершается, и ее продолжения запускаются на этой нити.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- `Parallel` в `lib/Threads.cs`, `Task.RunOnThread` in `lib/ThreadTasks.cs`,
  `ThreadCompletionSource` in `lib/ThreadCompletion.cs`, `lock` и `Monitor` in
  `lib/Monitor.cs`параллельные запросы в `lib/SeqParallel.cs`.
- `samples/Threads.cs` бежит `Parallel`Замок, арена и `[ThreadStatic]` примеры;
  `samples/Tasks.cs` и `samples/Fibers.fs` тот `Task.RunOnThread` и
  `ThreadCompletionSource` Ошибка в общем списке - это `threads-list` случай
  `samples/Guards.cs`.
