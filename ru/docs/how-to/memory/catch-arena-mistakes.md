> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/catch-arena-mistakes.md)

---
title: Catch arena mistakes index: 9
---

<a id="catch-arena-mistakes"></a>
# Поймать ошибки арены

In .NET Ссылка сохраняет объект живым. [арена](../../concepts/memory.md) Это не работает так: он освобождает все в нем сразу, независимо от того, указывает ли что-то на это. Остается несвежий указатель, и проблема с несвежим указателем в том, что он обычно все еще работает.

Эта программа принимает `int` С арены, освобождает память арены `Reset`И читается в
`int` Опять же:

```csharp no-sample
Arena frame = Arena.Create(4096, "frame");
unsafe
{
    int* count = frame.Alloc<int>();
    *count = 7;
    frame.Reset();
    Console.WriteLine(*count);   // invalid read, even if it prints 7
}
```

```text
 before Reset                       after Reset

 frame: | 7 |   free ...   |        frame: |   free ...        |
          ^                                  ^
          count                              count still points here,
                                             and the 7 is still in memory
```

С защитой он может напечатать 7 и выглядеть правильно. Этот результат говорит вам, какие байты там оказались. Он ничего не говорит вам о том, есть ли у программы разрешение на их чтение. Это идет не так позже, когда арена отдает эти байты чему-то еще и `count` Неправильное значение затем появляется далеко от линии, которая вызвала его, и, возможно, только на некоторых пробежках.

Две проверки превращают такую ошибку в остановку на линии, которая сделала это. Эта страница говорит, что они, когда они включены, а затем проходит через ошибки, которые они ловят, по одной за раз.

<a id="the-two-checks"></a>
## Две проверки

| | Проверка отладчиков | Защита страниц |
|---|---|---|
| настройка | `Arena.DebugChecks` | `Arena.PageProtection` |
| Как это работает | Библиотека проверяет свои собственные записи каждый раз, когда вы используете коллекцию, и перезаписывает освобожденную память байтом. `0xDD`. | Операционная система отнимает доступ к свободной памяти, поэтому любое чтение или запись имеет неисправность. |
| ловить | Список, словарь или струнный конструктор, используемый после освобождения памяти, две нити с использованием одной арены, статическое поле, указывая на освобожденную память. | Все, что касается освобожденной памяти: указатель, пролет, объект, поле. С более сильной настройкой, также один шаг мимо любого конца распределения. |
| Где? | Каждая цель. | Linux, macOS, WindowsAndroid и iOS. |
| Стоимость | Маленький: чек на каждый звонок и заполнение на каждый бесплатный. | Большой: каждый блок памяти занимает хотя бы целую страницу. |

Когда кто-то из них находит ошибку, программа печатает сообщение и останавливается с ненулевым кодом выхода. Под отладчиком она останавливается на линии оскорбления. Это не исключение:
[`Catch.Run`](../errors/recover-from-errors.md) не может восстановиться, так как программа
Памяти больше нельзя доверять.

При включенной защите страницы программа выше больше не печатает 7. Первая строка - единственное изменение:

<!-- sample: samples/Guards.cs pages-pointer-after-reset -->
```csharp
Arena.PageProtection = PageProtection.UseAfterFree;
Arena frame = Arena.Create(4096, "frame");
unsafe
{
    int* count = frame.Alloc<int>();
    *count = 7;
    frame.Reset();
    Console.WriteLine(*count);   // stops here
}
```

```text
Arena "frame":
Arena.PageProtection: memory was used after Arena.Reset freed it
```

Таким образом, последняя строка делает одну из трех вещей:

| Проверка | `Console.WriteLine(*count)` |
|---|---|
| ни одного | отпечатки `7`До тех пор, пока более позднее выделение не повторно использует память |
| только отладочные чеки | отпечатки `-572662307`Освобожденная память была наполнена `0xDD`И это `0xDDDDDDDD` читать как `int` |
| Защита страниц | Остановить программу с помощью сообщения выше |

ценность `0xDDDDDDDD` Таким образом, в отладчике или на выходе программы есть ключ к разгадке: что-то читается освобожденной памятью. `zero: false` Никогда не пишется с одинаковыми байтами.

