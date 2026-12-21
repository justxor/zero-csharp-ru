> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/optional-libraries.md)

---
title: Optional libraries index: 6
---

<a id="optional-libraries"></a>
# Дополнительные библиотеки

Программа, которая создает ZIP, сохраняет значение между запросами, извлекает веб-страницу или запрашивает базу данных, нуждается в коде, которого нет у большинства программ. Этот код не поставляется с SDK: каждая из этих функций является отдельной. NuGet пакет, а [ноль](../../concepts/glossary.md#zero03) Библиотеку вы добавляете в проект, когда вам это нужно.

На этой странице перечислены пакеты и преподаются три из них: сжатие, кэширование и HTTP. У других есть свои страницы, связанные со столом.

<a id="add-a-package"></a>
## Добавить пакет

Добавить `PackageReference` к твоему C# or F# Используйте тот же проект. NuGet источник и версия в виде SDK; `$(ZeroSdkVersion)` Это версия SDK. Сжатие, кэширование и HTTP требуют SDK.
0.23.0 или более поздней версии.

```xml
<ItemGroup Condition="'$(ZeroTarget)' != 'dotnet'">
  <PackageReference Include="ZeroCSharp.Compression" Version="$(ZeroSdkVersion)" />
  <PackageReference Include="ZeroCSharp.MemoryCache" Version="$(ZeroSdkVersion)" />
  <PackageReference Include="ZeroCSharp.Http" Version="$(ZeroSdkVersion)" />
</ItemGroup>
```

Пакеты используют .NETПространства имен и имена классов, поэтому код - это код, который вы написали бы для .NETУсловие на `ItemGroup` Это важно только в том случае, если проект
[построенный как .NET программа](../platforms/build-for-dotnet.md)Вперед. .NETИспользуйте платформу
Типы сжатия и HTTP и ссылки `Microsoft.Extensions.Caching.Memory` для кэша.

<a id="the-packages"></a>
## Пакеты

| Пакет | Для чего это | Версия примечания | Наученный |
|---|---|---|---|
| `ZeroCSharp.Compression` | DEFLATE, gzip, zlib и классический ZIP (недоступная ссылка).`System.IO.Compression`) | SDK 0.23.0 или более поздней версии | [ниже](#compression-and-zip-files) |
| `ZeroCSharp.MemoryCache` | кэш-память с ограничениями по срокам действия и размерам (`Microsoft.Extensions.Caching.Memory`) | SDK 0.23.0 или более поздней версии | [ниже](#cache-values) |
| `ZeroCSharp.Http` | `HttpClient`, серверный читатели событий, `ClientWebSocket` | SDK 0.23.0 или более поздней версии, с банкой cookie, считывателем событий и WebSocket Клиент 0.26.0 | [ниже](#http-and-https) |
| `ZeroCSharp.HttpServer` | HTTP-сервер в стиле ASP.NET Основные минимальные API | SDK 0.24.0 или более поздней версии с файлами cookie и промежуточного ПО от 0.26.0 | [Обслуживание HTTP API](../network/serve-http.md) |
| `ZeroCSharp.Authentication` | сеансы cookie, обратные вызовы проверки токенов на предъявителя и политики маршрутов | SDK 0.26.0 или более поздней версии | [Защитить маршрут](../network/serve-http.md#protect-a-route) |
| `ZeroCSharp.Pipelines` | подмножество `System.IO.Pipelines`Оба HTTP-пакета вводят его в | Пакет сервера приносит его из SDK 0.25.0 | [Поток загрузки и ответа](../network/serve-http.md#stream-an-upload-and-response) |
| `ZeroCSharp.Data.Sqlite` | SQLite через ADO.NET (`Microsoft.Data.Sqlite`) | SDK 0.25.0 или более поздней версии | [SQLite и PostgreSQL](databases.md) |
| `ZeroCSharp.Data.PostgreSql` | PostgreSQL через ADO.NET (`Npgsql`) | SDK 0.25.0 или более поздней версии | [SQLite и PostgreSQL](databases.md) |
| `ZeroCSharp.Data` | общий `System.Data` каждый пакет базы данных приносит его в | SDK 0.25.0 или более поздней версии | [SQLite и PostgreSQL](databases.md) |
| `ZeroCSharp.Configuration` | параметры JSON, переменные среды и аргументы (`Microsoft.Extensions.Configuration`) | SDK 0.26.0 или более поздней версии | [Настройки более простых приложений](configuration.md) |
| `ZeroCSharp.Logging` | Структурированные бревна как линии JSON | SDK 0.26.0 или более поздней версии | [Написать структурированные журналы](structured-logging.md) |
| `ZeroCSharp.Script` | ZeroScriptПравила, которые работают с бюджетом топлива и явными разрешениями | Версия для SDK | [Сделать правила с ZeroScript](run-zeroscript.md) |
| `ZeroCSharp.SDL3` | SDL 3: окно, 2D-чертеж, клавиатура и мышь | | [Создайте игровое окно](../platforms/make-a-game-window.md) |
| `ZeroCSharp.Stories260K` | небольшая языковая модель и ее токенизатор, скомпилированный в программу; | | [Запуск языковой модели](../speed/run-a-language-model.md) |

Некоторые вещи не требуют пакета вообще:

- **[Zero.Размышления](use-reflection.md)** SDK 0.27.0 или более поздний.
  Позволяет с экспериментальной `ZeroReflection` собственность.
- **Сериализаторы JSON и XML** и формы типов: генераторы их источника поставляются с SDK.
  Видишь? [Сериализация JSON](../text/serialize-json.md),
  [Сериализация XML](../text/serialize-xml.md) и
  [Ходить по типу без отражения](walk-a-type-without-reflection.md).
- **Шаблоны проектов** это `dotnet new` пакет, `ZeroCSharp.Templates`
  ([Ваша первая программа](../../get-started/install-with-dotnet.md)).
- **Проверка совместимости** это .NET инструмент, `ZeroCSharp.Check`
  ([Проверьте совместимость](../../from-dotnet/check-compatibility.md)).

<a id="compression-and-zip-files"></a>
## Сжатие и ZIP файлы

Типы живут в `System.IO.Compression`.

<a id="one-stream"></a>
### Один поток

Чтобы сжать один поток, оберните записываемый поток в `GZipStream`, `ZLibStream` or
`DeflateStream` и скопировать ввод в него. Отложите обертку, чтобы написать окончательный блок.
`leaveOpen: true` когда вам все еще нужен основной поток для декомпрессии, оберните читаемый
стримить с `CompressionMode.Decompress` Прочитайте в конце, чтобы проверить трейлер.

```csharp no-sample
var packed = new MemoryStream();
using (var gzip = new GZipStream(packed, CompressionMode.Compress, true))
    gzip.Write(data);
packed.Position = 0;
var decoded = new MemoryStream();
using (var gzip = new GZipStream(packed, CompressionMode.Decompress))
    gzip.CopyTo(decoded);
```

<a id="named-files-in-a-zip"></a>
### Названы файлы в ZIP

Этот пример приводит к существующему `item.txt`, создает новый архив, затем извлекает запись в новый файл. Закрытие архива пишет каталог. Путь назначения исходит из программы, поэтому имя внутри архива не может перенаправить запись.

<!-- sample: sdk/test/fixtures/optional/Program.cs archive -->
```csharp no-check reason="Built by the optional_libraries SDK test with the NuGet packages"
using (var file = ZipFile.Open("test.zip", ZipArchiveMode.Create))
    file.CreateEntryFromFile("item.txt", "item");
using (var file = ZipFile.OpenRead("test.zip"))
    file.GetEntry("item").ExtractToFile("copy.txt");
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/optionalfs/Program.fs archive -->
```fsharp no-check reason="Built by the optional_libraries SDK test with the NuGet packages"
do
    use file = ZipFile.Open("test.zip", ZipArchiveMode.Create)
    file.CreateEntryFromFile("item.txt", "item") |> ignore
do
    use file = ZipFile.OpenRead("test.zip")
    file.GetEntry("item").ExtractToFile("copy.txt")
```

`copy.txt` В итоге получается содержимое `item.txt`.

Использовать `ZipArchive` Для потоков. Откройте каждый вход `Open()` И дописывайте его, прежде чем создавать следующий.

- Создание работ на потоке только вперед. Чтение нуждается в поиске потока, такого как
  `MemoryStream` or `FileStream`.
- Ограничьте количество декомпрессированных байтов, которые вы принимаете от ненадежного ввода.
- Классические однодисковые ZIP, UTF-8 названия, сохраненные и спущенные записи работают.
- Обновление, шифрование и ZIP64 не поддерживаются.

<a id="cache-values"></a>
## Значения кэша

Сервер, который вычисляет один и тот же ответ для многих запросов, может хранить его некоторое время. `Microsoft.Extensions.Caching.Memory`Эта запись истекает через две минуты после ее последнего попадания или через десять минут после введения, в зависимости от того, что наступит раньше.

<!-- sample: sdk/test/fixtures/optional/Program.cs cache -->
```csharp no-check reason="Built by the optional_libraries SDK test with the NuGet packages"
using var cache = new MemoryCache(new MemoryCacheOptions());
var options = new MemoryCacheEntryOptions()
    .SetAbsoluteExpiration(TimeSpan.FromMinutes(10))
    .SetSlidingExpiration(TimeSpan.FromMinutes(2));
cache.Set("answer", 42, options);
int answer = cache.Get<int>("answer");
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/optionalfs/Program.fs cache -->
```fsharp no-check reason="Built by the optional_libraries SDK test with the NuGet packages"
use cache = new MemoryCache(MemoryCacheOptions())
let options =
    MemoryCacheEntryOptions()
        .SetAbsoluteExpiration(TimeSpan.FromMinutes(10.0))
        .SetSlidingExpiration(TimeSpan.FromMinutes(2.0))
cache.Set("answer", 42, options) |> ignore
let answer = cache.Get<int>("answer")
```

`answer` 42 года.

| To | Использовать |
|---|---|
| Сказать кэшированный нуль из промаха | `TryGetValue` |
| Вычислить значение на промах | `GetOrCreate`или `GetOrCreateAsync` Для возвращающей задачи фабрики |
| размер кэша | `SizeLimit` in `MemoryCacheOptions`и размер для каждой записи в одних и тех же единицах |
| Записи выселяем сейчас | `Compact`которые выселяются по приоритету, а затем по крайней мере в последнее время |

- Параллельные промахи могут работать более чем на одной фабрике.
- Кэш проверяет истечение срока доступа.
- Ввод, превышающий лимит размера, отклоняется.
- Нет возврата выселения или изменения токенов.

Храните ключи и ценности живыми, пока кэш их держит. Удаление записи оставляет ссылку. [арена](../../concepts/glossary.md#arena) При этом объекту принадлежит его хранение.

<a id="http-and-https"></a>
## HTTP и HTTPS

По поступающим запросам см. [Обслуживание HTTP API](../network/serve-http.md).

импорт `System.Net.Http`Поставить ускользнувший абсолютный HTTP или HTTPS URL в `url`. `TrySend`, которая существует только здесь, сообщает о транспортной ошибке как о значении, а не о броске.Успешная отправка может по-прежнему производить статус ошибки HTTP, такой как 404:

<!-- sample: sdk/test/fixtures/http/Program.cs http -->
```csharp no-check reason="Built by the optional_libraries SDK test with the NuGet packages"
using var client = new HttpClient();
using var request = new HttpRequestMessage(HttpMethod.Get, url);
if (client.TrySend(request, out var reply, out string error))
{
    if (reply.IsSuccessStatusCode)
        Console.WriteLine(reply.Content.ReadAsString());
    else
        Console.WriteLine((int)reply.StatusCode);
}
else
    Console.WriteLine(error);
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/optionalfs/Program.fs http -->
```fsharp no-check reason="Built by the optional_libraries SDK test with the NuGet packages"
use client = new HttpClient()
use request = new HttpRequestMessage(HttpMethod.Get, url)
match client.TrySend(request) with
| true, reply, _ when reply.IsSuccessStatusCode ->
    Console.WriteLine(reply.Content.ReadAsString())
| true, reply, _ -> Console.WriteLine(int reply.StatusCode)
| false, _, error -> Console.WriteLine(error)
```

Программа печатает тело, код состояния или причину отказа запроса.

.NETМетоды тоже работают:

- `GetAsync`, `PostAsync`, `PutAsync`, `DeleteAsync` и `SendAsync` Ответить на ответ даже
  Для 404-го.
- `GetStringAsync` и `GetByteArrayAsync` Требуется успешный статус.
- Для POST, используйте `StringContent` or `ByteArrayContent`.

On Linux, macOS, Windows Android-клиент использует TCP
[TLS 1.3](../network/use-https.md) для HTTPS. На веб-странице он использует браузер Fetch
([WebAssembly страницы](#webassembly-pages)).

- На родные цели, `HttpClient.Timeout` Дает всей просьбе один срок (100 секунд)
  Это включает в себя ожидание DNS, подключение, переговоры по TLS и буферизацию.
  Передайте токен отмены `Send` или асинхронные методы, чтобы остановить раньше.
  Отмена и тайм-аут замыкают активное соединение. Подождите задачи перед выпуском
  объем его запроса.
- На веб-странице уже отмененный токен пропускает Fetch. Как только Fetch запускается, модуль
  Остается приостановленным до тех пор, пока браузер не закончит запрос или не истечет тайм-аут.
- Нативный клиент не следует перенаправлениям или автоматически декомпрессирует ответы.
- Клиент принимает HTTP/1.1-ответы, обрамленные длиной, фрагментами или закрытой связью.
- HTTP-пакет приносит `ZeroCSharp.Pipelines`Клиент и сервер делят кусок
  Декодер, который проверяет кадрирование и выбрасывает прицепы.

<a id="keep-cookies-across-requests"></a>
### Сохраняйте файлы cookie в запросах

Включите cookies с `new SocketsHttpHandler { UseCookies = true }` и передать управляющему `HttpClient`Обработчик делится своей банкой с файлами cookie между клиентами. Используйте отдельную банку для каждого пользователя. Банку отключают по умолчанию. WebSocketустановленный `socket.Options.Cookies = handler.CookieContainer` Browser Fetch использует политику cookie браузера.

Для кросс-сайтового встраивания, установить `HttpRequestMessage.TopLevelSite` or
`ClientWebSocketOptions.TopLevelSite` Абсолютный сайт для встраивания
HTTP(S) URL. Используйте тот же сайт при хранении и отправке
[раздельный cookie](../network/serve-http.md#cookies-and-middleware).
Отказ от сайта означает запрос первой стороны. Нативный клиент сравнивает схему и точный хост, игнорируя путь и порт. У него нет общедоступной базы данных суффикса. Поддомены остаются отдельными, а файлы cookie родительского домена игнорируются. Он рассматривает запросы как подзапросы, поэтому только безопасные `SameSite=None` Cookies имеют право на разных сайтах.

<a id="stream-a-native-response"></a>
### Поток родного ответа

Для большой загрузки, используйте `await client.GetStreamAsync(url)` и читать в буфер многоразового использования. Звонок проверяет на успешный статус и возвращается, как только заголовки прибывают. Чтобы проверить статус или отправить POST, пройдите `HttpCompletionOption.ResponseHeadersRead` to `GetAsync` or
`SendAsync`Тогда позвони `await response.Content.ReadAsStreamAsync()`.

Прочитайте один блок за раз. Передайте токен отмены `ReadAsync` - связать ожидание данных. - Удалить поток или ответ, когда закончите.

- Для потоковой передачи токен отправки и тайм-аут клиента прекращают применение после заголовков.
- Чтение до конца позволяет клиенту повторно использовать здоровое соединение. Отмена ожидающего чтения
  или утилизация частично считанного тела закрывает соединение.
- По умолчанию, `GetAsync` и `SendAsync` буферизовать все тело, включая все куски.
  `MaxResponseContentBufferSize` Назначение: изначально 16 MiBЧтение потокового тела как
  Струнный или байтовый массив также использует этот предел.
- Выберите один из способов потребления тела перед открытием потока.
- WebAssembly Страницы всегда буферизируют ответы Fetch.
- Текст расшифровывается как UTF-8.

<a id="reuse-native-connections"></a>
### Использовать родные связи

Сохраняйте жизнь клиента в запросах, чтобы избежать повторения рукопожатий TCP и TLS. Каждое праздное соединение имеет свои буферы труб и состояние TLS на отдельной арене. Ответ принадлежит абоненту. [объектная область](../../concepts/glossary.md#object-scope)Удалите клиента, прежде чем выпустить область, которая им владеет.

Бассейн соответствует схеме, хосту и порту.

- Он поддерживает до четырех неработающих соединений по всему происхождению, выселяя наименее используемые в последнее время.
  Один.
- Конкурентные запросы используют отдельные соединения.
- Клиент отбрасывает соединение по ошибке кадрирования, близкой директиве, неожиданному байту
  или неудавшийся обмен. Он не автоматически воспроизводит запросы.

Чтобы разделить пул, создайте клиентов с одним и тем же. `SocketsHttpHandler` и
`disposeHandler: false`Держите куратора живым, пока все клиенты не закончат.
Обработчик закрывает неработающие соединения. Активные запросы могут закончиться, а затем закрыть свои соединения.

Настройка `PooledConnectionIdleTimeout` и `PooledConnectionLifetime` на обработчике перед первым отправлением.

| настройка | по умолчанию | Zero |
|---|---|---|
| `PooledConnectionIdleTimeout` | Одна минута | отключить повторное использование |
| `PooledConnectionLifetime` | бесконечно | отключить повторное использование |

Обработчик проверяет истечение срока действия при приеме и возврате соединений.Без дальнейших запросов неработающие розетки могут оставаться открытыми до утилизации.

<a id="read-server-sent-events"></a>
## Прочитайте события, отправленные сервером

Сервер может нажимать обновления на один длинный HTTP-ответ, поток событий, отправленных сервером. Чтобы потреблять его по мере поступления каждого обновления, импортируйте `System.Net.ServerSentEvents` и открыть поток отклика. `ZeroCSharp.Http` В пакете есть парсер. .NET 11 использовать тот же код с типами платформы. `url` в
[конечная точка событий сервера](../network/serve-http.md).

Для чтения событий требуется SDK 0.26.0 или более поздней версии.

<!-- sample: sdk/test/fixtures/sse/Program.cs sseclient -->
```csharp no-check reason="Built by the http_server SDK test with the NuGet packages"
using var client = new HttpClient();
using var stream = await client.GetStreamAsync(url);
var parser = SseParser.Create(stream);
await foreach (var item in parser.EnumerateAsync())
    Console.WriteLine(item.EventType + " " + item.Data);
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/httpserverfs/Program.fs sseclient -->
```fsharp no-check reason="Built by the http_server SDK test with the NuGet packages"
use client = new HttpClient()
use stream = client.GetStreamAsync(url).Result
let parser = SseParser.Create(stream)
for item in parser.Enumerate() do
    Console.WriteLine(item.EventType + " " + item.Data)
```

Каждая пустая строка завершает событие, если у нее есть хотя бы одна строка. `data` поле.

- Парсер соединяет линии данных с LF, игнорирует комментарии и пропускает незавершенное событие в EOF.
- Тип события по умолчанию является `message`.
- Линия или объединенные данные одного события могут занимать до 16 MiB UTF-8.
- Чтобы декодировать данные напрямую, пропустите `SseItemParser<T>` to `SseParser.Create`Его байт
  Пролет действителен только во время обратного вызова.

Перечислите один раз. Для долгого кормления держите парсер и числитель в зоне соединения. Откройте свежий [объектная область](../../concepts/glossary.md#object-scope) вокруг каждого `MoveNext` и работы, которые используют `Current` Чтобы можно было выпустить строки события, а Синк читал, оставьте в живых прицел, пока не выйдете. `MoveNextAsync` Покончить и передать токен `EnumerateAsync` - отменить праздное ожидание. - Установить поток на выходе.

Ваша программа решает, когда подключиться.Читать далее `parser.ReconnectionInterval` для последней действительной задержки повторного использования и отправки непустого `parser.LastEventId` В следующей просьбе `Last-Event-ID` Сервер решает, какие события воспроизвести.

<a id="connect-to-a-websocket"></a>
## Подключение к a WebSocket

A WebSocket - держит одно соединение открытым, чтобы обе стороны могли отправлять сообщения в любое время. `ClientWebSocket` из `System.Net.WebSockets`- Вон там. WebSocket Клиенту требуется SDK 0.26.0 или более поздней версии.

Перейдите по абсолютному ускользающему URL, например `ws://127.0.0.1:5080/ws` as `url` in C# or `endpoint` in F#Этот пример говорит о
[маршрут эхо](../network/serve-http.md#exchange-websocket-messages)Собирает максимум 128
байты перед декодированием текста, чтобы символ UTF-8 мог охватывать прочитанные тексты. `System.Text` для
`Encoding` in C#.

<!-- sample: sdk/test/fixtures/websocket/Program.cs wsclient -->
```csharp no-check reason="Built by the http_server SDK test with the NuGet packages"
using var socket = new ClientWebSocket();
socket.Options.AddSubProtocol("echo.v2");
socket.Options.AddSubProtocol("echo.v1");
await socket.ConnectAsync(url);
if (socket.SubProtocol == null)
    throw new Exception("No echo protocol selected.");
byte[] message = Encoding.UTF8.GetBytes("hello");
await socket.SendAsync(message, WebSocketMessageType.Text, true);
var buffer = new byte[128];
int used = 0;
while (true)
{
    var part = await socket.ReceiveAsync(buffer.AsMemory(used));
    if (part.MessageType != WebSocketMessageType.Text)
        throw new Exception("Expected a text reply.");
    used += part.Count;
    if (part.EndOfMessage) break;
    if (used == buffer.Length) throw new Exception("Reply too long.");
}
string reply = Encoding.UTF8.GetString(buffer.AsSpan(0, used));
await socket.CloseAsync(WebSocketCloseStatus.NormalClosure, "bye");
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/httpserverfs/Program.fs wsclient -->
```fsharp no-check reason="Built by the http_server SDK test with the NuGet packages"
use socket = new ClientWebSocket()
socket.Options.AddSubProtocol("echo.v2")
socket.Options.AddSubProtocol("echo.v1")
socket.ConnectAsync(endpoint).Wait()
if socket.SubProtocol = null then failwith "No echo protocol selected."
let message = Text.Encoding.UTF8.GetBytes("hello")
socket.SendAsync(ReadOnlyMemory<byte>(message),
                 WebSocketMessageType.Text, true).GetAwaiter().GetResult()
let buffer = Array.zeroCreate<byte> 128
let mutable used = 0
let mutable reading = true
while reading do
    let part = socket.ReceiveAsync(Memory<byte>(buffer).Slice(used)).Result
    if part.MessageType <> WebSocketMessageType.Text then
        failwith "Expected a text reply."
    used <- used + part.Count
    reading <- not part.EndOfMessage
    if reading && used = buffer.Length then failwith "Reply too long."
let reply = Text.Encoding.UTF8.GetString(buffer, 0, used)
socket.CloseAsync(WebSocketCloseStatus.NormalClosure, "bye").Wait()
```

Использовать `wss://` для [TLS 1.3](../network/use-https.md)Клиент проверяет цепочку сертификатов и имя хоста. .NET Создайте клиент платформы и передайте `Uri` и отмену токена на `ConnectAsync`.

- Поддерживает обновления HTTP/1.1, текстовые и двоичные сообщения, фрагментацию и пинг/понг.
- Он не следует за перенаправлениями или сжатием переговоров.
- Клиент открывает выделенное соединение для каждого WebSocketНе заимствует праздности
  соединение с `HttpClient`.

<a id="subprotocols"></a>
### Подпротоколы

Звони. `Options.AddSubProtocol` в порядке предпочтения перед подключением. Пример предлагает две версии. Связанный сервер эхо выбирает `echo.v1`Проверь. `socket.SubProtocol` перед отправкой сообщений, относящихся к конкретному протоколу.

- Каждое имя должно быть одним HTTP-токеном.
- Клиент сравнивает имена без учета случая ASCII, в том числе при проверке на наличие
  дубликаты.
- Если сервер ничего не выбирает, соединение открывается с помощью `SubProtocol` устанавливать `null`.
- Пустая, повторяющаяся или непредложенная подборка не дает рукопожатия.

<a id="sending-receiving-and-closing"></a>
### Отправка, получение и закрытие

- Получатель может ждать, пока идет отправка.
- Держите буфер живым и нетронутым до окончания его работы.
- Поставка токена отмены, чтобы связать ожидание. Отмена активной биржи прерывает
  розетка.
- Если вы получаете отчеты `WebSocketMessageType.Close`- Проверь. `CloseStatus` и ответить на него
  `CloseOutputAsync`.
- Удалите клиента до окончания его распределения.
- Создайте нового клиента для переподключения.

<a id="webassembly-pages"></a>
## WebAssembly страницы

`HttpClient` Также работает в программе, которая работает на веб-странице, а
[модуль страницы](../../concepts/glossary.md#page-module)Там он посылает запросы с
Браузерный набор. `ZeroTarget` to `wasm` и `ZeroWasmModule` to `page` в проекте. Пакет снабжения `zero-http.js` В сценарии модуля загрузите приложение с включенным импортом Fetch.

```javascript
import { load } from './zero-dom.js';
import { http } from './zero-http.js';
await load('./app.wasm', { http });
```

Страница также принимает корневой URL, такой как `/api/items`.Применяются правила браузера для истоков, учетных данных и заголовков. Тайм-аут охватывает весь Fetch.

- Используйте браузер с WebAssembly JavaScript Обещаем интеграцию
  ([ДСИ](../../concepts/glossary.md#jspi)Приведите паузу в этом модуле, пока страница остается
  отзывчивый.
- Звонки в модуль выполняются по одному за раз, и его задачи HTTP завершены при выполнении.
  резюме.
- A [Вази](../../concepts/glossary.md#wasi) Командование не имеет импорта приманки.
  кэширование работы в WASI, с доступом к файлам, ограниченным каталогами грантов хоста.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой, с клоном хранилища.

- `sdk/pack.sh` SDK и библиотеки в `sdk/feed/`Используйте эту папку как NuGet
  Источник, чтобы попробовать местное строительство.
- Репозиторий [Доказывает размер проверки](../errors/prove-with-contracts.md#prove-the-optional-libraries-size-checks)
  Используется для ZIP-записей, записей кэша и HTTP-кусков с DotNetProve.
