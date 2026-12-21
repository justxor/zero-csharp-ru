> Машинный перевод · [Оригинал](../../../../docs/how-to/network/serve-http.md)

---
title: Serve an HTTP API index: 4
---

<a id="serve-an-http-api"></a>
# Обслуживание HTTP API

Тип `/hello/Ada` После адреса сервера и обратно `Hello Ada`Изменить последнее слово на `Sam` и тот же код должен приветствовать Сэма. Тебе нужно только одно правило для всех имен.

```text
Browser asks for     GET /hello/Ada
Server matches       GET /hello/{name}
Your code receives   name = Ada
Browser displays     Hello Ada
```

Правило является a **маршрут**Функция, которая создает ответ, является его
**управляющий**Мы зарегистрируем оба в небольшой родной программе с
`ZeroCSharp.HttpServer` Проверить его можно со второго терминала.

Сервер построен на базе библиотеки [Сокеты TCP](use-the-network.md) и обслуживает запросы на небольшом пуле [волокна](../../concepts/glossary.md#fiber)Вы можете разместить его на Linux, macOS и WindowsБраузер. WebAssembly Программа может
[Отправка запросов](../libraries/optional-libraries.md#http-and-https) Невозможно слушать TCP
связи.

<a id="add-the-package"></a>
## Добавить пакет

Используйте соответствующие версии SDK и сервера, начиная с 0.24.0. В проекте 0 03 добавьте следующую ссылку:

```xml
<ItemGroup Condition="'$(ZeroTarget)' != 'dotnet'">
  <PackageReference Include="ZeroCSharp.HttpServer" Version="$(ZeroSdkVersion)" />
</ItemGroup>
```

`$(ZeroSdkVersion)` Условие оставляет пакет, когда проект строит для .NET (`ZeroTarget=dotnet`).

<a id="map-a-route"></a>

<a id="a-first-server"></a>
## Первый сервер

импорт `Microsoft.AspNetCore.Builder` и `Microsoft.AspNetCore.Http`Создайте приложение и нанесите на карту каждый путь к обработчику:

<!-- sample: sdk/test/fixtures/httpserver/Program.cs server -->
```csharp no-check reason="Built by the http_server SDK test with the NuGet packages"
using var app = WebApplication.Create();
app.MapGet("/", () => "Hello!");
app.MapGet("/hello/{name}", ctx =>
    Results.Text("Hello " + ctx.Request.RouteValues["name"]));
app.MapPost("/echo", ctx => Results.Text(ctx.Request.ReadAsString()));
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/httpserverfs/Program.fs server -->
```fsharp no-check reason="Built by the http_server SDK test with the NuGet packages"
use app = WebApplication.Create()
app.MapGet("/", fun () -> "Hello!") |> ignore
app.MapGet("/hello/{name}", fun (ctx: HttpContext) ->
    Results.Text("Hello " + ctx.Request.RouteValues.["name"]))
|> ignore
```

Тогда звоните. `app.Run(5080)` После отображения маршрутов. Он слушает на порту 5080 адреса обратной связи IPv4, 127.0.0.1, пока сервер не остановится. С другого терминала:

```bash
curl http://127.0.0.1:5080/hello/Ada
```

Ответом является `Hello Ada`. `curl http://127.0.0.1:5080/` получать `Hello!`и
`curl -d hello http://127.0.0.1:5080/echo` посты `hello` в C# версия `/echo`который
Отправляет его обратно.

Попробуй `/hello/Ada/Lovelace` Следующий. `{name}` Часть обозначает один кусок пути. Дополнительный слэш начинает второй кусок, так что маршрут приветствия больше не совпадает.

Серверу нужны его маршруты и обработчики, пока он принимает запросы.

- Регистрируйтесь перед запуском сервера.
- Создайте управляющих делегатов и любое государство, которое они захватывают на хранение, которое живет до тех пор, пока вы не получите доступ к ним.
  Приложение владеет данными маршрута, адаптерами и прослушивающим сокетом.

<a id="routes"></a>
## Маршруты

`MapGet`, `MapPost`, `MapPut`, `MapPatch` и `MapDelete` Зарегистрируйте обработчика для одного метода.
`Map` Взять метод по имени, как в `app.Map("HEAD", "/", handler)`Зарегистрируйтесь.
отдельно.

Как проходит путь:

- Такой параметр, как `{name}` - один непустый сегмент.
  `ctx.Request.RouteValues["name"]`.
- Буквально такой, как `/hello/me` победа над `/hello/{name}`независимо от порядка регистрации.
- Совпадение игнорирует случай и следящую порезку.
- Сервер декодирует проценты убегающих, но уходящих `%2F` внутри сегмента дорожки.
- В запросе, `+` Это означает пространство, и последнее значение выигрывает для повторных ключей.

Что получает клиент, когда не подходит маршрут:

| Просьба | Ответ |
|---|---|
| Путь, по которому нет пути | 404 |
| известный путь с неправильным методом | 405, с одной `Allow` Для обозначения методов, которые он имеет |

Руководители получают `HttpContext`Читать ценности из `Request.Headers` и `Request.Query`и установить пользовательские заголовки на `Response.Headers`Сервер записывает тип контента, длину и заголовки соединений.

<a id="cookies-and-middleware"></a>
## Cookies и промежуточное ПО

Для файлов cookie и промежуточного программного обеспечения, используйте `ZeroCSharp.HttpServer` 0.26.0 или более поздней версии.

Встроенный виджет может сохранять различную тему для каждого сайта, который встраивает его. Установите раздельный файл cookie (CHIPS), когда пользователь выбирает тему. Браузер сохраняет разделы отдельно. Отображайте этот пример по HTTPS через доверенный терминатор TLS. Нативный сервер сам говорит по простому HTTP.

<!-- sample: sdk/test/fixtures/httpserver/Cookies.cs cookie -->
```csharp no-check reason="Built by the http_server SDK test with the NuGet packages"
app.Use((ctx, next) =>
{
    ctx.Response.Headers["X-Example"] = "theme";
    return next(ctx);
});
app.MapPost("/theme", ctx =>
{
    var options = new CookieOptions
    {
        Secure = true, HttpOnly = true,
        SameSite = SameSiteMode.None, Partitioned = true
    };
    ctx.Response.Cookies.Append("__Host-theme", "dark", options);
    return Results.NoContent();
});
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/httpserverfs/Program.fs cookie -->
```fsharp no-check reason="Built by the http_server SDK test with the NuGet packages"
app.Use(fun (ctx: HttpContext) (next: RequestDelegate) ->
    ctx.Response.Headers.["X-Example"] <- "theme"
    next.Invoke(ctx))
|> ignore
app.MapPost("/theme", fun (ctx: HttpContext) ->
    let options = CookieOptions(Secure = true, HttpOnly = true,
                                SameSite = SameSiteMode.None,
                                Partitioned = true)
    ctx.Response.Cookies.Append("__Host-theme", "dark", options)
    Results.NoContent())
|> ignore
```

Прочитайте значение с `ctx.Request.Cookies["__Host-theme"]`Недостающее значение возвращает нуль, чтобы удалить его вызов `ctx.Response.Cookies.Delete` с одинаковым именем и опциями. Каждый файл cookie получает свой собственный `Set-Cookie` Установите cookie перед началом ответа, в том числе перед WebSocket Обновление или первое событие в потоке.

Использовать `SameSiteMode.Lax` or `Strict` Для одноместных функций. Встроения на перекрестном участке нужны `None` и `Secure`Сервер требует `Secure` для обоих
`SameSite=None` и `Partitioned`- Вон там. `__Host-` Префикс также требует
`Path=/` И никакого домена. `__Http-` и `__Host-Http-` Префиксы требуют
`HttpOnly` и `Secure`Ценность cookie исходит от клиента.
перед использованием для принятия решения о разрешении.

Регистрировать промежуточное ПО с помощью `app.Use` перед запуском сервера первый обратный вызов окружает второй. `await next(ctx)` один раз продолжить или установить `ctx.Response.StatusCode`необязательно звонить `Response.WriteAsync`, и вернуться к остановке. Маршрут и его параметры выбираются до запуска промежуточного ПО. Прикрепить принадлежащие приложениям метаданные с помощью `.WithMetadata(marker)` И читать его вместе с
`ctx.GetEndpoint()?.Metadata.GetMetadata<MyMarker>()`Непревзойденные запросы
все еще проходите через промежуточное ПО и не имеет выбранной конечной точки. `next` Если ответ был получен, то куратор, возможно, уже отправил ответ.

<a id="protect-a-route"></a>
## Защитить маршрут

С SDK 0.26.0 или более поздней версией, ссылка `ZeroCSharp.Authentication` из NuGet в той же версии, что и SDK. Включает в себя зависимость от сервера. Импорт
`Microsoft.AspNetCore.Authentication` и `System.Security.Claims`.

Маршрут отчетов ниже требует как роли администратора, так и претензии арендатора. Маршрут профиля принимает любого зарегистрированного пользователя. Регистрация аутентификации перед авторизацией, чтобы политика видела текущего пользователя.

<!-- sample: sdk/test/fixtures/authentication/Program.cs protect -->
```csharp no-check reason="Built by the authentication SDK test"
app.UseAuthentication(sessions, validate);
app.UseAuthorization();
app.MapGet("/me", ctx => ctx.User.Identity.Name).RequireAuthorization();
app.MapGet("/reports", () => "reports").RequireRole("Admin")
    .RequireAuthorization(user => user.HasClaim("tenant", "one"));
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/authenticationfs/Program.fs protect -->
```fsharp no-check reason="Built by the authentication SDK test"
app.UseAuthentication(sessions, validate) |> ignore
app.UseAuthorization() |> ignore
app.MapGet("/me", fun (ctx: HttpContext) -> ctx.User.Identity.Name)
    .RequireAuthorization() |> ignore
app.MapGet("/reports", fun () -> "reports").RequireRole("Admin")
    .RequireAuthorization(fun (user: ClaimsPrincipal) ->
        user.HasClaim("tenant", "one")) |> ignore
```

создавать `sessions` с `new CookieSessions("https://app.example", resolve)`Приложение предлагает два обратного вызова. `resolve` Идентификатор пользователя по стабильному предмету по каждому запросу. `validate` Проверяет токен на предъявителя. Каждый возвращает `ClaimsPrincipal` с а `ClaimsIdentity` чей тип аутентификации является непустым или нулевым при отказе. `ClaimTypes.Name` и
`ClaimTypes.Role` для имен и ролей. Явный заголовок авторизации
имеет преимущество перед файлами cookie, даже если токен не валидируется.

Для сеансов cookie держите HTTP-слушателя за доверенным прокси HTTPS, который пересылает оригинальный заголовок Origin. Используйте точное общедоступное HTTPS-происхождение без пути. Запросы cookie, кроме GET, HEAD и OPTIONS, требуют этого происхождения, как и WebSocket Сохраняйте безопасные методы только для чтения.

После проверки учетных данных в POST одного происхождения, позвоните
`await ctx.SignInAsync(subject)` Перед тем, как написать ответ, используйте стабильную
Идентификатор от 1 до 128 единиц UTF-16. Если все 64 слота заняты и у абонента нет сеанса для вращения, вызов возвращается ложным. Обработка этого дела с помощью 503. Браузер получает непрозрачный Secure, HttpOnly, SameSiteСтрогий файл cookie. Сессии истекают через 30 минут по умолчанию или при перезапуске. Вы можете установить
`capacity` и `lifetimeSeconds` в конструкторе. В одном и том же происхождении
POST Call (Пост-звонок) `await ctx.SignOutAsync()` отменить сессию.

Маршруты общественные до тех пор, пока не будут защищены. `AllowAnonymous()` Недостающие учетные данные дают 401, а несостоявшаяся политика дает 403. WebSockets проверка происходит один раз, по запросу входа. Перепроверка разрешений в обработчике, если доступ может измениться во время потока.

<a id="read-and-return-json"></a>
## Читать и возвращать Дж.

Для C#Объявить класс `Item` с целым числом `Count` собственности и частичной `AppJson` Класс, полученный из `JsonSerializerContext`Марк `AppJson` с `[JsonSerializable(typeof(Item))]` из `System.Text.Json.Serialization`Передайте полученные метаданные в обе операции:

<!-- sample: sdk/test/fixtures/httpserver/Program.cs json -->
```csharp no-check reason="Built by the http_server SDK test with the NuGet packages"
app.MapPost("/items", ctx =>
{
    Item item = ctx.Request.ReadFromJson(AppJson.Default.Item);
    item.Count++;
    return Results.Json(item, AppJson.Default.Item, statusCode: 201);
});
```

Опубликовать `{"Count":1}` to `/items` возврат `{"Count":2}` Недействительный Джейсон получает 400.

Другие ответы обработчик может вернуть:

| Результат | Ответить |
|---|---|
| `Results.Text(text)` | текст |
| `Results.Bytes(bytes)` | байты |
| `Results.Json(value, typeInfo)` | Дж., как выше |
| `Results.NoContent()` | Нет тела |
| `Results.StatusCode(code)` | Нет тела, с таким статусом. |

<a id="stream-an-upload-and-response"></a>
## Поток загрузки и ответа

По умолчанию сервер считывает весь орган запроса, прежде чем он позвонит обработчику. Чтобы начать обработку загрузки, прежде чем она все прибыла, включить `StreamRequestBodies` Перед запуском сервера, это относится к каждому маршруту.

SDK 0.25.0 - пакет сервера `ZeroCSharp.Pipelines`Импорт `System.Buffers` Для писателя `Write` Этот маршрут отправляет каждый блок обратно по мере его поступления:

<!-- sample: sdk/test/fixtures/httpserver/Program.cs stream -->
```csharp no-check reason="Built by the http_server SDK test with the NuGet packages"
app.StreamRequestBodies = true;
app.MapPost("/copy", async ctx =>
{
    var input = ctx.Request.BodyReader;
    var output = ctx.Response.BodyWriter;
    ctx.Response.ContentType = "application/octet-stream";
    while (true)
    {
        var read = await input.ReadAsync();
        foreach (var memory in read.Buffer) output.Write(memory.Span);
        input.AdvanceTo(read.Buffer.End);
        if (read.IsCompleted) break;
        await output.FlushAsync();
    }
    return Results.Ok();
});
```

`AdvanceTo` позволяет читателю повторно использовать хранилище. Отбросьте предыдущий буфер и его ломтики в
Вот в чем дело.

<a id="reading-a-streamed-upload"></a>
### Читать потоковую загрузку

- Сервер проверяет заголовки и любую заявленную длину перед отправкой.
  Он проверяет каждый размер по отношению к оставшейся части тела, как говорит обработчик.
- Таким образом, короткая загрузка, негабаритный кусок или тайм-аут могут всплыть, пока обработчик читает.
  Завершите чтение перед совершением изменений, которые зависят от полной загрузки.
- Для потокового запроса используйте либо `BodyReader` or `Body`Помощники Джона и струны
  байты, оставшиеся в `Body` При первом использовании. `BodyReader`Завершить чтение
  Через этого читателя.
- Для расчлененной загрузки прочитайте до окончания потока или отчета читателя. `IsCompleted`Блок.
  Может содержать часть куска.
- Сервер потребляет конечный нулевой кусок и трейлеры перед повторным использованием соединения.
  - выбраковывают прицепы и расширения. Каждая линия обрамления ограничена 8 KiBи объединённой
  Расширения и прицепы до 64 KiB.
- `Request.ContentLength` является недействительным и сообщает только заявленную длину.

<a id="writing-a-streamed-response"></a>
### Написать потоковый ответ

- Задайте заголовки ответов, `StatusCode` и `ContentType` перед первым непустым сливом.
- Сервер отправляет ожидающие байты, когда обработчик возвращается.
- Однажды `HasStarted` Верно, что возвращенный результат не может заменить ответ.
- Потоковый ответ на постоянное соединение использует скомпонованное кодирование. Сервер отправляет
  Окончательный нулевой отрезок только после того, как обработчик добьется успеха.
- При непостоянном соединении конец потока обозначает конец тела.

<a id="stream-server-sent-events"></a>
## Поток событий, отправленных сервером

Используйте события, отправленные сервером (SSE), чтобы продвигать прогресс или уведомления в браузер по одному HTTP-ответу. [WebSockets](#exchange-websocket-messages).

Использовать `ZeroCSharp.HttpServer` 0.26.0 или более поздней версии.
`System.Threading.Channels` и `System.Net.ServerSentEvents`Этот пример посылает одно имя
событие и финиш. Канал принадлежит к этому запросу:

<!-- sample: sdk/test/fixtures/sse/Program.cs sse -->
```csharp no-check reason="Built by the http_server SDK test with the NuGet packages"
app.MapGet("/events", () =>
{
    var updates = Channel.CreateBounded<SseItem<string>>(1);
    updates.Writer.TryWrite(new SseItem<string>("ready", "progress")
    {
        EventId = "1",
        ReconnectionInterval = TimeSpan.FromSeconds(1)
    });
    updates.Writer.Complete();
    return Results.ServerSentEvents(updates.Reader.ReadAllAsync());
});
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/httpserverfs/Program.fs sse -->
```fsharp no-check reason="Built by the http_server SDK test with the NuGet packages"
app.MapGet("/events", fun () ->
    let updates = Channel.CreateBounded<SseItem<string>>(1)
    let item = SseItem<string>("ready", "progress",
                               EventId = "1",
                               ReconnectionInterval =
                                   Nullable(TimeSpan.FromSeconds(1.0)))
    updates.Writer.TryWrite(item) |> ignore
    updates.Writer.Complete()
    Results.ServerSentEvents(updates.Reader.ReadAllAsync()))
|> ignore
```

На странице того же происхождения слушайте названное событие. Закройте подписку после ожидаемого сообщения, чтобы браузер не подключился:

```javascript
const events = new EventSource("/events");
events.addEventListener("progress", event => {
    console.log(event.lastEventId, event.data);
    events.close();
});
```

Чтобы смотреть поток вручную, используйте `curl -N http://127.0.0.1:5080/events`Родной клиент может
[Читать корм](../libraries/optional-libraries.md#read-server-sent-events) с
`GetStreamAsync` и `SseParser` из `ZeroCSharp.Http`.

<a id="a-live-feed"></a>
### Живая корма

Для живого кормления возвращайте результат, пока другое волокно поставляет канал. Заполните автор, когда корм закончится.

- Используйте отдельный ограниченный канал для каждого абонента при трансляции. Читатели делятся одним
  Канал по очереди потребляет предметы.
- Держите каждый элемент живым, пока сервер не напишет его.

<a id="what-the-server-sends"></a>
### Что посылает сервер

`Results.ServerSentEvents` принимает a `IAsyncEnumerable<string>` с необязательным типом события,
или `IAsyncEnumerable<SseItem<string>>` Метаданные за событие.

- Сервер отправляет `text/event-stream` Заголовок сразу же и смывается каждое событие как UTF-8.
- Данные могут охватывать линии. Типы событий и идентификаторы не могут содержать CR или LF.
- Интервал повторного подключения устанавливает задержку повторного подключения браузера в миллисекундах.
- Для повторения, читайте `Last-Event-ID` из `ctx.Request.Headers` Выберите, какие товары отправлять.
  Сервер не хранит историю событий.

<a id="when-the-client-goes-away"></a>
### Когда клиент уходит

Каждый открытый поток занимает одного рабочего. `app.Stop()` сигнализирует о том, что токен отмены передан в числитель асинхронизации. Пользовательский источник должен соблюдать этот токен во время ожидания. Читатели канала делают это автоматически.

<a id="exchange-websocket-messages"></a>
## обмен WebSocket сообщения

Для двусторонней связи через одно соединение, используйте
`ZeroCSharp.HttpServer` 0.26.0 или более поздней версии.
`System.Net.WebSockets` и регистрируйте маршрут GET перед запуском приложения.
текстовые и двоичные сообщения с использованием одного буфера приема, даже если сообщение охватывает несколько кадров:

<!-- sample: sdk/test/fixtures/websocket/Program.cs websocket -->
```csharp no-check reason="Built by the http_server SDK test with the NuGet packages"
app.MapGet("/ws", async ctx =>
{
    if (!ctx.WebSockets.IsWebSocketRequest) return Results.BadRequest();
    var offers = ctx.WebSockets.WebSocketRequestedProtocols;
    string selected = offers.Contains("echo.v1") ? "echo.v1" : null;
    using var socket = await ctx.WebSockets.AcceptWebSocketAsync(selected);
    var buffer = new byte[1023];
    while (true)
    {
        var part = await socket.ReceiveAsync(buffer);
        if (part.MessageType == WebSocketMessageType.Close) break;
        await socket.SendAsync(buffer.AsMemory(0, part.Count),
            part.MessageType, part.EndOfMessage);
    }
    return Results.Ok();
});
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/httpserverfs/Program.fs websocket -->
```fsharp no-check reason="Built by the http_server SDK test with the NuGet packages"
app.MapGet("/ws", fun (ctx: HttpContext) ->
    if not ctx.WebSockets.IsWebSocketRequest then Results.BadRequest()
    else
        let offers = ctx.WebSockets.WebSocketRequestedProtocols
        let selected = if offers.Contains("echo.v1") then "echo.v1" else null
        use socket = ctx.WebSockets.AcceptWebSocketAsync(selected).Result
        let buffer = Array.zeroCreate<byte> 1023
        let mutable reading = true
        while reading do
            let part = socket.ReceiveAsync(Memory<byte>(buffer)).Result
            if part.MessageType = WebSocketMessageType.Close then
                reading <- false
            else
                let data = ReadOnlyMemory<byte>(buffer, 0, part.Count)
                socket.SendAsync(data, part.MessageType, part.EndOfMessage)
                    .GetAwaiter().GetResult()
        Results.Ok())
|> ignore
```

Подключить к `ws://127.0.0.1:5080/ws` с а
[родной WebSocket клиент](../libraries/optional-libraries.md#connect-to-a-websocket) или
Браузер, который поддерживает WebSocket Версия 13.

- Для обновления требуется HTTP/1.1 GET без тела.
- Проверьте любые требования к приложениям, включая разрешенные источники браузера, перед звонком
  `AcceptWebSocketAsync`.
- Прием посылает ответ 101. С этого момента используйте только сокет.
- Сервер не ведет переговоры о сжатии.

<a id="choose-a-subprotocol"></a>
### Выберите подпротокол

Пример принимает `echo.v1` когда предложено. `echo.v1` и `echo.v2` Примеры прикладных протоколов.

- `WebSocketRequestedProtocols` Перечислите предложения клиента в порядке предпочтения.
- Пройти одно точное имя `AcceptWebSocketAsync` Выбрать его или пройти `null` чтобы опустить
  Непредложенное имя не отвечает на рукопожатие с HTTP 400.
- Если приложение требует определенного протокола, возвращайте `Results.BadRequest()` когда это
  отсутствует.
- После обновления, `socket.SubProtocol` имеет согласованное название или `null`.
- Вы можете комбинировать выбор и проверку сердцебиения с
  `AcceptWebSocketAsync("echo.v1", keepAliveMilliseconds: 5000)`.

<a id="receive-in-parts"></a>
### Получать по частям

Получатель может вернуть часть кадра. `Count` байты принадлежат к этому чтению.
`EndOfMessage` чтобы найти границу сообщения. символ UTF-8 может охватывать считанные буквы.
Все сообщения, соблюдайте свой собственный лимит размера: `MaxRequestBodySize` Это относится только к HTTP.

<a id="send-while-waiting-for-a-message"></a>
### Отправьте, ожидая сообщения

Начинать `ReceiveAsync`, сохранить возвращенное значение, отправить сообщение с отдельным буфером, затем дождаться получения.Одна отправка и одна приемка могут быть в полете вместе на кооперативном планировщике сервера.

- Вторая операция в том же направлении бросает.
- Держите буфер живым и нетронутым до тех пор, пока операция не закончится.
- Потребляйте каждый возвращенный `ValueTask` Один раз.

Использовать `CloseOutputAsync` Инициировать закрытие, пока не будет получено. Продолжать получать до тех пор, пока не ответит одноранговый. `CloseAsync` Обрабатывает оба шага. Близость однорангового устройства получает автоматический ответ. Сервер сериализует кадры управления с записью приложения. Возвращение от обработчика завершает соединение.

<a id="detect-disconnects-and-shut-down"></a>
### Обнаружить отключение и выключить

Держите прием в ожидании обработки пингса, понгов и закрытых кадров. Чтобы проверить тихий сверстник, пройдите положительный интервал, чтобы `AcceptWebSocketAsync`Например, `AcceptWebSocketAsync(5000)`:

- Сервер отправляет пронумерованный пинг через каждый интервал.
- Пропавший подходящий понг к следующему клещу прерывает розетку.
- Интервал по умолчанию равен нулю, что отключает пинг.
- Выберите интервал короче, чем `IoTimeoutMilliseconds`, который ограничивает каждый входящий кадр и
  Каждый пишет.

Отмена:

- Токен, отмененный до начала отправки или получения, оставляет розетку пригодной для использования.
- Отмена операции в полете прерывает соединение, потому что часть рамы может уже
  Пересекли провод.
- `Abort()` Немедленно прерывает I/O.

Каждое соединение занимает одного рабочего, пока его обработчик не вернется. `app.Stop()` Для того, чтобы прекратить прием соединений, посылает код 1001 для открытия WebSockets и дает односекундный ответ, прежде чем прервать свои розетки. Работодатели, ожидающие несвязанной работы с приложением, все еще должны закончить эту работу.

<a id="reuse-a-connection"></a>
## Повторное использование соединения

HTTP/1.1 сохраняет соединение открытым по умолчанию. `Connection: close` HTTP/1.0 всегда закрывается. Клиент считывает каждый ответ, используя свой `Content-Length` Или же кусочек обрамления перед чтением следующего.

- Одинокий `PipeReader` сохраняет байты в запросах, даже если чтение содержит конец
  Загрузка и начало следующего запроса.
- Сервер обрабатывает запросы в порядке.
- Если обработчик потоковой передачи оставляет байты загрузки на соединении, сервер закрывает его после того, как
  Отвечаю.

Неработающее соединение удерживает своего работника и освобождает его активный слот запроса. Это позволяет другому клиенту работать даже тогда, когда `MaxConcurrentRequests` Когда бассейн заполняется, сервер закрывает старейшую розетку, чтобы освободить место. `MaxIdleConnections` Отключить повторное использование.

Время ожидания тихо уходит после `IoTimeoutMilliseconds`Как только данные поступают, рабочий ждет активного слота. Крайний срок для чтения заголовков и тела начинается, когда он получает этот слот. `Stop()` Разбудил праздных рабочих и рабочих, ожидающих слота.

<a id="control-lifetime-and-resource-use"></a>

<a id="many-requests-at-once"></a>
## Много запросов одновременно

Сервер обрабатывает запросы на рабочих. Каждый рабочий - это [волокно](../../concepts/glossary.md#fiber)Рабочие бегают совместно по одной нити: когда один ждет своего клиента, другой бежит.
[Используйте сеть](use-the-network.md) показывает, как розетки ждут внутри волокон, и
[Прогоняй зеленые нити](../concurrency/use-fibers.md) объясняет волокна.

```text
 one thread      time ->
 worker 1    read request  handler  send ... waits for the next request ...
 worker 2                 ... waits for its client ...  read  handler  send
 whenever one worker waits for its socket, another one runs
```

Сервер запускает одного работника и увеличивает пул по требованию, до
`MaxConcurrentRequests + MaxIdleConnections`Каждый открытый поток событий или WebSocket
использует один активный слот запроса до тех пор, пока его обработчик не закончит.

<a id="handlers-that-wait"></a>
### Рукописи, которые ждут

GET и POST могут вернуться `Task<IResult>`Пасс. `context.RequestAborted` В ожидании, подобном `Task.Delay(5000, context.RequestAborted)` так что он может закончиться рано, если клиент отключается или приложение вызывает `Stop()`Отмена является совместной. Ожидайте всю работу, которая использует запрос или его маркер перед возвращением.

Промежуточное ПО и обработчик делят один токен на запрос. Чтение его запускает часы отключения, которые экономят до 16 KiB Если этот буфер заполняется или потоковая загрузка имеет непрочитанные данные, серверу, возможно, придется потреблять данные, прежде чем он сможет обнаружить отключение. WebSocket Обновление, розетка сообщает об абортах через токен.

<a id="what-a-request-may-keep"></a>
### Что может содержать запрос

Каждый запрос имеет свой [объектная область](../../concepts/glossary.md#object-scope)- объекты, созданные во время обработки, живут до тех пор, пока не будет отправлен ответ. Каждый работник освобождает объем запроса после отправки ответа.

- Хранение контекста, его строк или десериализированного объекта в поле или фоновой задаче
  Оставил бы висящий ориентир.
- Копируйте любые данные, которые вам нужно хранить в более длительном хранилище.

Рабочие используют свои [арены](../../concepts/glossary.md#arena) до закрытия.

<a id="settings"></a>
### Настройки

Размер пула для памяти и файловых дескрипторов, доступных на хосте. Установите эти свойства перед началом слушателя:

| Собственность | по умолчанию | значение |
|---|---|---|
| `StreamRequestBodies` | ложный | Отправьте после заголовков и прочитайте тело по требованию |
| `MaxConcurrentRequests` | 4 | Активные запросы, от 1 до 4096 |
| `MaxIdleConnections` | 16 | Неразборчивые соединения, от 0 до 4096 |
| `MaxRequestBodySize` | 1 MiB | Максимальный декодированный размер тела в байтах от 0 до 16 MiB |
| `IoTimeoutMilliseconds` | 15000 | Один крайний срок для заголовков и тела вместе, затем тайм-аут за ответ написать |

<a id="start-and-stop-the-server"></a>
## Запустите и остановите сервер

`app.Run(port)` - Служит до тех пор, пока сервер не остановится. `RunAsync`:

1. `RunAsync(0)` Связывает доступный порт перед возвращением. `app.Port`.
2. Звони. `app.Stop()` Прекратить принимать запросы.
3. Ждите задания, которое вы вернете `RunAsync` Завершить активные запросы.

Создайте новое приложение, чтобы начать снова.

<a id="limits"></a>
## пределы

| Система | Сервер |
|---|---|
| Linux, macOS, Windows | да |
| WebAssembly в браузере | Нет: может [Отправка запросов](../libraries/optional-libraries.md#http-and-https) Невозможно прослушивать TCP-соединения |

Что принимает сервер:

- Обычные HTTP/1.0 и HTTP/1.1 запросы с маршрутом, начинающимся с `/`.
- Для загрузки, либо `Content-Length` или, например, HTTP/1.1, `Transfer-Encoding: chunked`.
- HTTP/1.1, одиночный `Host` поле с именем ASCII или скобчатым IPv6-адресом и
  необязательный десятичный порт от 0 до 65535.
- повторяющийся `Sec-WebSocket-Protocol` Предложения, которые он объединяет в проводном порядке.
- Линия запроса и до 100 полей заголовка, которые вписываются в 16 KiB.

Что он отказывается, и что идет не так в обработчике:

| Просьба | Ответ |
|---|---|
| другие дублирующие заголовки, конфликтующие кадры, коды передачи, отличные от фрагментированных | 400 |
| an `Expect` заголовок | 417 |
| Недействительный JSON `ReadFromJson` | 400 |
| тело над `MaxRequestBodySize` | 413 |
| строка запроса и заголовки более 16 KiB | 431 |
| хедер или тело, не приходящее внутрь `IoTimeoutMilliseconds` | 408 |
| Руководитель, который бросает до того, как его ответ начался | 500, без сообщения исключения; сервер продолжает обслуживать другие запросы |

The [доказательство договора](../errors/prove-with-contracts.md#prove-the-optional-libraries-size-checks) охватывают десятичные границы, границы тела, размеры кусков и оставшееся время чтения.

Пакет сервера не включает TLS, автоматическое связывание модели или впрыск зависимости. [аутентификация и маршрутная политика](#protect-a-route)добавить `ZeroCSharp.Authentication`.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Чтобы использовать пакеты сервера из кассы, запустите `sdk/pack.sh` и использовать `sdk/feed/` как
  Источник посылки.
- Беги. `sdk/test/run.sh http_server authentication` Чтобы создавать и запускать примеры.
  приспособления под `sdk/test/fixtures/` есть `httpserver`, `httpserverfs`, `sse`, `websocket`,
  `authentication` и `authenticationfs`.
