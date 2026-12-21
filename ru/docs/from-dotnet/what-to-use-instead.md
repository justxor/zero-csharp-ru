> Машинный перевод · [Оригинал](../../../docs/from-dotnet/what-to-use-instead.md)

---
title: What to use instead index: 4
---

<a id="what-to-use-instead"></a>
# Что использовать вместо

Язык - это тот, который вы знаете, и большая часть библиотеки, к которой вы обращаетесь, находится здесь. .NET Эта страница - карта для каждой вещи, которую вы используете в .NETЧто здесь использовать, и страница, которая его объясняет. "То же самое" означает .NET Код компилирует и дает .NETРезультаты. Он по-прежнему выделяет, как это происходит на .NETи обычные куча предметов остаются до выхода.
[проверенные временные рамки](../how-to/memory/temporary-scopes.md).
[Ваш первый порт](first-port.md) Это показывает более сложный случай.

После карты приходят вещи, которые компилируются как в .NET Но ведут себя по-другому, и то, что уже не компилируется.

<a id="console-and-text"></a>
## Консоль и текст

| In .NET | Здесь | Больше |
|---|---|---|
| `Console.Write`, `Console.WriteLine` | То же самое | [Текст формата](../how-to/text/format-text.md) |
| `Console.Out`, `Console.Error` | То же самое; нет цветов или курсоров | [Написать Stderr](../how-to/text/format-text.md#write-to-stderr-console.error) |
| `Console.ReadLine` | то же самое; `In.ReadLine(buffer)` в петле | [Прочитать ввод](../how-to/text/read-input.md) |
| `Console.ReadKey`, `KeyAvailable` | То же самое, на каждую цель | [Читать ключи](../how-to/text/read-input.md#read-keys-one-at-a-time) |
| `int.Parse`, `double.TryParse` | То же самое | [Парные числа](../how-to/text/read-input.md#parse-numbers) |
| `$"..."`, `string.Format` | Для вывода консоли формат напрямую с `Console.WriteLine` | [Текст формата](../how-to/text/format-text.md#nets-format-strings-tostring-string.format-and-tryformat) |
| `StringBuilder` | По возможности, повторно использовать застройщика. | [Добавить в Строитель](../how-to/text/format-text.md#append-to-a-builder-strbuilder.append) |
| `char.IsLetter`, `Encoding.UTF8` | То же самое | [Персонажи и кодировки](../concepts/strings.md#characters-and-encodings) |
| `CultureInfo`, `string.Compare` | То же самое, со встроенными культурами. | [Культура](../concepts/strings.md#cultures) |
| `decimal`, `Math.Round` | То же самое | [Круглая стоимость](../how-to/text/format-text.md#round-a-value-math.round-and-decimal.round) |
| `Regex` | Используйте Zero API шаблонов. Никаких ссылок или обходных путей | [Совпадение моделей](../how-to/text/match-patterns.md) |
| `Utf8JsonReader`, `Utf8JsonWriter`, `JsonDocument`, `JsonNode` | То же самое | [Читать и писать JSON](../how-to/text/read-and-write-json.md) |
| `JsonSerializer` | То же самое, с a `[JsonSerializable]` контекст | [Сериализация JSON](../how-to/text/serialize-json.md) |
| `XmlReader`, `XmlWriter`, `XDocument`, `XmlDocument` | То же самое | [Читать и писать XML](../how-to/text/read-and-write-xml.md) |
| `XmlSerializer` | То же самое, написанное в момент сборки | [Сериализация XML](../how-to/text/serialize-xml.md) |

<a id="memory-and-collections"></a>
## Память и коллекции

| In .NET | Здесь | Больше |
|---|---|---|
| сборщик мусора | Обычный `Main` Для одного пробега, [временные рамки](../how-to/memory/temporary-scopes.md) для повторных работ | [Память без ГК](../concepts/memory.md) |
| `List<T>`, `Dictionary`, `HashSet<T>`, `Queue<T>`, `Stack<T>` | Повторное использование коллекции или хранение коротких списков в проверенном объеме | [Выберите коллекцию](../how-to/memory/choose-a-collection.md) |
| `PriorityQueue<TElement, TPriority>` | Используйте Zero Приоритетная очередь API | [Очередь и приоритеты](../how-to/memory/choose-a-collection.md#queues-stacks-and-priorities) |
| `LinkedList<T>` | Используйте Zero Связанный список API | [Связанный список](../how-to/memory/remove-items-one-by-one.md#a-linked-list-you-can-remove-from) |
| Линк.`System.Linq`) | То же самое (от SDK 0.22.0 на); выделяется, поэтому в горячем цикле `AsQuery()` (`lib/Seq.cs`) | [Запросить данные](../how-to/memory/query-data.md) |
| `GC.GetTotalAllocatedBytes` | Подсчитывает обычные кучные распределения в родных зданиях | [Проверь петлю](../how-to/memory/query-data.md#check-that-a-loop-allocates-nothing) |
| Профильер памяти | `ZeroAllocationReport` | [Объекты, которые накапливаются на куче](../how-to/memory/find-memory-leaks.md#objects-that-pile-up-on-the-heap) |
| `NativeMemory`, `Marshal.AllocHGlobal` | `NativeMemory` | [Свободная память о себе](../how-to/memory/free-memory-yourself.md) |
| `Lazy<T>` | То же самое | [Восстановление от ошибок](../how-to/errors/recover-from-errors.md) |
| Тест, который не выделяют методом | `[NoAlloc]`Предупреждение о сборке (ZERO027) | [Убедитесь, что метод никогда не выделяет и не ждет](../how-to/memory/check-a-method-never-allocates.md) |

<a id="errors"></a>
## ошибки

| In .NET | Здесь | Больше |
|---|---|---|
| `try`/`catch` | `Catch.Run`, который возвращает исключение | [Восстановление от ошибок](../how-to/errors/recover-from-errors.md) |
| `finally`, `using` | То же самое, но a `throw` пропустить их | [Ничто не бегает по дороге назад](../how-to/errors/recover-from-errors.md#nothing-runs-on-the-way-back) |
| Исключение из ожидаемого провала | A `Try` метод или союз | [пределы](../concepts/limits.md) |
| `Debug.Assert` | То же самое | [пределы](../concepts/limits.md) |
| `Contract.Requires`, `Contract.Ensures` | То же самое, проверенное DotNetProve через [`scripts/prove/check.sh`](../how-to/errors/prove-with-contracts.md#run-it) | [`Contracts.cs`](https://github.com/OnurGumus/zero-csharp/blob/master/zerocore/System/Contracts.cs) |

<a id="concurrency"></a>
## параллелизм

| In .NET | Здесь | Больше |
|---|---|---|
| `Task`, `async`/`await`, `Task.Run`, `Task.Delay` | То же самое, на волокнах в одной нити | [Используйте асинхронизацию и ждите](../how-to/concurrency/use-async-and-await.md) |
| `new Thread(...)` | No `Thread`; `Task.RunOnThread` | [Еще одна нить](../how-to/concurrency/run-in-parallel.md#run-a-blocking-call-on-another-thread) |
| `Thread.Sleep` | `Fiber.Sleep`или `await Task.Delay` | [спать](../how-to/concurrency/use-fibers.md#sleep) |
| `Parallel.For`, `ForEach`, `Invoke` | То же самое, плюс `Parallel.For(from, to, state, body)` | [Пробег параллельно](../how-to/concurrency/run-in-parallel.md) |
| `lock`, `Interlocked`, `Monitor`, `SemaphoreSlim` | То же самое | [Заблокировать общие данные](../how-to/concurrency/run-in-parallel.md#lock-shared-data) |
| `System.Threading.Channels` | Связанные и неограниченные каналы на одной нити | [Каналы](../how-to/concurrency/use-async-and-await.md#await-a-channel) |
| `CancellationToken`, `TimeProvider` | То же самое | [отменять](../how-to/concurrency/use-async-and-await.md#cancel) |
| `System.Threading.Timer`, `PeriodicTimer` | То же самое | [Пожар на таймере](../how-to/concurrency/use-async-and-await.md#fire-on-a-timer) |

<a id="files-and-the-system"></a>
## Файлы и система

| In .NET | Здесь | Больше |
|---|---|---|
| `File.ReadAllText`, `WriteAllText`, `ReadAllLines`, `Exists` | То же самое; также `Try` формы, которые возвращаются `false` | [Целый файл](../how-to/system/read-and-write-files.md#a-whole-file-at-once) |
| `File.OpenRead`, `File.Create` | Возвращение `FileStream` Для струнных путей, а `File` Рукоятка для пролетов | [Открытый файл](../how-to/system/read-and-write-files.md#an-open-file) |
| `FileInfo`, `DirectoryInfo` | Базовые метаданные, `Refresh` и `Delete` | [Посмотрите на файл](../how-to/system/read-and-write-files.md#copy-move-and-look-at-a-file) |
| `Directory.CreateDirectory`, `Delete`, `Move` | Струнные перегрузки бросают, размах перегрузок возвращает `FileError` | [Создавать каталоги](../how-to/system/work-with-paths-and-directories.md#create-and-delete-directories) |
| `EnumerateFiles`, `EnumerateDirectories`, `GetFiles`, `GetDirectories` | Один каталог за один раз | [Перечислить каталог](../how-to/system/work-with-paths-and-directories.md#list-a-directory) |
| `Path.GetFileName`, `GetExtension`, `GetDirectoryName`, `GetPathRoot` | струны или пролеты, как в .NET | [Части одного пути](../how-to/system/work-with-paths-and-directories.md#the-parts-of-a-path) |
| `Path.Combine`, `Join`, `GetFullPath`, `GetRelativePath`, `GetTempPath` | `Combine` и `Join` взять две или три части | [Присоединяйтесь к путям](../how-to/system/work-with-paths-and-directories.md#join-and-tidy-paths) |
| `Stream`, `FileStream`, `MemoryStream`, `StreamReader` | То же самое | [Используйте потоки](../how-to/system/use-streams.md) |
| `Process.Start` | То же самое, .NET API 11 | [Стартовые программы](../how-to/system/start-programs.md) |
| `Environment.GetEnvironmentVariable`, `Exit` | То же самое | [Окружающая среда](../how-to/system/use-the-environment.md) |
| `DateTime`, `DateTimeOffset`, `TimeZoneInfo` | То же самое; нет базы данных часового пояса | [Даты и время](../how-to/system/work-with-dates-and-times.md) |
| `Stopwatch` | То же самое | [Время измерения](../how-to/system/work-with-dates-and-times.md#measure-how-long-something-takes) |
| `new Random()`, `Random.Shared` | То же самое | [Кости для ролла](../how-to/system/use-random-numbers.md#roll-dice) |
| `Guid.NewGuid` | То же самое, когда есть случайный источник | [Уникальные идентификаторы](../how-to/network/use-cryptography.md#unique-identifiers) |

<a id="network-and-the-web"></a>
## Сеть и Интернет

| In .NET | Здесь | Больше |
|---|---|---|
| `TcpClient`, `TcpListener`, `Socket`, `Dns` | То же самое, на волокнах | [Используйте сеть](../how-to/network/use-the-network.md) |
| АСП.NET Основные минимальные API | [ZeroCSharp.HttpServer](../how-to/network/serve-http.md) | Нативный HTTP-слушатель с явными маршрутами и метаданными JSON |
| Куки и аутентификация на предъявителя | [ZeroCSharp.Подлинность](../how-to/network/serve-http.md#protect-a-route) | Сеансы в памяти, проверка токенов приложений и политика маршрутов |
| `Results.ServerSentEvents` | [ZeroCSharp.HttpServer](../how-to/network/serve-http.md#stream-server-sent-events) | Потоковые строки или `SseItem<string>` Значения HTTP |
| `ClientWebSocket` | [ZeroCSharp.Http](../how-to/libraries/optional-libraries.md#connect-to-a-websocket) | коренной WebSockets С помощью URL для `ws://` or `wss://` |
| `HttpClient` | [ZeroCSharp.Http](../how-to/libraries/optional-libraries.md#http-and-https) | HTTP/1.1 над розетками или на веб-странице |
| `System.IO.Compression` | [ZeroCSharp.Сжатие](../how-to/libraries/optional-libraries.md#compression-and-zip-files) | DEFLATE, gzip, zlib и классический ZIP |
| `Microsoft.Extensions.Configuration` | [ZeroCSharp.Конфигурация](../how-to/libraries/configuration.md) | Настройки запуска из памяти, JSON, среды и аргументов |
| `Microsoft.Extensions.Logging` | [ZeroCSharp.Логгинг](../how-to/libraries/structured-logging.md) | Отдельный API для JSON Lines с типизированными полями и фильтрацией уровней |
| `Microsoft.Extensions.Caching.Memory` | [ZeroCSharp.MemoryCache](../how-to/libraries/optional-libraries.md#cache-values) | Сроки исчерпания, ограничения по размеру и выселение |
| `SHA256.HashData`, `HMACSHA256.HashData`, `AesGcm`, `RandomNumberGenerator` | То же самое | [Используйте криптографию](../how-to/network/use-cryptography.md) |
| Блейз WebAssembly | Модуль, который вызывает страница, десятки КБ | [Создавайте веб-компоненты](../how-to/web/make-web-components.md) |
| WinFormsWPF, MAUI | Нет, SDL 3 для окна | [Создайте игровое окно](../how-to/platforms/make-a-game-window.md) |

<a id="building-and-native-code"></a>
## Строительный и родной код

| In .NET | Здесь | Больше |
|---|---|---|
| `System.Reflection`, `Activator.CreateInstance` | `Zero.Reflection` для выбранных типов или генераторов источников | [Используйте рефлексию](../how-to/libraries/use-reflection.md), [Создайте код](../how-to/libraries/generate-code-at-build-time.md) |
| NuGet пакеты | Zero библиотеки для `zero03` | [Создать библиотеку](../how-to/libraries/create-a-library.md) |
| `[DllImport]`, `[LibraryImport]` | То же самое, без марсельских | [Библиотеки C Call C](../how-to/platforms/call-c-libraries.md) |
| `[UnmanagedCallersOnly]`, `NativeLib=Shared` | То же самое | [Построить родную библиотеку](../how-to/libraries/build-a-native-library.md) |
| `Avx2.IsSupported` в свободное время | При строительстве принято решение (`ZeroInstructionSet`) | [Используйте SIMD](../how-to/speed/use-simd.md) |

<a id="things-that-compile-but-behave-differently"></a>
## Вещи, которые компилируются, но ведут себя по-разному

- **A `catch` Блок никогда не бежит.** A `throw` Завершает программу, если `Catch.Run` Ждать, и
  пропустить `finally` блоки и `using` вывозить на своем пути
  ([Восстановление от ошибок](../how-to/errors/recover-from-errors.md)).
- **Объекты на родной куче остаются до выхода.** Вставить краткосрочные ассигнования в
  [временный охват](first-port.md#step-2-free-each-round) Внутри петли.
- **Debug build может печатать `leak:` и `growth:` линии** стандартная ошибка, для повторных утечек ресурсов ([Найти утечки](../how-to/memory/find-memory-leaks.md#read-the-exit-report)).
- **Струны сортируют по коду символов, пока вы не выберете культуру**: `"Banana"` перед `"apple"`Как
  .NET с `InvariantGlobalization` ([Культура](../concepts/strings.md#cultures)).
- **`HashCode` То же самое на каждом бегу**: нулевой режим не имеет ничего случайного в запуске, чтобы посеять его.
- **Положение, которое перекрывает только `Equals(object)` Выделить на каждое сравнение.** Осуществление
  `IEquatable<T>` ([пределы](../concepts/limits.md)).
- **A `Type` У него нет имени.** `typeof` и `GetType()` Сравнение типов: класс без своего собственного
  `ToString` отпечатки `object`.
- **Генерическая дисперсия в литьях** Может остановить программу. `List<string>` непосредственно в том месте, где
  `IEnumerable<object>` На C64, Commander X16 и Uno R4, сначала
  [Возможность альтернативной отправки](../concepts/what-works.md#casts-and-variance) или использовать `names.Cast<object>()`.
- **`Avx2.IsSupported` является постоянной**, `true` Только когда в сборке названы имена команд.
- **`[ModuleInitializer]` не бегать** на C64, Commander X16, микроконтроллеры или в
  родная библиотека.
- **`Environment.NewLine` is `"\n"`** На каждую цель, Windows Включая.
- **A `throw` внутри `Parallel.For`Тело завершает программу**Даже внутри а `Catch.Run`Если только не
  Тело имеет `Catch.Run` собственной ([Пробег параллельно](../how-to/concurrency/run-in-parallel.md)).

[пределы](../concepts/limits.md) Имеет полный список и известные вопросы.

<a id="what-no-longer-compiles"></a>
## Что больше не компилируется

- **Классика `unsafe` Код.** Код здесь построен с C#Обновленные правила безопасности памяти: `unsafe`
  обозначает линию, в которой используется указатель, и абоненты участника выбирают. C# CS9389, в том числе
  CS9377, CS9360 и CS9362; [Безопасность памяти
  правила](../concepts/safety-rules.md#errors-from-classic-unsafe-code) Что означает каждый и что
  Вместо этого писать.
- **.NET Размышления.** Свойства, методы и конструкторы по известным типам см.
  [Zero.Размышления](../how-to/libraries/use-reflection.md)Заменить `Emit` и `dynamic` с
  Явные вызовы или [генератор источника](../how-to/libraries/generate-code-at-build-time.md).

<a id="next"></a>
## Следующий

- [Ваш первый порт](first-port.md)Маленькая программа, которая двигалась в три шага.
- [Порт .NET программа](port-a-dotnet-program.md) У вас уже есть один компонент за раз.
- [Ваша первая программа](../get-started/install-with-dotnet.md)Если вы не: `dotnet new zero`
  и `dotnet build`.
- [Zero режим](../concepts/zero-mode.md) Объясняет, что заменило время выполнения.
