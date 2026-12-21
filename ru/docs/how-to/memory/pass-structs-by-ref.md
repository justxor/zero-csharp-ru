> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/pass-structs-by-ref.md)

---
title: Pass structs by reference index: 7
---

<a id="pass-structs-by-reference"></a>
# Порядок прохождения по ссылке

Точка начинается с `(1, 2)`Вы просите метод, чтобы переместить его десять шагов вправо. Внутри метода точка находится на `(11, 2)`Вернись к звонку, он все еще на `(1, 2)`Куда делись изменения?

Здесь речь идет о **структура**, значение, содержащее два числа. Передавая его по значению, метод дает копию. `ref` Пусть он изменит оригинал.

```text
Pass by value    caller (1, 2)      method's copy (1, 2) -> (11, 2)
Pass by ref      caller and method share one point (1, 2) -> (11, 2)
```

Мы будем двигаться вперед с `ref`, измерить его только для чтения ссылки
(`in`Затем выберите более длинную из двух точек и отредактируйте ее на месте.
Если точка находится на арене, любая ссылка на нее должна прекратиться до того, как арена вернет себе свое пространство.

Код приходит из [`samples/Refs.cs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/Refs.cs)Поместите это в нулевой проект `Program.cs` и `dotnet build`или в репозитории, `./build.sh Refs` и `./run.sh Refs`.

<a id="why-ref-when-nothing-moves"></a>
## Почему `ref` Когда ничто не движется

In .NET, a `ref` позволяет методу работать на структуре вызывающего абонента или на элементе массива, не копируя его, и остается действительным, когда сборщик мусора перемещает массив; указатель должен будет
`fixed` Чтобы сначала закрепить. Zero В режиме нет сборщика мусора, поэтому ничего не движется, и указатель будет
У реферата есть преимущества:

- Работает для любого `T`Показатель `T*` потребности `T : unmanaged`, поэтому он не может указывать на структуру, которая удерживает
  струна или в родовом `T`(Память Арены принимает только неуправляемые структуры, как это было раньше). `AllocSpan<T>` делает;
  структура, которая удерживает строку, живет в массиве или `List<T>`и при этом его элемент работает
  Точно так же.
- Он не может быть нулевым, и на нем нет арифметики.
- Чтение и письмо через него не требует `*` и нет `unsafe` Блок.
- Компилятор отслеживает, куда он указывает. Реф на локальный не может быть возвращен или сохранен за локальным
  метод.

После компиляции ref — это адрес, тот же машинный код, что и указатель.

<a id="allocate-the-struct-and-return-a-ref-to-it"></a>
## Выделите структуру и верните ей ref

Вот структура:

<!-- sample: samples/Refs.cs point -->
```csharp
public struct Point
{
    public int X;
    public int Y;
}
```

`Arena.AllocSpan<T>(1)` возвращает пролет одного элемента, и `ref span[0]` Это и есть реферат на этот элемент.
Метод может вернуть этот ref, потому что память не находится в стековой рамке:

<!-- sample: samples/Refs.cs new-point -->
```csharp
// Allocates a point in the arena and returns a ref to it, not a copy.
// `unsafe` because the ref dangles once the arena frees the memory,
// which the compiler can't see: callers opt in, as for AllocSpan.
static unsafe ref Point NewPoint(Arena arena, int x, int y)
{
    Span<Point> one;
    unsafe { one = arena.AllocSpan<Point>(1); }
    // An empty span if the arena is out of memory: [0] then throws
    // IndexOutOfRangeException, which ends the program unless a
    // Catch.Run is waiting.
    ref Point p = ref one[0];
    p.X = x;
    p.Y = y;
    return ref p;
}
```

`NewPoint` помечено `unsafe` по той же причине `AllocSpan` Компилятор проверяет, что реф не
Переживите раму стека, в которую она указывает, но она относится к памяти арены, как если бы она жила вечно. `Reset`, `Restore` или конец области освобождает его. Маркировка метода `unsafe` заставляет каждого звонящего выбрать и указать, почему арена переживает реф.
[Правила безопасности памяти](../../concepts/safety-rules.md).

`Arena.Alloc<T>()` возвращает `Point*` Вместо этого. `return ref *arena.Alloc<Point>();` Делает то же самое,
Но только для неуправляемых `T`С уважением в одном из `unsafe` Блок.

<a id="pass-it-with-ref-or-in-and-return-a-ref-you-were-given"></a>
## Передай это `ref` or `in`И возврати назад то, что тебе было дано.

`ref` позволяет методу изменить структуру вызывающего. `in` Также можно пройти и по адресу, но метод может
Способ может также вернуть один из полученных отказов:

<!-- sample: samples/Refs.cs by-ref -->
```csharp
// Changes the caller's point in place.
static void Move(ref Point p, int dx, int dy)
{
    p.X += dx;
    p.Y += dy;
}

// Reads the caller's point without copying it, and can't change it.
static int LengthSquared(in Point p) => p.X * p.X + p.Y * p.Y;

// Returns one of the two refs it was given, not a copy.
static ref Point Farther(ref Point a, ref Point b)
{
    if (LengthSquared(in a) >= LengthSquared(in b))
        return ref a;
    return ref b;
}
```

Ни один из этих трех методов не является `unsafe`: они работают над refs, которые уже есть у их абонента, и компилятор проверяет, что `Farther` Он возвращает только ту, которая живет столько, сколько его аргументы.

Звонивший пишет `ref` or `in` и в результате, и в результате в `ref` Местный, признаю `far` писать `a`Память на арене:

<!-- sample: samples/Refs.cs use -->
```csharp
// SAFETY: the arena isn't reset or destroyed inside this block.
unsafe
{
    ref Point a = ref NewPoint(arena, 1, 2);
    ref Point b = ref NewPoint(arena, 5, 5);
    Move(ref a, 10, 0);                // a is (11, 2) now
    ref Point far = ref Farther(ref a, ref b);
    far.Y = 99;                        // writes to a, in the arena
    Console.WriteLine($"a = ({a.X}, {a.Y}), b = ({b.X}, {b.Y})");
    CheckRefs(ref a, ref b);
}
```

После переезда, `a` имеет квадратное расстояние `11 × 11 + 2 × 2 = 125` от начала до начала. `b` Результатом является `5 × 5 + 5 × 5 = 50`Так что `far` относится к `a`Писать `far.Y` Меняет координаты, как и письменность `a.Y`.

Он печатает `a = (11, 99), b = (5, 5)`Без `ref` на местном, `Point far = Farther(...)` Если бы я скопировал точку, то письмо изменило бы только копию. Образец также проверяет, что тысяча звонков на `Move` и `Farther` Ничего не выделять.

Если вы пройдете струю с `in` и назовите на нем метод, пометьте структуру `readonly struct` В противном случае компилятор не может быть уверен, что метод оставляет структуру неизменной, и он вызывает метод на скрытой копии, которая стоит копии, которая не может быть использована. `in` Этого следовало избегать. Чтение полей, как `LengthSquared` Никогда не делает копии.

Собственный метод или собственность строения не могут вернуть реф на одно из его полей, потому что структура может быть местным, который собирается уйти. `[UnscopedRef]` (`System.Diagnostics.CodeAnalysis`) и компилятор позволяет это, проверяя, что структура вызывающего абонента переживает ref:

<!-- sample: samples/Core.cs unscoped-ref -->
```csharp
// [UnscopedRef] lets a struct hand out a ref to its own field.
public struct Counter
{
    int _value;
    [UnscopedRef] public ref int Value => ref _value;
}
```

<a id="work-on-elements-in-place"></a>
## Работа над элементами на месте

То же самое касается и ряда структур. `ref points[i]` Это является ответом на элемент, и `foreach (ref ...)` Каждый элемент приводится по ссылке:

<!-- sample: samples/Refs.cs elements -->
```csharp
Span<Point> points;
// SAFETY: the span isn't used after the arena is reset.
unsafe { points = arena.AllocSpan<Point>(3); }
for (int i = 0; i < points.Length; i++)
{
    ref Point p = ref points[i];
    p.X = i;
    p.Y = i * i;
}
// `foreach (ref ...)` changes the elements in place too.
foreach (ref Point p in points)
    Move(ref p, 100, 0);
```

<a id="dont-keep-a-ref-past-the-memory-it-points-at"></a>
## Не сохраняйте реф мимо памяти, на которую он указывает

Компилятор останавливает ref от переживания стек-кадра. Он не останавливает две ошибки ниже, потому что обе связаны с памятью, которую библиотека освобождает или перемещает. Оба блока неверны нарочно, и образец проверяет, что ошибка происходит, как описано.

**Список перемещает свои предметы, когда он растет.** `ArenaList<T>.AsSpan()` - это вид буфера списка.
Список полон, и буфер не является последним распределением арены. `Add` В новом буфере копируется информация, которая была сделана до этого, и указывает на старый буфер:

<!-- sample: samples/Refs.cs stale-list -->
```csharp
ArenaList<Point> list = ArenaList<Point>.Create(arena, 4);
for (int i = 0; i < 4; i++)
    list.Add(new Point { X = i });
// WRONG, on purpose: the ref outlives the list's buffer.
unsafe
{
    ref Point first = ref list.AsSpan()[0];
    arena.Alloc<int>();     // the list's buffer isn't last any more,
    list.Add(new Point());  // so growing copies it somewhere new
    first.X = 42;           // and this writes to the old copy
    Console.WriteLine($"first.X = {first.X}, list[0].X = {list.Get(0).X}");
}
```

Он печатает `first.X = 42, list[0].X = 0`: запись ушла в память список больше не используется.
"Ничего не движется" держится за мусороуборщик, а не за ваши собственные структуры данных.
Элемент списка после последнего `Add`, `RemoveAt` or `Clear`И не держи его на одном.

**Сфера освобождает то, что было выделено внутри нее.** Когда `using` блокировать `arena.OpenScope()` Конец, конец,
Арена снова выдает память. Местному реф, объявленному вне блока, все еще можно назначить реф изнутри:

<!-- sample: samples/Refs.cs stale-scope -->
```csharp
Point outside = default;
ref Point leaked = ref outside;
Arena.Scope temp;
// WRONG, on purpose: `leaked` is used after the scope frees it.
unsafe
{
    temp = arena.OpenScope();
    using (temp)
        leaked = ref NewPoint(arena, 7, 7);
    // The scope gave the memory back; the next point gets it.
    ref Point next = ref NewPoint(arena, 1, 1);
    Console.WriteLine($"leaked = ({leaked.X}, {leaked.Y})");
}
```

Он печатает `leaked = (1, 1)`: `leaked` В сборке Release ничто не останавливает программу, потому что память по-прежнему остается на арене. Linux, macOS, Windows Или симулятор iOS имеет защиту страницы: память области никогда не раздается снова и читается через
`leaked` Остановить программу; смотрите [Поймать ошибки арены](catch-arena-mistakes.md).
`samples/Refs.cs` Отключает страницы охраны от первого, чтобы показать, что читает застойный реферат.

Правило для обоих: реф на арену или коллекцию хороши только тогда, когда эта память. Держите ее внутри блока, который `SAFETY` Комментарий говорит об этом, и не храните его там, где он может пережить этот блок.
