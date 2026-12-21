> Машинный перевод · [Оригинал](../../../../docs/how-to/fsharp/fsharp-async-and-agents.md)

---
title: F# async, tasks and agents index: 2
---

<a id="f-async-tasks-and-agents"></a>
# F# асинхронизация, задачи и агенты

Вам нужно пять ответов. Они занимают 10, 20, 30, 40 и 50 миллисекунд. Стоит ли ждать 150 миллисекунд? Только если каждый запрос зависит от предыдущего ответа. Для независимых запросов можно начинать все пять и ждать самого медленного.

В этом примере используется `Async.Sleep` квадрат каждого номера запроса позволяет вам сказать, какой ответ пришел из какого запроса. `square` Подготовляет работу, следующий блок начинает ее.

<!-- sample: sdk/test/fixtures/fsasync/Program.fs async -->
```fsharp
let square (i: int) =
    async {
        do! Async.Sleep(i * 10)
        return i * i
    }
```

Пять из них ходят бок о бок:

<!-- sample: sdk/test/fixtures/fsasync/Program.fs async-run -->
```fsharp
let squares =
    Async.Parallel [ for i in 1..5 -> square i ]
    |> Async.RunSynchronously
printfn "parallel: %s" (String.concat "," (Array.map string squares))
```

```text
parallel: 1,4,9,16,25
```

Дожди перекрываются. Позволяют примерно 50 мс для самого медленного таймера плюс время для запуска кода. Результат массива сохраняет порядок ввода. Квадратные числа все еще работают на одном потоке. Экономия происходит от перекрывающихся ожиданий.

