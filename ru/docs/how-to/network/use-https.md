> Машинный перевод · [Оригинал](../../../../docs/how-to/network/use-https.md)

---
title: Connect with TLS (HTTPS) index: 2
---

<a id="connect-with-tls-https"></a>
# Подключение к TLS (HTTPS)

Простое TCP-соединение ничего не скрывает: любой на пути может прочитать его, изменить или притвориться сервером. HTTPS и большинство других протоколов в Интернете ставят TLS между программой и соединением. TLS шифрует то, что проходит, и сервер доказывает, кто это с сертификатом.

Для HTTP-запросов, [ZeroCSharp.Http](../libraries/optional-libraries.md#http-and-https) обеспечивает `HttpClient`Чтобы говорить по другому протоколу через TLS или управлять байтами на проводе, заверните соединение в `SslStream`аутентифицировать, а затем читать и писать как обычно.
[Запрос HTTP записывается напрямую](#write-the-request).

```
  your program ── SslStream ── NetworkStream ── TCP ── the server
                  encrypts, checks the
                  server's certificate
```

<!-- sample: samples/Https.cs https -->
```csharp
using TcpClient tcp = new TcpClient();
tcp.Connect(host, port);
using SslStream tls = new SslStream(tcp.GetStream());
var options = new SslClientAuthenticationOptions
{
    TargetHost = host,
    ApplicationProtocols = new[] { SslApplicationProtocol.Http11 },
};
if (!tls.TryAuthenticateAsClient(options, out string? error))
{
    Console.WriteLine(error);
    return 1;
}
```

После этого, `tls.Write` Отправляет зашифрованные и `tls.Read` возвращает то, что сервер отправил, пока он не закроется. `samples/Https.cs` Выберите страницу таким образом: `./run.sh Https github.com /`.

<a id="write-the-request"></a>
## Напишите запрос

HTTP/1.1 - это текст: строка запроса, заголовки, пустая строка. `GET`Это несколько строк для написания и цикл для чтения ответа:

<!-- sample: samples/Https.cs https-request -->
```csharp
// Write the HTTP/1.1 request directly to the TLS stream, then read
// the response until the server closes the connection.
string request = $"GET {path} HTTP/1.1\r\nHost: {host}\r\n"
    + "User-Agent: zero-csharp\r\nConnection: close\r\n\r\n";
tls.Write(System.Text.Encoding.ASCII.GetBytes(request));
byte[] buffer = new byte[16384];
long total = 0;
string? firstLine = null;
int n;
while ((n = tls.Read(buffer, 0, buffer.Length)) > 0)
{
    if (firstLine == null)
    {
        int end = 0;
        while (end < n && buffer[end] != (byte)'\r')
            end++;
        firstLine = System.Text.Encoding.ASCII.GetString(buffer, 0, end);
    }
    total += n;
}
```

`Connection: close` просит сервер закрыть соединение после ответа, поэтому конец
Поток — это конец ответа, и цикл не нуждается в этом. `Content-Length` или расшифровка с разбивкой по частям. Ответ начинается с строки состояния (`HTTP/1.1 200 OK`), затем заголовки, пустая строка и тело. `Content-Length` и запишите тело после пустой строки. [Читать и писать JSON](../text/read-and-write-json.md).

<a id="what-authenticating-checks"></a>
## Какие проверки подлинности

Рукопожатие (TLS 1.3, RFC 8446) согласовывает свежие ключи с X25519 (или P-256, когда сервер запрашивает его), поэтому запись соединения и последующее обучение ключа сервера не открывает его.

- **Сертификационная цепочка** достигает корня, которому доверяет система, с `X509Chain`Как
  [Используйте криптографию](use-cryptography.md#check-a-certificate) Каждый сертификат должен быть
  В его датах и предназначен для серверов TLS.
- **Сертификат для этого хозяина**: `TargetHost` должно быть в числе его названий (`MatchesHostname`).
- **Сервер имеет ключ сертификата**Он подписывает с ним рукопожатие и подпись.
  Должна проверить.

`AuthenticateAsClient(host)` Делает то же самое и бросает `AuthenticationException` когда он не срабатывает.
Бросок завершает программу, если только [`Catch.Run`](../errors/recover-from-errors.md) Он ждет этого.
`TryAuthenticateAsClient` Один из них используется, когда другой конец может быть ненадежным: он возвращается.
ложные по причине, например:

```
SslStream: the server's certificate isn't trusted. The certificate isn't for 127.0.0.1.
```

Это удерживает все, что посылает сервер, а также когда он висит на полпути, потому что lib's
`NetworkStream` не бросает ни того, ни другого: разорванное соединение читается как 0 и роняет то, что написано.
Поток, который бросает сам, бросает все равно заканчивает программу.

После рукопожатия неудавшаяся посылка оставляет поток непригодным для использования. `Write` бросать
`IOException` и `ShutdownAsync` возвращает неисправную задачу, если посылает закрытие
После успешного отключения, снова называя это бросками
`InvalidOperationException` В нулевом режиме `Read` Также посылает
Ответ, когда сервер запрашивает обновление ключа, так что ошибка отправки может появиться там. .NET OpenSSL Backend может отложить ответ до следующего письма.

Для выпадающей розетки напишите сообщение начинается с
`Unable to write data to the transport connection:`После этого слова
Зависит от платформы. Проверьте внутреннюю часть. `SocketException.SocketErrorCode`Поток, завернутый в нулевой режим `NetworkStream` должны либо броситься на неудачу, либо реализовать `ISocketWriteStatus` и вперед `LastWriteError` после каждого синхронного `Write` и `Flush`TLS не может обнаружить обертку, которая молча роняет байты.

<a id="choosing-what-to-trust"></a>
## Выбираем, чему доверять

Корни берутся из системы, как `X509Chain` читать их (где каждая система держит их в
[Используйте криптографию](use-cryptography.md#the-systems-roots)Одна ловушка - это WindowsОн заполняет свой
хранить как есть, добавляя корень в первый раз, когда его собственный код TLS (браузер, скажем) нуждается в нем. Windows Машине может не хватать корня, который нужен сайту, и соединение отклоняется с помощью
`UntrustedRoot` or `PartialChain`Там, или выбрать корни самостоятельно, установить `SSL_CERT_FILE` в
Файлы PEM корней или дайте их в коде:

```csharp no-sample
var policy = new X509ChainPolicy();
policy.TrustMode = X509ChainTrustMode.CustomRootTrust;
policy.CustomTrustStore.Add(X509Certificate2.CreateFromPem(myRootPem));
options.CertificateChainPolicy = policy;
```

Чтобы решиться, дайте `RemoteCertificateValidationCallback`Он получает сертификат, построенную цепочку и `SslPolicyErrors` Чеки найдены, и возвращает, нужно ли идти дальше.
`true` Какие бы ошибки ни выключали защиту, делайте это только для тестов.

<a id="free-each-connections-memory"></a>
## Освободите память каждого соединения

Zero В режиме нет мусоросборника. Соединение выделяет свои сообщения рукопожатия, сертификаты сервера, их ключи и чеки цепи: около 40 КБ, которые остаются взятыми после закрытия соединения. Программе, которая подключается один раз, все равно, но та, которая поддерживает соединение, медленно закончится. временная проверка не может проверить сетевые вызовы `Fetch`Образец создает `Arena connection = Arena.Create(64 * 1024, "connection");` Только целочисленное состояние оставляет это [объектная область](../../concepts/memory.md#ordinary-objects-in-an-arena)Заканчивайте чтение ответа и закройте соединение внутри `Fetch`.

<!-- sample: samples/Https.cs https-scope -->
```csharp
Arena.ObjectScope objects;
// SAFETY: nothing made inside is kept after the block
unsafe { objects = connection.OpenObjectScope(); }
using (objects)
    result = Fetch(host, port, path);
```

Ничего изнутри после блока не может быть сохранено: ни поток, ни поток. `RemoteCertificate`Не строка, прочитанная из соединения. Сначала скопируйте то, что вам нужно. Что lib/хранит для всего пробега
(корни системы, прочтите один раз, и таблицы кривых) сделаны за пределами каждого объема, поэтому первый
Связь внутри одного из них хорошая.

<a id="whats-supported"></a>
## Что поддерживается

| | |
|---|---|
| Версии | Сервер, который говорит только на TLS 1.2, получает отказ, и сообщение гласит: |
| Шифровые люксы | AES-128-GCM, AES-256-GCM, ChaCha20-Поли1305 |
| Ключевой обмен | X25519, или P-256, когда сервер запрашивает его (в постоянное время, как X25519). |
| Сертификаты сервера | RSA (2048 бит и выше, подписание с PSS) и ECDSA P-256, P-384 |
| АЛПН | `ApplicationProtocols`Здесь же находится массив (a) `List` in .NET) |
| Сертификаты клиентов | Нет: сервер, который запрашивает, получает пустой список и все еще может отказаться |
| Возобновление, 0-RTT | Нет: каждое соединение делает целую рукопожатие |

Здесь присутствует только клиентская сторона: программа может подключаться к серверу TLS, но не может быть таковой.

On .NET (`ZeroTarget=dotnet`Видишь? [Строить для .NET](../platforms/build-for-dotnet.md)), `SslStream` is .NETСобственный TLS, работающий над lib/'s розетками: он говорит на TLS 1.2, а также на 1.3.

`SslStream` Проверяли по зарегистрированному байту рукопожатия RFC 8448 за байт, против OpenSSL's
сервер с каждым набором шифров и типом ключа (`scripts/tls-interop.sh`и против реальных сайтов.