<a id="debug-builds-have-the-first-two-on"></a>
<a id="sdk-defaults"></a>

<a id="are-they-on-already"></a>
## Они уже включены?

Обычно да. Сборка отладчика (`dotnet build`, `dotnet run`) включает их для вас там, где цель может себе позволить.`-c Release`) выключил оба.

| Для создания | Проверка отладчиков | Защита страниц |
|---|---|---|
| Linux, macOS, Windows, симулятор iOS | on | on |
| Android, .NETРодная библиотека | on | выключать |
| WebAssemblyДОС, UEFIC64, X16, микроконтроллеры | выключать | выключать |

Если программа плохо работает на маленькой машине, создайте ее в Debug для своего компьютера и запустите ее там первым. Это тот же код с гораздо большей проверкой.

Вторая и третья строки имеют причины:

- Android имеет меньше адресного пространства для бесплатных страниц.
- Нативная библиотека работает внутри чужой программы и делится с ней ошибками.
- На небольших мишенях только отладочные чеки добавляют 2 к 3 КБ, что Commodore 64 не может сэкономить.

Вы все еще можете запросить чек, который выключен по умолчанию, как показано в следующем разделе. Защита страницы - исключение: где система не может защитить страницы (последняя строка, и .NET), установка ничего не делает и читается как `PageProtection.None`.

<a id="standard-checks"></a>

<a id="turn-them-on-yourself"></a>
## Поверните их на себя

Установите предустановку как первое, что `Main`, до того, как программа создает арену или запускает нить. Арена сохраняет макет страницы и заполнение освобожденной памяти, с которой она была создана, поэтому для тех, предустановленный набор позже применяется только к аренам, сделанным после нее. Проверки, что коллекции запускаются на себя, следуют за настройками сразу, для коллекций Это тоже уже существует.

<!-- sample: samples/BuildGuards.cs standard -->
```csharp
Arena.Diagnostics = ArenaDiagnostics.Standard;
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs standard -->
```fsharp no-check reason="the SDK tests build and run the Memory sample"
Arena.Diagnostics <- ArenaDiagnostics.Standard
```

Предустановленный набор устанавливает обе проверки одновременно:

| `ArenaDiagnostics` | Проверка отладчиков | Защита страниц | Используйте его. |
|---|---|---|---|
| `Off` | выключать | `None` | Измерение скорости или использования памяти |
| `Standard` | on | `UseAfterFree` | День за днем; это то, что Debug создает на рабочем столе |
| `Overruns` | on | `Overruns` | когда указатель или код C может [Написать в конце](#past-the-end) |
| `Underruns` | on | `Underruns` | Когда что-то может [Напишите перед началом](#before-the-start) |

`Overruns` и `Underruns` Оба включают в себя `UseAfterFree`Их нельзя комбинировать: запустить программу
Один раз с каждым.

<a id="choose-individual-checks"></a>

<a id="one-check-without-the-other"></a>
### Один чек без другого

После предустановки каждый параметр может быть прочитан или изменен в одиночку. Тест, который работает в течение нескольких часов, может потребовать повторного использования освобожденных адресов, например, который никогда не защищает страницу:

```csharp no-sample
Arena.Diagnostics = ArenaDiagnostics.Standard;
Arena.PageProtection = PageProtection.None;   // debug checks stay on
```

| настройка | ценности |
|---|---|
| `Arena.DebugChecks` | `true` or `false` |
| `Arena.PageProtection` | `None`, `UseAfterFree`, `Overruns` or `Underruns` |

Коллекции следуют за текущим `DebugChecks` настройка, так что он может изменяться во время работы программы. Защита страницы, и будет ли свободная память заполнена `0xDD`Они создаются для того, чтобы создать арену.

<a id="for-the-whole-project"></a>
### Для всего проекта

Два свойства в файле проекта, с которого начинается программа, в любой конфигурации. Это сохраняет проверку отладки сборки Debug и отключает защиту страницы:

```xml
<PropertyGroup>
  <ZeroGuardPages>false</ZeroGuardPages>
