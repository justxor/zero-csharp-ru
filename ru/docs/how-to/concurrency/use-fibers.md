> Машинный перевод · [Оригинал](../../../../docs/how-to/concurrency/use-fibers.md)

---
title: Run green threads index: 2
---

<a id="run-green-threads"></a>
# Прогоняй зеленые нити

Три клиента подключаются к серверу. Первый тип - одна буква и уходит. Если сервер ждет оставшуюся часть этой строки, прежде чем смотреть на другое соединение, два других клиента тоже ждут.

Дайте каждому разговору **волокно**.Волоконно-волокнистый элемент сохраняет свое место в коде и свои локальные переменные. Когда первый разговор ждет большего количества входных данных на розетке, обладающей волокнистым компонентом, может работать другой. Все три могут совместно использовать один системный поток.

Важно то, что код отдает свой ход. Длинный расчет без ожидания может заставить всех остальных ждать. Мы будем использовать небольшой журнал, чтобы точно увидеть, когда заканчивается каждый поворот.

код, который уже написан с `await`Начнем с
[Используйте асинхронизацию и ждите](use-async-and-await.md)Для работы, которая требует большего
более одного процессора, см. [Выберите нити, волокна или задачи](run-in-parallel.md).

<a id="what-a-fiber-is"></a>
## Что такое волокно

Волокно - это поток, который программа переключает сама, в точках, где код ждет. Это одно различие определяет, как вы пишете код для него:

| | Система | волокно | Метод асинхронизации |
|---|---|---|---|
| кто меняет | Операционная система в любой момент | Программа, только там, где волокно ждет, дает или заканчивается | Программа, в одной `await` Это должно подождать, и на блокировочном вызове, таком как: `Fiber.Sleep` или канал `Read` |
| Бежит | На любом процессоре, одновременно с другими потоками | На нити, которая породила его, по одному волокну за раз | На нити, которая его называла, на волокнах |
| Код между двумя ожиданиями | Можно прервать где угодно | Бежит к следующему ожиданию без перерыва | Бежит к следующему `await` Блокировка звонка без перерыва |
| Потребности в общих данных | `lock` or `Interlocked` | Ничего, если только он не ждет в середине обновления. | Ничего, если только он не ждет или не делает блокирующий звонок в середине обновления. |
| Ожидание выглядит как | Блокирующий звонок | Блокирующий звонок: `Send`, `Receive`, `Sleep` | `await` |
| Стоимость ожидания | Системная нить | Стек волокна (256 КБ, если не указано иное, на рабочем столе) | Около ста байт ([Сколько стоит ожидание](use-async-and-await.md#what-waiting-costs)) |

Методы Async позволяют писать код для .NET Код костюма волокна, который лучше всего читается как цикл блокирующих вызовов, как трубопровод ниже. Программа, которая использует только волокна и `FiberChannel` Не несет в себе ни одного кода для задач, который имеет значение на небольшой машине.

<a id="take-turns"></a>

<a id="your-first-fibers"></a>
## Ваши первые волокна

`Fiber.Spawn` создает волокно из состояния, в котором оно нуждается, и `static` Ламбда, как и
`Parallel.For`Волокно еще не работает. `Fiber.Run` И беречь их, пока не будет у каждого
Здесь три волокна добавляют свое число к журналу три раза и дают после каждого:

<!-- sample: samples/Fibers.cs yield -->
```csharp
// Three fibers take turns: each logs its number and yields, so the
// log interleaves them, in the order they were spawned.
var log = new Log();
for (int id = 1; id <= 3; id++)
    Fiber.Spawn((log, id), static s =>
    {
        for (int round = 0; round < 3; round++)
        {
            s.log.Add(s.id);
            Fiber.Yield();
        }
    });
Fiber.Run();
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs yield -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Three fibers take turns: each logs its number and yields, so the log
// interleaves them, in the order they were spawned.
let log = ref ([]: int list)
for id in 1 .. 3 do
    Fiber.Spawn(id, fun id ->
        for _ in 1 .. 3 do
            log.Value <- id :: log.Value
            Fiber.Yield()) |> ignore
Fiber.Run()
```

Цифры добавляются в порядке `1 2 3 1 2 3 1 2 3`- Вон там. C# образец прилагается к массиву с подсчетом. F# Образец добавляется в переднюю часть списка, поэтому самая новая запись занимает первое место в хранилище.

```text
 Fiber.Run, on one system thread; time goes down

 fiber 1           fiber 2           fiber 3            log
 adds 1, yields                                         1
                   adds 2, yields                       1 2
                                     adds 3, yields     1 2 3
 adds 1, yields                                         1 2 3 1
                   adds 2, yields                       1 2 3 1 2
 ...
 after its third round each fiber ends; when all have, Run returns
```

<details class="lesson">
<summary>Что покажет журнал, если вы удалите Yield?</summary>

Каждое волокно может закончить три дополнения до начала следующего. `1 1 1 2 2 2 3 3 3`Создание трех волокон дало каждому место для паузы. `Yield` Это то, что дало другим поворот внутри петли.

</details>

`Fiber.Yield` Помещает волокно в конец линии и запускает следующее.
Другой находится в середине поворота, поэтому три могут разделить. `log` Без замка.

- `Spawn` копирует состояние на стек волокна, поэтому он не выделяет ничего, кроме стека
  Сама по себе.
- `Spawn` возвращает идентификатор волокна, начисленный из 1. Сообщения о волокне называют его этим идентификатором.
- Волокно может породить больше волокон. Они присоединяются к концу линии.
- Волокно наследует асинхронные местные ценности вызывающего ассоциацию, включая современные культуры.
- `Fiber.Count` Это количество волокон на этой нити, которые еще не закончились.
- Снаружи волокна, `Fiber.Yield` И сразу же возвращается и `Fiber.Sleep` Спит нить.

<a id="pass-values-through-channels"></a>
## Пропуск через каналы

A `FiberChannel<T>` Это очередь между волокнами. `Send` Пока канал заполнен, и
`Receive` Ждать, пока он пуст. `Close` Заканчивается поток: `Receive` Сливает то, что осталось и
Этот трубопровод имеет три волокна и два канала:

```text
 fiber 1                      fiber 2                     fiber 3
 sends 1..100 --> Numbers --> sends n * n --> Squares --> adds to Total
                  holds 4                     holds 0
```

<!-- sample: samples/Fibers.cs pipeline -->
```csharp
// A pipeline: one fiber produces numbers, one squares them, and one
// adds them up. Receive returns false once its channel is closed and
// drained, which ends each loop.
var stages = new Stages();
Fiber.Spawn(stages, static p =>
{
    for (int i = 1; i <= 100; i++)
        p.Numbers.Send(i);
    p.Numbers.Close();
});
Fiber.Spawn(stages, static p =>
{
    while (p.Numbers.Receive(out int n))
        p.Squares.Send(n * n);
    p.Squares.Close();
});
Fiber.Spawn(stages, static p =>
{
    while (p.Squares.Receive(out int square))
        p.Total += square;
});
Fiber.Run();
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs pipeline -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A pipeline: one fiber produces numbers, one squares them, and one adds
// them up. Receive returns false once its channel is closed and drained,
// which ends each loop.
let numbers = FiberChannel<int>()
let squares = FiberChannel<int>()
let total = ref 0
Fiber.Spawn((), fun () ->
    for i in 1 .. 100 do
        numbers.Send(i)
    numbers.Close()) |> ignore
Fiber.Spawn((), fun () ->
    let mutable n = 0
    while numbers.Receive(&n) do
        squares.Send(n * n)
    squares.Close()) |> ignore
Fiber.Spawn((), fun () ->
    let mutable square = 0
    while squares.Receive(&square) do
        total.Value <- total.Value + square) |> ignore
Fiber.Run()
```

`Stages` класс выборки, который содержит два канала и общее: `Numbers` это
`new FiberChannel<int>(4)` и `Squares` a `new FiberChannel<int>()`Когда `Run` Возвращается,
`Total` 338350, сумма квадратов от 1 до 100.

Способность определяет, насколько далеко отправитель может продвинуться вперед:

| Канал | `Send` ждать |
|---|---|
| `new FiberChannel<int>(4)` | когда он содержит 4 значения, которые никто еще не получил |
| `new FiberChannel<int>()` | до тех пор, пока получатель не получит значение: каждое значение переходит прямо от отправителя к приемнику. |

- `TryReceive` принимает значение, если человек готов, и возвращает ложное, если нет, не дожидаясь.
- `Receive(out value, token)` возвращает ложные данные, если токен отменен.
- `Send` на закрытом канале прекращает программу с `FiberChannel.Send: the channel is closed`.
- `Send` и `Receive` Внешне, только внутри волокна, вызов, который бы остановил
  программы, например, с `FiberChannel.Receive: the channel is empty, and only a fiber can wait`.
- Если все оставшиеся волокна находятся в ожидании на канале, ни одно из них не может работать снова. `Run` После этого остановите
  Программа с `Fiber.Run: every fiber is waiting on a channel or a task, so none can run again`.
- Чтобы смешать волокна с методами асинхронизации, используйте
  [`System.Threading.Channels`](use-async-and-await.md#await-a-channel) Вместо этого.
  трубопровод, полностью изготовленный из волокон, `FiberChannel<T>` Удалить код задачи из программы.

<a id="sleep"></a>
## спать

`Fiber.Sleep` Пусть другие волокна работают по крайней мере столько миллисекунд.
готовый к запуску, нить спит до самого раннего срока:

<!-- sample: samples/Fibers.cs sleep -->
```csharp
// Each deadline starts at Sleep. The last fiber records when all
// three sleeps have been scheduled, including any pauses between them.
var woke = new Log();
foreach (int ms in (int[])[30, 10, 20])
    Fiber.Spawn((woke, ms), static s =>
    {
        Fiber.Sleep(s.ms);
        s.woke.Add(s.ms);
    });
var registered = new long[1];
Fiber.Spawn(registered, static stamp => stamp[0] = Clock.Monotonic);
long start = Clock.Monotonic;
Fiber.Run();
long took = (Clock.Monotonic - start) / 1_000_000;
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs sleep -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Each deadline starts at Sleep. The last fiber records when all
// three sleeps have been scheduled, including any pauses between them.
let woke = ref ([]: int list)
for ms in [ 30; 10; 20 ] do
    Fiber.Spawn(ms, fun ms ->
        Fiber.Sleep(int64 ms)
        woke.Value <- ms :: woke.Value) |> ignore
let registered = ref 0L
Fiber.Spawn((), fun () -> registered.Value <- Clock.Monotonic) |> ignore
let start = Clock.Monotonic
Fiber.Run()
let took = (Clock.Monotonic - start) / 1_000_000L
```

Волокна просыпаются в порядке своих сроков, поэтому спящий 10 мс идет перед спящим 20 мс, и `took` 30 и более. `Clock.Monotonic` Подсчитывает наносекунды.

- `Fiber.Sleep(ms, token)` Если же он будет удален, то он будет возвращен в срок.
- За работу, которая возвращается каждые столько миллисекунд, `System.Timers.Timer`,
  `System.Threading.Timer` и `PeriodicTimer` Также работает на волокнах
  ([Пожар на таймере](use-async-and-await.md#fire-on-a-timer)).

<a id="what-lets-the-other-fibers-run"></a>
## Что позволяет другим волокнам работать

Волокно отдает нить только в вызове, который ждет через волокна. Звонок, который блокирует саму нить, удерживает каждое волокно на ней:

| Пусть другие волокна работают, пока они ждут | Блокирует всю нить |
|---|---|
| `Fiber.Yield`, `Fiber.Sleep` | Длинный цикл без `Fiber.Yield` |
| `FiberChannel` `Send` и `Receive` | Чтение файла или стандартного ввода |
| `Pipe` `Read` и `Write` ([ниже](#stream-bytes-through-a-pipe)) | Функция C, которая спит или ждет |
| Сокеты ()[Используйте сеть](../network/use-the-network.md)) | Волокно, которое питает `Pipe` из файла, в то время как он читает файл |
| The `Async` файловые звонки (File Calls)[Читать и писать файлы](../system/read-and-write-files.md#without-blocking)) | |
| В ожидании программы ()[Стартовые программы](../system/start-programs.md)) | |
| `await`, `Wait()` и `.Result` На задание ([Смешивать с волокнами](use-async-and-await.md#mix-with-fibers)) | |
| `lock` на замке держится другое волокно ([Заблокировать общие данные](run-in-parallel.md#lock-shared-data)) | |

Медленный звонок из правой колонки может перейти в другую нить с помощью
[`Task.RunOnThread`](run-in-parallel.md#run-a-blocking-call-on-another-thread)И долгое
петля может вызвать `Fiber.Yield` Время от времени.
[сторожевой пёс](#find-a-fiber-that-keeps-the-others-waiting) Найдено волокно, которое делает это.

<a id="stream-bytes-through-a-pipe"></a>
## Пропускать байты через трубу

A `Pipe` переносит байты, а не значения, через буфер фиксированного размера. [арена](../../concepts/glossary.md#arena)блок памяти, который освобождается сразу, когда он сделан. `Write` копирует то, что подходит и ждет, пока читатель освободит место для остальных. `Read` возвращает все, что есть, хотя бы один байт и ждет, пока труба пуста.Как бы далеко ни забегал автор, труба никогда не удерживает больше своей емкости:

<!-- sample: samples/Fibers.cs pipe -->
```csharp
// A pipe streams bytes through a buffer of fixed size from an arena:
// here 64 bytes carry 10,000. The writer waits whenever the buffer is
// full, so it never runs more than 64 bytes ahead of the reader.
Arena arena = Arena.Create(4096);
var transfer = new Transfer { Pipe = new Pipe(arena, 64) };
Fiber.Spawn(transfer, static t =>
{
    Span<byte> chunk = stackalloc byte[100];
    while (t.Sent < 10_000)
    {
        int n = Math.Min(chunk.Length, 10_000 - t.Sent);
        for (int i = 0; i < n; i++)
            chunk[i] = (byte)(t.Sent + i);
        t.Pipe.Write((ReadOnlySpan<byte>)chunk.Slice(0, n));
        t.Sent += n;
    }
    t.Pipe.Close();
});
Fiber.Spawn(transfer, static t =>
{
    Span<byte> buffer = stackalloc byte[37];
    int n;
    while ((n = t.Pipe.Read(buffer)) > 0)
    {
        for (int i = 0; i < n; i++)
            if (buffer[i] != (byte)(t.Received + i))
                t.Wrong++;
        t.Received += n;
        t.MostBuffered = Math.Max(t.MostBuffered, t.Pipe.Count + n);
    }
});
Fiber.Run();
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs pipe -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A pipe streams bytes through a buffer of fixed size from an arena: here
// 64 bytes carry 10,000. The writer waits whenever the buffer is full, so it
// never runs more than 64 bytes ahead of the reader.
let arena = Arena.Create(4096un)
let pipe = Pipe(arena, 64)
let received = ref 0
Fiber.Spawn((), fun () ->
    let chunk: byte[] = Array.zeroCreate 100
    let mutable sent = 0
    while sent < 10_000 do
        let n = min chunk.Length (10_000 - sent)
        for i in 0 .. n - 1 do
            chunk[i] <- byte (sent + i)
        pipe.Write(ReadOnlySpan<byte>(chunk, 0, n)) |> ignore
        sent <- sent + n
    pipe.Close()) |> ignore
Fiber.Spawn((), fun () ->
    let buffer: byte[] = Array.zeroCreate 37
    let mutable n = pipe.Read(Span<byte>(buffer))
    while n > 0 do
        received.Value <- received.Value + n
        n <- pipe.Read(Span<byte>(buffer))) |> ignore
Fiber.Run()
```

Читатель получает все 10 000 байт, и труба никогда не вмещает более 64.

- `Close` Работает с обоих концов. `Read` возвращает то, что осталось, и затем 0, и `Write`
  И читатель, который видел достаточно, может закрыть трубу, чтобы остановиться.
  Писатель.
- `Write` Также используется в качестве UTF-8.
- Арена должна пережить все волокна, которые используют трубу.
  `Arena.Scratch`который освобождается, когда это волокно заканчивается.
- Несколько волокон могут писать в одну трубу, но запись больше, чем в комнате, входит в комнату.
  Появляется, так что байты другого волокна могут приземлиться в середине.

`AsStream` Делает трубу а `System.IO.Stream`код, который принимает один (см.
[Используйте потоки](../system/use-streams.md)Удаление потока писателя закрывает трубу,
чем заканчивается читатель `CopyTo`:

<!-- sample: samples/Fibers.cs pipe-stream -->
```csharp
// AsStream makes the pipe a System.IO.Stream, for code that takes one:
// CopyTo here reads until the writer disposes its end.
var streamed = new Transfer
{
    Pipe = new Pipe(arena, 16),
    Copy = new System.IO.MemoryStream(),
};
Fiber.Spawn(streamed, static t =>
{
    using System.IO.Stream output = t.Pipe.AsStream();
    for (int i = 0; i < 10; i++)
        output.Write("0123456789"u8);
});
Fiber.Spawn(streamed, static t => t.Pipe.AsStream().CopyTo(t.Copy!));
Fiber.Run();
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs pipe-stream -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// AsStream makes the pipe a System.IO.Stream, for code that takes one:
// CopyTo here reads until the writer disposes its end.
let streamed = Pipe(arena, 16)
let copy = new MemoryStream()
Fiber.Spawn((), fun () ->
    use output = streamed.AsStream()
    for _ in 1 .. 10 do
        output.Write(ReadOnlySpan<byte>("0123456789"B))) |> ignore
Fiber.Spawn((), fun () -> streamed.AsStream().CopyTo(copy)) |> ignore
Fiber.Run()
```

Копия заканчивается всеми 100 байтами.

<a id="use-scratch-memory-and-arenas"></a>
## Используйте память и арены

[Запечатлить память](../../concepts/glossary.md#scratch-memory) память на длину одного
Звони: `Arena.Scratch` Дает лямбда временную арену и освобождает её, когда лямбда возвращается. Каждое волокно имеет свою собственную арену царапин, сделанную на его первой `Scratch` Когда волокно кончается, оно может ждать внутри. `Scratch` без другого звонка с царапинами, освобождающего память:

<!-- sample: samples/Fibers.cs scratch -->
```csharp
// Each fiber has its own Arena.Scratch arena, so a fiber can wait
// inside Scratch: both fill a buffer, yield, and find their values
// still there after the other has opened and closed a scope.
var intact = new Log();
for (int id = 1; id <= 2; id++)
    Fiber.Spawn((intact, id),
        static s => Arena.Scratch(s, FillYieldCheck));
Fiber.Run();
```

<div class="fs-alt"></div>

<!-- sample: samples/Fibers.fs scratch -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Each fiber has its own Arena.Scratch arena, so a fiber can wait inside
// Scratch: both fill a buffer, yield, and find their values still there
// after the other has opened and closed a scope.
let intact = ref ([]: int list)
let clobber = ScratchAction(fun other -> other.AllocSpan<int>(256).Fill(-1))
let fillYieldCheck =
    ScratchActionIn<int>(fun scratch id ->
        let mine = scratch.AllocSpan<int>(256)
        mine.Fill(id)
        Fiber.Yield()
        Arena.Scratch(clobber)
        Fiber.Yield()
        let mutable ok = true
        for value in mine do
            ok <- ok && value = id
        if ok then intact.Value <- id :: intact.Value)
for id in 1 .. 2 do
    Fiber.Spawn(id, fun id -> Arena.Scratch(id, fillYieldCheck)) |> ignore
Fiber.Run()
```

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/Fibers.cs scratch-body -->
```csharp
static void FillYieldCheck(
    scoped ScratchScope scratch, (Log log, int id) s)
{
    Span<int> mine = scratch.AllocSpan<int>(256);
    mine.Fill(s.id);
    Fiber.Yield();
    Arena.Scratch(static other => other.AllocSpan<int>(256).Fill(-1));
    Fiber.Yield();
    bool ok = true;
    foreach (int value in mine)
        ok &= value == s.id;
    if (ok)
        s.log.Add(s.id);
}
```

</div>

Оба волокна находят свои 256 значений, и оба регистрируют свой идентификатор.

- Волокно также может ждать внутри `Scratch` Вызовите свой собственный буфер или внутри
  `ScratchOnStack`, память которого находится на стеке волокна (см.
  [Запечатлить память](../../concepts/memory.md)Эта память обозначает царапину волокна
  Арена до тех пор, пока звонок не вернется, поэтому волокно не нуждается в арена царапины от Маллока вообще.
- The `ObjectAllocator` Строить, что указывает, где `new` берёт память, также на волокно,
  И начинается с Каллока. [объектная область](../../concepts/glossary.md#object-scope)
  (`AllocateObjectsHere`) открытая в одном волокне, не посылает объекты другого волокна в его
  Арена.

<a id="find-a-fiber-that-keeps-the-others-waiting"></a>
## Найдите волокно, которое заставляет других ждать

Волокна по очереди на одном потоке, поэтому волокно, которое не дает, останавливает все из них: длинный цикл или вызов, который блокирует, например, функцию C, которая спит, или чтение файла или стандартный ввод. Ничто не сообщает об этом. Тимеры запускаются поздно, розетки остаются без ответа, и программа кажется медленной.

При тестировании устанавливают `Fiber.WatchdogMilliseconds`Волокно, которое сохраняет свою нить дольше, чем между выходами, затем останавливает программу, говоря, какая и как долго:

<!-- sample: samples/Fibers.cs fiber-hog -->
```csharp
Fiber.WatchdogMilliseconds = 50;
Fiber.Spawn(200, static ms => Busy(ms));   // never yields for 200 ms
Fiber.Spawn(10, static ms => Fiber.Sleep(ms));
Fiber.Run();
```

`Busy` Это метод образца: он петляет по часам в течение многих миллисекунд без использования стрелок.
Программа заканчивается следующими словами:

```text
Fiber 1 ran for 200 ms without yielding (Fiber.WatchdogMilliseconds is 50)
Fiber.WatchdogMilliseconds: a fiber kept its thread too long. A blocking C call, a synchronous read or a long computation in a fiber makes every other fiber, timer and socket on the thread wait.
```

И это один из тех, кто в [Что позволяет другим волокнам работать](#what-lets-the-other-fibers-run):
`Fiber.Yield` в длинной петле, или медленный звонок перемещается в другую нить с
[`Task.RunOnThread`](run-in-parallel.md#run-a-blocking-call-on-another-thread).

- 0, выключен, по умолчанию.
- Метод асинхронизации проверяется с одного `await` В следующем сообщении говорится:
  "Метод асинхронизации".
- Он проверяет поворот, когда поворот заканчивается. Волокно, которое никогда не дает вообще, держит нить, и
  Проверка с ним.
- Commodore 64 не имеет его (он остается 0 там): его 8 байтов будут выходить из каждого.
  Программа волоконной кучи.

<a id="choose-a-stack-size"></a>
## Выберите размер стека

Стек волокна - это `Fiber.DefaultStackSize` если только `Spawn` Говорят иначе
(`stackSize: 16 * 1024`и никогда не меньше, чем `Fiber.MinStackSize`Оба зависят от
Машина:

| Машина | `DefaultStackSize` | `MinStackSize` | Зарезервировано ниже каждого стека |
|---|---|---|---|
| Linux, macOS, Windows, UEFI | 256 КБ | 16 КБ | Страница, 4 КБ или более |
| ДОС | 32 КБ | 4 КБ | 2 КБ |
| Pico 2, Uno R4, RISC-V | 4 КБ | 1 КБ | 1 КБ |
| Коммодор 64, командир X16 | 2 КБ | 512 байт | 256 байт |

Что происходит, когда волокно использует больше, чем его стек:

| Машина | Что его останавливает |
|---|---|
| Linux, macOS, Windows | Страница под стеком — это страница охраны. Программа останавливается сразу с ошибкой сегментации вместо перезаписи памяти. |
| Пико 2 | Его процессор (Cortex-M33) имеет регистр для самого низкого адреса, который может достичь стек. Переключатель устанавливает его для каждого волокна, и волокно, которое проходит мимо него, останавливает программу с ошибкой сразу. |
| UEFIDOS, другие микроконтроллеры, C64, X16 | Они не могут защитить страницу, поэтому память под стеком только резервируется. Каждый раз, когда волокно переключается назад, `Run` Проверяет шаблон в нижней части стека и останавливает программу, если она изменилась. |

Сообщение этой последней проверки:

```text
Fiber 1 overflowed its stack: give it a bigger one (Spawn's stackSize)
```

Он улавливает перелив, но только на следующем переключателе. Волокно, которое проходит мимо зарезервированной памяти перед переключением, возможно, уже перезаписало другую память, поэтому на этих машинах волокнам отводится место.

<a id="fibers-and-other-threads"></a>
## Волокна и другие нити

Волокна, порожденные на системной нити, проходящей по этой нити, внутри ее `Fiber.Run`Волокно никогда не переходит в другую нить, и волокна используют один процессор между ними.

- Чтобы использовать несколько процессоров, дайте каждому `Parallel.For` часть собственных волокон и собственные `Run`
  ([Выберите нити, волокна или задачи](run-in-parallel.md)).
- A `FiberChannel`, задача и волокно принадлежат их нити. Результат от другой нити
  Возвращается через
  [`ThreadCompletionSource`](run-in-parallel.md#complete-a-task-from-another-thread).
- Волокно, которое ждет в середине обновления для общих данных, нуждается в обновлении. `lock`Между волокнами,
  Тот, кто находит замок, уступает, поэтому другие бегут
  ([Заблокировать общие данные](run-in-parallel.md#lock-shared-data)).
- A `throw` Заканчивается программа, как это происходит везде в мире.
  [нулевой режим](../../concepts/glossary.md#zero-mode)Если только а
  [`Catch.Run`](../errors/recover-from-errors.md) На том же клетчатке его ждут.

<a id="where-fibers-run"></a>
## Где бегают волокна

Волокнам нужен способ переключения стеков. WebAssembly У него нет ни одного волокна. Метод асинхронизации все еще работает там, пока каждый `await` Он уже выполнил свою задачу; тот, кто должен ждать, бросает вызов. `PlatformNotSupportedException` (`WebAssembly cannot suspend an async method`).

| Цель | волокно |
|---|---|
| Linux (x64 и arm64), macOS, WindowsAndroid, симулятор iOS | да |
| UEFIДОС | да |
| Raspberry Pi Pico 2, Arduino Uno R4, RISC-V | Да.[ниже](#fibers-on-a-microcontroller)) |
| Коммодор 64, командир X16 | Да.[ниже](#fibers-on-a-commodore-64)) |
| WebAssembly | no |
| .NET (`ZeroTarget=dotnet`) | Каждый из них – это муравейник, и он будет мучить их. [Строить для .NET](../platforms/build-for-dotnet.md)); из SDK 0.22.0, который также работает в программе, опубликованной с использованием NativeAOT ([Опубликовать с NativeAOT](../platforms/build-for-dotnet.md#publish-with-nativeaot)) |

<a id="fibers-on-a-microcontroller"></a>
### Волокна на микроконтроллере

Pico 2 имеет 520 КБ оперативной памяти и Uno R4 32 КБ, поэтому посчитайте, сколько стоят волокна. Каждый берет свой стек, память, зарезервированную под ним, и около ста байтов для его записи и состояния, все освобождаются, когда он заканчивается. Шесть волокон при размере по умолчанию достигают около 30 КБ, больше, чем Uno R4 должен сэкономить. Дайте Там небольшие кусочки (...)`stackSize: 1024`или меньшего количества за один раз.

- Нижняя четверть стека волокон микроконтроллера держит его
  [Теневой стек](../../concepts/glossary.md#shadow-stack):там, C# Код сохраняет местный
  переменные, которые относятся к объектам в стеке своих собственных, и каждое волокно нуждается в одном.
  и C64 теневой стек также начинается в нижней части стека волокна, без фиксированного
  Поделиться.
- Прерывание, которое приходит, когда волокно работает, использует стек волокна для своего обработчика, поэтому оставьте
  И для этого тоже место.

<a id="fibers-on-a-commodore-64"></a>
### Вибрация на Commodore 64

Программа и ее куча делят 50 КБ, а код волокон занимает несколько из них. Небольшая тестовая программа волокон оставляет около 7 КБ кучи, место для семи волокон на самых маленьких стеках.
(900 байт каждый, с тем, что зарезервировано ниже стека и записи волокна).

- Сплющи их с `stackSize: Fiber.MinStackSize`.
- Делайте объекты, которые они дают перед нерестом. Объект, сделанный между двумя нерестами, остается
  Между памятью волокна свободны, и могут разделить его на слишком маленькие куски для следующих.
- 6502 сохраняет адреса возврата и сохраненные регистры в своем собственном стеке, который всегда является единственным, что можно найти в этом списке.
  256 байт памяти, так что переключатель копирует часть, используемую в стеке волокна,
  Чем глубже зовет волокно, тем медленнее оно
  Переключай, и чем больше его стека, тем больше копий.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Волокна, `FiberChannel` и `Pipe` в `lib/Fibers.cs`.
- `samples/Fibers.cs` Прогоняет каждый C# Пример на этой странице и `samples/Fibers.fs` тот F# Один.
  `SmallFibers`, `SmallChannels` и `SmallScratch` Те же самые тесты проводятся на машинах, слишком маленьких для этого.
  Численность C64 около 7 КБ кучи составляет `SmallFibers`'s.
- `ZERO_FIBER_WATCHDOG=1 ./test.sh` Прогоняет каждый образец с `Fiber.WatchdogMilliseconds` at
  200 мс.
