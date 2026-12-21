> Машинный перевод · [Оригинал](../../../docs/concepts/limits.md)

---
title: Limits index: 6
---

<a id="limits"></a>
# пределы

Уилл мой .NET Кодовый порт? C# Язык делает: классы, структуры, дженерики, интерфейсы, записи, сопоставление шаблонов, лямбда, пролеты, `async` и `await`Что пропало, так это .NET Среда выполнения под ним и большая часть библиотеки базового класса. [Zero режим](zero-mode.md) Объясняет почему, и стоит сначала прочитать.

Эта страница начинается с четырех ограничений, которые соблюдает каждая программа, затем перечисляет все ограничения, сгруппированные по тому, что вы пытались сделать, каждый из которых имеет свои цели, и заканчивается ограничениями каждой цели. [Что работает как в .NET](what-works.md) показывает части, которые работают, с деталями, которые стоит знать, и [Что использовать вместо](../from-dotnet/what-to-use-instead.md) карты .NETБиблиотеки для этого.

<a id="the-four-limits-every-program-meets"></a>
## Четыре ограничения, которым соответствует каждая программа

**Ничто не освобождается для вас.** Нет мусоросборщика, так что `new`бокс и струна
`+` - задержаться до окончания программы. Это хорошо для короткой программы; для длинной,
[Память без ГК](memory.md) Показывает, как арены освобождают память в группах.

