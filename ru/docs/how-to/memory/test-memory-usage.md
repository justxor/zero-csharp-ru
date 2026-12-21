> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/test-memory-usage.md)

---
title: Test memory usage index: 12
---

<a id="test-memory-usage"></a>
# Тестирование памяти

Уроженец Zero Программа сохраняет выделение кучи по умолчанию до выхода. Для цикла, который нуждается в объектах с коротким сроком службы, начните с
[один временный интервал для итерации](temporary-scopes.md).
Затем измеряйте весь цикл. Распределение непосредственно перед открытием области может все еще складываться, даже когда область работает идеально.

```text
 a game loop that makes one 32-byte object per frame, 60 frames a second

 after 1 minute        115 KB
 after 1 hour          6.9 MB
 after 1 day           166 MB, and still growing
```

Ничего не терпит неудачу, и каждый кадр выглядит одинаково, поэтому никто не замечает, пока программа не заработает на день. То же самое касается арены, которая заканчивает каждый проход немного полнее, чем он начался.

Какой тест его уловит? Представьте кадр, который заимствует пространство на 100 точек и возвращает все это назад, прежде чем рисовать следующий кадр. Этот кадр может пройти **Нет роста** Если он оставляет одну точку позади на арене, то тест, который смотрит только кучу, пропустит его. Поместите чек вокруг всего кадра, включая очистку.

