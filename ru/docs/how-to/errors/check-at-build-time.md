> Машинный перевод · [Оригинал](../../../../docs/how-to/errors/check-at-build-time.md)

---
title: Let the build check your code index: 4
---

<a id="let-the-build-check-your-code"></a>
# Пусть сборка проверяет ваш код

Сервер отображает размер файла как `4 KB` or `500 B`Он строит список имен единиц один раз и сохраняет его для каждого запроса. Это звучит эффективно. Почему это может быть так? **второй** Это просьба, которая не срабатывает?

```text
Request 1   make ["B", "KB"] in request memory    save it in a static field
End         free request memory                  field still points there
Request 2   look up "KB"                         read freed memory
```

Если сервер форматирует размер во время запуска, список уже существует до запроса 1 и ошибка остается скрытой. Тест может проходить каждый раз только потому, что он запускает сервер по-разному.

SDK проверяет компилируемый C# or F# Код для таких ошибок во время
`dotnet build`Предупреждение, начинающееся с `ZERO` указывает на линию, которая
Мы прочитаем одно предупреждение, отремонтируем кэш, а затем посмотрим на правила прерываний и совместно используемую память.

Вот код, который создает массив на первом вызове. Статическое поле сохраняет ссылку между вызовами.

```csharp no-sample
static string[] s_units;

public static string Unit(int i)
{
    if (s_units == null)
        s_units = new[] { "B", "KB" };
    return s_units[i];
}
```

`dotnet build` Предупреждения в магазине:

```text
Program.cs(25,13): warning ZERO025: Caches.Unit fills the static
  Caches.s_units outside a static constructor. If that first happens
  inside an object scope (Arena.AllocateObjectsHere, OpenObjectScope),
  what it stores is in the scope's arena, and the static keeps pointing
  at it after the scope frees it. Fill it in a static constructor, or
  under `using (ObjectAllocator.Lasting())`; or, if what it stores can't
  come from a scope, mark the field [ScopeSafe("why", nameof(Unit))].
```