</PropertyGroup>
```

`ZeroDebugChecks` То же самое происходит и с отладкой. Настройка программы начинается раньше.
Первая арена, побеждает обоих.

<a id="a-collection-used-after-its-arena-was-reset"></a>
## Коллекция, использованная после сброса арены

`Reset` Это освобождает все на арене, и это включает в себя память о списке, а не только его.
Вариабельность `list` Он все еще там, указывая на память, что арена снова раздастся.

<!-- sample: samples/Guards.cs list-after-reset -->
```csharp
Arena.DebugChecks = true;
Arena arena = Arena.Create(256);
ArenaList<int> list = ArenaList<int>.Create(arena);
list.Add(1);
unsafe { arena.Reset(); }
list.Add(2);
```

```text
Arena.DebugChecks: collection used after its arena was reset or restored
```

**Пойманный:** Проверка отладки. `ArenaList`, `Dict`, `StrBuilder`, `StrDict`, `RefList` и
`RefDict` Проверяйте каждый звонок, что память все еще выделена.

**Исправь:** Снова создать список после сброса. Список, который должен выжить, принадлежит арене.
Это не перезагрузка.

<a id="turn-on-arena.guardpages"></a>
<a id="use-after-free"></a>

<a id="a-pointer-span-or-object-used-after-its-memory-was-freed"></a>
## Указатель, пролет или объект, используемый после освобождения памяти

Коллекция может проверить себя, потому что каждое использование проходит через свои методы. Необработанный указатель, пролет или обычный объект не имеет метода проверки: чтение его - это одна машинная инструкция. `best` является объектом, выполненным внутри прицела, и прицел освобождает его при его закрывающей скобке:

<!-- sample: samples/Guards.cs pages-object-after-scope -->
```csharp
Arena.Diagnostics = ArenaDiagnostics.Standard;
Arena frame = Arena.Create(4096, "frame");
Player best;
Arena.ObjectScope objects;
unsafe { objects = frame.OpenObjectScope(); }
using (objects)
{
    best = new Player { Name = "Ada", Score = Opaque(90) };
}   // best's memory is freed here
Console.WriteLine(ScoreOf(best));   // stops here
```

```text
Arena "frame":
Arena.PageProtection: memory was used after Arena.Restore, or the end of a scope, freed it
```

С обеими чеками это может распечатать `90` и скрывать ошибку до тех пор, пока другое выделение не повторно не использует память.

**Пойманный:** Защита страниц. Она дает каждому блоку арены целые страницы.
`Reset`, `Restore`, `Destroy` или конец области освобождает блок, система забирает все
Вы можете получить доступ к этим страницам и никогда не выдавать адреса снова:

```text
 while the scope is open           after the scope ends

 | older data | scope's objects |  | older data | no access, for good |
              ^ the scope starts a new block here
```

Он работает для указателей, пролетов, коллекций, объектов, статических полей и копий разрушенной арены.

**Исправь:** копировать то, что должно пережить сферу до того, как область закончится.
[Сохранить результат с `CopyOut`](run-dotnet-code-in-an-arena.md#keep-a-result-with-copyout)
Это делается для объектов и [Держите веревку](keep-a-string.md) Для текста.

Что нужно знать о защите страниц:

- **Он находит только ошибки, которые бегут.** Проверяйте пути, которые вас волнуют.
- **Он медленный и использует много памяти.** Каждый блок содержит хотя бы одну страницу (16 Кбайт в Apple).
  аппаратное обеспечение), и каждый прицел запускает новый блок. `Capacity`, `BlockCount` и `Dump()` шоу
  Разные цифры, чем без него.
- **Свободные адреса никогда не используются повторно.** Тест, который длится долго, может использовать его
  Выключите защиту страницы для такого теста.
- **Память, которую вы предоставляете, не защищена.** Это арена, созданная с `FromBuffer`и объекты
  сделанный из `new` вне сферы действия объекта, которая в любом случае никогда не освобождается.

<a id="a-collection-that-grew-inside-a-scope"></a>
## Коллекция, которая выросла в пределах

Сфера освобождает то, что было выделено после ее открытия. Список, составленный до того, как область, все еще может выделить внутри нее: когда она выходит из комнаты и растет, ее новый буфер - это новая память.

```text
 before the scope     inside the scope            after the scope

 | list: 4 items |    | list: 10 items       |    | list: 4 |  freed  |
                 ^ scope opens here                         ^ the list still
                                                              thinks it has 10