| Что должно держаться? | Использовать |
|---|---|
| Ничто в этом блоке не может пойти к куче | [`Arena.GuardHeapAllocations()`](#catch-an-accidental-heap-allocation) |
| Арена должна закончить блок не более полным и не больше, чем он начался, и ничто не может пойти к куче. | [`arena.AssertNoGrowth()`](#check-a-repeated-operation) |
| Каждая арена, созданная в этом тесте, должна быть уничтожена. | [`Arena.LeakChecks` и `Arena.AssertNoLeaks()`](find-memory-leaks.md#find-a-missing-destroy) |
| Запрос должен соответствовать фиксированному бюджету | [`maxCapacity`](#stop-at-a-budget) |

Эти проверки не зависят от [Арена Проверки](catch-arena-mistakes.md) И работать с ними.

Обе проверки видят только пути, которые проходит тест.
[Проверьте внутреннюю петлю](check-a-method-never-allocates.md#arenas-scopes-and-collections)
До того, как программа запустится.

| Код | Что проверить |
|---|---|
| Петля, которая работает на пролете, буфер стека или массив или `List<T>` индекс | Отметьте метод `[NoAlloc]`SDK предупреждает о возможных распределении средств. |
| Кадр, который открывает область или использует память с царапинами | Проверьте разогретую раму во время выполнения, поместите охрану за пределы прицела, чтобы прицел закрылся первым. |
| A [запрос](query-data.md) с а `static` лямбда | После разминки, здание может предупредить о делегате, созданном по первому вызову. |

<a id="warm-up-first"></a>
## Разогреть первым

Проверяйте операцию один или два раза, прежде чем проверить. Первые проходы часто выделяют по веским причинам, которые не повторяются: список увеличивается до нужного размера, кэш заполняется. Проверка вокруг самого первого прохода сообщала бы о них. Поместите чек вокруг прохода, который не должен выделять ничего нового, как только вы получите доступ к системе. Операция находится в стабильном состоянии.

<a id="catch-an-accidental-heap-allocation"></a>
## Поймать случайное распределение кучи

Заверните разогретый код в `using (Arena.GuardHeapAllocations())`Первый объект, который будет идти к куче внутри блока, останавливает программу.

В этом примере массив является ошибкой. `Opaque` и `Boxed` Это небольшие помощники образца: `Opaque(4)` возвращает 4 таким образом, что компилятор не может видеть сквозь `Boxed` Они берут массив как объект, и вместе они удерживают компилятор от удаления распределения.

<!-- sample: samples/Guards.cs heap-allocation -->
```csharp
using (Arena.GuardHeapAllocations())
    Boxed(new int[Opaque(4)]);
```

```text
Arena.GuardHeapAllocations: an object would be allocated on the heap
```

Программа останавливается на `new`Таким образом, отладчик показывает линию, которая выделена.

Что позволяет охранник и что он считает:

- **Допускаются арендаторы с арены.** Так же объекты, сделанные внутри
  [объектная область](../../concepts/glossary.md#object-scope)которые берут свою память из
  Арена.
- **Что не вписывается в F#'s `printf` Буферный счет.** F#'s `printf` Помещает объекты в него
  в виде небольшого буфера из нити (`Arena.OpenFormatScope()`Объект слишком большой для
  Этот буфер идет к куче, и охранник останавливается там.
- **Каждая нить и каждая [волокно](../../concepts/glossary.md#fiber) У него есть своя охрана.** A
  Охрана, открытая на одном, не видит выделений на другом.
- **Вложенные охранники должны закрыться по порядку.** A `using` Блок делает это для вас.

<a id="check-a-repeated-operation"></a>
## Проверить повторную операцию

Заверните один разогретый проход в `using (arena.AssertNoGrowth())`Когда блок заканчивается, чек сравнивает арену с тем, как это было, когда блок начинался. Он останавливает программу, если какая-либо из них выросла:

| Что выросло | Послание |
|---|---|
| байты, используемые на арене | `Arena.AssertNoGrowth: more arena bytes in use` |
| вместимость арены, даже если байты, используемые в ней, вернулись вниз | `Arena.AssertNoGrowth: arena capacity grew` |
| выделения на кучу, даже если их память с тех пор была освобождена | `Arena.AssertNoGrowth: the object heap received allocations` |

Пропуск, освобождающий выделенные пропуска. Здесь пропуск выполняет свою работу в
[область применения](../../concepts/glossary.md#scope)И сфера освобождает восьмерку `int`s перед тем как
Проверка пробегов:

<!-- sample: samples/Arena.cs steady-loop -->
```csharp
using (frame.AssertNoGrowth())
{
    using var temp = frame.OpenScope();
    frame.AllocArray<int>(8);
}
```

`OpenScope` нуждается в `unsafe` блок, потому что все выделенное в области освобождается при ее
Конец; петля образца уже внутри одного. Держите каждый указатель на эту память внутри области.

Теперь пропуск, который что-то сохраняет. `heap` Ложь, которая оставляет `int` на арене; с
`heap` Это действительно делает массив на куче:

<!-- sample: samples/Guards.cs growth -->
```csharp
Arena arena = Arena.Create(256, "loop");
using (arena.AssertNoGrowth())
{
    if (heap)
        Boxed(new int[Opaque(4)]);
    else
        arena.Alloc<int>();
}
```

```text
Arena "loop":
Arena.AssertNoGrowth: more arena bytes in use
```

С `heap` Вторая строка является `Arena.AssertNoGrowth: the object heap received allocations`Первая линия называет арену, если она имеет название.

Пропуск также может оставить байты в использовании там, где они были, и все еще выращивать арену. Здесь одно распределение не подходит к первому блоку, поэтому арена получает второй. `Reset` Арена опустошена, но с `keepCapacity: true`Сохраняет оба блока:

<!-- sample: samples/Guards.cs capacity-growth -->
```csharp
Arena arena = Arena.Create(256, "loop");
using (arena.AssertNoGrowth())
{
    // Force a second block, then return Used to zero.
    arena.Alloc(arena.Capacity + 1);
    unsafe { arena.Reset(keepCapacity: true); } // SAFETY: no pointers retained.
}
```

```text
Arena "loop":
Arena.AssertNoGrowth: arena capacity grew
```

Держите арену живой до закрытия блока: чек читает ее в конце.

Если проверка не удалась, [Найти, откуда происходит выделение](find-memory-leaks.md) Прежде чем решить, где открыть область.

<a id="limits-of-both-checks"></a>
### Пределы обеих проверок

- **`AssertNoGrowth` Подсчитывает кучу всей программы** в нулевом режиме, а не в одном потоке.
  Держите других работников бездействующими, пока идет чек, или их распределение также считается.
  `GuardHeapAllocations` наоборот, он видит только свою нить или волокно, поэтому
  Он не улавливает то, что выделяет рабочая нить.
- **Память, взятая непосредственно из системы, не учитывается.** такие как `NativeMemory.Alloc`.
  В чеках видны только арены и куча, которая `new` использования.

<a id="on-net"></a>
### On .NET

построенный с [`ZeroTarget=dotnet`](../platforms/build-for-dotnet.md)Те же самые звонки работают с .NETСреда выполнения внизу, с этими различиями:

| | Zero режим | .NET |
|---|---|---|
| `GuardHeapAllocations` остановки | при первом выделении, на его линии | когда блок заканчивается |
| Его послание | `...an object would be allocated on the heap` | `...an object was allocated on the heap` |
| объекты, выполненные в объектной области | разрешенный | как и любое управляемое распределение |
| куча графа `AssertNoGrowth` | Вся программа | Текущая нить |
| `AssertNoGrowth` Также проверка | | .NET Рукоятки арены держат: `Arena.AssertNoGrowth: more GC handles outstanding` |

<a id="when-an-arena-runs-out-of-memory"></a>
## Когда арена иссякает из памяти

Вышеприведенные проверки показывают, что память растет. Этот раздел о том, что происходит, когда больше нет памяти.

<a id="throw-instead-of-checking-for-null"></a>
### Бросай вместо проверки на нулевую

По умолчанию неудавшееся распределение возвращает нуль, и `Add` or `Set` На собрании возвращается ложная арена, созданная с помощью `throwOnOutOfMemory: true` бросать `OutOfMemoryException` Вместо этого, чтобы ничего не было построено на нем, нужно проверить. [`Catch.Run`](../errors/recover-from-errors.md#out-of-memory) В ожидании, чтобы поймать его, это завершает программу сообщением:

<!-- sample: samples/Guards.cs out-of-memory -->
```csharp
Arena arena = Arena.Create(256, "small", throwOnOutOfMemory: true);
// Half the address space: no system has that much to give.
arena.Alloc(~(nuint)0 / 2);
```

```text
Arena "small":
Arena: out of memory
```

Используйте его везде, где код не может продолжаться в любом случае. WebAssemblyЗапросы, которые сами по себе неверны, такие как плохое выравнивание или отрицательный подсчет, все еще возвращаются к нулю.

<a id="stop-at-a-budget"></a>
### Остановитесь на бюджете

On Linux и macOSПамять почти никогда не заканчивается `throwOnOutOfMemory` Маллок говорит да, и беглая петля растёт на арене, пока система не убьет программу, без сообщения. `maxCapacity` И вместо этого он останавливается там, говоря, какая арена и почему:

<!-- sample: samples/Guards.cs arena-limit -->
```csharp
Arena arena = Arena.Create(256, "budget", throwOnOutOfMemory: true,
    maxCapacity: 1024);
arena.Alloc(600);  // fits
arena.Alloc(600);  // 1200 bytes in all: past the limit
```

```text
Arena "budget":
Arena: out of memory (it reached its maxCapacity)
```

Внутри `Catch.Run` Он бросает `OutOfMemoryException` Вместо этого, что вы можете
[восстанавливаться после](../errors/recover-from-errors.md#out-of-memory)Арена из города `FromBuffer`
останавливается таким же образом, когда его буфер заполнен, `Arena: out of memory (its buffer is full)`Видишь? [Бегство из памяти](../../concepts/memory.md#running-out-of-memory).

[Запечатлить память](../../concepts/glossary.md#scratch-memory) (`Arena.Scratch`) всегда бросает
когда он заканчивается, что завершает программу, если `Catch.Run` Он ждет.
`Arena.ScratchMaxCapacity` Также выделяется бюджет:

<!-- sample: samples/Guards.cs scratch-limit -->
```csharp
// First thing in Main, before anything calls Arena.Scratch:
Arena.ScratchSize = 1024;         // a scratch arena's first block,
Arena.ScratchMaxCapacity = 1024;  // and the most it may grow to

Arena.Scratch(static (scoped ScratchScope scratch) =>
{
    scratch.AllocSpan<byte>(600);  // fits
    scratch.AllocSpan<byte>(600);  // past the limit
});
```

```text
Arena "scratch":
Arena: out of memory (it reached its maxCapacity)
```

<a id="see-where-the-memory-goes"></a>
## Посмотрите, куда уходит память

`arena.Dump()` печатает название арены, насколько она полна, и ее блоки:

```text
Arena "frame": 920 of 1152 bytes used (peak 920 of 1152), 3 blocks
  block 1: 128 bytes
  block 2: 256 bytes
  block 3: 768 bytes, 88 free (current)
```

Многие небольшие блоки означают, что первый блок слишком мал для работы. `arena.PeakUsed` Это самая большая арена, когда-либо проводимая одновременно: запустите работу, прочитайте ее и передайте, что как размер первого блока, так арена никогда не должна расти.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

Неудачные примеры на этой странице - это случаи, когда `samples/Guards.cs`и
`tests/expected/Guards.fail` держа сообщение, которое каждый должен распечатать.
`./run.sh Guards <case>`: `heap-allocation`, `format-overflow`, `arena-growth`,
`heap-growth`, `capacity-growth`, `out-of-memory`, `arena-limit` or `scratch-limit`.