In .NET - сборщик мусора сохраняет массив живым. `new` Помещает массив туда, куда в этот момент идут объекты. `Unit` входит внутрь
[объектная область](../../concepts/glossary.md#object-scope)блок, все объекты которого освобождены
Когда он заканчивается, массив идет вместе с ними. `s_units` Затем указывает на свободную память, и следующий звонок читает все, что было помещено туда с тех пор.

И это одно из самых запоминающихся имен. `ObjectAllocator.Lasting()` Что в ней делается, то и остается для всей программы:

<!-- sample: samples/Arena.cs lasting -->
```csharp
// A cache a static fills the first time it's needed. That first time
// may be inside an object scope, whose arena frees what it made;
// Lasting() makes the cache with calloc instead, for the whole program.
static string[]? s_units;

static string Unit(int power)
{
    if (s_units == null)
        using (System.Runtime.ObjectAllocator.Lasting())
            s_units = new string[] { "B", "KB", "MB", "GB" };
    return s_units[power];
}
```

<a id="the-warnings"></a>
## Предупреждения

| Предупреждение | О чем сообщает | Читать далее | Выключите чек с |
|---|---|---|---|
| Зеро025 | Статическое поле, заполненное вне статического конструктора | [Статический заполненный на первом использовании](#a-static-filled-on-first-use-zero025) | `ZeroStaticsCheck=false` |
| Зеро027 | обработчик прерываний или `[NoAlloc]`/`[NoLock]` Способ, который выделяет или может ждать | [Код, который работает в прерывании или сигнале](#code-that-runs-in-an-interrupt-or-a-signal-zero027) | `ZeroHandlersCheck=false` |
| Зеро028 | Арена, `ArenaList` or `Dict` Используется двумя нитями одновременно | [Арена или список, разделяемый между потоками](#an-arena-or-list-shared-between-threads-zero028) | `ZeroThreadCaptureCheck=false` |
| Зеро007 | F# Код, который вызывает `unsafe` не объясняя, почему это безопасно | [Правила безопасности памяти](#the-memory-safety-rules) | |

другой `ZERO` сообщения, о файле проекта, нативном коде и генераторах, находятся в
[Другие сообщения ZERO](#other-zero-messages) В конце.

<a id="hide-a-warning-or-make-it-an-error"></a>
### Скрыть предупреждение или сделать ошибку

Каждый из них - предупреждение, а не ошибка. В файле проекта:

| To | Писать |
|---|---|
| спрячьте | `<NoWarn>$(NoWarn);ZERO025</NoWarn>` |
| Чтобы остановить строительство | `<WarningsAsErrors>ZERO025</WarningsAsErrors>` |
| Пропустить сам чек и время, которое он занимает | свойство в последней колонке таблицы выше, например, `<ZeroStaticsCheck>false</ZeroStaticsCheck>` |

<a id="where-they-run"></a>
### Куда они бегут

- ZERO025, ZERO027 и ZERO028 работают для C# и F#в программах и библиотеках, на каждую цель
  кроме .NET (`ZeroTarget=dotnet`), чья среда выполнения не нулевая и чьи объекты мусор
  Коллекционер держит.
- Они поставляются с SDK 0.22.0: 0.21.0 не имеет ни одного из них.

<a id="a-static-filled-on-first-use-zero025"></a>
## Статический заполненный при первом использовании (ZERO025)

Пример в верхней части страницы показывает ошибку. Есть три выхода, как говорится в предупреждении:

- **Статический конструктор** (или инициализатор поля, который является одним из них). То, что он делает, никогда не находится в точке, где он находится.
  Предпочитаю, когда можно сделать стоимость при запуске.
- **`ObjectAllocator.Lasting()`** Вокруг магазина, когда стоимость должна ждать своего первого использования.
  Объекты, сделанные внутри, идут к куче для всей программы, независимо от того, какой объем открыт.
  Пример в верхней части использует его.
- **`[ScopeSafe]`** на поле, когда то, что метод хранит, не может исходить из области, такой как
  Дайте причину и назовите каждый метод, чьи магазины он охватывает:

  ```csharp no-sample
  [ScopeSafe("the program's own writer, passed in", nameof(SetLog))]
  static TextWriter s_log;

  public static void SetLog(TextWriter log) => s_log = log;
  ```

  Магазин из любого другого метода все еще предупреждает, и так же делает метод, названный, который больше не хранит в магазинах.
  поле: причина остается рядом с кодом, о котором идет речь.

Что считается, а что нет:

- **Без предупреждения** для магазинов `null`Буквальное или другое статическое значение, а также для лямбда
  тот C# кэш компилятора в статике, который вы не можете перемещать.`Arena.DebugChecks` Найти те, которые когда
  Программа работает.
- **Магазин в лямбде, местная функция, `async` метод, а F# закрытие или `task { }`**
  Засчитывается как функция, в которой она записана.
- **In F#**модуль `let mutable` и тип `static let mutable` заполненный снаружи
  Собственная инициализация модуля или типа предупреждает об этом.

[Заполненные кэши при первом использовании](../memory/run-dotnet-code-in-an-arena.md#caches-filled-on-first-use)
Объясняет память.

В SDK 0.22.0 ошибка для `ZeroNativeSource` чей `Feature` В именах без переключателя функций также используется ZERO025. Эта ошибка теперь имеет собственный код, ZERO029.
[Написать C и сборку](../libraries/write-c-and-assembly.md).

<a id="code-that-runs-in-an-interrupt-or-a-signal-zero027"></a>
## Код, который работает в прерывании или сигнале (ZERO027)

Обработчик прерываний на микроконтроллере работает между любыми двумя инструкциями остальной части программы, и так же обработчик сигналов на Linux or macOSДве вещи идут не так, что не может пойти не так в обычном коде:

- **Распределение.** Если прерванный код был внутри `malloc`- Руководитель `malloc` Найдет, что
  Половину изменили, и развращают.
- **Жду замка.** Если прерванный код держит замок, он не может отпустить, пока не будет
  Повторяйте, и повязка будет ждать вас вечно.

В коде не видно: `x.ToString()` распределяется, и так же `$"..."` Это превращается в струну; `lock` Итак, сборка следует за каждым вызовом, который делает обработчик, в библиотеку и FSharp.Core, и предупреждает цепочкой вызовов, которая приводит к выделению или ожиданию:

```csharp no-sample
[UnmanagedCallersOnly]
public static void Prints() => Console.WriteLine(s_ticks.ToString());
```

```text
warning ZERO027: Handlers.Prints runs in an interrupt and allocates:
  Int32.ToString: System.Number::FormatInt64: ... An interrupt or a signal
  can come in the middle of malloc, which the allocation would corrupt.
  Keep it to fixed memory (static fields, stackalloc, a RingBuffer made
  beforehand).
```

Руководитель - это метод, переданный `Interrupts.Attach`, `Board.StartTicks` or `Pin.OnChange`Держите его на прилавках, флагах и значках, с `Volatile` и `Interlocked` вместо того, чтобы `lock`Этот от образца Пико 2 проходит:

<!-- sample: samples/Blink.cs handler -->
```csharp
// 20 times a second; every fifth tick turns the LED over: two blinks
// a second.
[UnmanagedCallersOnly]
static void OnTick()
{
    s_ticks++;
    if (s_ticks % 5 == 0)
    {
        Board.Led(!Board.LedIsOn);
        s_toggles++;
    }
}
```

[Строится для микроконтроллеров](../platforms/build-for-microcontrollers.md#the-led-registers-and-interrupts)
Показывает кураторов в целой программе.

<a id="mark-your-own-methods"></a>
### Отметьте свои собственные методы

`[NoAlloc]` По его словам, метод не должен выделяться. `[NoLock]` Он говорит, что не должен ждать замка, спать.
или переключатель волокон. Оба покрывают свой собственный код и все, что он вызывает. На рабочем столе пометьте собственный обработчик сигналов (тот, который вы установили с помощью компьютера). `sigaction` через P/Invoke: сборка не находит его, поскольку находит обработчика прерываний. F# И еще:

<!-- sample: sdk/test/fixtures/fshandlers/Program.fs marks -->
```fsharp no-check reason="an SDK test fixture: the SDK tests build it"
[<NoAlloc; NoLock>]
let counts () = Interlocked.Increment &ticks |> ignore

[<NoAlloc>]
let makesList () = [ ticks; ticks ] |> List.length // warns

[<NoAlloc>]
let prints () = Console.WriteLine(string ticks) // warns

[<NoLock>]
let locks () = lock gate (fun () -> ticks <- ticks + 1) // warns
```

```text
warning ZERO027: Program.locks is marked [NoLock] and may wait for a lock:
  ... If the code it interrupted holds the lock, it waits forever. Use
  Volatile and Interlocked instead.
```

<a id="which-target-it-checks-against"></a>
### На какую цель он нацелен

Библиотека выделяет и запирает в разных местах по каждой цели. `lock` Ждет на мутексе pthread LinuxИ держит прерывания на Pico 2. Так что чек использует одну из пяти групп.

| Цели | Предупреждение библиотеки начинается с |
|---|---|
| Linux, macOSiOS, Android | `on Linux, macOS, iOS, Android: ...` |
| Windows, UEFI | `on Windows, UEFI: ...` |
| C64, командир X16 | `on the C64, the X16: ...` |
| Микроконтроллеры | `on the microcontrollers: ...` |
| WebAssembly | `on WebAssembly: ...` |

- **Программа** Проверяется на группу своей цели и проверяет только свой код.
- **Библиотека** проверяется на всех пяти одновременно, так как его код может оказаться в программе для
  - Называется группа, для которой цепь. - Нативная библиотека.`NativeLib`
  `Shared`), построенный для одной цели, проверяется как программа.

<a id="what-it-cant-see"></a>
### Что он не может видеть

- **Звонок через делегата, интерфейс или виртуальный метод, или указатель функции** мог бы
  Запустите что угодно: чек сообщает, что это "код вызова, который чек не видит". Назовите статический метод
  Если вы знаете, какая реализация работает, вы можете
  [Примите этот призыв с `HandlerSafe`](../memory/check-a-method-never-allocates.md#accept-a-call-you-have-checked).
  `#pragma warning disable ZERO027` Это не имеет никакого эффекта, потому что проверка выполняется после компиляции.
- **Неразрешенный адрес обработчика** Предупреждение, где оно прилагается.
- **Метод другой библиотеки, переданный в качестве обработчика** Об этом тоже сообщается.
  `[NoAlloc, NoLock]` В библиотеке, где она построена, проверяется.
- **Общий штат.** Печать буквального от обработчика ничего не выделяет, но если основная программа
  Находясь в середине печати, текст обработчика попадает внутрь его линии.
- **Неявные проверки.** Неудачные границы или нулевая проверка в обработчике прерывания дает
  собственный куратор `Catch.Run` Если нет одного, программа прекращается без
  В вашем собственном обработчике сигналов чек может выделить сборку, которая предупреждает о том, что
  создание исключения в программе, даже если обработчик вызывает помощника;
  Библиотечные сводки опускают выделения, ограниченные путями неудачи.

<a id="an-arena-or-list-shared-between-threads-zero028"></a>
## Арена или список, разделяемый между потоками (ZERO028)

`List<T>` не является безопасным в .NET либо, но в .NET Раса развращает только этот список.
[арена](../../concepts/glossary.md#arena), а `ArenaList` или `Dict` делится памятью с
Все остальное на арене, поэтому две нити, растущие одна за раз, могут раздавать одни и те же байты дважды. `Arena.DebugChecks` останавливает программу Debug, которая делает это, когда время показывает это
([Две нити с использованием одной арены](../memory/catch-arena-mistakes.md#two-threads-using-one-arena-or-collection)).
Сборка находит его в коде. Сообщается о двух формах.

**Lambda нити делится коллекцией с методом, который ее начал.** Метод использует
Перечислите еще раз, прежде чем ждать нити:

```csharp no-sample
ArenaList<int> list = ArenaList<int>.Create(s_arena);
Task t = Task.RunOnThread(() => { list.Add(1); });
list.Add(2); // warns: the thread may be adding at the same moment
t.Wait();
```

```text
Program.cs(25,9): warning ZERO028: Program.UsedBeforeWait uses list after
  giving it to a thread (Task.RunOnThread), before waiting for that
  thread. An arena, ArenaList or Dict must not be used by two threads at
  once: give each thread its own, wait for the thread first, or take a
  lock around it.
```

двигаться `t.Wait()` (или) `await t`) раньше `list.Add(2)` Поправьте, и чек это увидит.

**Тело параллельной петли изменяет ту, которую достигает каждая нить.** A `Parallel.For` тело или а
параллельный запрос `Where` or `Select`, добавляет, растет, удаляет или выделяет на одной и той же арене или коллекции на каждой нити, вне `lock`:

```csharp no-sample
StrDict<int> names = StrDict<int>.Create(s_arena);
Parallel.For(0, 100, names, static (d, i) => d.Set("n", i)); // warns
```

```text
Program.cs(79,9): warning ZERO028: Program.AddsThroughStrDict the body
  given to Parallel.For changes state (StrDict`1::Set -> StrDict`1::Grow
  -> Arena::AllocArray), on every thread at once. ...
```

Она следует за телом в то, что называется библиотекой, включая: `StrDict` Это арена, которая растет в своей арены.
[Дайте каждой нити свою собственную арену](../concurrency/run-in-parallel.md#give-each-thread-its-own-arena)
спектакля или а `lock` вокруг перемен.

О чем не сообщается:

- **Чтение из каждой нити**И каждая нить пишет свой собственный пункт на месте
  (`list.Set(i, x)`Сквозь `[i]`Это обычная параллельная петля.
- **Волокна, `Task.Run` и `async` код**Все они тянутся по нитке, которая их завела.

Чего не следует проверка:

- вызов делегата или интерфейса;
- a статическое поле, за исключением собственного кода тела `[ThreadStatic]` каждый из них является своим;
- Использование в методе, называемом после `Task.RunOnThread`.

Это требует любого `lock` в обоих местах, чтобы быть одним и тем же замком, и не считается `Monitor.TryEnter` or
`SemaphoreSlim` как один.

<a id="the-memory-safety-rules"></a>
## Правила безопасности памяти

The C# Сам компилятор проверяет больше, чем вы можете использовать. C# 15 обновленных правил безопасности памяти: отмена ссылки на указатель требует `unsafe` блок, и поэтому вызывает член, отмеченный `unsafe`таких как `Arena.Reset` or `ArenaList.AsSpan`Это ошибки, а не предупреждения. [Правила безопасности памяти](../../concepts/safety-rules.md) Объясните им и ошибки, которые вы увидите.

F# не имеет `unsafe` блок, поэтому вместо этого SDK предупреждает (ZERO007), где функция вызывает `unsafe` Член без `[<Safety "why">]` знак
([Почему небезопасный звонок безопасен](../fsharp/write-fsharp.md#say-why-an-unsafe-call-is-safe)).

<a id="checked-temporary-scopes"></a>
## Проверенные временные рамки

Нативный SDK строит чеки [временные рамки](../memory/temporary-scopes.md) Даже без `[NoEscape]`Две ошибки останавливают строительство.

- **Зеро035** Выявляет возможный побег или считывание после удаления.
  Если отчет нуждается в подсчете, прочитайте его до закрытия области и сохраните номер.
- **Зеро036** - значит, что проверяющий не может проверить область действия.
  - собственные выделения, даже если вы только передадите ему номер.
  Если вам нужно поставить арена самостоятельно, просмотрите
  [Правила ручного пожизненного](../memory/run-dotnet-code-in-an-arena.md).

**Зеро037** Это предупреждение. Признанный F# Запросник будет использовать обычный
Обработчик по-прежнему возвращает свой запрос, но звонивший
`let!` Продолжения могут накапливаться. Держите только скалярные счетчики и
Руководитель в [Запросить цикл](../memory/temporary-async.md#await-requests-in-an-f-loop)Чтобы отклонить откат в CI, беги `dotnet build -warnaserror:ZERO037`Измерьте цикл, так как непрямые вызовы могут остаться незамеченными.

The .NET Цель использует ГК и пропускает этот пропуск. Прямая бфлат строит также обход. Пропуск не проверяет произвольный `OpenObjectScope()` Звонки.

<a id="checks-that-prove"></a>
## Проверки, которые доказывают

Предупреждения выше ищут шаблоны. [DotNetProve](../../concepts/glossary.md#dotnetprove), отдельный инструмент, доказывает свойства метода для каждого ввода:

- [NoEscape](prove-with-contracts.md#check-row-lifetimes-with-noescape) Найдены ссылки, которые
  Может пережить объектный охват.
- [NoThrow](prove-with-contracts.md#check-for-exceptions-with-nothrow) Проверить, что метод
  не делает никаких исключений из действительных входов.

Пробеги оба по отдельности DotNetProve; [Оформление и подтверждение договоров](prove-with-contracts.md) Показывает как.

<a id="other-zero-messages"></a>
## Другие сообщения ZERO

другой `ZERO` Коды - это файл проекта, нативный код и генераторы кода. Некоторые останавливают сборку, а некоторые предупреждают; каждое сообщение называет, что изменить. Страница, которая объясняет каждый:

| Код | О чем речь | Видишь? |
|---|---|---|
| Зеро001 | `TargetFramework` or `TargetFrameworks` В нулевом проекте | [Построить ошибки](../../from-dotnet/port-a-dotnet-program.md#build-errors) |
| Зеро002 | Библиотека, построенная с более новым SDK, чем проект | [Поделитесь им как пакетом](../libraries/create-a-library.md#share-it-as-a-package) |
| Зеро003 | an F# Программа без точки входа | [Писать F#](../fsharp/write-fsharp.md) |
| Зеро005 | an F# Функция, которую не может экспортировать библиотека | [Построить родную библиотеку](../fsharp/write-fsharp.md#build-a-native-library) |
| Зеро006 | F#: a `ref struct` Пройденное государством `ref` to `Arena.Scratch` | [Используйте CRIPS ОЗУ](../memory/use-scratch-memory.md#the-smallest-example) |
| Зеро007 | F#: `unsafe` Звонок без `[<Safety>]` знак | [Правила безопасности памяти](#the-memory-safety-rules) |
| Зеро008 | экспорт библиотеки, которая использует структуру из другой сборки | [Назовите это от .NET](../libraries/build-a-native-library.md#call-it-from.net) |
| Зеро010 | Библиотека C, чтобы связать, что не найдено | [Где находится библиотека](../platforms/make-a-game-window.md#where-a-library-is-found) |
| Зеро011 | a `ZeroLinkLibrary` Файл вне проекта, который не упакован | [Связывание: ZeroLinkLibrary](../platforms/make-a-game-window.md#linking-zerolinklibrary) |
| ZERO012, ZERO013 | a `[LibraryImport]` метод, который не может быть сделан, или нуждается в маршаллинге | [DllImport и LibraryImport](../platforms/call-c-libraries.md#dllimport-and-libraryimport) |
| Зеро014 | a .NET SDK старше 10.0.400 | [Построить ошибки](../../from-dotnet/port-a-dotnet-program.md#build-errors) |
| Зеро015 | недействительным, например, F# боксировать с размахом | [Чего не хватает](../fsharp/write-fsharp.md#whats-missing) |
| Зеро016 | Для построения .NET Это не может продолжаться | [Построить ошибки](../../from-dotnet/port-a-dotnet-program.md#build-errors) |
| Зеро017 | a `[Comptime]` Тип, чей статический конструктор все еще работает в стартапе | [Постройте таблицы во время компиляции](../libraries/build-tables-at-compile-time.md#let-the-compiler-compute-it) |
| Зеро018 | `dotnet run` or `dotnet publish` с несколькими целями и ни одна не была выбрана | [Одна цель за один раз](../platforms/build-for-several-targets.md#one-target-at-a-time) |
| Зеро019 | - элемент, который генератор JSON не может серийно | [Сериализация JSON](../text/serialize-json.md#options) |
| Зеро020 | элемент или тип генератора XML не может быть сериализован | [Сериализация XML](../text/serialize-xml.md#building-it) |
| Зеро021 | a `ZeroNativeSource` с именем цели, которое не является таковым, или отсутствующим файлом | [Написать C и сборку](../libraries/write-c-and-assembly.md#how-it-works-a-switch-decided-at-build-time) |
| Зеро022 | Структурная компоновка компилятора цели не может быть выложена | [Импорт](../platforms/make-a-game-window.md#the-imports) |
| Зеро023 | a `ZeroRun` это не так `board` or `qemu`или `board` Для целей, отличных от Пико 2; `[Comptime]` Проверить, что можно прочитать только часть программы | [Установите и посмотрите, как он работает](../platforms/build-for-microcontrollers.md#install-and-watch-it-run), [Постройте таблицы во время компиляции](../libraries/build-tables-at-compile-time.md) |
| Зеро024 | an F# стол, который не складывался во время сборки; `[ThreadStatic]` полевой .NET который остается у каждого волокна | [In F#](../libraries/build-tables-at-compile-time.md#in-f), [Чем отличается .NET](../platforms/build-for-dotnet.md#whats-different-on.net) |
| Зеро026 | an F# Собственный пакет проекта с C# генераторы, не обозначенные как анализаторы | [В одном F# проект](../libraries/generate-code-at-build-time.md#in-an-f-project) |
| Зеро027 | также, для типовых форм: тип, для которого сборка не может написать форму, или форма, используемая в файле, которая заявляет свой тип | [In F#](../libraries/walk-a-type-without-reflection.md#in-f) |
| Зеро029 | a `ZeroNativeSource` `Feature` Не назовите никаких переключателей функций | [Написать C и сборку](../libraries/write-c-and-assembly.md#how-it-works-a-switch-decided-at-build-time) |
| Зеро030 | `-r` or `RuntimeIdentifier` Оригинальное название: Pick the Target with `ZeroTarget` | [Постройте для другой цели](../platforms/build-for-another-target.md) |
| Зеро031 | an F# Функция коммутатора Getter, которая может быть включена | [Назовите родной источник](../fsharp/write-fsharp.md#call-a-native-source) |
| Зеро032 | `nint`/`nuint` Переведено по стоимости на импорт C64 или X16 | [Название функции](../libraries/write-c-and-assembly.md#the-functions-name) |
| Зеро033 | a `Marshal.SizeOf` or `OffsetOf` Режим нулевой запрос не может ответить | [Импорт](../platforms/make-a-game-window.md#the-imports) |
| Зеро034 | недействительный `ZeroReflection` настройки, неподдерживаемый запрос или отсутствие типов кандидатов для поиска во время выполнения | [Когда запрос не удается](../libraries/use-reflection.md#when-a-query-fails) |
| Зеро035 | Возможное временное бегство или использование после удаления | [Проверенные временные рамки](#checked-temporary-scopes) |
| Зеро036 | неспособность проверить временный объем | [Проверенные временные рамки](#checked-temporary-scopes) |
| Зеро037 | an F# Запросная петля может сохранять продолжение | [Проверенные временные рамки](#checked-temporary-scopes) |

Несколько цифр, более одного сообщения: ZERO019 также является одним из самых популярных и популярных. `volatile` поле на цели, где он еще не работает, и ZERO022 также происходит от наименования следа сбоя без файлов, которые ему нужны.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

`lib/`Нулевой ядро и F# библиотеки получают те же чеки и больше в CI, от `scripts/`Каждый
Читать далее IL, есть `--self-test` о случаях, о которых он должен и не должен сообщать, и `allowed.txt` Это объясняет, почему каждый отчет является хорошим.

| сценарий | Что проверяет |
|---|---|
| `no-alloc` | обработчики и `[NoAlloc]`/`[NoLock]` методы, и пишет резюме ЗЕРО027 читает.Внутри библиотеки, `[AllocatesOnce]` Метод, который выделяется только в первый раз, который он сообщает как «выделяет на его первое использование». |
| `static-stores` | статика, как это делает ZERO025, и поля экземпляров, заполненные после строительства |
| `thread-capture` | Правила ZERO028 |
| `exclusivity` | Код, который сохраняет пролет в коллекции, в то время как он называет код, который может его вырастить |

`tests/must-not-compile/` содержит программы, от которых компилятор должен отказаться. `lib/` компилировать
Правила безопасности памяти, как и в случае с новыми проектами.