```

<!-- sample: samples/Guards.cs grew-in-place -->
```csharp
Arena.DebugChecks = true;
Arena arena = Arena.Create(256, "in place");
ArenaList<int> list = ArenaList<int>.Create(arena, 4);

Arena.Scope temp;
unsafe { temp = arena.OpenScope(); }
using (temp)
{
    // The list is still the arena's newest allocation, so its buffer
    // is made longer where it is: it starts before the scope's mark
    // and now ends after it.
    for (int i = 0; i < 10; i++)
        list.Add(i);
}
list.Get(0);
```

```text
Arena "in place":
Arena.DebugChecks: collection's buffer was freed (it grew after Save() and was used after Restore(), or its arena was reset)
```

**Пойманный:** Без них ничего не сообщает об этом, и список продолжает читать
память, которая позже перезаписывается.

**Исправь:** внутри области, добавить только к коллекциям, созданным внутри нее. Или сделать временную работу
in [царапина памяти](use-scratch-memory.md), который отделен от вашей арены, и копировать результат. [Восстановить опасность](../../concepts/memory.md#the-restore-hazard) Есть более длинное объяснение.

<a id="turn-on-arena.guardoverruns"></a>
<a id="past-the-end"></a>

<a id="one-step-past-the-end"></a>
## Один шаг за конец

Спайны и коллекции проверяют свои индексы. Необработанный указатель не проверяет, и не дает кода C, который был дан. Цикл, который забегает на один шаг слишком далеко, записывает в то, что будет дальше на арене, обычно следующее распределение, и повреждение появляется где-то еще, позже.

The `Overruns` Preset ставит страницу без доступа сразу после каждого размещения:

```text
 one allocation, with Overruns:

 | bookkeeping | unused |   the allocation's bytes   | no access |
                                                     ^ page boundary
```

Первый байт, прошедший конец, находится на этой странице, поэтому прикосновение к нему останавливает программу там:

<!-- sample: samples/Guards.cs pages-overrun-pointer -->
```csharp
Arena.Diagnostics = ArenaDiagnostics.Overruns;
Arena frame = Arena.Create(4096, "frame");
int* totals = frame.AllocArray<int>(count);
unsafe
{
    for (int i = 0; i <= count; i++)   // <= : one too many
        totals[i] = i;                 // stops at i == count
}
```

```text
Arena "frame":
Arena.PageProtection: memory just past the end of an allocation was used (an overrun)
```

**Пойманный:** Защита страницы установлена `Overruns`Это намного медленнее, чем `UseAfterFree`Так что используйте
Это для одного теста, не всегда:

- **Каждый раздел получает свои страницы,** по крайней мере два и несколько системных вызовов.
  И в объектном пространстве тоже. Linux Программа с очень большим количеством живых выделений может
  достичь предела системы на картах памяти.
- **Ничто не растет на месте,** Собрание копирует, когда растет, и `Used`, `Capacity` и
  `BlockCount` отличается от обычного бега.
- **Только после конца.** Написание перед началом остается незамеченным, это следующий раздел.
- **Необычные размеры оставляют небольшой разрыв.** `Alloc<T>`, `AllocArray<T>` и `AllocSpan<T>` Конец точно
  На защищенной странице. `Alloc(size, align)` с размером, который не является кратным `align`
  дойти до `align - 1` Незащищенные байты после него.

<a id="turn-on-arena.guardunderruns"></a>
<a id="before-the-start"></a>

<a id="one-step-before-the-start"></a>
## За один шаг до старта

Отрицательный индекс записывает все, что находится непосредственно перед распределением, часто собственную бухгалтерию арены. `Underruns` Preset ставит страницу без доступа вперед:

```text
 one allocation, with Underruns:

 | bookkeeping | no access |   the allocation's bytes   | unused |
                           ^ first byte
