> Машинный перевод · [Оригинал](../../../../docs/how-to/concurrency/use-async-and-await.md)

---
title: Use async and await index: 3
---

<a id="use-async-and-await"></a>
# Используйте асинхронизацию и ждите

Экрану нужно два ответа, прежде чем он сможет рисовать. Один занимает 30 миллисекунд, другой 10. Если вы ждете первого ответа перед отправкой второго запроса, ожидания складываются в 40 миллисекунд. Начните оба первого и ожидания перекрываются. Вы можете получить оба ответа примерно за 30 миллисекунд.

A **задача** Это результат, который может быть еще на пути. `await` Это позволяет текущему методу приостановиться до тех пор, пока результат не будет готов. Пока он приостановлен, другие методы могут работать на той же нити. Zero режим использования
[волокна](use-fibers.md) Пусть они по очереди.

Мы будем использовать таймеры вместо двух ответов, чтобы вы могли видеть, какой метод работает дальше, не настраивая сервер. Сначала найдите более короткий запрос, хотя мы запускаем его вторым.

Async код, который ждет, работает везде, где волокна делают, так что не на WebAssembly ([пределы](#limits)).

<a id="write-an-async-method"></a>

<a id="your-first-async-method"></a>
## Ваш первый метод айсинга

The `1` В журнале значится, что запрос начался. `2` Удвоение ввода дает каждому вызову результат, который вы можете распознать позже.

<!-- sample: samples/Tasks.cs order -->
```csharp
static async Task<int> Twice(string name, int value, int delay)
{
    s_log += name + "1 ";
    await Task.Delay(delay);
    s_log += name + "2 ";
    return value * 2;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs order -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let twice (name: string) value (delay: int) =
    task {
        steps <- steps + name + "1 "
        do! Task.Delay(delay)
        steps <- steps + name + "2 "
        return value * 2
    }
```

`Main` Дважды звонит, а затем пишет в сам журнал. `Main` может быть `async`
(`static async Task<int> Main(string[] args)`), и не нуждается больше ни в чем, чтобы запустить код асинхронизации:

<!-- sample: samples/Tasks.cs await -->
```csharp
// Each call runs until its first await, then returns, and the
// caller goes on: a and b wait at the same time, on fibers.
Task<int> a = Twice("a", 1, 30), b = Twice("b", 2, 10);
s_log += "main ";
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs await -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Each call runs until its first wait, then returns, and the caller
// goes on: a and b wait at the same time, on fibers.
let a = twice "a" 1 30
let b = twice "b" 2 10
steps <- steps + "main "
```

Потом `await a + await b` 6, и журнал читает `a1 b1 main b2 a2 `- Вон там. F# Программа Prints `a1 b1 main b2 a2 = 2 4`Вот порядок, как в .NET:

```text
time    Twice("a", 1, 30)      Twice("b", 2, 10)      Main
 0 ms   logs "a1", waits ---------------------------> goes on
 0 ms                          logs "b1", waits ----> goes on, logs "main",
                                                      awaits a
10 ms                          logs "b2", returns 4
30 ms   logs "a2", returns 2 -----------------------> a + b is 6
```

Каждый звонок проходит в стеке абонента, пока не будет ждать чего-то, что еще не сделано. `Task`И звонящий продолжает. Две задержки идут одновременно, так что `b` Закончил первым.

`Task.WhenAll` и `Task.WhenAny` Подождите несколько заданий одновременно:

<!-- sample: samples/Tasks.cs when-all -->
```csharp
// Three delays of 50 ms side by side take about 50 ms, not 150.
int[] all = await Task.WhenAll(
    Twice("x", 1, 50), Twice("y", 2, 50), Twice("z", 3, 50));
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs when-all -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Three delays of 50 ms side by side take about 50 ms, not 150.
let! (all: int[]) = Task.WhenAll(twice "x" 1 50, twice "y" 2 50, twice "z" 3 50)
```

`all` 2, 4 и 6 в порядке выполнения задач; F# Программа Prints `when all: 2 4 6`.

Все остальные API работают как в .NET:

- `Task.Run(work)` бегать `work` на новом волокне на этой нити (см.
  [Смешивать с волокнами](#mix-with-fibers)).
- `Task.Yield()` Другие методы асинхронизации должны быть первыми.
- `TaskCompletionSource` Выполняет задачу вручную.
- `ValueTask` и `ValueTask<T>` Работать, и так делать `async ValueTask` методы.
- `IAsyncEnumerable<T>` работать с `await foreach`.
- In F#, `let!` и `do!` взять `Task`, a `ValueTask`, `Task.Yield()` или что
  `ConfigureAwait` Возвращается[F# асинхронизация, задачи и агенты](../fsharp/fsharp-async-and-agents.md)).

<a id="what-is-different-from-net"></a>
## Чем отличается от .NET

| .NET | Здесь |
|---|---|
| `await` Продолжение в потоке Pool Threy | Он продолжается на той же нити, после того как методы асинхронизации, которые были впереди, подождали. |
| `Task.Run(work)` бегать `work` в бассейне | Он бежит `work` на новом волокне, на этой нити. `Task.RunOnThread` использует другой поток ()[Запустите блокирующий звонок](run-in-parallel.md#run-a-blocking-call-on-another-thread)) |
| `.Result` и `Wait()` может зайти в тупик, блокируя поток, необходимый для выполнения задачи | Они никогда не блокируют эту нить: другие волокна продолжают работать (...)[Смешивать с волокнами](#mix-with-fibers)) |
| `catch (OperationCanceledException)` | `catch` Блоки не запускаются [нулевой режим](../../concepts/glossary.md#zero-mode): [Ждать с нетерпением `SuppressThrowing`](#cancel) И посмотреть `IsCanceled` |
| Бросок в метод асинка ловится с помощью `try`/`catch` вокруг `await` | Он пойман с `Catch.RunAsync` ([Ошибки в задачах](#errors-in-tasks)) |
| Неправильная задача, которую никто не ждет, игнорируется. | Об этом сообщается на Stderr, когда программа заканчивается (...)[Ошибки в задачах](#errors-in-tasks)) |
| `ContinueWith`, `SynchronizationContext` | Не там. `ConfigureAwait(bool)` ничего не меняет, так как нет контекста, чтобы вернуться к |
| `async` итераторы (`yield return` в `async` метод | Не там. `await foreach` над `IAsyncEnumerable<T>` работа |
| Таймер стреляет по нитке бассейна, пока `Main` ждать в `Console.ReadLine` | Смолы горят только тогда, когда нить находится в `Fiber.Run` или ожидание ()[Пожар на таймере](#fire-on-a-timer)) |
| `System.Threading.Channels` | [Ограниченные и неограниченные каналы](#await-a-channel)Без опций или режимов падения |
| `TaskCompletionSource` завершенный из любой нити | Только из собственной нити. `ThreadCompletionSource` от любого[Выполнить задачу из другой нити](run-in-parallel.md#complete-a-task-from-another-thread)) |
| Мусорщик освобождает от выполнения поставленных задач | Zero Режим никогда не освобождает их ()[Сколько стоит ожидание](#what-waiting-costs)) |
| Бежит повсюду .NET бегать | On WebAssembly an `await` Не могу дождаться ()[пределы](#limits)) |

<a id="cancel"></a>
## отменять

`CancellationTokenSource` и `CancellationToken` работать как в .NET: `Cancel`, `CancelAfter`,
`Register`, связанные источники и перегрузки токенов `Task.Delay`, `Task.Run` и
`WaitAsync`Тайм-аут — это токен-источник, созданный с помощью времени, такого как
`new CancellationTokenSource(20)` 20 миллисекунд, или один, который вы называете `CancelAfter` Давай.

Отмененная задача бросает в его `await`как в .NET: `OperationCanceledException`или а
`TaskCanceledException` Если ничего не бросали. .NET В нулевом режиме, в нулевом режиме,
`catch` Блок никогда не работает, так что бросок заканчивает программу, если только
[`Catch.Run`](../../concepts/glossary.md#catch.run) Он ждет этого. `.Result`, `Wait()`
и `ThrowIfCancellationRequested` Окончить программу таким же образом.

Вместо этого, ожидайте задания с .NET 8's `SuppressThrowing` А потом посмотришь
`IsCanceled`:

<!-- sample: samples/Tasks.cs cancel -->
```csharp
// A delay of 10 s, canceled after 20 ms: SuppressThrowing makes the
// await return (a plain await would end the program).
using (var cts = new CancellationTokenSource(20))
{
    Task pause = Task.Delay(10_000, cts.Token);
    await pause.ConfigureAwait(ConfigureAwaitOptions.SuppressThrowing);
    Console.WriteLine($"canceled: {pause.IsCanceled}");
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs cancel -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A delay of 10 s, canceled after 20 ms: SuppressThrowing makes the
// wait return (a plain one would end the program).
use cts = new CancellationTokenSource(20)
let pause = Task.Delay(10_000, cts.Token)
do! pause.ConfigureAwait(ConfigureAwaitOptions.SuppressThrowing)
printfn "canceled: %b" pause.IsCanceled
```

The F# Программа Prints `canceled: true` после 20 мс, а не 10 с.

Или проверьте токен между шагами, чтобы ничто не было отменено броском:

<!-- sample: samples/Tasks.cs cancel-loop -->
```csharp
// Works until canceled, checking the token between steps; returns how
// many steps it did.
static async Task<int> Work(CancellationToken token)
{
    int steps = 0;
    while (!token.IsCancellationRequested)
    {
        await Task.Delay(5);
        steps++;
    }
    return steps;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs cancel-loop -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Works until canceled, checking the token between steps; returns how many
// steps it did.
let work (token: CancellationToken) =
    task {
        let mutable count = 0
        while not token.IsCancellationRequested do
            do! Task.Delay(5)
            count <- count + 1
        return count
    }
```

Код, перенесенный из .NET который ловит `OperationCanceledException` должны быть изменены на одно из двух или `Catch.RunAsync` ([Ошибки в задачах](#errors-in-tasks)).

Подробности:

- `SuppressThrowing` Работает в a `Task`Не в а `Task<T>`как в .NET: не будет результата
  Возвращайся, отдай `Task<T>` to `Task` Сначала.
- Отмененная задержка оставляет свой таймер, поэтому `Fiber.Run` Не дождется этого.
- Нет никакого `WaitAsync(timeout)` or `WaitAsync(timeout, timeProvider)`Только
  `WaitAsync(token)`Используйте источник токенов с течением времени или `Task.WhenAny` с а `Task.Delay`.
- Собственные ожидания волокон также принимают маркер: `Fiber.Sleep(ms, token)` и
  `channel.Receive(out value, token)` возвращение `false` Если отменено.

<a id="errors-in-tasks"></a>
## Ошибки в задачах

Бросок в метод асинка нарушает его задачу, как и в случае с .NETЖду задания, `Wait()` or
`.Result` Исключение снова падает, и оно поднимается вверх, пока не достигнет точки.
`Catch.Run`Или это завершает программу.

A `Catch.Run` Обратный вызов не может содержать `await`внутри метода асинхронизации
`Catch.RunAsync`Он выполняет функцию асинхронизации и возвращает то, что он бросил, или `null`:

<!-- sample: samples/Tasks.cs run-async -->
```csharp
Exception? error = await Catch.RunAsync(() => FailLate("late"));
// error is the IOException the method threw after its await
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs run-async -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let! (error: exn) = Catch.RunAsync(fun () -> failLate "late")
// error is the IOException the task threw after its wait
```

Здесь `FailLate` Он ждет короткого отсрочки, а затем бросает `IOException` С сообщением, которое было дано.

Задание, которое не выполняется и которое ничего не ждет, не ждет и не спрашивает о (...)`IsFaulted`, `Exception`,
`Status`) сообщается о Stderr, когда `Main` возвращает или `Environment.Exit` Это называется. .NET
В отчете всё тихо, вот так:

```text
Unobserved task exception: a task faulted and nothing awaited it: Connection refused
```

[Восстановление от ошибок](../errors/recover-from-errors.md#async-code) Остальное: что
`Task.Exception` держат, что происходит с файлами, открытые методом асинхронизации, и `async void`.

<a id="mix-with-fibers"></a>
## Смешивать с волокнами

Методы асинхронизации и волокна работают на одном и том же планировщике, поэтому они могут ждать друг друга.

`Task.Run` запускает новое волокно и возвращает задачу для его результата:

<!-- sample: samples/Tasks.cs task-run -->
```csharp
// Task.Run starts a fiber.
Task<int> run = Task.Run(() => 6 * 7);
Check("Task.Run<T>", await run == 42);
```

`Check` Вот помощник образца: он записывает, что условие держит.

`Wait()` и `.Result` блокировать, но они не останавливают поток, необходимый для выполнения задачи, и именно так
Они зашли в тупик .NETВнутри волокна они паркуют только это волокно, а остальные бегут. `Main`Они запускают волокна, пока задача не будет выполнена. Ждать в круге все еще никогда не заканчивается: метод, который держит семафор и ждет задачи, которая нуждается в том же семафоре, ждет вечно, здесь, как и в .NET.

<!-- sample: samples/Tasks.cs wait -->
```csharp
// Wait and Result block the caller: in a fiber, only that fiber.
Task<int> later = Twice("w", 4, 10);
Check("Result waits", later.Result == 8);
Task delay = Task.Delay(10);
delay.Wait();
Check("Wait", delay.IsCompleted);
Task<int> inFiber = Task.Run(() => Twice("v", 3, 10).Result);
Check("Result in a fiber", await inFiber == 6);
```

Метод асинхронизации может также вызывать блокирующие ожидания волокна, такие как чтение канала с помощью
`Reader.Read` or `Fiber.Sleep`После своего первого `await`Этот канал получает от
Что волокно пишет на:

<!-- sample: samples/Tasks.cs blocking-receiver -->
```csharp
// Blocks on a channel after its first await: the dispatcher running it
// hands its other continuations to a new dispatcher.
static async Task<int> Receiver(Channel<int> channel)
{
    await Task.Yield();
    int total = 0;
    while (channel.Reader.Read(out int value))
        total += value;
    return total;
}
```

<!-- sample: samples/Tasks.cs fiber-sender -->
```csharp
// Async code and channels mix: an async method on its fiber receives.
var channel = Channel.CreateBounded<int>(0);
Task<int> received = Receiver(channel);
Fiber.Spawn(channel, static ch =>
{
    for (int i = 1; i <= 10; i++)
        ch.Writer.Write(i);
    ch.Writer.Complete();
});
Check("channel total", await received == 55);
```

Метод, который блокирует, сохраняет свое волокно до тех пор, пока оно не закончится или не будет ждать снова. Библиотека запускает другое волокно для других методов асинхронизации, поэтому они не ждут его. (Это волокно является диспетчером [Как это работает](#how-it-works).)

Метод, который блокирует больше, чем ожидает, может вместо этого попросить собственное волокно, от первого ожидания до конца:

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/Tasks.cs own-fiber -->
```csharp
// A fiber of its own from the first await to the end, for a method
// that mostly blocks.
[AsyncMethodBuilder(typeof(OwnFiberMethodBuilder<>))]
static async Task<int> Sleeper(int times)
{
    await Task.Yield();
    for (int i = 0; i < times; i++)
        Fiber.Sleep(1);
    return times;
}
```

</div>

<div class="lang-text" data-lang="fsharp">

Этот один из C# Только: `[AsyncMethodBuilder]` Выберите, как a C# `async` Метод работает. F# `task { }` которые в основном блоки могут работать на собственном волокне с `Fiber.Spawn`и дать результат через `TaskCompletionSource`.

</div>

<a id="guard-state-across-an-await"></a>
## Стража напротив в ожидании

Методы Async переключаются только там, где они ждут, поэтому код, который не ждет, не нуждается в блокировке. Код, который что-то читает, ждет и записывает обратно, делает: другой метод асинхронизации может работать во время ожидания, и его обновление теряется. `SemaphoreSlim` работает как в .NET, и с количеством 1 это замок для этого:

<!-- sample: samples/Tasks.cs semaphore -->
```csharp
// Reads the total, waits, writes it back: without the gate, another
// call could run in the wait and its update would be lost.
static readonly SemaphoreSlim s_gate = new(1);
static int s_total;

static async Task AddOne()
{
    await s_gate.WaitAsync();
    try
    {
        int seen = s_total;
        await Task.Yield(); // others run here
        s_total = seen + 1;
    }
    finally
    {
        s_gate.Release();
    }
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs semaphore -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Reads the total, waits, writes it back: without the gate, another call
// could run in the wait and its update would be lost.
let gate = new SemaphoreSlim(1)
let mutable shared = 0

let addOne () =
    task {
        do! gate.WaitAsync()
        try
            let seen = shared
            do! Task.Yield() // others run here
            shared <- seen + 1
        finally
            gate.Release() |> ignore
    }
```

Десять звонков `addOne` бегать с `Task.WhenAll` Оставьте общее число в 10; F# Программа Prints
`total: 10`.

Более высокий показатель ограничивает количество запусков одновременно, например, количество открытых соединений.

- `WaitAsync` Не стоит волокнистых, и официанты попадают в том порядке, в котором пришли.
- Тайм-аут делает `WaitAsync` возвращение `false`И отмененный токен отменяет его.
- `Wait()` Вместо этого блокирует волокно.
- Пропуск за максимум заканчивается программой, где .NET бросать `SemaphoreFullException`.
- Семафор принадлежит к одной нити, как и остальные задачи. `Parallel.For`нити
  Не могу поделиться одним: они используют `Interlocked`.

<a id="await-a-channel"></a>
## Подождите канал

Используйте канал, когда производитель и потребитель работают с разной скоростью.
`System.Threading.Channels` Выберите, как далеко может зайти производитель.

| Фабрика | Что происходит, когда потребитель отстает |
|---|---|
| `Channel.CreateBounded<int>(10)` | Десять предметов подходят. `WriteAsync` Ждет комнату. |
| `Channel.CreateBounded<int>(0)` | Каждая книга ждет читателя, как в .NET 11. |
| `Channel.CreateUnbounded<int>()` | Буфер растет по мере необходимости, писатель никогда не ждет места. |

Этот производитель отправляет 1 на 10 и закрывает канал. Потребитель суммирует то, что приходит:

<!-- sample: samples/Tasks.cs channel-async -->
```csharp
// Sends 1..10 and closes; the reader's await foreach ends there.
static async Task Produce(Channel<int> channel)
{
    for (int i = 1; i <= 10; i++)
        await channel.Writer.WriteAsync(i);
    channel.Writer.Complete();
}

static async Task<int> Consume(Channel<int> channel)
{
    int sum = 0;
    await foreach (int value in channel.Reader.ReadAllAsync())
        sum += value;
    return sum;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs channel-async -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Sends 1..10 and closes; the reader's loop ends there.
let produce (channel: Channel<int>) =
    task {
        for i in 1 .. 10 do
            do! channel.Writer.WriteAsync(i)
        channel.Writer.Complete()
    }

let consume (channel: Channel<int>) =
    task {
        let mutable sum = 0
        let mutable more = true
        while more do
            let! waiting = channel.Reader.WaitToReadAsync()
            let mutable value = 0
            if waiting && channel.Reader.TryRead(&value) then sum <- sum + value
            else more <- waiting
        return sum
    }
```

The F# Программа работает как на `CreateBounded<int>(0)` Канал и печать `channel sum: 55`.

Запуск обоих концов на одном потоке. Подождите асинхронизацию на канале, используя многоразовую задачу и не требуя волокон.

| Звони. | Что он делает |
|---|---|
| `Writer.TryWrite`, `Reader.TryRead` | Возвращение сразу, с `false` Если операция не увенчалась успехом |
| `WaitToWriteAsync`, `WaitToReadAsync` | Сигнал, когда нужно повторить. Другой абонент может сначала взять слот или предмет |
| `Writer.Complete()` | Остановить новые записи |
| `Writer.TryComplete()` | То же самое, возвращаясь `false` по второму вызову |
| `Writer.Complete(error)` | Пропускает отказ производителя потребителю, после того как он сливает буфер |

После последнего пункта, `Reader.Completion` финишировать, `ReadAllAsync` Конец и `WaitToReadAsync` возврат `false`Одинокий `ReadAsync` После окончания, или после завершения, не удается
`ChannelClosedException`И так же, как и операция, которая ждала.

Подробности:

- A [волокно](use-fibers.md#pass-values-through-channels) Можно использовать тот же канал
  `Writer.Write` и `Reader.Read(out item)`Сначала припаркованные волокна, а потом эти два блокирующих.
  Методы существуют только здесь, а не в .NET.
- Варианты каналов и режимы выпадения не реализованы.
- A .NET строить с [`ZeroDotnetTypes=Net`](../../concepts/glossary.md#zerodotnettypes)
  Использует собственные каналы BCL.

<a id="keep-a-value-across-awaits"></a>
## Держите ценность в ожидании

Два запроса могут по очереди включать один и тот же поток и даже одно и то же волокно. Затем в журнале другого появится идентификатор запроса, установленный одним запросом. Используйте один
`System.Threading.AsyncLocal<int>` для удостоверения личности и прочитать его `Value` Где ты регистрируешься.
ценностью является `default(T)`.

Метод асинхронизации наследует ценности абонента. Назначения в методе остаются с ним во время ожидания, в том числе `ConfigureAwait(false)`Даже назначение перед первым ожиданием оставляет значение абонента в покое. Например, если абонент устанавливает идентификатор до 1 и запускает два метода, которые устанавливают его до 2 и 3, каждый видит свой собственный идентификатор после того, как он будет установлен. `await Task.Yield()`Абонент все еще видит 1.

| Где? | Наследует ценности |
|---|---|
| C# задачи и задачи ценности, F# `task` и `async` | Да, и так же делают современные культуры. |
| `Task.Run`, `Fiber.Spawn` | Да, как это было, когда началась работа. |
| `Task.RunOnThread` (другой системный поток) | Нет: передайте то, что нужно в качестве аргументов |

Подробности:

- Zero Режим имеет безпараметрический конструктор и `Value`У него нет обратного вызова изменения стоимости
  и никакой публичной `ExecutionContext` API.
- Значения совместно хранятся до тех пор, пока письмо не нуждается в частной копии.
  Изменение списка видно всем, кто его держит.
- Храните ключи и ценности до тех пор, пока не завершится каждая операция, которая унаследовала их.
- Очистка от звонящего оставит копию ребенка в ожидании.
- [Арены](../../concepts/glossary.md#arena),
  [царапина памяти](../../concepts/glossary.md#scratch-memory) И гвардейцы не
  асинхронные ценности: они сохраняют свою собственную жизнь.

<a id="fire-on-a-timer"></a>
## Пожар на таймере

`System.Timers.Timer` повышение `Elapsed` каждый `Interval` миллисекунды, как в .NETно на a
волокно, а не нить, поэтому таймер зажигается только тогда, когда нить находится в
`Fiber.Run`, который запускает волокна. `Fiber.Run` возвращается, когда каждый таймер остановился и каждый
Другие волокна закончились. F# подписываться с `timer.Elapsed.Add(fun _ -> ...)`Как это делает любой
.NET событие:

<!-- sample: samples/Timers.cs timer -->
```csharp
// Fires every 20 ms, on a fiber of its own, until its handler
// stops it. Fiber.Run returns once every timer has stopped.
var timer = new Timer(20);
int ticks = 0;
timer.Elapsed += (sender, e) =>
{
    Console.WriteLine($"tick {++ticks}");
    if (ticks == 5)
        timer.Stop();
};
timer.Start();
Fiber.Run();
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs timer -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Fires every 20 ms, on a fiber of its own, until its handler stops it.
// Fiber.Run returns once every timer has stopped.
let timer = new System.Timers.Timer(20.0)
let ticks = ref 0
timer.Elapsed.Add(fun _ ->
    ticks.Value <- ticks.Value + 1
    printfn "tick %d" ticks.Value
    if ticks.Value = 5 then timer.Stop())
timer.Start()
Fiber.Run()
```

Он печатает `tick 1` to `tick 5`Тогда `Fiber.Run` Возвращается.

Обработчик работает на той же нити, что и все остальное, поэтому ему не нужны замки, и два вызова обработчиков одного таймера никогда не перекрываются. `Console`, `Fiber.Sleep` и каналов.
`AutoReset = false` Огонь совершается один раз: он останавливается до того, как его обработчики бегут, поэтому
Руководитель может начать его снова. `Stop` Заканчивает волокно таймера сразу, даже в середине длинного интервала.

`System.Threading.Timer` Работает так же, с обратным вызовом, должным временем и периодом.
`Timeout.Infinite` как период делает таймер, который один раз выстреливает, и
`Change(Timeout.Infinite, Timeout.Infinite)` Прекрати.

`PeriodicTimer` иметь .NET's `WaitForNextTickAsync`Который ждет `Task.Delay`Таймер, без
собственного волокна:

<!-- sample: samples/Tasks.cs periodic-async -->
```csharp
// Ticks every 10 ms without a fiber of its own; Dispose ends the loop.
using (var timer = new PeriodicTimer(TimeSpan.FromMilliseconds(10)))
{
    int ticks = 0;
    while (await timer.WaitForNextTickAsync())
        if (++ticks == 3)
            timer.Dispose();
    Console.WriteLine($"ticks: {ticks}");
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs periodic-async -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Ticks every 10 ms without a fiber of its own; Dispose ends the loop.
use timer = new PeriodicTimer(TimeSpan.FromMilliseconds(10.0))
let mutable ticked = 0
let mutable running = true
while running do
    let! tick = timer.WaitForNextTickAsync()
    if tick then
        ticked <- ticked + 1
        if ticked = 3 then timer.Dispose()
    else running <- false
printfn "ticks: %d" ticked
```

Он печатает `ticks: 3`. `PeriodicTimer` также имеет `WaitForNextTick()`, который блокирует: в волокне он позволяет другим волокнам работать, а снаружи он спит нить, поэтому ему не нужно `Fiber.Run`.

В чем таймеры отличаются от .NET:

| Дело | Здесь |
|---|---|
| `Main` ждать в `Console.ReadLine` В то время как таймеры стреляют, как .NET Программы часто | Снаружи ничего не горит `Fiber.Run`И чтение входных блоков каждого волокна. `Fiber.Run` вместо |
| `Main` возвращается, пока таймер еще работает | Программа заканчивается на `Timer: Main returned with a timer still running. Timers fire only inside Fiber.Run(): call it after starting them, instead of waiting in Console.ReadLine. Stop timers that shouldn't fire.` `Environment.Exit` не проверяет |
| Обработчик занимает больше времени, чем интервал | Следующий тик опаздывает. Затем таймер выстреливает раз за разом и сохраняет свой ритм, не придумывая каждый тик, который он пропустил. |
| Распределение на клеща | Нет: каждый таймер повторно использует один `ElapsedEventArgs` |
| `-=` | Удалить тот же объект делегата, который `+=` Добавлено: делегатов здесь не объединить, поэтому таймер ведет список |
| `StackSize` | Устанавливает размер стека волокна таймера (0, по умолчанию, является `Fiber.DefaultStackSize`) |
| `SynchronizingObject` | Нет, нет. |
| `System.Threading.Timer` | имеет .NET's `TimeSpan` перегрузки и `DisposeAsync`Но нет `Dispose(WaitHandle)` or `ActiveCount` |

<a id="use-another-clock"></a>
## Используйте другие часы

Код, который ждет час, тестируется медленно. `TimeProvider`, .NET 8 способ дать коду время извне, исправляет это. Код, который ждет с `Task.Delay(delay, timeProvider)`,
`new CancellationTokenSource(delay, timeProvider)` or `new PeriodicTimer(period, timeProvider)`,
и мерами, которые `GetTimestamp` и `GetElapsedTime`, работает на реальных часах, когда
`TimeProvider.System`Тест может дать ему поддельные часы, время которых движется только тогда, когда они не работают.
Тест говорит. `ManualTime` Это такие часы из библиотечных тестов, около 80 строк, как .NET's
`FakeTimeProvider`:

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/Timers.cs fake-time -->
```csharp
var time = new ManualTime();
Task delay = Task.Delay(TimeSpan.FromHours(1), time);
time.Advance(TimeSpan.FromMinutes(59));
bool early = delay.IsCompleted;     // false
time.Advance(TimeSpan.FromMinutes(1));
bool done = delay.IsCompleted;      // true
```

</div>

<div class="lang-text" data-lang="fsharp">

`ManualTime` является классом того, C# образец (a) `TimeProvider` Часы, которые двигаются только по заданному F# может быть выведен из `TimeProvider` Так же и передать его `Task.Delay` И таймеры, как C# Правда.

</div>

Поставщик собственных оверрайдов `GetTimestamp`, `TimestampFrequency`, `GetUtcNow` и
`CreateTimer`Вышеуказанные ожидания затем запускаются на таймерах, которые они создают.
`System.Threading.Timer`s, который стреляет внутри `Fiber.Run`.

Перемещение поддельных часов из теста запускает их таймеры сразу, поэтому задачи, которые они выполняют, выполняются, когда они выполняются. `Advance` Методы асинхронизации, ожидающие выполнения этих задач, продолжаются в следующем
`Fiber.Run`или следующий `await` Снаружи волокна.

Две вещи отличаются от .NET:

- Нет никакого `LocalTimeZone` or `GetLocalNow`.
- Нет никакого `Task.WaitAsync(timeout, timeProvider)`Только `WaitAsync(token)`- Используй.
  `Task.WhenAny` с `Task.Delay(timeout, timeProvider)` Вместо этого.

<a id="what-waiting-costs"></a>
## Сколько стоит ожидание

Таблица измеряет нативный цикл на куче по умолчанию. Некоторые ждут повторного использования существующей задачи. Другие оставляют свежее распределение каждый раз. Если вам нужны временные объекты через ожидание, используйте
[временный обработчик айны](../memory/temporary-async.md) Поддерживаемый
Операции. Синхронные `Temporary.Open()` Закрыть нужно до ожидания.

| Каждый раунд петли | байты |
|---|---|
| `await Task.Yield()` | 0 |
| `await timer.WaitForNextTickAsync(token)` | 0 |
| `await channel.ReceiveAsync(token)`, `SendAsync`, `await foreach` | 0 |
| `channel.Receive` и `Fiber.Sleep` в волокне | 0 |
| `await Task.Delay(1)` | 96 |
| `await` Метод асинхронизации, который ждет | 120 |

Это нормально для программы, которая выполняет свою работу и заканчивается. Цикл, который никогда не заканчивается, на микроконтроллере, прежде всего, должен ждать на таймере или канале, или с собственными вызовами волокон, а не `Task.Delay`.

Другие расходы:

- Метод, который заканчивается без ожидания, не делает ничего, кроме его `Task<T>`. A `Task` возвращает
  И тогда ничего общего, уже завершенного и не будет. `async ValueTask` Способ выделяет
  Ничего вообще.
- Метод, который ждет, держит локальные переменные в небольшом ящике на куче, около ста.
  байты, сделанные один раз и повторно используемые для каждого `await` В нем.
- Миллион звонков, ожидающих одновременно, занимает около 250 МБ, и ни одного волокна каждый: `Task.Delay` имеет один
  Для всех из них – фибромиалгии.
- Таймер или канал `ValueTask` - повторно использовать свою задачу. .NETЖдите его только один раз.
  Ожидая его снова после повторного использования таймера или канала, программа заканчивает его.
  `ValueTaskожидалось после повторного использования (а) ValueTask С помощью канала или таймера можно
  Ждать только один раз, как в .NETИспользование AsTask() сохранить его`. `AsTask()` or `Сохранение() дает
  Что-то, что нужно сохранить.

Если программа выделит в [арена](../../concepts/glossary.md#arena)блок памяти, освобождаемый сразу (см. [Память](../../concepts/memory.md)):

- Метод асинка сохраняет тот распределитель, который был актуальным в его первом `await` Это ждет.
  Последующие этапы выделяют на той же арене.
- Поэтому звонивший должен сохранить эту арену, и ее
  [область применения](../../concepts/glossary.md#scope)Живой до задания и всего, что его ждет
  Закончили.
- Волокно начинается с `Task.Run` Имеет своего аллокатора.

<a id="reuse-storage-between-requests"></a>
### Использование хранилища между запросами

Для повторных целочисленных запросов на нативную цель с волокнами, подготовьте
[`Temporary.AsyncHandler`](../memory/temporary-async.md)
Подождите каждый результат один раз, прежде чем повторно использовать этого обработчика. Арена запросов остается в живых через ожидания. Чтобы перекрывать работу, зарегистрируйтесь
[дети](../memory/temporary-async.md#wait-for-every-child) с
`group.Run(id)`У каждого ребенка своя арена на одной нити.
Отмена до сих пор ждет каждого ребенка до того, как родитель закроется.

Для конечного ожидания в проверенном обработчике, используйте
[`Temporary.Delay`](../memory/temporary-async.md#wait-for-a-timer).
Примеры таймера в других местах на этой странице `Task.Delay`, который начинается немедленно и остается вне проверенного подмножества.
`Temporary.Open()` Внутреннее прикрытие, которое заканчивается перед следующим ожиданием.

<a id="await-a-helper-inside-a-request"></a>
### Подождите помощника внутри запроса

Вам нужен другой обработчик каждый раз, когда вы извлекаете метод асинхронизации?
**Один из кураторов покрывает весь запрос.** Предположим, что вторая тарелка
Приходит после ожидания. Переместите это ожидание в помощника. Приказ остается в живых, пока помощник бежит, и помощник может ждать другого проверенного помощника по очереди.

Этот пример требует встроенной сборки SDK с помощью проверки помощника асинка.
0.27.0 Опубликовать отчет `ZERO036` для этих звонков.

<!-- sample: sdk/test/fixtures/cstemporaryasync/Program.cs await-helper -->
```csharp
static async Task<int> LoadDishAsync(int dish)
{
    await Task.Yield();
    return dish;
}

static async Task<int> CountOrderAsync(int dish)
{
    var order = new List<int> { dish };
    order.Add(await LoadDishAsync(dish));
    return order.Count;
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fstemporaryasync/Program.fs await-helper -->
```fsharp no-check reason="Built and run by sdk/test/run.sh temporary_async"
let loadDishAsync (dish: int) = task {
    do! Task.Yield()
    return dish
}

let countOrderAsync (dish: int) = task {
    let order = ResizeArray<int>()
    order.Add(dish)
    let! other = loadDishAsync dish
    order.Add(other)
    return order.Count
}
```

Пассажир `CountOrderAsync` to `new Temporary.AsyncHandler(CountOrderAsync)` in C# или использовать `Temporary.AsyncHandler(fun dish -> countOrderAsync dish)` in F#Подожди. `RunAsync(7)` Один раз. Результат - **2**Обе функции совместно используют хранилище запроса до тех пор, пока не завершится внешняя задача.

```text
RunAsync(7)    open -------------------------------------- close
CountOrder     [7] ---- wait for helper ---- [7, 7] -> 2
LoadDish                yield -> return 7
```

Нативный SDK проверяет сайт вызова и тело помощника. Используйте статический метод или функцию модуля в той же сборке, возвращая `Task<int>` с одним целым аргументом или без аргументов. Ожидайте его результата непосредственно с помощью одного целого аргумента или без аргументов. `await` or `let!`.Сохранение задачи на потом, ее отбрасывание или просто прием ее получателя может оставить работу запущенной, когда запрос заканчивается. Проверка отвергает те шаблоны, рекурсивные звонки и звонки она не может проверить. Для перекрывающей работы используйте зарегистрированных детей, описанных выше.

<a id="limits"></a>
## пределы

Код асинхронизации, каналы и таймеры работают везде, где работают волокна. Волокнам нужен способ переключения стеков, поэтому они не включены. WebAssemblyМетод асинхронизации все еще работает там, пока каждый `await` Он уже выполнил свою задачу, которую нужно подождать, и `Wait` or `Result` на задачу, которая не завершена, бросить `PlatformNotSupportedException`.
[Прогоняй зеленые нити](use-fibers.md) Перечислите цели, которые имеют волокна.

<a id="how-it-works"></a>
## Как это работает

Как и в .NET, компилятор превращает метод асинхронизации в машину состояния. Он начинается на стеке абонента. Когда он ожидает невыполненной задачи, его машина состояния копируется в коробку на куче и звонок возвращается.

Каждая нить имеет одно волокно, диспетчер, который выполняет методы асинхронизации. Когда ожидаемая задача завершается, ящики, ожидающие ее, идут в очередь диспетчера. Диспетчер выполняет каждый из них в следующий. `await` или его конец:

```text
 Twice("a") awaits Task.Delay ---> box a waits on the delay
 Twice("b") awaits Task.Delay ---> box b waits on the delay
                                   ...
 b's delay completes ------------> box b goes on the queue
 dispatcher fiber: runs box b to its end, completes task b
```

В ожидании вне волокна, как `Main` - "запускает" волокна, пока не будет выполнена задача. Поэтому программа асинхронизации не нуждается в `Fiber.Run`.

Когда метод на диспетчере блокирует, как `Receiver` Если это не так, то диспетчер остается с этим методом до тех пор, пока он не закончится или не будет ждать. Новый диспетчер на новом волокне берет на себя другие методы.
`OwnFiberMethodBuilder` Вместо этого метод дает собственное волокно от первого ожидания.

Каждый шаг асинхронного метода с самого начала или `await` к своему следующему `await` или его конец, как `Catch.Run` Вот так броск не справляется с задачей, вместо того чтобы закончить программу.

<a id="where-to-go-next"></a>
## Куда пойти дальше

- [Прогоняй зеленые нити](use-fibers.md) объясняет волокна, на которых работают асинхронные методы.
- [Выберите нити, волокна или задачи](run-in-parallel.md) Сравнение способов выполнения работы в
  В то же время и шоу `Task.RunOnThread`.
- [Восстановление от ошибок](../errors/recover-from-errors.md) объяснять `Catch.Run` и
  `Catch.RunAsync`.
- [Используйте сеть](../network/use-the-network.md) Есть методы асинхронизации.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Задачи, `async`/`await` Строители и диспетчеры находятся в `lib/Tasks.cs` (с)
  `lib/ValueTasks.cs` и `lib/ThreadTasks.cs`Отмена производится `lib/Cancellation.cs`,
  `SemaphoreSlim` in `lib/SemaphoreSlim.cs`Таймеры в `lib/Timers.cs` и `TimeProvider` in
  `lib/TimeProvider.cs`.
- `samples/Tasks.cs` Прогоняет каждый C# Пример на этой странице, кроме таймеров, которые
  `samples/Timers.cs` Бежит. `samples/Fibers.fs` бежит F# В них есть свои плоды.
  `tests/expected/Fibers.fs.txt`.
- `ManualTime`Фальшивые часы — это класс в `samples/Timers.cs`.
- `samples/AsyncLocals.cs` проверка `AsyncLocal` с нулевым типом и .NET's.
