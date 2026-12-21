> Машинный перевод · [Оригинал](../../../../docs/how-to/network/use-the-network.md)

---
title: Use the network index: 1
---

<a id="use-the-network"></a>
# Используйте сеть

Клиент отправляет 100 байт. Как вы можете сказать, что все 100 прибыли? **Эхо-сервер**Он отправляет назад байты, которые он читает, чтобы каждый клиент мог сравнить ответ с оригиналом. Мы запустим оба конца на одной машине.

TCP-соединение обеспечивает поток байтов. Прочтение может дать вам первые 40, в то время как остальные 60 все еще находятся на пути. Если сервер ждет одного медленного клиента, что происходит с другими?

Дать каждому соединению [волокно](../concurrency/use-fibers.md)Функция, которая может приостановиться и возобновиться. `Fiber.Spawn` Подготовьте. `Fiber.Run` Когда розетка, считываемая в одном волокне, должна ждать, другие получают поворот. Снаружи волокна то же самое чтение может блокировать нить.

Типы являются .NETСобственные: `IPAddress`, `IPEndPoint`, `Dns`, `Socket`, `TcpListener`,
`TcpClient`, `UdpClient` и `NetworkStream`, от `System.Net` и `System.Net.Sockets`Код
Здесь написано против них, каждый звонок ожидания также имеет свой `async` близнец, который не стоит волокон вообще (см. [Методы асинхронизации](#async-methods)), и эти два способа смешиваются.

Сокеты работают на Linux, macOS, Windows, Android и симулятор iOS; [пределы](#limits) Эта страница охватывает необработанные разъемы TCP и UDP. Для HTTP-сервера см.
[Обслуживание HTTP API](serve-http.md)Для HTTP-клиента см.
[HTTP и HTTPS](../libraries/optional-libraries.md#http-and-https).

<a id="a-server"></a>

<a id="an-echo-server-and-its-clients"></a>
## Эхо-сервер и его клиенты

Эта программа запускает сервер, который отправляет обратно все, что отправляет каждый клиент, и несколько клиентов, которые каждый отправляет 100 байтов и проверяют, что возвращается.
(127.0.0.1), поэтому не нуждается в сети. Сервер и клиенты разделяют один встречный объект:

<!-- sample: samples/Network.cs echo-state -->
```csharp
public sealed class Echo
{
    public required TcpListener Listener;
    public int Port;
    public int Clients;     // how many connections the server takes
    public int Served;
    public int Correct;     // clients whose echo came back right
}
```

Каждое соединение работает с оптоволокном `Serve`Он читает то, что клиент отправляет, и записывает его через `NetworkStream`, a `Stream` Как и любой другой (см.)
[Используйте потоки](../system/use-streams.md)):

<!-- sample: samples/Network.cs serve -->
```csharp
// Each connection gets a fiber: it reads what the client sends and
// writes it back, until the client shuts its sending down.
static void Serve(TcpClient client)
{
    using NetworkStream stream = client.GetStream();
    Span<byte> buffer = stackalloc byte[512];
    int n;
    while ((n = stream.Read(buffer)) > 0)
        stream.Write(buffer.Slice(0, n));
}
```

`Read` возвращает 0, когда другой конец отключает
(`Shutdown(SocketShutdown.Send)`) или замыкает соединение, что завершает цикл.

Основная программа запускает одно волокно, которое принимает соединения, одно волокно на клиента, а затем
`Fiber.Run`В ней, `small` Это верно для машин с небольшими волоконными стеками, где образец
3 клиента вместо 20, и `Same` Сравнение двух байтовых пролетов:

<!-- sample: samples/Network.cs echo -->
```csharp
// A server fiber accepts connections and gives each a fiber; client
// fibers connect, send, and read the echo. Every call that waits
// lets the other fibers run.
var echo = new Echo
{
    Listener = new TcpListener(IPAddress.Loopback, 0), // any free port
    Clients = small ? 3 : 20,
};
echo.Listener.Start();
echo.Port = ((IPEndPoint)echo.Listener.LocalEndpoint).Port;
Fiber.Spawn(echo, static e =>
{
    while (e.Served < e.Clients)
    {
        // A failure (too many sockets open, say) waits and tries
        // again, rather than ending the program.
        if (!e.Listener.TryAcceptTcpClient(out TcpClient? client, out _))
        {
            Fiber.Sleep(10);
            continue;
        }
        e.Served++;
        Fiber.Spawn(client, static c => Serve(c));
    }
});
for (int id = 0; id < echo.Clients; id++)
    Fiber.Spawn((echo, id), static s =>
    {
        using var client = new TcpClient();
        client.Connect(IPAddress.Loopback, s.echo.Port);
        NetworkStream stream = client.GetStream();
        Span<byte> message = stackalloc byte[100];
        message.Fill((byte)s.id);
        stream.Write(message);
        client.Client!.Shutdown(SocketShutdown.Send);
        Span<byte> back = stackalloc byte[100];
        stream.ReadExactly(back);
        if (Same(back, message) && stream.Read(back) == 0)
            s.echo.Correct++;
    });
Fiber.Run();
echo.Listener.Stop();
```

Когда `Fiber.Run` Возвращается, каждое волокно заканчивается: `echo.Served` и `echo.Correct` равные обе равные
`echo.Clients`Каждый клиент получил свои 100 байтов назад. Образец проверяет оба.
Пробежал по одной нитке:

```text
             time ->
 accepting   Accept ... waits ... Accept ... waits ... Accept
 client 0        Connect Write Shutdown ReadExactly ... waits ... done
 serving 0                  Read Write Read ... waits ... Read = 0, done
 client 1            Connect Write ... (and so on)

 whenever one fiber waits for its socket, the next one in line runs
```

Что нужно знать об этом примере:

- **Порт 0** позволяет системе выбрать свободный порт; `LocalEndpoint` Он говорит, какой из них выбрал.
- **`Spawn` принимает состояние волокна** (здесь) `echo`, `client` или трость `(echo, id)`) и а)
  `static` Лямбда, значит, лямбда ничего не захватывает.
- **Большой `Write` И ждет тоже.** A `Write` больше, чем буферы системы, ждет другой
  В конце читать, а остальные волокна работают между тем. Образец также посылает 2 МБ из одного волокна
  Другой читает эхо на той же связи.

<a id="timeouts"></a>
## Тайм-ауты

Один из пэров, который молчит, заставит читателя ждать вечно. `ReadTimeout` и
`WriteTimeout` на `NetworkStream` Установите, сколько времени в миллисекундах ждет звонок.
`ReceiveTimeout` и `SendTimeout` То же самое сделать на a `Socket` or `TcpClient`.

<!-- sample: samples/Network.cs timeouts -->
```csharp
// A read that waits longer than ReadTimeout returns 0, with Error
// TimedOut. The connection stays open, and the next read goes on.
var timed = new TcpListener(IPAddress.Loopback, 0);
timed.Start();
using var silent = new TcpClient();
silent.Connect(IPAddress.Loopback, ((IPEndPoint)timed.LocalEndpoint).Port);
using TcpClient other = timed.AcceptTcpClient();
NetworkStream patient = silent.GetStream();
patient.ReadTimeout = 50; // milliseconds
Span<byte> one = stackalloc byte[1];
int got = patient.Read(one);
// got is 0, and patient.Error is SocketError.TimedOut
```

Сроки `Read` Отдачи 0 и наборы `Error`И оставляет связь такой, какой она была: следующая
`Read` В волокне другие волокна работают во время ожидания; снаружи нити
Подождет.

| Позвоните в "Таймс" | Что ты получаешь |
|---|---|
| `NetworkStream.Read` | 0, и `Error` is `TimedOut`Поток остается пригодным для использования. |
| `NetworkStream.Write` | `Error` is `TimedOut`И каждый раз, когда он пишет, он пишет: .NET's `Write` бросать `IOException`. |
| `Socket.Receive` / `Send` с `out SocketError` | `TimedOut` в `out` ценность. `Send` Сколько байтов было потрачено до того, как он сдался? |
| `Socket.Receive` / `Send` без него | a `SocketException`как в .NET |
| соединить | не имеет своего собственного времени, как в .NETДать `ConnectAsync` a `CancellationToken` |

A `Write` Другой конец не мог сказать, где начинаются байты следующей записи, поэтому поток больше ничего не посылает и сохраняет. `Error` at
`TimedOut`.

<a id="when-something-goes-wrong"></a>
## Когда что-то идет не так

В нулевой программе a `throw` Завершает программу, если
[`Catch.Run`](../../concepts/glossary.md#catch.run)Замена этой библиотеки
`try`/`catch`Сервер не может позволить перезагрузке одного клиента закончиться другим
Сбои, которые являются частью нормальной сетевой жизни, возвращаются в качестве ценностей, и ничто из того, что делает клиент, не может закончить сервер.

<a id="a-broken-connection-ends-only-its-own-stream"></a>
### Разрыв соединения заканчивается только собственным потоком

Когда другой конец сбрасывает соединение, или гнездо закрывается под ним,
`NetworkStream.Read` возвращает 0, как в конце потока, и `Write` падает, что это
Дано. `NetworkStream.Error` Фиброволокно соединения заканчивает цикл, а остальные продолжают. Клиент, который закрывается грубо, выглядит так:

<!-- sample: samples/Network.cs reset -->
```csharp
// Closing with LingerOption(true, 0), or with data still unread,
// resets the connection: the other end's Read returns 0, with
// Error ConnectionReset.
var rude = new TcpClient();
rude.Connect(IPAddress.Loopback, f.Port);
rude.GetStream().Write("x"u8);
Span<byte> peek = stackalloc byte[1];
rude.Client!.Receive(peek, SocketFlags.Peek); // the greeting: left unread
rude.Client!.LingerState = new LingerOption(true, 0);
rude.Dispose();
```

| `NetworkStream.Error` | значение |
|---|---|
| `Success` | Второй конец закончился нормально. |
| `ConnectionReset`, `ConnectionAborted` | Связь разорвалась |
| `OperationAborted` | Сокет был закрыт во время использования |
| `TimedOut` | Для этого у него закончился тайм-аут (см. [Тайм-ауты](#timeouts)) |

<a id="methods-that-return-the-reason"></a>
### Методы, которые возвращают причину

`TryAcceptTcpClient`, `TryAccept`, `TryConnect` и `Dns.TryGetHostAddresses` Возвратить
Причина вместо окончания программы. Сервер, на котором заканчиваются розетки
(`TooManyOpenSockets`) может подождать и попробовать еще раз, как это делает эхо-сервер выше.
Не получается, потому что в порту ничего не слышно:

<!-- sample: samples/Network.cs refused -->
```csharp
// Outside a fiber a call simply waits. TryConnect says why it
// couldn't connect, rather than ending the program.
var probe = new TcpListener(IPAddress.Loopback, 0);
probe.Start();
int closedPort = ((IPEndPoint)probe.LocalEndpoint).Port;
probe.Stop(); // nothing listens there now
using var socket = new Socket(AddressFamily.InterNetwork,
    SocketType.Stream, ProtocolType.Tcp);
bool connected = socket.TryConnect(
    new IPEndPoint(IPAddress.Loopback, closedPort),
    out SocketError error);
// connected is false, and error is SocketError.ConnectionRefused
```

`Receive` и `Send` с `out SocketError` Делать то же самое на голом `Socket`Неудачный `Send`
Также возвращается, сколько байтов вышло до отказа.

<a id="methods-that-throw"></a>
### Методы, которые бросают

Методы без a `Try` or `out SocketError` Формирование бросок на неудачу, а `SocketException` как бы .NETЭто покрывает `Connect`, `AcceptTcpClient`, `Dns.GetHostAddresses` и
`IPAddress.Parse`Используйте их там, где сбой является ошибкой, а не сетевым событием или внутри сети.
`Catch.Run`Там бросок возвращается как значение, а розетка обратного вызова открывается и уходит.
Открытый закрыт:

<!-- sample: samples/Network.cs catch -->
```csharp
// Connect throws a SocketException where TryConnect returns false.
// Catch.Run gets it back, and closes the socket the callback opened
// and left open.
Socket? attempt = null;
Exception? thrown = Catch.Run(() =>
{
    attempt = new Socket(AddressFamily.InterNetwork,
        SocketType.Stream, ProtocolType.Tcp);
    attempt.Connect(new IPEndPoint(IPAddress.Loopback, closedPort));
});
// thrown is a SocketException, and attempt.Handle is -1
```

<a id="one-catchrun-per-connection"></a>
### One Catch.Run для подключения

Ваш собственный код, который обслуживает соединение, может также подаваться по запросу, который он не может понять. У каждого волокна есть своя собственная стопка, и `throw` Возвращается только в `Catch.Run` на той же стеке. `Catch.Run` вокруг `Fiber.Run()` находится на основном стеке, поэтому ничего не ловит брошенное внутрь волокна:

```text
 Catch.Run(() => Fiber.Run())         Catch.Run inside each fiber

 main stack     fiber's stack         main stack     fiber's stack
 Catch.Run                            Fiber.Run      Catch.Run   <-+
 Fiber.Run      Serve                                Serve         |
                throw  -> nothing                    throw  -------+
                          here: the                  this connection
                          program ends               ends, the rest go on
```

Так что дайте каждому соединению волокно a `Catch.Run` Собственные:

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

В выборке три клиента подключаются к серверу, который работает. `ServeGuarded` Для каждого, кто посылает `!` Он видит, что его связь закрыта, и ничто не отголоски, а два других получают свое эхо. [Восстановление от ошибок](../errors/recover-from-errors.md) объяснять `Catch.Run` Полностью.

<a id="closing-a-socket-to-give-up-on-it"></a>
### Закрыть розетку, чтобы отказаться от нее

Закрытие розетки из другого волокна или другой нити, будит ожидающий звонок. `OperationAborted`или его поток `Read` Официант никогда не видит данные другого соединения, даже когда система передает номер закрытой розетки новой розетке.

<a id="what-still-ends-the-program"></a>
### Чем заканчивается программа

- A `throw` вне любого `Catch.Run`И это приводит к тому, что каждая клетчатка заканчивается ею.
- Такие ошибки, как индекс вне диапазона.

Чтобы выжить, запустите программу под тем, что перезапускает ее, например, под политикой перезапуска контейнера.

Запись на соединение, которое закрыл другой конец, возвращает ошибку. На Unix она не поднимает сигнал SIGPIPE, который в противном случае положил бы конец программе.

<a id="udp"></a>
## UDP

`UdpClient` Отправляет и принимает дейтаграммы. `Receive` В пролет ничего не выделяет и говорит
Откуда взялась датаграмма. Вот одно волокно `ping` И еще один посылает его обратно:

<!-- sample: samples/Network.cs udp -->
```csharp
// UDP: a datagram there and back, between two fibers.
var udp = new Datagrams
{
    Server = new UdpClient(new IPEndPoint(IPAddress.Loopback, 0)),
    Client = new UdpClient(),
};
udp.Port = ((IPEndPoint)udp.Server.Client!.LocalEndPoint!).Port;
Fiber.Spawn(udp, static u =>
{
    Span<byte> datagram = stackalloc byte[64];
    int n = u.Server.Receive(datagram, out IPEndPoint from);
    u.Server.Send(datagram.Slice(0, n), from);
});
Fiber.Spawn(udp, static u =>
{
    u.Client.Send("ping"u8, new IPEndPoint(IPAddress.Loopback, u.Port));
    IPEndPoint? from = null;
    byte[] reply = u.Client.Receive(ref from);
    u.Echoed = Same(reply, "ping"u8) && from.Port == u.Port;
});
Fiber.Run();
```

`Datagrams` Удерживает двух клиентов, порт сервера и ответ на вопрос.

- `Receive(ref IPEndPoint)` Возвращает новый массив, как в .NETФорма пролета не выделяется.
- Датаграмма больше, чем буфер, разрезается в соответствии.

<a id="addresses"></a>
## Адреса

`IPAddress` анализирует и печатает адреса IPv4 и IPv6, а также `IPEndPoint` Парный адрес с
Порт:

<!-- sample: samples/Network.cs addresses -->
```csharp
// Addresses parse and print as in .NET; IPv6 prints in its
// shortest form.
IPAddress v4 = IPAddress.Parse("192.168.1.10");
IPAddress v6 = IPAddress.Parse("2001:0db8:0000:0000:0000:0000:0000:0001");
var endpoint = new IPEndPoint(IPAddress.IPv6Loopback, 8080);
// v6 prints as 2001:db8::1, endpoint as [::1]:8080
```

- IPv6 печатает в самой короткой форме (RFC 5952), как .NET- Правда.
- `Parse` Для IPv6 требуется четыре десятичных числа, для IPv4 - шестнадцатеричная группа. `::`, a
  IPv4 часть и цифровая `%scope`.
- Текст, который не является адресом, делает `Parse` Завершить программу, как `FormatException` - Пользуйся.
  `TryParse` на входе.
- `IPAddress.Any` и `IPAddress.Loopback` У них есть близнецы IPv6 (`IPv6Any`, `IPv6Loopback`).
  `MapToIPv6` и `MapToIPv4` Преобразуйтесь между ними.

<a id="names"></a>
## Имена

`Dns.GetHostAddresses("example.com")` Запросить у разрешителя системы ()`getaddrinfo`) для хозяина
адреса. `TryGetHostAddresses` Вернуть причину ()`HostNotFound`, `TryAgain`, `NoData`) вместо прекращения программы. `Socket.Connect(host, port)` и `new TcpClient(host, port)` Просмотрите имя и попробуйте каждый адрес по очереди.

Поиск может занять несколько секунд, и разрешитель системы не может позволить волокнам работать самостоятельно. Так что в волокне поиск работает на собственной нити, и волокно спит миллисекунду за раз, позволяя другим работать, пока не придет ответ. За пределами волокна это простой вызов.

<a id="async-methods"></a>
## Методы асинхронизации

Каждый звонок ожидания имеет свой .NET Асин Близнец:

| Тип | Методы асинхронизации |
|---|---|
| `NetworkStream` | `ReadAsync`, `WriteAsync` |
| `Socket` | `ReceiveAsync`, `SendAsync`, `AcceptAsync`, `ConnectAsync`, `ReceiveFromAsync`, `SendToAsync` |
| `TcpListener` | `AcceptTcpClientAsync` |
| `TcpClient` | `ConnectAsync` |
| `UdpClient` | `ReceiveAsync`, `SendAsync` |
| `Dns` | `GetHostAddressesAsync` |

Они берут `Memory<byte>` где блокирующие вызовы занимают промежуток, потому что метод асинхронизации не может удерживать промежуток через `await`. массив преобразуется в один, и `AsMemory` Вот вам эхо-сервер, который вы можете найти. `Serve` Опять же, как метод асинхронизации для соединения вместо волокна:

<!-- sample: samples/Network.cs async-serve -->
```csharp
// The async way: each connection is an async method rather than a
// fiber. A wait costs no fiber, so thousands of connections can wait
// at once.
static async Task ServeAsync(TcpClient client)
{
    using NetworkStream stream = client.GetStream();
    byte[] buffer = new byte[512];
    int n;
    while ((n = await stream.ReadAsync(buffer)) > 0)
        await stream.WriteAsync(buffer.AsMemory(0, n));
}
```

Выборка запускает 50 клиентов против петли принятия, которая запускает `ServeAsync` И каждый эхо возвращается.

Сколько это стоит:

- Звонок, который может закончиться сразу, не выполняется.
- Звонок, который должен ждать, не стоит волокон. Подключение к ожиданию стоит только метода асинхронизации.
  состояние, несколько сотен байт, где волокно стоит целый стек.
- Каждая сокет использует одну задачу для получения и одну для отправки.
  `ReadAsync` и `WriteAsync` Он идет, ничего не выделяет; образец проверяет это.
- Как и в .NETЖдите каждого из `ValueTask` Один раз.

<a id="cancel-and-time-out"></a>
### Отмена и тайм-аут

A `CancellationToken` Отменяет ожидание. `Socket`, `TcpListener` or `TcpClient`Отмена отменяет задачу, как в .NET, и ожидание отмененного задания завершает программу (см.
[Используйте асинхронизацию и ждите](../concurrency/use-async-and-await.md)Сервер не может себе этого позволить.
По соединению. `NetworkStream` Отменяет то, как он относится к тайм-ауту: `ReadAsync` возвращает 0 и `Error` Он говорит почему. `ReadTimeout` и `WriteTimeout` Также применяется к асинхронным звонкам, которые .NETНе надо:

<!-- sample: samples/Network.cs cancel -->
```csharp
// Canceled or timed out, NetworkStream's ReadAsync returns 0, and
// Error says why; the stream stays usable. So a timeout doesn't
// need an await of a canceled task, which would end the program.
byte[] buffer = new byte[16];
using (var cts = new CancellationTokenSource(30))
{
    int n = await a.ReadAsync(buffer, cts.Token);
    // n is 0, and a.Error is SocketError.OperationAborted
    Check("canceled read", n == 0 && a.Error == SocketError.OperationAborted);
}
a.ReadTimeout = 30; // milliseconds, for ReadAsync too
int timedOut = await a.ReadAsync(buffer);
// timedOut is 0, and a.Error is SocketError.TimedOut
```

Здесь `a` Это `NetworkStream` соединенный между собой `TcpClient`и `Check` Записи, которые содержит условие.

<a id="stop-an-accept-loop"></a>
### Остановить петлю принятия

Закрытие розетки пробуждает то, что на ней ждет:

| Ждать не дождусь | Что происходит, когда сокет закрыт |
|---|---|
| a `NetworkStream` звонить | возвращается 0, с `Error` `OperationAborted` |
| a `Socket`, `TcpListener` or `UdpClient` задача | Задание не справляется с a `SocketException` (`OperationAborted`), как в .NET |

Чтобы остановить приемную петлю без броска, остановите слушателя (или отмените его токен) и ждите принятия как простой. `Task` с `SuppressThrowing`:

<!-- sample: samples/Network.cs stop -->
```csharp
// Stopping the listener faults the accept that waits on it. Awaited
// as a plain Task with SuppressThrowing, it doesn't throw: the loop
// looks at IsCompletedSuccessfully instead.
Task<TcpClient> next = pair.AcceptTcpClientAsync();
pair.Stop();
await ((Task)next).ConfigureAwait(
    ConfigureAwaitOptions.SuppressThrowing);
bool stopped = !next.IsCompletedSuccessfully; // true
```

`pair` Это начало `TcpListener`.

<a id="async-differences-from-net"></a>
### Отличия асинхронизма от .NET

| | Здесь | .NET |
|---|---|---|
| Секунду. `ReceiveAsync` Пока кто-то ждет | Заканчивается программа: сокет принимает один прием и один посылает за раз | очередей |
| Неудача в A `Socket` | Неисправность задачи с помощью `SocketException`; ожидая, когда он бросит, что завершает программу, если только `Catch.RunAsync` В ожидании его ждет | То же самое, с `try`/`catch` |
| Неудача в A `NetworkStream` | `ReadAsync` Отдачи 0 и наборы `Error`Как `Read` делать | бросать `IOException` |
| Отмененный `Dns.GetHostAddressesAsync` | задание отменяется, а сам поиск продолжается в фоновом режиме на собственной нити | |

<a id="what-isnt-here"></a>

<a id="limits"></a>
## пределы

| Система | Сокетки |
|---|---|
| Linux, macOS, WindowsAndroid, симулятор iOS | да |
| WebAssembly | Нет: WASI Preview 1 не может открыть розетки |
| ДОС, UEFIМикроконтроллеры | no |

Программа, которая использует сокеты в системе без них, не может подключиться.

`Select` и `SocketAsyncEventArgs` здесь нет: волокна и методы асинхронизации берут свое
место.

HTTP и TLS находятся на своих страницах: [Обслуживание HTTP API](serve-http.md) Для сервера,
[HTTP и HTTPS](../libraries/optional-libraries.md#http-and-https) Для клиента и
[Используйте HTTPS](use-https.md) Для TLS над a `NetworkStream`.

<a id="how-it-works"></a>
## Как это работает

Когда вызов будет ждать, розетка и то, что она ждет (чтобы читать или писать) идут по волокну, и волокно паркуется. Операция асинхронизации идет по тому же списку, вместо волокна. Когда волокно не готово к работе, `Fiber.Run` Задать вопрос системе
(`poll`) ждать, пока розетка не будет готова, наступает самое раннее время спящего волокна, или
В то время как волокна заняты, он также проверяет розетки каждые 64 выключателя, не дожидаясь. Когда розетка операции асинхронизации готова, `Fiber.Run` завершает операцию и завершает свою задачу.

<a id="where-to-go-next"></a>
## Куда пойти дальше

- [Прогоняй зеленые нити](../concurrency/use-fibers.md) объясняет волокна.
- [Обслуживание HTTP API](serve-http.md) Показывает библиотеку HTTP-сервера.
- The [`Socket`](../../reference/socket.html) и
  [`IPAddress`](../../reference/ipaddress.html) Список литературы каждого члена.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Типы живут в `lib/Net.cs`, `lib/Sockets.cs` и `lib/SocketsAsync.cs`.
- `samples/Network.cs` Запускает каждый пример на этой странице через петлевую обратную связь; запустите его с помощью
  `./run.sh Network`.
- Библиотека вызывает розетки библиотеки C с помощью LinuxЧисла и схемы строения.
  macOSОни отличаются, и `lib/Sockets.cs` Знают оба. Windows, `win/runtime.c` Ответы на вопросы
  Те же звонки через Уинсока.