**Блоки не бегают.** A `throw` Завершает программу, если
[`Catch.Run`](glossary.md#catch.run) Он ждет этого. `try` и `catch` компилировать, и
[Восстановление от ошибок](../how-to/errors/recover-from-errors.md) Показать, как использовать `Catch.Run`
Вместо этого.

**Отражение ограничено типами, выбранными во время сборки.** Экспериментальный SDK
[`Zero.Reflection`](../how-to/libraries/use-reflection.md) API по умолчанию отключен.
[Сериализация JSON](../how-to/text/serialize-json.md) Использует генератор источника.

**Не вся библиотека базового класса находится здесь.** Общий `System` Типы бывают, с .NET's
Названия и результаты ([Что работает](#what-works)Для остальных библиотека имеет свои виды, которые [Что использовать вместо](../from-dotnet/what-to-use-instead.md) Списки.

<a id="what-doesnt-work"></a>

<a id="every-limit-by-what-you-were-doing"></a>
## Все ограничения, которые вы делали

Каждая строка — это то, что вы напишете в .NETЧто происходит здесь и что делать вместо этого?

<a id="the-language"></a>
### Язык

| In .NET | Здесь | Вместо |
|---|---|---|
| `System.Reflection`, `Type.Name`, `Activator` | A `Type` Поддерживает только проверку личности | [Используйте отражение в нулевом режиме](../how-to/libraries/use-reflection.md) для названий типов, свойств, методов, конструкторов и F# профсоюзные дела |
| Печать класса, который не имеет `ToString` собственной | Он печатает `object` | Дайте классу свой `ToString` |
| Неявное преобразование, которое требует общей дисперсии, такой как `IEnumerable<string>` to `IEnumerable<object>` | Интерфейс вызывает через него работу по умолчанию, за исключением C64, Commander X16 и Uno R4. | На этих трех, [Возможность альтернативной отправки](what-works.md#casts-and-variance)Используйте точный тип или вызов `list.Cast<object>()` |
| Средний бросок, который нуждается в общей дисперсии | Остановить программу: не поддерживается | использовать точный тип или `list.Cast<object>()` |
| Бокс А `Nullable<T>` (`object o = (int?)5`) | Остановить программу | Держите его невредимым; тест `HasValue` |
| Постройка, которая перекрывает `Equals(object)` но не реализует `IEquatable<T>` | Каждое сравнение создает реальную коробку, которая ничего не освобождает вне поля зрения. [объектная область](glossary.md#object-scope) | Осуществление `IEquatable<T>` |

Дефолт структуры `Equals` Сравнение поля по полю, как в .NET. `EqualityComparer<T>`Так, например, ключи от `Dict` и `ArenaHashSet`Использует собственную структуру `Equals` и `GetHashCode` Без бокса.

<a id="memory"></a>
### Память

| In .NET | Здесь | Вместо |
|---|---|---|
| Мусорщик освобождает то, что `new`бокс и `+` делать | Ничего не освобождается: программа утечка | Хорошо для короткой программы. [Арены](memory.md) Когда это важно или [`NativeMemory`](#nativememory) За блок, который вы освобождаете |

<a id="errors"></a>
### ошибки

| In .NET | Здесь | Вместо |
|---|---|---|
| `try`/`catch` | A `throw` Пойман только на [`Catch.Run`](../how-to/errors/recover-from-errors.md); `catch` Блоки никогда не работают | `Catch.Run`или ошибки, возвращенные в качестве значений ([профсоюзы](what-works.md#unions)) |
| `finally` блоки и `using` между собой, между `throw` и обработчик | Они тоже не бегут | [Восстановление от ошибок](../how-to/errors/recover-from-errors.md) Что говорят пропущенные |
| Недооценка бросков `NullReferenceException` | Бросает, как в .NET, на Linux, macOSAndroid и WindowsОднажды а `Catch.Run` Бегнул. WebAssembly Проверка сгенерированного кода. UEFI Не имеет дефектов обработчик | On UEFIПроверьте себя на нулевую ()[Восстановление от ошибок](../how-to/errors/recover-from-errors.md#null-references-and-division-by-zero)) |
| Целое деление на нулевые броски `DivideByZeroException` | То же самое, что нулевое отклонение, но только для этих четырех систем на x64. | Та же страница |
| Неправильное использование типа библиотеки, например, восстановление отметки арены в неположенном состоянии | Библиотека прекращает программу | Исправьте код: это ошибка ([Поймать ошибки арены](../how-to/memory/catch-arena-mistakes.md)) |
| Неудачи внешнего мира, такие как отсутствие файла | Библиотека, как и .NET делать | `Catch.Run` |

<a id="text-numbers-and-dates"></a>
### Текст, цифры и даты

| In .NET | Здесь | Вместо |
|---|---|---|
| `"n=" + 5`, `ToString()` и `string.Format` | Новые строки на куче по умолчанию длятся до выхода | Печать непосредственно с `Console.WriteLine($"n={5}")`Для короткоживущих струн см. [какие операции работают во временном диапазоне](strings.md#use-a-string-for-one-iteration). |
| `Console.ForegroundColor`, позиции курсора | Нет, нет. | Побег последовательности, или экран API DOS, UEFI и C64 |
| часовых поясов, кроме системных | Нет базы данных часового пояса | UTC и местная зона ([Работа с датами и временем](../how-to/system/work-with-dates-and-times.md)) |
| `Avx2.IsSupported` проверено во время бега | Постоянная, определяемая при построении: наборы инструкций за пределами базового уровня (AVX2, FMA, dotprod) `false` | Назовите их в `ZeroInstructionSet` (`-m x86-64-v3` or `-m dotprod`): [Используйте SIMD](../how-to/speed/use-simd.md) |

<a id="files-and-the-network"></a>
### Файлы и сеть

| In .NET | Здесь | Вместо |
|---|---|---|
| `HttpClient` | Буферные запросы и ответы, до четырех неработающих нативных соединений на обработчика | [ZeroCSharp.Http](../how-to/libraries/optional-libraries.md#http-and-https) or [`SslStream`](../how-to/network/use-https.md) |

Файлы и розетки существуют не для каждой цели: см. [Цели](targets.md#what-works-where).

<a id="threads-and-async"></a>
### Нити и асинхронизация

| In .NET | Здесь | Вместо |
|---|---|---|
| `new Thread(...)` | No `Thread` класс | [`Parallel.For`](../how-to/concurrency/run-in-parallel.md) or `Task.RunOnThread` |
| `Thread.Sleep` | No `Thread` класс | `Fiber.Sleep` or `await Task.Delay` on [волокна](../how-to/concurrency/use-fibers.md) |
| Пул для нитей | `Task.Run` Начинается [волокно](glossary.md#fiber) На одной и той же нити | [Используйте асинхронизацию и ждите](../how-to/concurrency/use-async-and-await.md) |

<a id="collections-and-libraries"></a>
### Коллекции и библиотеки

| In .NET | Здесь | Вместо |
|---|---|---|
| `PriorityQueue`, `LinkedList`, `SortedDictionary` | Не там. `List<T>`, `Dictionary`, `HashSet<T>`, `Queue<T>` и `Stack<T>` есть | `ArenaPriorityQueue`, `ArenaLinkedList` ([Выберите коллекцию](../how-to/memory/choose-a-collection.md)) |
| NuGet пакеты для .NET | Отказ: они нуждаются .NETбиблиотеки | Zero библиотеки[Создать библиотеку](../how-to/libraries/create-a-library.md)или библиотеками С ([Библиотеки C Call C](../how-to/platforms/call-c-libraries.md)) |

<a id="known-issues-and-workarounds"></a>

<a id="limits-of-each-target"></a>
## Пределы каждой цели

| Цель | предел | Что делать |
|---|---|---|
| WebAssembly | Одна нить, никаких волокон | [Строить для WebAssembly](../how-to/web/build-for-webassembly.md) Имеет полный список |
| ДОС | Один поток | |
| ДОС | Нужен репозиторий: SDK не для него | [Построение для DOS](../how-to/retro/build-for-dos.md) |
| UEFI | Одна нить; волокна работают | |
| UEFI | Нет обработчика ошибок: нулевое отступление не поймано | Проверьте себя на нуль |
| Коммодор 64 | 50 КБ для программы, кучи и стека вместе | [Вместимость 50 КБ](../how-to/retro/fit-in-50-kb.md) |
| C64, Commander X16, Uno R4 | Вариантные вызовы интерфейса отключены по умолчанию | [Возможность отправки варианта](what-works.md#casts-and-variance) |
| macOS | Apple Silicon: Intel Mac не может создавать программы | Строить для `osx-arm64` На любой машине |
| iOS | Только симулятор, как консольные программы (без пакета приложений, без устройства) | [Создайте для Android и симулятора iOS](../how-to/platforms/build-for-android-and-ios.md) |
| Android | программы командной строки arm64 (без приложения) | Та же страница |
| Windows рука 64 | Не может разместить сборку; он запускает программы, построенные в другом месте | строить на Linux, Windows x64 или Mac |
| RISC-V | Нужен репозиторий | [Строится для микроконтроллеров](../how-to/platforms/build-for-microcontrollers.md#risc-v) |

[Цели](targets.md) Что работает на каждой цели и как каждая из них тестируется.

<a id="what-works"></a>
## Что работает

Работа как в .NETс .NETИмена и результаты:

- **Язык:** классы, структуры, дженерики, виртуальные и интерфейсные вызовы, интерфейс по умолчанию
  методы, статические абстрактные члены ([Выбираем, как отправить](what-works.md#choosing-how-to-dispatch)),
  [рекорды](what-works.md#records), [профсоюзы](what-works.md#unions),
  [Продление членских](what-works.md#extension-members)делегаты и лямбда, `async` и
  `await`, [индексы и диапазоны](what-works.md#indices-and-ranges)и
  [касты](what-works.md#casts-and-variance) и бокс.
- **Статика:** Статические поля каждого типа и статические конструкторы, которые работают один раз, даже когда
  Несколько нитей достигают одного типа сразу.
- **Струны и текст:** `string`, `StringBuilder`, .NETформатные строки и разбор, `char`'s
  Методы Unicode, `Encoding`около 80 культур с их облицовкой и коллацией;
  ([Строки без GC](strings.md)).
- **Номера:** `Math`, `MathF`, `decimal`, `Half`, `BitOperations`, `BitArray`
  ([Половину и биты](what-works.md#half-bitoperations-and-bitarray)), `BinaryPrimitives`Шеф и
  База 64 ([Бинарные форматы](what-works.md#binary-formats-hex-and-base64)), `System.Numerics` и
  `TensorPrimitives` ([ниже](#system.numerics)), `Vector128<T>` ([Используйте SIMD](../how-to/speed/use-simd.md)),
  и `Tensor<T>` ([Работа с тензорами и матрицами](../how-to/speed/use-tensors.md)).
- **Сравнение и хеширование:** `IEquatable<T>`, `IComparable<T>`, `EqualityComparer<T>.Default`,
  `Comparer<T>.Default` и `HashCode`Без бокса (...)[Сравнительные приборы](what-works.md#comparers)).
- **Коллекции:** `List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`, `Queue<T>` и `Stack<T>`
  ([Выберите коллекцию](../how-to/memory/choose-a-collection.md)).
- **Даты и время:** `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`, `TimeSpan`,
  `TimeZoneInfo.Local`, `Stopwatch`и `Guid`
  ([Работа с датами и временем](../how-to/system/work-with-dates-and-times.md)).
- **Система:** файлы, пути, каталоги, потоки, `Process`розетки, `SslStream`, `Environment`,
  `OperatingSystem` и `CLong` ([OperatingSystem и Клонг](what-works.md#operatingsystem-and-clong)).
- **Задачи и задачи:** `Parallel.For`, `lock`, `Interlocked`, `Volatile`, `[ThreadStatic]`,
  `Task`, `ValueTask`, `CancellationToken`, `TimeProvider` и таймеры, на волокнах.
- **JSON и XML:** `Utf8JsonReader`, `Utf8JsonWriter`, `JsonSerializer` сгенерированным источником
  контекст, `XmlReader`, `XmlWriter`, `XmlDocument`, `XDocument` и `XmlSerializer`.
- **Вступительное слово:** `[DllImport]`, `[LibraryImport]`указатели функций, `[UnmanagedCallersOnly]` и
  [`NativeMemory`](#nativememory).
- **Диагностика:** абонентская информация и `Debug.Assert`
  ([Информация о звонке](what-works.md#caller-information-and-debug.assert)).

<a id="library-details"></a>
## Библиотечные подробности

<a id="systemnumerics"></a>
### System.Numerics

`Complex`, `Vector2`, `Vector3`, `Vector4`, `Matrix3x2`, `Matrix4x4`, `Quaternion` и `Plane` иметь
.NETЧлены и конвенции: векторы строк (точка преобразуется как точка) `v * M`Так `A * B` применяется
`A` первый), правосторонние проекции с глубиной от 0 до 1, и .NET's `ToString` форматы.

<!-- sample: samples/Numerics.cs camera -->
```csharp
// A camera at z = 5 looking at the origin sees it 5 units ahead,
// which is -Z in a right-handed view space.
var eye = new Vector3(0, 0, F(5));
var view = Matrix4x4.CreateLookAt(eye, Vector3.Zero, Vector3.UnitY);
Check("CreateLookAt",
    Near(Vector3.Transform(Vector3.Zero, view), 0, 0, -5));

// A 90° field of view, square, drawing from 1 to 100 units away:
// the far plane lands at depth 1.
var projection = Matrix4x4.CreatePerspectiveFieldOfView(
    F(MathF.PI / 2), 1, 1, 100);
var clip = Vector4.Transform(new Vector3(0, 0, -100), projection);
Check("CreatePerspectiveFieldOfView",
    Near(clip.Z / clip.W, 1, 1e-6) && projection.M34 == -1);
```

`Complex` имеет арифметику, `Abs`, `Sqrt`, `Exp`, `Log`, `Pow` тригонометрический и
гиперболические функции, с .NET"Ветка" сокращается:

<!-- sample: samples/Numerics.cs complex -->
```csharp
var a = new Complex(D(1), D(2));
var b = new Complex(D(3), D(-4));
Check("+ - * /", a + b == new Complex(4, -2)
    && a * b == new Complex(11, 2) && Near(a / b, -0.2, 0.4));
Check("Sqrt of a negative", Complex.Sqrt(-4) == new Complex(0, 2));
// e^(iπ) = -1, up to the rounding of π.
Check("Euler", Near(Complex.Exp(Complex.ImaginaryOne * Math.PI), -1, 0));
Check("ToString", a.ToString() == "<1; 2>");
```

Они отличаются от .NET тремя способами:

- **Они являются простыми структурами.** .NET передает векторы в SIMD-регистр процессора; режим нулевой
  Компилятор делает это только для типов, отмеченных `[Intrinsic]`Здесь каждая операция является скалярным кодом.
  который работает на каждую цель. `Vector128<T>` или библиотека `Kernels` для SIMD-петлей
  ([Используйте SIMD](../how-to/speed/use-simd.md)).
- **`Complex.Tan`, `Tanh` и `Atan` Они более точны.** .NETФормулы отменяются рядом `Tan`Полюсы
  (где результаты выпадают на четвертую цифру) и для `Atan` Маленькие ценности: библиотека
  не надо, и согласитесь с 40-значным ссылочным. В другом месте результаты согласуются с .NETВ пределах a
  В бесконечности, в последней точке, в нескольких единицах. `Atan` дает предел (±π/2, 0), где .NET 10 отдавать
  NaN.
- **`ToString` Использует инвариантную культуру**Как и все в нулевом режиме: `<1, 2.5>`Никогда `<1; 2,5>`.

`Math` также получил `Asin`, `Acos`, `Atan`гиперболические функции и их обратные стороны, `Cbrt`,
`Log(a, newBase)`, `IEEERemainder`, `Sign` и `CopySign`Они построены на математических функциях C
Каждая цель уже имеет (...)`atan2`, `exp`, `log`, `sqrt`, `pow`в пределах 3 единиц на последнем месте .NET's.

<a id="tensorprimitives"></a>
### TensorPrimitives

`System.Numerics.Tensors.TensorPrimitives` Работает на целых отрезках `float`: арифметика по принципу элемента
(`Add`, `Multiply`, `MultiplyAdd`, , математические функции (`Exp`, `Sqrt`, `Tanh`, `Sigmoid`, ...),
сокращение ()`Sum`, `Dot`, `Norm`, `Max`, `IndexOfMax`, ...), `SoftMax`, `CosineSimilarity` и конверсии в и из `Half`Имена, перегрузки и проверки аргументов - это те, что .NETSystem.Numerics.Tensors Package, для `float`; .NET"общие перегрузки" (`double`Целых чисел там нет.

<!-- sample: samples/Tensors.cs similarity -->
```csharp
// How alike two embeddings are: 1 for the same direction, 0 for
// unrelated, -1 for opposite.
float[] cat = { 0.9f, 0.1f, 0.4f }, kitten = { 0.8f, 0.2f, 0.5f };
float[] car = { -0.1f, 0.9f, -0.3f };
float close = TensorPrimitives.CosineSimilarity(cat, kitten);
float far = TensorPrimitives.CosineSimilarity(cat, car);
Check("CosineSimilarity", close > 0.98f && far < 0);
```

Место назначения может быть входом, который выполняет операцию на месте, но он не может частично перекрывать один:

<!-- sample: samples/Tensors.cs inplace -->
```csharp
// The destination may be an input: this scales x in place.
float[] v = { 1, 2, 3, 4, 5 };
TensorPrimitives.Multiply(v, 10, v);
Check("in place", v[0] == 10 && v[4] == 50);
```

Арифметика, суммы и функции, в которых нейронные сети проводят свое время (...)`Exp`,
`Sigmoid`, `Tanh` и `SoftMax`) работать сразу на 4 или 8 значениях:

| Цель | Как |
|---|---|
| рука 64 | НОН, всегда там |
| x64 | SSE2, который есть у каждого процессора x64, или AVX в программе, созданной для него. |
| WebAssembly | SIMD-код, написанный на C, который делает то, что делает код SSE2, поэтому результаты имеют те же биты, что и сборка x64 без использования SSE2. `-m` |
| DOS, микроконтроллеры | скалярная петля |

Запуск на 1М поплавках, четыре функции занимают 1,0-1,5× время .NETна руке 64 и 1,2-1,7× с SSE2 (X64 сборка под Rosetta, против .NETСобственный код SSE.

**На x64 AVX удваивает ширину.** Zero Режим не проверяет процессор во время работы, поэтому он использует AVX.
только в программе, созданной для него, с `-m x86-64-v3`С SDK:

```xml
<ZeroInstructionSet Condition="'$(ZeroTarget)' == 'linux-x64' or '$(ZeroTarget)' == 'win-x64'">x86-64-v3</ZeroInstructionSet>
```

Для такой программы необходимы AVX2 и FMA (Haswell, 2013 или новее); см. [Используйте SIMD](../how-to/speed/use-simd.md)Без него код SSE2 работает. arm64 ничего не нужно: NEON всегда есть.

Как результаты соотносятся с .NET's:

- **Арифметика дает те же биты** as .NETs и петля: каждый элемент по-прежнему один IEEE
  Суммы могут отличаться последними цифрами, так как добавляются в другом порядке, как .NET"Действуй от"
  Один процессор другому.
- **`Exp`, `Sigmoid`, `Tanh` и `SoftMax` Несколько локтей от точных**Как будто .NETs, но точно рядом
  0, где .NET's `Tanh` выключен на 6e-8 ()`Tanh(-1e-30)` дает +5,96e-8. Блок, удерживающий NaN или
  значение, результат которого переполняется или является ненормальным, переходит к скалярной функции, поэтому они выходят
  Точно.
- **Остальные функции** (`Log`, `Sin`, `Sinh`...) являются `MathF`s, один элемент за один раз: как
  точная как математическая библиотека C-мишени, в пределах ulp точного с glibc, musl или Apple, но
  примерно на 3 × медленнее, чем .NETвекторизованные, которые отходят до 4 ulps (и их `Sinh(-0)` давать
  -5.96e-8).
- **`SoftMax` Вычитает самое большое значение первым**Так что большие баллы не переполняются (.NET"Дает" NaN
  выше 88), и корректирует округление этого вычитания, поэтому малые вероятности сохраняют свои
  цифры:

<!-- sample: samples/Tensors.cs softmax -->
```csharp
// Scores to probabilities. Large scores are fine: the largest is
// subtracted first, so e^x doesn't overflow.
float[] scores = { 1000, 1001, 1002 };
var p = new float[3];
TensorPrimitives.SoftMax(scores, p);
Check("SoftMax", Near(p[0], 0.09003057f) && Near(p[2], 0.66524096f)
    && Near(TensorPrimitives.Sum(p), 1));
```

Остальная часть .NETФункции плавания также существуют, один элемент одновременно с собственными формулами плавания:
`SinPi`, `CosPi`, `TanPi`, `AcosPi` и другой `Pi` формы, `Exp2`, `Exp10`, `ExpM1`, `LogP1` и
их вариации, `DegreesToRadians`, `Ieee754Remainder`, `ILogB`, `RootN`, `Average`и
`MaxNumber`, `MinNumber` и их формы величины, которые пропускают NaNs. `ExpM1`, `Exp2M1` и
`Exp10M1` работают в двойном режиме, поэтому они сохраняют свои цифры около 0, где `Exp(x) - 1` Отменяет.

`Tensor<T>`, `TensorSpan<T>` и `Tensor` класс строится на них для тензоров любого ранга: см.
[Работа с тензорами и матрицами](../how-to/speed/use-tensors.md).

<a id="nativememory"></a>
### NativeMemory

`NativeMemory` работает как в .NETВ каждой цели, в чем разница
[Свободная память о себе](../how-to/memory/free-memory-yourself.md#what-differs-from.net).

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- **Здание:** Репозиторий `build.sh` бежит Linux и macOS; `build.ps1`Для WindowsЭто
  Непроверенный и использует нулевой уровень Bflat. WindowsDOS и RISC-V в сочетании
  `./build.sh --dos` и `./build.sh --riscv`.
- **Проверки против .NET:** `scripts/numerics-fuzz` сравнивать `System.Numerics` и новый `Math`
  функций с .NET на случайных значениях. `scripts/tensor-fuzz` сравнивать `TensorPrimitives` с
  .NETпакет, на пролетах каждой длины до 70.
- **Где код SIMD:** Библиотека `Kernels` is `lib/Kernels.cs`и тот WebAssembly
  simd128 ядра `TensorPrimitives` использования в `wasm/simd.c`С Bflat, AVX - это `-m x86-64-v3`.

<a id="errors-from-the-compiler"></a>
### Ошибки компилятора

Большая часть zerocore — это контракт с компилятором, который выглядит по типам, методам и полям.
(`System.Runtime.TypeCast.CheckCastClass`, `String._stringLength`Когда один из них отсутствует,
Сборка не срабатывает с «Ожидаемый тип ... не найден» или «Не удалось загрузить тип ...», а не с C# Эти имена нельзя изменить.

SDK и `build.sh` Пропускай бфлэт, что нужно нулькору. `--no-reflection`
(без него: "Не удалось загрузить тип 'Internal.Metadata.NativeFormat.TypeDefinitionПотому что блаженство
Библиотека, названная `System.Private.CoreLib` для .NETи ищет его отражение поддержки и
`-i <library>` Для каждой библиотеки а `[DllImport]` Имена (без них: "Ожидаемый тип)
"Внутренний.Рано".CompilerHelpers.InteropHelpers"не найден", потому что bflat связывает функцию
когда он впервые называется, который нуждается в поддержке времени выполнения, нолькор не имеет.
