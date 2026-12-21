> Машинный перевод · [Оригинал](../../../../docs/how-to/network/use-cryptography.md)

---
title: Use cryptography index: 3
---

<a id="use-cryptography"></a>
# Используйте криптографию

Программа, которая хранит пароль, подписывает сообщение, проверяет загрузку или разговаривает с сервером через Интернет, нуждается в криптографии, и криптография — это единственное место, где собственный код неправильный ответ: хэш или шифр, который почти прав, не дает предупреждения. .NET's
`System.Security.Cryptography` имеет стандартные элементы и `lib/` У них есть соединение TLS 1.3.
Он построен из тех же названий, поэтому код, написанный против них, компилируется здесь:

- **Хашес:** `SHA256`, `SHA384` и `SHA512`, `HMACSHA256` и его сирот, `HKDF`и
  `IncrementalHash` Данные, которые приходят по частям.
- **Шифрование:** `ChaCha20Poly1305` и `AesGcm`, которые шифруют и аутентифицируют в один шаг.
- **Ключевое соглашение:** `X25519`Наш собственный класс (.NET Не имеет X25519.
- **Подписи и сертификаты:** `RSA` и `ECDsa` (P-256, P-384) для проверки подписей,
  `X509Certificate2` читать сертификаты и `X509Chain` Проверить один корень до корня, которому вы доверяете.
- **Случайные байты:** `RandomNumberGenerator`, из операционной системы.
- **Поток:** `EncryptedStream`, также наш, который шифрует то, что проходит через другой поток в TLS
  Формат записи 1.3.

Приходит из .NETНекоторые классы, которые вы можете получить, не здесь:

| In .NET | Здесь |
|---|---|
| `SHA1`, `MD5` | Не здесь. Для контрольной суммы или хэша контента используйте `SHA256`Для проверки файла на опубликованную сумму SHA-1 или MD5 пока ничего не существует. |
| `Aes` CBC или ECB, `TripleDES` | Не здесь. `AesGcm` or `ChaCha20Poly1305` шифрование и аутентификация; CBC без MAC делает только первое |
| `ECDiffieHellman` | `X25519` ([Согласен на ключ](#agree-on-a-key-then-encrypt-a-connection)Ключевое соглашение P-256 используется внутри TLS, но не является публичным. |
| `RSA.SignData`, `ECDsa.SignData`, `RSA.Encrypt` | Не здесь: `RSA` и `ECDsa` Проверить только подписи ()`VerifyData`, `VerifyHash`) |
| `Rfc2898DeriveBytes` (PBKDF2) для паролей | Не здесь. `HKDF` Получает ключи из секрета, который уже является случайным, а не из пароля. |
| `SHA3_256`, `Kmac`, `MLKem` | Не здесь |

Это просто. C#Один и тот же код на каждой цели, и он работает в одно и то же время независимо от ключей и данных: никаких ветвей или таблиц поиска по секретам. `samples/Crypto.cs` Проверяет его на соответствие собственным тестовым векторам стандартов (FIPS 180-4, RFC 4231, 5869, 7748, 8439, спецификации GCM и рукопожатию TLS 1.3 RFC 8448, чей клиент Finished записывает его расшифровку).
`samples/CryptoErrors.cs` Проверки, в которых измененные данные отклоняются, и `scripts/crypto-fuzz` сравнивать
с ним .NETСобственные на случайный вход.

`SslStream` строит TLS, и так HTTPS из этих частей: см. [Подключение к TLS (HTTPS)](use-https.md).

On .NET (`ZeroTarget=dotnet`Видишь? [Строить для .NET](../platforms/build-for-dotnet.md)) Программа получает .NETСобственная криптография, а платформа. `X25519` и `EncryptedStream`который .NET Не имеет, останься Либ/с.

Сторона открытого ключа проверяет подписи, но не делает их: это то, что клиент TLS должен доверять серверу, а не то, что сервер должен доказать.

Бросок завершает программу, если только [`Catch.Run`](../errors/recover-from-errors.md) Он ждет этого.

<a id="hash-and-authenticate"></a>
## Hash и аутентификация

<!-- sample: samples/Crypto.cs hash -->
```csharp
byte[] digest = SHA256.HashData("abc"u8);
byte[] mac = HMACSHA256.HashData("key"u8, "message"u8);
```

Каждый из них имеет также `HashData(source, destination)` что записывается в отрезок, который вы даете, без выделения. `IncrementalHash.CreateHash` or `CreateHMAC` брать
`AppendData` Звонки. `GetCurrentHash` Он дает хеш до сих пор и позволяет приложению идти дальше, что и является
ТЛС рукопожатие требует транскрипта.

Сравните MAC и теги с `CryptographicOperations.FixedTimeEquals`Никогда не останавливайтесь на первом отличии: сколько времени это займет, говорит злоумышленнику, насколько кованая тег была права.

`HKDF.DeriveKey` превращает секрет в столько байтов ключей, сколько вам нужно, прикрепленных к этикетке (`info`),
Один секрет может дать несколько независимых ключей.

<a id="encrypt-and-authenticate"></a>
## Шифровать и аутентифицировать

`ChaCha20Poly1305` Каждое сообщение требует 12-байтного нонсе, который никогда не используется дважды.
Сосчитайте сообщения или возьмите 12 случайных байтов для каждого:

<!-- sample: samples/Crypto.cs seal -->
```csharp
// Encrypt: ciphertext as long as the plaintext, and a 16-byte tag
// over it and the associated data (sent as is, but protected).
byte[] ciphertext = new byte[plaintext.Length];
byte[] tag = new byte[16];
using var aead = new ChaCha20Poly1305(key);
aead.Encrypt(nonce, plaintext, ciphertext, tag, aad);
```

Другой конец открывает его с помощью того же ключа, nonce и связанных данных:

<!-- sample: samples/Crypto.cs open -->
```csharp
byte[] back = new byte[plaintext.Length];
aead.Decrypt(nonce, ciphertext, tag, back, aad);
```

Если что-то изменится, `Decrypt` бросать `AuthenticationTagMismatchException` и пишет нули, а не подделанный простой текст. `Catch.Run` Вернёмся к исключению:

<!-- sample: samples/CryptoErrors.cs tag-mismatch -->
```csharp
// Decrypt checks the tag before anything else: a changed byte
// anywhere throws, and the destination gets zeros, not plaintext.
ciphertext[40] ^= 1;
Exception? error = Catch.Run(
    () => aead.Decrypt(nonce, ciphertext, tag, back, aad));
```

Повторяющееся несение под одним ключом отдает XOR двух простых текстов и позволяет любому подделать теги, так что это единственное правило, которое никогда не нарушается.

Оба `ChaCha20Poly1305` и `AesGcm` поддержка на месте и частично перекрывающиеся вход и выход. Связанные данные аутентифицируются до написания шифротекста, даже если их пролеты перекрываются. Установить шифр при завершении: он стирает ключ, а позже шифрует или дешифровывает вызовы бросать
`ObjectDisposedException`.

`AesGcm` работает таким же образом, с 16-, 24- или 32-байтовым ключом и размером тега (12-16 байт)
Его создатель, как и в .NETЭто шифр, который предлагает каждый сервер TLS. AES обычно представляет собой поиск таблицы на байт, и который вводит программу, читающую шоу в кэше процессора, где другой код на машине может его время. В этом нет таблиц: он работает на битах четырех блоков одновременно.
("нарезанный"), с S-боксом в виде схемы AND и XOR. Это стоит некоторую скорость (около 85 МБ/с на)
Apple M2 Max против одного ядра ChaCha20-Poly1305 106 МБ/с), намного больше, чем требуется для подключения. Здесь нет инструкций AES: нулевой режим не имеет обнаружения процессора времени выполнения, чтобы выбрать их.

<a id="random-bytes"></a>
## Случайные байты

<!-- sample: samples/CryptoRandom.cs random-bytes -->
```csharp
Span<byte> key = stackalloc byte[32];
RandomNumberGenerator.Fill(key);
```

Они приходят из операционной системы, в отличие от `Random`s, которые любой может предсказать по нескольким из них. `GetInt32(from, to)` выбирает число в диапазоне с одинаковой вероятностью всех значений.

| Цель | Откуда берутся байты |
|---|---|
| LinuxAndroid | `getentropy` (Перенаправлено с `getrandom` системный звонок |
| macOSiOS | `getentropy` |
| Windows | `BCryptGenRandom` |
| WebAssembly | Вази `random_get` (страница браузера использует `crypto.getRandomValues`) |
| UEFI | Прошивка `EFI_RNG_PROTOCOL`Прошивка QEMU имеет одну с `virtio-rng` Устройство или процессор с RDRAND |
| DOS, микроконтроллеры, C64 | Ничего. `Fill` бросать `CryptographicException` |

Последний ряд не является недосмотром: у ПК под DOS нет ничего, что могло бы безопасно получить ключ, поэтому он получает ошибку, а не байты, которые выглядят случайными. `ChaCha20Poly1305` и `X25519` Ключи, которые вы даете, все еще работают там.

<a id="unique-identifiers"></a>
## Уникальные идентификаторы

<!-- sample: samples/CryptoRandom.cs guids -->
```csharp
Guid first = Guid.NewGuid();       // 122 random bits
Guid sorted = Guid.CreateVersion7(); // the time, then 74 random bits
```

`Guid.NewGuid` и `Guid.CreateVersion7` и выводить свои случайные биты из того же места, что и
`RandomNumberGenerator`Так что на последнем ряду стола они бросают `CryptographicException` И тоже.
7-я версия Guid начинается с времени Unix в миллисекундах, поэтому сортировка их приводит их в порядке, в котором они были сделаны, к миллисекунде; это удерживает индекс базы данных на них от разброса новых строк. .NETформаты, от струн и UTF-8, форматирование, `ToByteArray` Сравнивая работу с каждой целью, .NETРезультаты и сообщения.

<a id="agree-on-a-key-then-encrypt-a-connection"></a>
## Согласитесь на ключ, затем зашифровайте соединение

`X25519` позволяет двум программам согласовывать секрет по открытому соединению: каждая отправляет открытый ключ, и
Оба вычисляют те же 32 байта, что не может сделать тот, кто видел только открытые ключи.
`EncryptedStream.FromSharedSecret` Это зашифрованное соединение:

<!-- sample: samples/Network.cs encrypted-handshake -->
```csharp
// Both ends send a fresh X25519 public key and agree on a secret; the
// stream then makes keys from it and random bytes each end adds.
// Nothing here proves who is at the other end: that's what TLS's
// certificates add.
static EncryptedStream Encrypt(NetworkStream stream, bool isInitiator)
{
    Span<byte> mine = stackalloc byte[32], myPublic = stackalloc byte[32];
    Span<byte> theirPublic = stackalloc byte[32], shared = stackalloc byte[32];
    X25519.GeneratePrivateKey(mine);
    X25519.GetPublicKey(mine, myPublic);
    stream.Write(myPublic);
    stream.ReadExactly(theirPublic);
    if (!X25519.TryGetSharedSecret(mine, theirPublic, shared))
        throw new IOException("the other end sent a bad key");
    EncryptedStream secure =
        EncryptedStream.FromSharedSecret(stream, shared, isInitiator);
    CryptographicOperations.ZeroMemory(mine);
    CryptographicOperations.ZeroMemory(shared);
    return secure;
}
```

`EncryptedStream` это `Stream`: `Write` отправляет записи до 16 КБ, каждая из которых запечатана
ChaCha20-Poly1305 под собственным номером и `Read` Запись, которая была изменена, уронена, повторена или переупорядочена, делает `Read` бросать `IOException`:

<!-- sample: samples/CryptoErrors.cs record-refused -->
```csharp
// A changed byte anywhere in a record: Read throws IOException.
byte[] changed = wireBytes.AsSpan().ToArray();
changed[30] ^= 0x80;
Exception? error = ReadAll(changed, keyB, ivB, keyA, ivA);
```

`Dispose` (или) `Shutdown`) отправляет заключительный отчет и `Read` 0 возвращается только после того, как один приходит.
связь, которая заканчивается без нее, может быть прервана кем-то посередине, поэтому `Read` И броски тоже.

`FromSharedSecret` Каждый конец посылает 32 случайных байта первым и смешивает их в ключи.
Подключение получает новые ключи, даже когда секрет в том, что одна из программ хранится долгое время. Конструктор, который принимает ключи и IV напрямую, не делает этого, поэтому дайте ему новые ключи для каждого соединения, как это происходит при рукопожатии TLS.

Что это еще не делает, так это говорит вам, кто находится на другом конце. Любой может отправить открытый ключ, так что кто-то в середине может запустить один обмен с каждой стороной. TLS решает это с сертификатами.

<a id="check-a-certificate"></a>
## Проверить сертификат

Сертификат гласит: «Этот открытый ключ принадлежит www.example.com», подписанный органом по сертификации. Собственный сертификат органа подписывается другим, вплоть до корня, которому ваша система (или вы) решили доверять. Сервер отправляет свой сертификат и те, которые между ним и корнем; проверяя его. - следить за этими подписями и проверять каждый сертификат на пути:

```
  www.example.com  ── signed by ──▶  intermediate CA  ── signed by ──▶  root CA
  (sent by the server)              (sent by the server)               (in your trust store)
   key, names, dates                 is a CA? may sign?                trusted as it is
```

Сертификаты загрузки из текста PEM (The Load Certificates from PEM text) `-----BEGIN CERTIFICATE-----` байты DER или форма:

<!-- sample: samples/Certificates.cs read -->
```csharp
X509Certificate2 leaf = X509Certificate2.CreateFromPem(LeafPem);
string subject = leaf.Subject;   // "CN=www.example.test, O=..."
string issuer = leaf.Issuer;
DateTime notAfter = leaf.NotAfter;   // local time; ToUniversalTime() for UTC
```

`MatchesHostname("www.example.com")` сообщает, является ли сертификат для этого хоста: он проверяет
имена в сертификате, wildcards (`*.example.com`Только одна метка) и IP-адреса.

`X509Chain` Дайте ему сертификаты, которые сервер отправил как `ExtraStore`И он строит
Цепь и проверяет ее:

<!-- sample: samples/Certificates.cs chain -->
```csharp
using X509Chain chain = new X509Chain();
chain.ChainPolicy.TrustMode = X509ChainTrustMode.CustomRootTrust;
chain.ChainPolicy.CustomTrustStore.Add(X509Certificate2.CreateFromPem(RootPem));
chain.ChainPolicy.ExtraStore.Add(inter);   // what the server sent
// Only for TLS servers:
chain.ChainPolicy.ApplicationPolicy.Add(new Oid("1.3.6.1.5.5.7.3.1"));
chain.ChainPolicy.RevocationMode = X509RevocationMode.NoCheck;
bool trusted = chain.Build(leaf);
```

`Build` проверяет, что каждая подпись проверяется, каждый сертификат находится в пределах своих дат, каждый эмитент является
CA разрешила подписывать сертификаты, и каждый сертификат предназначен для запрашиваемой цели (сервер TLS здесь). `chain.ChainStatus` Скажите, почему, с .NETФлаги: `NotTimeValid`,
`UntrustedRoot`, `PartialChain` (промежуточный отсутствует, или не подписан сертификат) и так далее.
`VerificationFlags` могут не учитывать некоторые из них, например, `IgnoreNotTimeValid` для испытательной машины
Чьи часы неправильные

Оставить `TrustMode` Вместо этого, чтобы доверять корням системы (см. [Корни системы](#the-systems-roots)).

| Что? | Поддерживаемый |
|---|---|
| Подписи | RSA PKCS #1 v1.5 (2048-8192 бит на практике) и ECDSA P-256, P-384, с SHA-256, 384 или 512 |
| Не приняты | SHA-1 (отказ в использовании, как это делают браузеры), RSA-PSS внутри сертификатов, P-521, Ed25519 |
| отзыв | Не проверено: набор `RevocationMode` to `NoCheck`- Слева от меня .NET"Неисправность"`Online`), `Build` доклады `RevocationStatusUnknown` Отказывается от цепи |
| Названия ограничений | проверенный как .NET on Linux Проверить их ()OpenSSLПравила: имена DNS, адреса электронной почты, URI, IP-адреса и имена каталогов в каждом сертификате в соответствии с CA, который их содержит, включая доверенный корень. `HasNotSupportedNameConstraint` |

Сертификат, который является некачественным броском `CryptographicException` Когда вы загружаете его:

<!-- sample: samples/CryptoErrors.cs bad-certificate -->
```csharp
// Bytes that aren't a certificate throw CryptographicException.
byte[] garbage = { 0x30, 0x82, 0x01, 0x00, 0x02, 0x01 };
Exception? error = Catch.Run(() => new X509Certificate2(garbage));
```

`Build` Сама по себе никогда не перебрасывает то, что есть в сертификатах, которые ей выдаются, поэтому проверяя, что такое сервер.
Отправленный не может закончить программу.

`RSA` и `ECDsa` Также работать самостоятельно, для подписей, которые не в сертификатах. Импортировать общественность
ключ`ImportSubjectPublicKeyInfo`, `ImportParameters`или `GetRSAPublicKey()` и
`GetECDsaPublicKey()` в сертификате) и звонить `VerifyData`Подписи ECDSA выпускаются в двух форматах:
.NETПо умолчанию r и s расположены бок о бок, а сертификаты и TLS используются
`DSASignatureFormat.Rfc3279DerSequence`.

<a id="the-systems-roots"></a>
## Корни системы

С `TrustMode` оставленный в одиночестве, `X509Chain` (и так далее) `SslStream`Они читаются один раз, когда цепочка нуждается в них, из первых, которые имеют любой:

| Где? | Корни |
|---|---|
| Любая цель | Файл PEM, названный `SSL_CERT_FILE` |
| Windows | магазин сертификатов ROOT (см. [Выбираем, чему доверять](use-https.md#choosing-what-to-trust) Для ловушки |
| Linux, macOS | PEM-пакет, который система сохраняет: `/etc/ssl/certs/ca-certificates.crt`, `/etc/ssl/cert.pem` и тому подобное |
| Android | `/system/etc/security/cacerts`Один файл на корень |
| WebAssemblyДОС, UEFIМикроконтроллеры | Нет, не надо: отдайте корни себе. `CustomRootTrust` |