Отличие заключается в том, что управляет ими. .NET, `task { }`, `async { }` и агенты работают на пуле потоков: вычисление, которое ждет, возвращает его поток и продолжается позже, независимо от того, какая нить пула свободна. Zero В режиме нет ниток, они работают в библиотеке. [волокна](../../concepts/glossary.md#fiber) Задачи, те же самые C#'s `async` и `await` использовать[Используйте асинхронизацию и ждите](../concurrency/use-async-and-await.md)): каждое вычисление включает в себя один поток, где он ждет. Волокно - это функция с небольшим собственным стеком; многие разделяют один системный поток.

```text
time    square 1          square 5          RunSynchronously
 0 ms   starts, waits     starts, waits     runs the fibers until all are done
10 ms   returns 1
50 ms                     returns 25 -----> gives [| 1; 4; 9; 16; 25 |]
```

Остальная часть этой страницы проходит через задачи, вычисления, агенты и ошибки, а затем
[Чем отличается от .NET](#what-differs-from.net)И заканчивается тем, как агент, который работает в течение нескольких дней
Освободите то, что было сделано каждым сообщением.

<a id="write-a-task"></a>
## Написать задание

A `task` Начинается сразу и дает `Task`:

<!-- sample: sdk/test/fixtures/fsasync/Program.fs task -->
```fsharp
open System.Threading.Tasks

let addLater (a: int) (b: int) =
    task {
        do! Task.Delay 10
        return a + b
    }
```

`printfn "addLater: %d" (addLater 2 3).Result` отпечатки `addLater: 5`.

- `let!` и `do!` Ждать a `Task`, a `Task<'T>`, а `Async`, a `ValueTask` (каналы)
  `Writer.WriteAsync`), `Task.Yield()` или что `ConfigureAwait` Возвращается.
- `let mutable` Ценности работают в ожидании, как в .NET: компилятор сохраняет значение, которое является более поздним шагом
  Используется в Ref-клетке.
- .NET События тоже работают: `timer.Elapsed.Add(fun _ -> ...)` подписываться, как в .NET.

<a id="reuse-a-request-handler-in-a-task-loop"></a>
### Повторное использование обработчика запросов в цикле задач

В длительном родном `task` петля, `let!` может создать продолжение в вызывающем до завершения запроса.
[`Temporary.AsyncHandler`](../memory/temporary-async.md)
Один раз используйте `let! n = handler.RunAsync(i)`SDK может вернуть эти продолжения в [Проверенные циклы запросов](../memory/temporary-async.md#await-requests-in-an-f-loop)Держите руль и скалярные счетчики локальными. `ZERO037` Предупреждение означает, что хранилище абонента может расти, даже если каждый запрос заканчивается.

<a id="run-async-computations"></a>
## Вычисления в Async

An `async` вычисления начинаются, когда они начинаются, как `square` выше, под `Async.Parallel`и передает свой токен отмены тому, чего он ждет. .NET:

- `Async.RunSynchronously`, `Start`, `StartImmediate`, `StartAsTask` и `StartChild`
- `Async.Parallel` и `Sequential`
- `Async.Sleep`, `AwaitTask` и `FromContinuations`
- отмена

<a id="pass-messages-to-an-agent"></a>
## Передавайте сообщения агенту

A `MailboxProcessor` Он принимает сообщения, отправленные ему по одному за раз. `Receive`, `TryReceive`,
`Scan`, `PostAndReply` и `PostAndAsyncReply` Работа, с тайм-аутами:

<!-- sample: sdk/test/fixtures/fsasync/Program.fs mailbox -->
```fsharp
type Msg =
    | Add of int
    | Get of AsyncReplyChannel<int>

let counter =
    MailboxProcessor.Start(fun inbox ->
        let rec loop total : Async<unit> =
            async {
                let! msg = inbox.Receive()
                match msg with
                | Add n -> return! loop (total + n)
                | Get reply ->
                    reply.Reply total
                    return! loop total
            }
        loop 0)

for i in 1..100 do
    counter.Post(Add i)
printfn "counter: %d" (counter.PostAndReply Get)
```

```text
counter: 5050
```

Агент, ожидающий сообщения, занимает около 1 Кб (агент, его замыкания и то, что ждет), а не нить или волокно, поэтому программа может иметь тысячи.

<a id="catch-errors"></a>
## Улавливать ошибки

`try ... with` Поймает то, что брошено внутрь, до или после ожидания:

<!-- sample: sdk/test/fixtures/fsasync/Program.fs async-errors -->
```fsharp
let fetch (name: string) =
    async {
        do! Async.Sleep 5
        if name = "" then failwith "no name"
        return name.Length
    }

let safeFetch name =
    async {
        try
            return! fetch name
        with e ->
            printfn "failed: %s" e.Message
            return -1
    }
```

бегать `safeFetch "zero"` и затем `safeFetch ""` с `Async.RunSynchronously`И печатая каждый результат, выдает:

```text
safeFetch: 4
failed: no name
safeFetch: -1
```

Это важно, потому что вне `async` и `task`, `with` часть `try ... with` никогда не работает в нулевом режиме ([Исключения вне асинхронизации и задачи](write-fsharp.md#exceptions-outside-async-and-task)Внутри них это происходит: строители прогоняют каждую деталь под `Catch.Run`, который выполняет функцию и возвращает то, что он бросил ([Восстановление от ошибок](../errors/recover-from-errors.md)).

- `try ... finally` и `use` Бегите, когда тело бросает или отменяется.
- `Async.Catch` дает `Choice`.
- `RunSynchronously` Он бросает то, что вычисления не поймали, и ждет ребенка от
  `StartChild`.
- Когда один из `Parallel`Вычисления бросают, остальные отменяются и `Parallel` Бросает.

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

| | .NET | Здесь |
|---|---|---|
| Где он бежит | Пул для нитей | Вычисления по очереди там, где они ждут |
| Когда начались рабочие спуски | На лужайке, на лужайке, | Когда программа ждет: `RunSynchronously`, `PostAndReply`, `Task.Wait` or `Fiber.Run()` |
| Когда `Main` возврат | Работа в бассейне все еще ждет конца | Оригинальное название: What's Still Waiting Ends |
| Исключением не является ничего, в `task` или `StartAsTask` вычисление | Виноваты `Task`; `Async.AwaitTask` Обернуть его в `AggregateException` | Виноваты `Task`, и ожидая, что он бросает само исключение: нулевой режим не имеет `AggregateException` |
| Исключением не является ничего, в `Async.Start`, `StartImmediate` или агент | Агенты идут к своему `Error` событие; одно в `Async.Start` переброшен на нить бассейна | Заканчивает программу. `MailboxProcessor.Error`Поймать внутри петли агента |
| Строение агента, построенное с `Optimize` ложный | Работает | Дайте петле его тип (`let rec loop n : Async<unit> = ...`Без оптимизации компилятор делает цикл, который только когда-либо называет себя общим закрытием, которое нулевой режим не может запустить. сборка по умолчанию оптимизирована и не нуждается в ней |
| WebAssembly | Работает | Не там: WebAssembly не имеет волокон |

<a id="give-each-message-a-scope"></a>
## Дайте каждому сообщению объем

Долгосрочный агент может обрабатывать тысячи сообщений. Сохранить их общее количество между сообщениями, а затем восстановить рабочие данные каждого сообщения.

Для синхронного расчета внутри агента начните с
[`use scope = Temporary.Open()`](../memory/temporary-scopes.md).
Для поддерживаемого `task` Это приостанавливается, см. [временные манипуляторыync](../memory/temporary-async.md)Примеры здесь используют F# `async` и `MailboxProcessor`Им нужен прицел, который останется открытым в ожидании агента.

| Звони. | Что он делает | Отстать от сообщения |
|---|---|---|
| `Async.InArena(frame, computation)` | Запускает одно вычисление в объеме `frame`В ожидании своего | Собственный цикл агента: около 1,1 КБ вместо 3,1 КБ |
| `MailboxProcessor.StartScoped(frame, handler)` | Агент, чей цикл принадлежит библиотеке, с размахом `frame` за сообщение | Ничего на стороне агента |

```text
 message arrives
   scope of frame opens
     handler runs: lists, closures, strings   -> into frame
     do! Async.Sleep 1                        the scope stays open
     more work                                -> into frame
   scope closes: everything above is freed
 next message
```

<a id="asyncinarena"></a>
### Асинк.InArena

`Async.InArena(frame, computation)` бежит `async` вычисления внутри предметного объема `frame`:
Каждый из них, от одного до другого, выделяется в `frame`, что бы еще не пробежало между ними, и область освобождается, когда она заканчивается. C# Метод асинхронизации также удерживает распределителя в ожидании, но его абонент управляет областью. F# агент `Async.InArena` Каждое сообщение имеет свой собственный диапазон:

<!-- sample: sdk/test/fixtures/fsmemory/Program.fs agent-arena -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
type Job =
    | Work of int
    | Describe of int * AsyncReplyChannel<string>
    | Total of AsyncReplyChannel<int>

let perMessage = Arena.Create(4096un, "message")

// What one message needs: a list, a wait, a sum.
let handle (n: int) =
    async {
        let squares = [ for i in 1 .. n -> i * i ]
        do! Async.Sleep 1
        return List.sum squares % 1000
    }

// Each message's work runs in its own scope of perMessage, across its waits,
// and is freed when the message is done.
[<Safety "a message's values stay in its scope; the agent keeps an int">]
let startWorker () =
    MailboxProcessor.Start(fun inbox ->
        let rec loop (total: int) : Async<unit> =
            async {
                let! job = inbox.Receive()
                match job with
                | Work n ->
                    let! part = Async.InArena(perMessage, handle n)
                    return! loop (total + part)
                | Describe(n, reply) ->
                    let numbers = async {
                        do! Async.Sleep 1
                        let parts = [ for i in 1 .. n -> string i ]
                        return String.concat "," parts }
                    let! text = Async.InArena(perMessage, numbers)
                    reply.Reply text
                    return! loop total
                | Total reply ->
                    reply.Reply total
                    return! loop total
            }
        loop 0)
```

Результат следует `arena { }`Правило: число, структура чисел или строка (выкопирована).

Здесь агент оставил 1,1 КБ за сообщением вместо 3,1 КБ: список и его закрытие вышли на арену, и осталось собственное произведение агента для каждого сообщения, `Receive` Нет мусоросборщика, поэтому агент, написанный таким образом, все еще растет на столько за сообщение, как и любой другой.
`async` Код выполняется в каждом `let!`Для тех, кто работает долго, используйте `StartScoped` (ниже).

Подробности:

- Некоторые вещи сделаны за пределами арены специально, потому что они могут пережить сообщение:
  За каждым ожиданием стоят предметы, за каждым ожиданием — таймер. `Sleep`, узлы очереди агента, а также сообщение и
  канал ответов `PostAndReply` Делает.
- Строка ответа копируется туда, где началось вычисление ожидания.
- После броска ничего не освобождается, поэтому исключение остается читаемым до тех пор, пока арена не будет сброшена.
- Отмена приводит к `finally` Затем он освобождает область.

<a id="mailboxprocessorstartscoped"></a>
### MailboxProcessor.StartScoped

`MailboxProcessor.StartScoped(frame, handler)` Создает агента, который не оставляет ничего позади
Для каждого сообщения цикл - это библиотечный цикл, сделанный один раз. `frame` и звонки `handler` с сообщением, так что вычисление, которое оно возвращает, и каждое закрытие для его шагов, находится на арене. Он освобождает область, когда обработчик выполняется, через его ожидания. Очередь узлов повторно используется, и так же, что цикл ждет. Состояние живет вне обработчика:

<!-- sample: sdk/test/fixtures/fsmemory/Program.fs scoped-agent -->
```fsharp no-check reason="uses the zero library: the SDK tests build and run it"
// The library runs this agent's loop: each message's handler gets a scope of
// perMessage, across its waits, and the loop makes nothing per message.
// State lives outside the handler.
let seen = ref 0

[<Safety "a message's values stay in its scope; only an int is kept">]
let startSummer () =
    MailboxProcessor<int>.StartScoped(perMessage, fun n ->
        async {
            let squares = [ for i in 1 .. n -> i * i ]
            do! Async.SwitchToThreadPool() // a wait inside the scope
            seen.Value <- seen.Value + List.sum squares % 1000
        })
```

Тысяча сообщений, каждое из которых составляет список и ждет один раз, оставляют 0 байтов позади. Это сторона агента. Остаются две другие расходы:

- **Само сообщение** Он сделан тем, кто его публикует, обычно вне любой арены.
  `[<Struct>]` профсоюз копируется в очередь и ничего не стоит. Обычный профсоюзный случай, такой как
  `Add 5`, запись или строка - это объект, 24 байта или более за сообщение, никогда не освобождаемый.
  Типы сообщений `[<Struct>]` Агент, который работает долго.
- **Что делает хозяин за пределами арены**: `Async.Sleep`Таймер, или сообщение и канал
  из одного `PostAndReply`который выделяется на вызов.

Бросок, который обработчик не ловит, завершает программу, и отмена токена агента останавливает его.

<a id="rules-for-both"></a>
### Правила для обоих

`InArena` и `StartScoped` Небезопасно звонить, так как `OpenObjectScope` Функция, которая вызывает
Они объясняют, почему их использование правильно. `[<Safety>]`
([Почему небезопасный звонок безопасен](write-fsharp.md#say-why-an-unsafe-call-is-safe)Кроме того,
обычное правило объема объекта ([Обычные объекты на арене](../../concepts/memory.md#ordinary-objects-in-an-arena)), не обращай внимания `Post` изнутри сферы:

- В ней содержится послание, такое как `Add 5`находится на арене, поэтому агент должен принять его до
  Область действия заканчивается: дождитесь ответа внутри области действия или отправьте сообщение снаружи.
- A `[<Struct>]` сообщение копируется, и `PostAndReply` Он выносит свое послание наружу.
- С `Arena.DebugChecks` В конце концов, `arena { }` or `InArena` Программа прекращает работу, если
  Сообщение, сделанное внутри, все еще находится в очереди агента.

<a id="where-to-go-next"></a>
## Куда пойти дальше

- [Используйте асинхронизацию и ждите](../concurrency/use-async-and-await.md) Покрывает задания, таймеры,
  каналов и отмены внизу, с F# Таблички.
- [Написать программу в F#](write-fsharp.md) покрывает остальную часть F# в нулевом режиме.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Примерами на этой странице являются тестовые проекты SDK. `sdk/test/fixtures/fsasync` (задача, асинк,
  агенты, ошибки; их `expected.txt` имеет то, что печатает и `sdk/test/fixtures/fsmemory` (Перенаправлено с
  агентов по шкале.
- `task`, `async`, `MailboxProcessor`, `Async.InArena` и `StartScoped` в `fsharp/control/`.