```

```text
Arena "prefix":
Arena.PageProtection: memory just before the start of an allocation was used (an underrun)
```

**Пойманный:** Защита страницы установлена `Underruns`с теми же затратами, что и `Overruns`Ан.
Распределение может иметь защищенную страницу только на одном конце, поэтому они являются отдельными запусками.

<a id="two-threads-using-one-arena-or-collection"></a>
## Две нити с использованием одной арены или коллекции

Арены, `ArenaList` и `Dict` Два потока, добавляемые в один и тот же момент, теряют элементы или получают одну и ту же память дважды, и ничего не говорит об этом.

<!-- sample: samples/Guards.cs threads-list -->
```csharp
Arena.DebugChecks = true;
Arena shared = Arena.Create(4096, "shared");
ArenaList<int> results = ArenaList<int>.Create(shared);
Parallel.For(0, 1_000_000, results, static (list, i) => list.Add(i));
```

```text
Arena "shared":
Arena.DebugChecks: an ArenaList was used by two threads at once. Give each thread its own, or take a lock around it.
```

**Пойманный:** проверка отладки, на цели, которые имеют нити (Linux, macOS, WindowsAndroid,
Они видят две операции, которые пересекаются во времени, и которые разделяют список в одном месте. `Parallel.For` Передача списка из одной нити в другую, одна за другой, это нормально.
`StrBuilder` Остальные коллекции не проверяются.

**Исправь:** Дайте каждой нити свою арену и список, и соберите результаты после цикла.
[Дайте каждой нити свою собственную арену](../concurrency/run-in-parallel.md#give-each-thread-its-own-arena)
Показывает как.

Сборка находит большинство из них до запуска программы, как предупреждение ZERO028.
[Арена или список, разделяемый между потоками](../errors/check-at-build-time.md#an-arena-or-list-shared-between-threads-zero028).

<a id="use-openscope-instead-of-save-and-restore"></a>

<a id="marks-restored-in-the-wrong-order"></a>
## Марки восстановлены в неправильном порядке

`Save()` возвращает знак, и `Restore(mark)` С тех пор все выделенные средства должны быть освобождены.
Восстановление старого знака также заканчивается каждым сохраненным после него знаком, и восстановление одного из них останавливает программу:

<!-- sample: samples/Guards.cs restore-order -->
```csharp
Arena arena = Arena.Create(256, "order");
Arena.Mark outer = arena.Save();
arena.AllocArray<byte>(64);
Arena.Mark inner = arena.Save();
arena.AllocArray<byte>(64);
unsafe
{
    arena.Restore(outer); // also ends `inner`
    arena.Restore(inner);
}
```

```text
Arena "order":
Arena.Restore: the mark was already freed by restoring an older one
```

**Пойманный:** Сама арена, в каждой сборке, без проверки. Проверка может пропустить конечную отметку достаточно один раз.
Он был вновь выделен для покрытия своей позиции.

**Исправь:** использовать `OpenScope()` вместо `Save()` и `Restore()`Это то же самое, что и
`using` Блокировать, и оставляя блок по любому пути, рано `return` Включено, восстанавливает
знак в правильном порядке. Пример в
[Коллекция, которая выросла в пределах](#a-collection-that-grew-inside-a-scope) Использует.
`OpenScope` is `unsafe` Все, что находится внутри блока, освобождается, когда он заканчивается.

<a id="name-your-arenas"></a>

<a id="read-the-message"></a>
## Прочитайте сообщение

Назовите каждому аренам имя: `Arena.Create(size, "frame")`Большинство сообщений начинаются с строки, в которой говорится, какая арена была, как в примерах выше. В программе с несколькими аренами, это первое, что вам нужно знать. Арена сохраняет ссылку на имя и не копирует его, поэтому передайте строку, которая переживет арену, например, буквальную.

Название арены переходит на стандартный выход и сообщение на стандартную ошибку. Затем программа прерывается с ненулевым кодом выхода. Чтобы увидеть линию, запустите программу под отладчиком:
[Отладить программу](../errors/debug-a-program.md#when-a-program-stops) Показать как и что
След сбоя программы, запущенной без одного средства.

Два сообщения не имеют строки имен: коллекция, чей собственный заголовок был освобожден, и индекс списка вне диапазона.

<a id="what-the-checks-cant-catch"></a>

<a id="what-the-checks-miss"></a>
## Что пропускают чеки

- **Дебютный чек в одиночку** пропустить несвежие указатели, пролеты, струны и объекты.
  Защита.
- **Защита страниц** видит только те доступы, которые происходят в ваших запусках, и только для
  буфер, который вы одолжили арены, и объекты на обычной куче
  Снаружи.
- **Ни то, ни другое** работает на C64 или микроконтроллере в сборке Release.
  Сначала рабочий стол.

Для объектов, выполненных в объеме, [NoEscape](../errors/prove-with-contracts.md#check-row-lifetimes-with-noescape) Проверка также может следовать за объектом с помощью вспомогательных методов без запуска программы.

<a id="throw-instead-of-checking-for-null"></a>
<a id="stop-at-a-budget"></a>
<a id="see-where-the-memory-goes"></a>
<a id="check-for-leaks"></a>
<a id="find-leaks"></a>
<a id="objects-that-pile-up-on-the-heap"></a>
<a id="an-arena-that-keeps-growing"></a>
<a id="memory-growth-and-limits"></a>
<a id="other-checks"></a>

<a id="related-checks"></a>
## Связанные проверки

Они находят другие ошибки. Только проверка статических полей и работа в очереди зависит от настроек выше: она нуждается в отладке проверок на арене области. Другие работают с каждой настрокой.

| Проблема | Где искать |
|---|---|
| Память продолжает расти, или арена никогда не разрушается. | [Найти утечки памяти](find-memory-leaks.md) |
| Цепочка не должна ничего выделять или оставаться в рамках бюджета. | [Тестирование памяти](test-memory-usage.md) |
| Метод должен использовать никакой распределитель вообще, арена включена, проверена, когда она построена. | [Убедитесь, что метод никогда не выделяет и не ждет](check-a-method-never-allocates.md) |
| Статическое поле, заполненное при первом использовании, внутри области (предупреждение о строительстве ZERO025) | [Заполненные кэши при первом использовании](run-dotnet-code-in-an-arena.md#caches-filled-on-first-use) |
| Статическое поле или очерченная работа асинхронизации по-прежнему указывают на область, когда она заканчивается (с отладкой проверки, программа останавливается) | [Что не должно превышать объем](run-dotnet-code-in-an-arena.md#what-must-not-outlive-the-scope) |
| Волокно, которое никогда не дает и заставляет других ждать | [Найдите волокно, которое заставляет других ждать](../concurrency/use-fibers.md#find-a-fiber-that-keeps-the-others-waiting) |
| Стек, который работает на C64, DOS или микроконтроллере | [Вместимость 50 КБ](../retro/fit-in-50-kb.md) |

<a id="what-the-library-stops-the-program-for"></a>

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

Неудачные примеры на этой странице приходят из
[`samples/Guards.cs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/Guards.cs),
Который совершает одну ошибку за пробег, и это более сотни.
[`tests/expected/Guards.fail`](https://github.com/OnurGumus/zero-csharp/blob/master/tests/expected/Guards.fail)
- один кейс с сообщением, которое он должен распечатать, так что файл - это полный список того, что было поймано. `./run.sh Guards <case>`.

`test.sh` Можно запустить каждый образец с включенной с самого начала чеком:

| переменный | Что включается | CI запускает его |
|---|---|---|
| `ZERO_GUARDS=1` | Что такое SDK Debug сборка: обе проверки с первой арены | |
| `ZERO_GUARD_PAGES=1` | Защита страниц, `UseAfterFree` | x64 Linux |
| `ZERO_GUARD_OVERRUNS=1` | Защита страниц, `Overruns` | рука 64 Linux |
| `ZERO_FIBER_WATCHDOG=1` | волокнистый сторожевой пёс на 200 мс | |
| `ZERO_STACK_CHECK=1` | Стековые чеки, с `--c64`, `--dos`, `--pico2` or `--r4`; `2` Также печатает, сколько каждый прогонный | |

Для `lib/` и zerocore, CI также читает скомпилированный код с помощью `scripts/static-stores/check.sh` и сообщает о каждом статическом поле или поле экземпляра, заполненном новым объектом вне статического конструктора, его владельца или `ObjectAllocator.Lasting()`.

Видишь? [Память без ГК](../../concepts/memory.md) и
[`Arena` ссылка](../../reference/arena.html).
