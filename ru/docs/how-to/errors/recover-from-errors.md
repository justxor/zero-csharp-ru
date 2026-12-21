> Машинный перевод · [Оригинал](../../../../docs/how-to/errors/recover-from-errors.md)

---
title: Recover from errors index: 1
---

<a id="recover-from-errors"></a>
# Восстановление от ошибок

У инструмента резервного копирования десять файлов. Третий файл был удален с момента составления списка. Вы хотите сообщить его имя и продолжить копирование остальных семи. Где программа должна обрабатывать ошибку?

Поместите код восстановления вокруг **один файл за один раз**Если завернуть весь цикл, провал в третьем экземпляре перескакивает через оставшиеся экземпляры.

В обычном .NET, a `throw` Обратно работает через звонки, чтобы найти совпадение
`catch`, управляя интервенцией `finally` блоки и `using` Уборка.
Это называется «раскрутка» (unwinding). [Zero режим](../../concepts/glossary.md#zero-mode) Сначала посмотрим, что произойдет, когда небольшая программа будет опираться на `catch`Затем сделайте инструмент резервного копирования продолжением `Catch.Run`.

`try`, `catch` и `finally` Все еще компилируется. `catch` Блок ниже никогда не работает:

<!-- sample: samples/Guards.cs throw-panic -->
```csharp
try
{
    throw new System.InvalidOperationException("the queue is empty");
}
catch (System.InvalidOperationException)
{
    // Never runs: the throw has already ended the program.
    Console.WriteLine("caught");
}
```

Программа печатает это на стандартной ошибке и останавливается с ненулевым кодом выхода:

```text
Unhandled exception: the queue is empty
at +0x1487c +0x14b60 +0x2a0c +0x2002c
```

Вторая линия там, где она остановилась, напечатанная Debug построена на Linux, macOS, WindowsiOS и Android. [Когда программа прекращается](debug-a-program.md#when-a-program-stops) показывает как
`dotnet run` Превращает эти числа в названия методов.

Что пишете вместо `try`/`catch` is `Catch.Run`Он выполняет обратный вызов и возвращает то, что
`throw` внутри него, или `null` Если обратный звонок вернулся, он ничего не напечатает, так что посмотрите, что
Это для сбоев программа должна пройти, например, файл, которого нет, или соединение, которое падает. Это не для собственных ошибок программы.

<a id="from-trycatch-to-catchrun"></a>
## От Try/catch до Catch.Run

Вот копия, которая сообщает о пропущенном файле и продолжается, как .NET Код будет писать:

```csharp no-sample
// .NET
static Exception Copy(string from, string to)
{
    try
    {
        using var source = new FileStream(from, FileMode.Open);
        using var target = new FileStream(to, FileMode.Create);
        source.CopyTo(target);
        return null;
    }
    catch (Exception e)
    {
        return e;
    }
}
```

В нулевом режиме `try` Блок становится лямбдой, и `Catch.Run` возвращает исключение, или `null`:

<!-- sample: samples/Catches.cs copy -->
```csharp
// Copies a file. A failure is one to report and go on from.
static Exception? Copy(string from, string to) => Catch.Run(() =>
{
    using var source = new FileStream(from, FileMode.Open, FileAccess.Read);
    using var target = new FileStream(to, FileMode.Create);
    source.CopyTo(target);
});
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs copy -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Copies a file. A failure is one to report and go on from.
let copy (from: string) (``to``: string) =
    Catch.result (fun () ->
        use source = new FileStream(from, FileMode.Open, FileAccess.Read)
        use target = new FileStream(``to``, FileMode.Create)
        source.CopyTo(target))
```

Для файла, которого там нет, `Copy` возвращает `IOException`Что? .NET вставлять
`catch (IOException)` и `catch (Exception)` Положения становятся `is` - тест на результат.
Исключение, которого звонящий не ожидает, он может бросить снова. `Catch.Run` или, без такового, завершает программу сообщением, как и раньше:

<!-- sample: samples/Catches.cs report -->
```csharp
Exception? error = Copy("no-such-file", "copy.tmp");
if (error is IOException)
    failedCopies++;  // count it, report it, and go on
else if (error != null)
    throw error;     // not an I/O failure: pass it on
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs report -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
match copy "no-such-file" "copy.tmp" with
| Ok () -> ()
| Error (:? IOException) ->
    failedCopies <- failedCopies + 1  // count it, report it, and go on
| Error e -> raise e                  // not an I/O failure: pass it on
```

Каждая часть а `try` У заявления есть свой коллега:

| .NET | Zero режим |
|---|---|
| `try { work } catch (Exception e) { handle }` | `var e = Catch.Run(() => { work });` затем `if (e != null) { handle }` |
| `catch (IOException e)` | `if (e is IOException io)` |
| `throw;` в `catch` | `throw e;` (след начинается снова оттуда) |
| `finally { cleanup }` | Код после `Catch.Run`Который всегда возвращается |
| `Exception.StackTrace` | То же самое, что и смещения ([Отладить программу](debug-a-program.md#log-where-a-caught-exception-came-from)) |

`Catch.Run` Есть также версия для функции,
`Catch.Run(() => Parse(text), out int value)`где `value` is `default` Если бы он бросил.

The `using`см. `Copy` Пропускаются, когда второй файл не открывается, но файлы все еще закрываются. Следующий раздел говорит почему.

<a id="nothing-runs-on-the-way-back"></a>
## Ничто не бегает по дороге назад

`Catch.Run` не C#'s `try`/`catch`. A `throw` Прыгает обратно к нему, как C's `longjmp` Правда.
Между ними ничего нет `throw` и `Catch.Run` Бежит: нет `catch` блок, нет `finally` блокировать и нет
`using` Утилизация методов между ними.

```text
 Main
  +- Catch.Run   <-------------------------------+ returns the exception
      +- Copy's lambda    (its usings: skipped)  |
          +- new FileStream(...)                 |
              +- throw --------------------------+ one jump, no unwinding
```

Когда ничего не выбрасывается, а `finally` блок и а `using` Как обычно (On the usual)
[.NET цель](#what-differs-by-target) Бросок разматывается, как в .NETОни также бегут после броска.
Напишите код, который работает в любом случае.

`Catch.Run` В любом случае, код возвращается, так что после него `finally` Что за код вокруг
Может дотянуться, там отпускает: открой раньше `Catch.Run`, использовать его внутри, закрыть его после. Сервер делает это с каждым соединением, в собственном соединении [волокно](../../concepts/glossary.md#fiber):

<!-- sample: samples/Network.cs serve-catch -->
```csharp
// The same with a Catch.Run of its own, which every fiber that should
// survive a throw needs: a throw while serving (here, for a message
// that starts with '!') ends this connection, not the program.
static bool ServeGuarded(TcpClient client)
{
    Exception? error = Catch.Run(ref client, static (ref TcpClient c) =>
    {
        using NetworkStream stream = c.GetStream();
        Span<byte> buffer = stackalloc byte[512];
        int n;
        while ((n = stream.Read(buffer)) > 0)
        {
            if (buffer[0] == (byte)'!')
                throw new IOException("a bad request");
            stream.Write(buffer.Slice(0, n));
        }
    });
    client.Dispose(); // runs either way: Catch.Run always returns
    return error == null;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs serve-catch -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Every fiber that should survive a throw needs a Catch of its own: a throw
// while serving (here, for a message that starts with '!') ends this
// connection, not the program.
let serveGuarded (client: TcpClient) =
    let served =
        Catch.result (fun () ->
            use stream = client.GetStream()
            let buffer: byte[] = Array.zeroCreate 512
            let mutable n = stream.Read(Span<byte>(buffer))
            while n > 0 do
                if buffer[0] = byte '!' then
                    raise (IOException("a bad request"))
                stream.Write(ReadOnlySpan<byte>(buffer, 0, n))
                n <- stream.Read(Span<byte>(buffer)))
    client.Dispose() // runs either way: Catch.result always returns
    Result.isOk served
```

<a id="what-catchrun-cleans-up-for-you"></a>
### Что Catch.Run убирает для вас

Некоторые вещи открываются глубоко внутри обратного вызова, где код вокруг не может до них добраться. `Catch.Run` Позаботьтесь об этих:

| Оставленный позади броском | После `Catch.Run` возврат |
|---|---|
| Файл или розетка, открываемые внутри и по-прежнему открытые | Закрыто (см. ниже) |
| [Запечатлить память](../../concepts/glossary.md#scratch-memory) из `Arena.Scratch` Звонки выпрыгнули из | освобожденный |
| An `AllocateObjectsHere` [объектная область](../../concepts/glossary.md#object-scope) Открытый внутри | Over: Объекты идут туда, куда они шли раньше |
| A `Lock` or `Monitor` Замок, забранный внутрь, не оставленный | слева[Замки остаются для вас](#locks-are-left-for-you)) |
| Уборка зарегистрирована `Catch.Defer` | Беги первым, новее всех ()[Регистрация очистки от сбоев](#registering-cleanup-on-failure)) |
| С [проверка отладки](../../concepts/glossary.md#debug-checks-and-page-protection) на, арены и коллекции, которые выпрыгивали из звонков использовали | Отдано назад, чтобы другой поток мог использовать их |

И вот что он оставляет для вас:

| Оставленный позади броском | Что делать |
|---|---|
| Память, которую обратный звонок взял с вашей арены | Освободить после `Catch.Run` ([Арена памяти ваша, чтобы быть свободным](#arena-memory-is-yours-to-free)) |
| Арену, созданную внутри, а не разрушенную, `NativeMemory` не освобожденный | Потерянные: создайте и освободите их вокруг `Catch.Run` |
| A `SemaphoreSlim` Слот внутри | все еще принимается ()[Замки остаются для вас](#locks-are-left-for-you)) |
| Объекты, сделанные с `new` За пределами арены | Никогда не освобождался, как всегда[Петель, которая продолжает падать](#a-loop-that-keeps-failing)) |

В этом `Copy` Это закрывает оба файла, когда второй не открывается или копия не открывается на полпути.

**Файлы и розетки.** A `FileStream`, a `File` (от перегрузки с размахом)
`File.OpenRead` и `File.Create`) или а `Socket` Открыт внутри переклички и открыт до сих пор
Закрыт на уровне системы. То есть файл или розетка закрыты; объект `Dispose` Никогда не бежит.

- Объект, если что-то все еще имеет его, оказывается закрытым при следующем использовании, и так же делает каждый объект.
  копия a `File` Порядок.
- Что за `FileStream` все еще удерживается в буфере (до 4096 байт по умолчанию), как при
  Поток никогда не утилизируется. `Flush` где имеет значение частичный файл или открыть файл вокруг
  `Catch.Run`. (A `File` Буфер ручки - это библиотека Си, которая записывает его при закрытии.
- Поток обратного вызова возвращается или остается открытым, когда он возвращается, остается открытым.

`Catch.Run` Не могу сказать, что поток, оставленный открытым `using` который был перепрыгнут с одного из перезвонов
Сокет или файл, открытый внутри и сохраненный для последующего (файл журнала, объединенное соединение, слушатель) также закрыт, и его следующее использование бросает `ObjectDisposedException`Это держится через гнездование: что такое внутреннее `Catch.Run` Если он будет закрыт, то он останется открытым, когда вернется, если тот, кто его окружает, позже поймает бросок. `Catch.Run`или сказать `Catch.Run` Оставить его наедине с `Catch.Keep`
([Держать что-то открытым](#keeping-something-open)).

<a id="locks-are-left-for-you"></a>
## Замки остаются для вас

A `lock` Блок оставляет свой замок в `finally` блок, через который перепрыгивает броск. Замок, который все еще удерживается, останется навсегда, и следующий `lock` На ней, на любой нити или волокне, будет ждать вечно. `Catch.Run` Каждый оставляет `Lock` и `Monitor` Замкнуть его обратной связью взял и не ушел:

<!-- sample: samples/Catches.cs locks -->
```csharp
var gate = new System.Threading.Lock();
e = Catch.Run(() =>
{
    lock (gate)
        throw new IOException("while holding the lock");
});
// gate is free again: another thread can take it
```

Каждый раз, когда был взят замок, он считается: один уже держался раньше. `Catch.Run` и снова занесён внутрь, после чего снова удерживается. `Catch.Run` Возвращающийся в него, он по-прежнему остается в
`Catch.Run` вокруг него, как это делают открытые файлы.

- **Замок, который нужно оставить после `Catch.Run`.** `Catch.Run` не может видеть `finally` блоки, так что
  Оставляет все замки, забранные внутрь и не оставленные не только теми, кто `lock` блок или `finally` был бы
  Замок, зажатый в обратном звонке и предназначенный для того, чтобы его оставили после `Catch.Run`с
  `Monitor.Exit` or `Lock.Exit` - Там, уже оставлен после броска. `Exit` После этого остановите
  программа как один для замка не удерживается. `Catch.Run` Вместо этого.
- **`SemaphoreSlim` Остается один.** У него нет хозяина: а `Release` из другой нити или волокна
  чем `Wait` Так как это работает. `Catch.Run` не может сказать a `Release` пропущенный бросок
  Из одной нити, которую еще нужно сделать, выпустить, чтобы вы могли добавить слот, который никто не освободил,
  и следующий `Wait` И ничего не будет скрывать за собой. `Wait` Внутри Callback
  чей `Release` бросок прыжков над взятыми, а следующий `Wait` Асинхронный блок может быть навсегда.
  код, который использует `SemaphoreSlim` как его замок там где этот кусается.
  `Catch.Run` И только работа внутри него: `Wait`Тогда `Catch.Run` (или) `await Catch.RunAsync`)
  вокруг работы, затем `Release` Что бы ни вернулось, или зарегистрируйтесь. `Release`Как и следующий
  Раздел показывает.

<a id="registering-cleanup-on-failure"></a>
## Регистрация очистки от сбоев

Помощнику может понадобиться приобрести слот семафора внутри операции. Зарегистрируйте выпуск сразу после того, как выжидание увенчается успехом. Если работа бросит, слот возвращается раньше.
`Catch.Run` Если работа удалась, отпустите ее сами.

<!-- sample: samples/Catches.cs defer -->
```csharp
static Exception? WithSlot(SemaphoreSlim slots, Action work) =>
    Catch.Run(() =>
    {
        slots.Wait();
        var release = Catch.Defer(() => slots.Release());
        work();
        slots.Release();
        release.Cancel(); // a later throw must not release it again
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs defer -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let withSlot (slots: System.Threading.SemaphoreSlim) (work: unit -> unit) =
    Catch.result (fun () ->
        slots.Wait()
        let release = Catch.Defer(fun () -> slots.Release() |> ignore)
        work ()
        slots.Release() |> ignore
        release.Cancel() |> ignore)
```

`Catch.Defer` возвращает регистрацию. `Cancel()` Удалить Callback без
Прогоняет его и возвращается `true` Сохраните регистрацию, когда вы можете досрочно выпустить ресурс или передать его другому владельцу.

- **Каждый `Catch.Run` владеет его регистрацией.** Успешное возвращение забывает их даже внутри.
  другой `Catch.Run`.
- **При неудаче, самый последний зарегистрированный обратный вызов работает первым.** Когда начинается уборка,
  Если один бросит, остальные все равно будут бежать, а звонящий получит
  Исключение оригинальное.
- **Используйте синхронный обратный вызов.** Держите делегата и все, что он использует, живыми до тех пор, пока не будет получено.
  Операция заканчивается или вы отменяете регистрацию. `Arena.DebugChecks` проверка
  делегат и его прямая цель, когда арена выпускает память.
  Ссылка внутри захваченного объекта.

<a id="keeping-something-open"></a>
## Держать что-то открытым

Файл или розетка, которые должны пережить сбой, открывают там, где `Catch.Run` запускается (файл журнала, открытый на первой строке, соединение, созданное для пула), вычеркивается из списка с помощью `Catch.Keep`Бросок, пойманный позже, оставляет его открытым, и закрытие снова является работой программы:

<!-- sample: samples/Catches.cs keep -->
```csharp
// A log opened at its first line, wherever that is written from:
// kept, it stays open when the work around it fails.
FileStream? log = null;
e = Catch.Run(() =>
{
    log = new FileStream("catches.log", FileMode.Create);
    Catch.Keep(log); // stored above: closing it is ours now
    log.WriteByte((byte)'1');
    throw new IOException("the work failed");
});
log!.WriteByte((byte)'2'); // still open
log.Dispose();
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs keep -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A log opened at its first line, wherever that is written from: kept, it
// stays open when the work around it fails. A ref cell, since a closure
// can't change a let mutable from outside.
let log = ref (null: FileStream)
let kept: Result<unit, exn> =
    Catch.result (fun () ->
        log.Value <- new FileStream("catches.log", FileMode.Create)
        Catch.Keep(log.Value) // stored above: closing it is ours now
        log.Value.WriteByte(byte '1')
        raise (IOException("the work failed")))
log.Value.WriteByte(byte '2') // still open
log.Value.Dispose()
```

Назовите его, как только объект будет сохранен, где программа найдет его: бросок между открытием и открытием.
`Catch.Keep` Закрывается, а один после `Catch.Keep` Это не так. Это требует `FileStream`, a
`File` ручка или `Socket`Для a `TcpClient`, a `TcpListener` или `UdpClient`Держите свою розетку
(`Client` or `Server`).

<a id="arena-memory-is-yours-to-free"></a>
## Арена памяти ваша, чтобы быть свободным

An [арена](../../concepts/glossary.md#arena) Это блок памяти, который освобождает все в нем сразу. `Catch.Run` То, что вы отдали на арену, остается до тех пор, пока вы не освободите его. `Arena.OpenScope` выпрыгнул из: восстанавливая старую отметку, или
`Reset`Так что положите область или `Reset`вокруг `Catch.Run`где он работает в любом случае:

<!-- sample: samples/Catches.cs arena -->
```csharp
// The Reset comes after Catch.Run, so it runs whether the work
// returned or threw, and frees what either left in the arena.
Arena work = Arena.Create();
int failures = 0;
for (int attempt = 0; attempt < 3; attempt++)
{
    Exception? failure = Catch.Run(ref work, static (ref Arena a) =>
    {
        Span<int> numbers;
        // SAFETY: not used after the Reset below
        unsafe { numbers = a.AllocSpan<int>(1000); }
        numbers.Fill(1);
        throw new IOException("the disk is full");
    });
    if (failure != null)
        failures++; // look at the exception here, before the Reset
    unsafe { work.Reset(); } // SAFETY: nothing from the arena is kept
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs arena -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The Reset comes after Catch.result, so it runs whether the work returned
// or threw, and frees what either left in the arena.
let work = Arena.Create()

[<Safety "nothing from the arena is used after the Reset">]
let attempt () =
    let failure: Result<unit, exn> =
        Catch.result (fun () ->
            let numbers = work.AllocSpan<int>(1000)
            numbers.Fill(1)
            raise (IOException("the disk is full")))
    let failed = Result.isError failure // look at it here, before the Reset
    work.Reset()
    failed

let mutable attemptsFailed = 0
for _ in 1 .. 3 do
    if attempt () then attemptsFailed <- attemptsFailed + 1
```

Арена, созданная внутри возвратного вызова и не разрушенная, потеряна, и так же `NativeMemory` Не освобождаемые: создайте и освободите тех, кто вокруг `Catch.Run` И тоже.

Исключением является объект, как и любой другой. Сделанный, когда объекты выходили на арену, он живет столько, сколько память этой арены, поэтому прочитайте его перед сбросом арены. Чтобы он оставался более длинным, открытым.
`AllocateObjectsHere()` На более долгоживущей арене и вызов `source.CopyOut(error)` перед
`source.Reset()`Используйте возвращенную копию с этого момента.

<a id="a-loop-that-keeps-failing"></a>
## Петель, которая продолжает падать

Ничто не освобождает то, что `new` делает, и a `throw` делает исключение, часто с сообщением, созданным для него. `Catch.Run` Это не имело значения, так как программа закончилась. Программа, которая ловит и пытается снова сохранить объекты каждой неудачи, так что цикл, который не удается в течение нескольких дней растет все время. Отправьте объекты попытки на арену, внутри обратного вызова, и `Reset` после `Catch.Run`:

<!-- sample: samples/Catches.cs retry -->
```csharp
static void Connect(string host)
    => throw new IOException(string.Concat("no answer from ", host));

// Tries up to limit times. What a failed attempt news, the exception
// and its message included, goes to the arena, and the Reset after the
// attempt frees it: nothing else ever would.
static int Retry(Arena attempts, int limit)
{
    int failed = 0;
    while (failed < limit)
    {
        Exception? error = Catch.Run(ref attempts, static (ref Arena a) =>
        {
            // SAFETY: nothing made in the scope is used after the Reset
            unsafe
            {
                using (a.AllocateObjectsHere())
                    Connect("example.org");
            }
        });
        if (error == null)
            break;
        failed++; // error and its Message are the arena's: use them here
        unsafe { attempts.Reset(); } // SAFETY: nothing from it is kept
    }
    return failed;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs retry -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let connect (host: string) : unit =
    raise (IOException(String.Concat("no answer from ", host)))

// Tries up to limit times. What a failed attempt makes, the exception and
// its message included, goes to the arena, and the Reset after the attempt
// frees it: nothing else ever would.
[<Safety "nothing made in the scope is used after the Reset">]
let retry (attempts: Arena) limit =
    let mutable failed = 0
    let mutable connected = false
    while not connected && failed < limit do
        let result =
            Catch.result (fun () ->
                use _ = attempts.AllocateObjectsHere()
                connect "example.org")
        match result with
        | Ok () -> connected <- true
        | Error _ ->
            failed <- failed + 1 // the error is the arena's: use it here
            attempts.Reset()
    failed
```

Образец прогоняет его тысячу раз и проверяет, что не остается байт.

Откройте область внутри обратного вызова, как здесь, а не вокруг `Catch.Run`Делегат лямбды появляется в первый раз, когда он используется, и один из первых, когда объекты выходят на арену, освобождается вместе с ним.
(см. [Обычные объекты на арене](../../concepts/memory.md#ordinary-objects-in-an-arena)).

<a id="out-of-memory"></a>
## Из памяти

Сервер, который анализирует отправленное, может быть создан для создания чего-то огромного: списка из миллиона элементов, строки гигабайта. Без ограничения программа растет, пока система не убьет ее, и каждый другой запрос не упадёт вместе с ней.

Так что дайте каждому запросу арену с бюджетом, отправьте туда свои объекты и запустите его внутрь.
`Catch.Run`.Прошло время, следующий запрос `new` бросать `OutOfMemoryException`,
`Catch.Run` возвращает его, и `Reset` После того, как он освобождает то, что запрос сделал:

```text
request arena, maxCapacity 4 KB
+------------------------------------+
| the list's arrays ...   | no room  |  the next `new` throws
+------------------------------------+
         | Catch.Run returns OutOfMemoryException
         v
+------------------------------------+
| (empty)                            |  after Reset: ready for the next request
+------------------------------------+
```

<!-- sample: samples/Catches.cs budget -->
```csharp
Arena request = Arena.Create(1024, maxCapacity: 4096);
Exception? tooBig = Catch.Run(ref request, static (ref Arena a) =>
{
    // SAFETY: nothing made in the scope is used after the Reset
    unsafe
    {
        using (a.AllocateObjectsHere())
            Collect(100_000);   // a List<int> of 400 KB
    }
});
unsafe { request.Reset(); } // SAFETY: nothing from the arena is kept
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs budget -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Past the arena's 4 KB, the request's next allocation throws an
// OutOfMemoryException; the Reset frees what the request made.
[<Safety "nothing made in the scope is used after the Reset">]
let handle (request: Arena) =
    let result =
        Catch.result (fun () ->
            use _ = request.AllocateObjectsHere()
            collect 100_000)    // a list of 400 KB
    request.Reset()
    result
```

Откройте область объекта внутри обратного вызова, как здесь. `Catch.Run` С прицелом вокруг него, полная арена все равно получит объекты, и первый
`new` после `Catch.Run` И снова провалится.

Вне памяти может произойти в середине любого кода, который выделяет, так что отнеситесь к тому, что обратный звонок был построен как потерянный: пусть он живет в арене запроса, и `Reset` Как и каждый бросок, он перепрыгивает через `finally` блоки; замки, удерживаемые в обратном вызове,
[оставленный для тебя](#locks-are-left-for-you).

<a id="what-throws-outofmemoryexception"></a>
### Что бросает OutOfMemoryException

Они бросают его, и он возвращается в `Catch.Run`или, не ожидая, завершает программу сообщением, как и раньше:

- **`new` когда нет памяти для объекта**Арена объекта, достигшая своего
  `maxCapacity` или конец буфера, или система из памяти.
- **Арена, созданная с `throwOnOutOfMemory: true`**и с ним `Arena.Scratch` над
  `Arena.ScratchMaxCapacity` или после окончания буфера
  ([Бросай вместо проверки на нулевую](../memory/test-memory-usage.md#throw-instead-of-checking-for-null)).
- **струна или массив длиннее, чем любой**таких как `new byte[int.MaxValue]` or
  `"x".PadLeft(int.MaxValue)`как в .NET x64 (несколько).NET 11 на руке64 бросок
  `OverflowException` Отрицательная длина массива вместо этого является ошибкой, и бросает
  `OverflowException`как в .NET.
- **`NativeMemory.Alloc` и `Realloc`** когда размер переполняется или система не имеет памяти
  отдай.

Каждый бросает один и тот же предмет исключения, сделанный первым. `Catch.Run`Потому что если память иссякла, то может и потерпеть неудачу. .NET«s» («Недостаточная память для продолжения выполнения программы», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти», «недостаточно памяти»); а цикл, который продолжает иссякать, не оставляет ничего позади.

<a id="when-running-out-still-ends-the-program"></a>
### Когда заканчивается программа

- **Память должна была продолжаться.** Выбег из него завершает программу даже внутри. `Catch.Run`: a
  стек волокон (`Fiber.Spawn`), собственные записи нити, статические объекты конструктора, таблица
  Закрытые предметы и записи `Catch.Run` Нужно очистить файлы, розетки, объекты
  и `Arena.CopyOut`Если запись очистки не может быть выделена, программа немедленно прекращается.
- **Полная куча.** Когда куча сама по себе полна, а не бюджет арены, пойманный
  `OutOfMemoryException` Получает сообщение, а не память: что это такое `new` Сделано на внешних аренах
  Никогда не освобождался. Linux и macOS В любом случае, это вряд ли когда-либо произойдет, так как Маллок обещает память о том, что произойдет.
  Бюджет - это то, что делает исчерпание чем-то, что видит программа.
- **На шее .NET цель** объекты идут к мусороуборщику независимо от объема, поэтому бюджет
  Выше не держится: против него засчитывается только то, что выделено на самой арене.

<a id="state-without-a-closure"></a>
## Государство без закрытия

Изменения, внесенные до `throw` С государством, пройденным мимо `ref` и `static` Лямбда, ничего не выделяется:

<!-- sample: samples/Catches.cs state -->
```csharp
var counter = new Counter();
e = Catch.Run(ref counter, static (ref Counter c) =>
{
    c.Calls++;
    c.Result = 7;
    throw new InvalidOperationException("after the changes");
});
// counter.Calls is 1 and counter.Result 7: they stay as they were
```

<div class="fs-alt"></div>

<!-- sample: samples/Catches.fs state -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// What the code changed before it threw stays changed: here, a ref cell's
// value, as C#'s state passed by ref.
let calls = ref 0
let changed: Result<unit, exn> =
    Catch.result (fun () ->
        calls.Value <- calls.Value + 1
        raise (InvalidOperationException("after the changes")))
// calls.Value is 1: it stays as it was
```

<div class="lang-text" data-lang="fsharp">

F#лямбда не может принять бэреф, поэтому нет `ref` Государство: F# Версия захватывает ячейку ref. Каждый вызов затем делает закрытие, и ячейка, никогда не освобождается. В петле, которая часто запускается, откройте область объекта вокруг нее, как это делает повторная запись выше.

</div>

<a id="each-fiber-and-each-thread-has-its-own"></a>
## Каждое волокно и каждая нить имеют свои

A `throw` Возвращаясь к a `Catch.Run` на собственной стойке. `Catch.Run` вокруг `Fiber.Run()` Ничего не выбрасывается внутри [волокна](../concurrency/use-fibers.md)Каждое волокно, которое должно выдержать бросок, нуждается в своем собственном, как и каждое соединение выше. То же самое касается возврата таймера, который работает на волокнах, и для тел. `Parallel.For`, которые работают на других нитях. `Catch.Run` Работает после того, как волокно подождет.

Файл или розетка, открываемые внутри `Catch.Run` может быть закрыта на другой нити: каждая закрыта один раз, какая нить попадает на нее. Но не оставляйте одну в использовании на другой нить, когда
`Catch.Run` Он был открыт в состоянии поймать бросок, так как он закрывается под другим.
Руки нити, сначала держите ее.`Catch.Keep`или открыть его на нити, которая его использует.

<a id="async-code"></a>
## код асинхронизации

Каждый шаг асинхронного метода с самого начала или `await` к своему следующему `await` или его конец, как `Catch.Run` бросок в шаге приводит к сбоям в задаче метода, после закрытия файлов и сокетов метод все еще владеет. `Wait()` or `.Result` И вновь он отбрасывает исключение, так что он поднимается в ожидании, пока не достигнет точки, где он находится. `Catch.Run`или завершает программу с асинхронного
`Main`.

Внутри асинхронного метода `await` Не может сидеть в `Catch.Run` Callback, так что используйте `Catch.RunAsync`:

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

Как задания сообщают о том, что было брошено:

- An `OperationCanceledException` отменяет задачу, а не нарушает ее, и
  `Catch.RunAsync` Верните его.
- `Task.Exception` является исключением, а не `AggregateException`.
- `WhenAll` Недостатки первого.
- An `async void` метод, который завершает программу, как в .NET.

<a id="a-faulted-task-nothing-looked-at"></a>
### Неисправная задача, на которую не смотрели

Задание, которое не выполняется и которое ничего не ждет, не ждет и не спрашивает о (...)`IsFaulted`, `Exception`,
`Status`) сообщается о Stderr, когда `Main` возвращает или `Environment.Exit` Завершает программу, с
Счет и первое сообщение такого исключения. .NET Код выхода не меняется:

```text
Unobserved task exception: a task faulted and nothing awaited it: Connection refused
```

Ожидание задачи после ее ошибки считается поиском, и поэтому ожидает ее с помощью
`ConfigureAwaitOptions.SuppressThrowing`, что говорит о том, что вы решили игнорировать ошибку.
Никогда не кончается, как сервер в `Fiber.Run()`Никогда не попадайте в отчет, поэтому ждите, что вы начнете в нем, или посмотрите на него. `IsFaulted`.

<a id="files-and-cleanup-across-awaits"></a>
### Файлы и уборка через ожидание

В одном C# aync метод, файл или сокет, открытый перед `await` Если последующий шаг отбрасывает или отменяется исключением, метод закрывает ручки, все еще находящиеся в списке. Это также работает, когда исключение исходит из ожидаемой задачи. Успешное возвращение оставляет ручки открытыми для абонента.

- Удаление ручки или вызов `Catch.Keep` Вычеркнуть его из списка, даже во время ожидания.
- Ручка, открытая абонентом, остается ответственностью абонента.
- В нулевом режиме прыжок все еще пропускает `finally` и `using` Закрытие лежащей в основе ручки
  не смывайте буфер потока и не утилизируйте произвольные объекты.

`Catch.Defer` также следует методу асинхронизации в ожидании, включая `ValueTask` Способ или один
Отмененный метод также выполняет обратные вызовы. Успешный метод забывает обратные вызовы, прежде чем уведомить наблюдателей завершения.

Когда делегат перешел к `Catch.RunAsync` возвращает задачу другого метода напрямую, его регистрация длится до тех пор, пока эта задача не закончится. .NETСобственные строители задач, регистрируйтесь внутри
`Catch.RunAsync`контекст его выполнения несет регистрацию всей операции;
В том числе и призывы к другим методам асинхронизации.

<a id="in-f"></a>
## In F#

`raise`, `failwith` и `invalidArg` бросать как .NETи `Catch.result` Превращает результат в
`Result`:

<!-- sample: sdk/test/fixtures/fscatch/Program.fs result -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
match Catch.result (fun () -> download url path) with
| Ok size -> printfn "%d bytes" size
| Error (:? IOException as e) -> printfn "couldn't: %s" e.Message
| Error e -> raise e
```

`Catch.Run` произведения из F# И возвращает исключение или `null`.

- **`try ... with` и `try ... finally`** вести себя как C#"S do here" - это `with` Часть никогда не бежит, и
  a `finally` Часть бежит только тогда, когда ничего не выбрасывается.
- **`use`** это `using`После повышения, `Catch.result` Закрывает файлы и розетки, которые были
  Открывался внутри.
- **Внутри `async { }` и `task { }`** Они работают как в .NETСтроители пробегают свои части под
  `Catch.Run`Так `with` Получает то, что бросается и `finally` Бежит в любом случае
  ([F# асинхронизация, задачи и агенты](../fsharp/fsharp-async-and-agents.md)).

<a id="null-references-and-division-by-zero"></a>
## Нулевые ссылки и деление на ноль

On .NET a `catch` Получить нулевое уважение как `NullReferenceException`, и целое деление на ноль как `DivideByZeroException`Здесь `Catch.Run` И возвращают их тем же способом:

<!-- sample: samples/Faults.cs catch-null -->
```csharp
Exception? e = Catch.Run(static () => { s_sink = NoText()!.Length; });
// e is a NullReferenceException: the fault came back as one
```

<div class="fs-alt"></div>

<!-- sample: samples/Faults.fs catch-null -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let length: Result<int, exn> = Catch.result (fun () -> noText().Length)
// Error (NullReferenceException)
```

On Linux, macOSAndroid и Windows Для этого требуется обработчик неисправностей, который первым `Catch.Run` Перед этим нулевое отклонение завершает программу сигналом. UEFI Не могу поймать ни одного.
[Улавливать нулевые ссылки и неисправности](catch-null-references.md) Как это работает, кто виноват
Что и как делает каждая цель.

<a id="bad-indexes-casts-and-overflow"></a>
## Плохие индексы, отливки и переполнение

Другой проверяет, что компилятор делает бросок, как на .NETи `Catch.Run` Вернуть их обратно:

| Ошибка | Исключение |
|---|---|
| Массив или индекс размаха вне диапазона | `IndexOutOfRangeException` |
| Неудавшийся актер | `InvalidCastException` |
| перелив в `checked` код | `OverflowException` |
| Неправильный тип в массиве | `ArrayTypeMismatchException` |
| срез или диапазон, который не соответствует его пролету или массиву | `ArgumentOutOfRangeException` |
| пролет `CopyTo` в более короткий | `ArgumentException` |

Тип является .NETs, но сообщение - это печать в режиме нулевой линии, когда ничего не ловит его, например `NullReferenceException` or `Span: slice out of range`Маленькая машина не имеет места для
.NETФормулировка в каждой программе, которая ловит.

<a id="what-an-argument-exception-says"></a>
## Что говорит исключение из аргумента

`ArgumentException.ParamName` и `ArgumentOutOfRangeException.ActualValue` как есть .NET:
имя параметра (для `ThrowIfNull` и его братья и сестры, аргумент, написанный по вызову, и значение, которое было вне диапазона:

<!-- sample: samples/Catches.cs param-name -->
```csharp
e = Catch.Run(() =>
    ArgumentOutOfRangeException.ThrowIfNegative(Opaque(-3)));
if (e is ArgumentOutOfRangeException range)
    badArgument = $"{range.ParamName} was {range.ActualValue}";
// badArgument is "Opaque(-3) was -3", as on .NET
```

(`Opaque` - это образец помощника, который скрывает значение от компилятора; см.
[глоссарий](../../concepts/glossary.md#opaque-and-check)) Проверки внутри собственной библиотеки
методы`string.IndexOf` Скажем, с плохим началом) назовите их параметр .NETs do, в сообщении и в `ParamName`.

<a id="what-it-doesnt-catch"></a>
## Что не ловит

- **Дикий указатель, переполнение стека, бесконечная петля.** Прочитать или написать через указатель, который
  не близок к нулю, в `unsafe` код или в свободную память, завершает программу.
  [Защита страниц](../memory/catch-arena-mistakes.md) На, сообщение говорит, какая арена.
  И из стопки тоже. Бесконечная петля никогда не возвращается к `Catch.Run` Во всяком случае.
- **Выброс из статического конструктора** Заканчивает программу даже внутри `Catch.Run`: Выпрыгивание
  Оставил бы половину сделанного типа. `Lazy<T>` Захватывает заводское исключение и снова бросает его на
  Каждое чтение.
- **Бросок в a `Parallel.For` итерация** завершает программу, какой бы ни был поток, на котором она работает, и
  когда петля находится внутри `Catch.Run`Другие нити петли будут оставлены работающими для
  Ушли из жизни. `Catch.Run` Внутри итерация ловит как обычно.
- **Бросок через границу прерывания.** На микроконтроллере, только на `Catch.Run` внутри
  Обработчик может поймать бросок там. Без него программа заканчивается, даже если прерван
  Код был внутри `Catch.Run`.

  Индекс массива, прошедший конец, нулевая ссылка или плохой индекс регистра могут выйти из строя, пока
  Прерванный код - это выделение памяти, чтобы избежать повторного вызова распределителя, время выполнения
  Запасы одного исключения на один вид чека. Хэндлеры на обоих ядрах делятся им. Его сообщение
  название типа исключения, поэтому плохой регистровый индекс дает `ArgumentOutOfRangeException`
  Без имени параметра, за пределами обработчика, обычные сообщения все еще применяются.

  Создайте делегат обратного вызова, прежде чем разрешить прерывания. `throw new ...` И все же выделяет.
  Держите распределительные прицелы, кучу охранников и буферы для царапин вне обработчика.
  `Catch.Run` Оставьте эти настройки в покое, потому что другое ядро может использовать их.
  Если `Lazy<T>` фабрика может провалить проверку, поставьте на чтение `Value` внутри куратора
  `Catch.Run` Внутренняя очистка завода не может поймать неудачу.

  [InterruptCatches](https://github.com/OnurGumus/zero-csharp/blob/master/samples/InterruptCatches.cs)
  Проверяет как таймер, так и линию прерывания.
- **WebAssembly ловушки**, например, внеблоковый линейный доступ к памяти, все еще выходит из модуля.
  `Catch.Run` обрабатывает только исключения, поднятые через нулевое время выполнения.
- **Код С.** A `throw` из одного C# Callback, который называется кодом C (`[UnmanagedCallersOnly]`) прыжки
  И в том числе и в коде C, который никогда не завершает того, что он делал.

<a id="what-differs-by-target"></a>
## Чем отличается цель

| Цель | Чем отличается |
|---|---|
| [.NET](../platforms/build-for-dotnet.md) (`ZeroTarget=dotnet`) | `Catch.Run` это `try`/`catch`Так `catch` и `finally` блоки и `using` между бросками и `Catch.Run` Бюджет арены учитывает только то, что выделяется на самой арене: предметы идут в мусороуборщик. |
| WebAssembly | SDK 0.26.0 или более поздней версии и хост со стандартом WebAssembly Исключение (ниже). WebAssembly Ловушки убегают. |
| UEFI | нулевое уважение не может быть поймано |
| Микроконтроллеры | Обработчик прерываний может поймать только в пределах своего собственного вызова. `Catch.Run`Как выше |

Нулевые отметки и деления на ноль также различаются по цели и процессору:
[Чем отличается цель](catch-null-references.md#what-differs-by-target) У меня есть этот стол.

On WebAssembly Модуль, который использует `Catch.Run` Нужен хост со стандартом WebAssembly обработка исключений`try_table`Поддержка начинается с SDK 0.26.0.

<a id="how-it-works"></a>
## Как это работает

A `throw` Идет прямо к самой внутренней `Catch.Run` на одном стеке, или, без него, печатает сообщение и заканчивает программу. `Catch.Run` ведет список того, что открывается обратный звонок (файлы, розетки, замки, области объектов, `Catch.Defer` регистрационные) и проходит через него, когда броск возвращается.

Программа, которая никогда не звонит `Catch.Run` В нем нет ни одного кода.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

`Catch.Run` в `lib/Catch.cs`и прыжок в нулевой ядрышко `Runtime/Catch.cs`.
`samples/Catches.cs` и `samples/Network.cs` Запустите примеры на этой странице (`./run.sh Catches`),
и `tests/expected/Catches.txt` В списке каждого дела, которое они проверяют. Непойманный бросок сверху - это
`throw` случай `samples/Guards.cs` (`./run.sh Guards throw`).
