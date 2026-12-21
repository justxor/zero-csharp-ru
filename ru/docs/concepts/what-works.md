> Машинный перевод · [Оригинал](../../../docs/concepts/what-works.md)

---
title: What works as in .NET index: 7
---

<a id="what-works-as-in-net"></a>
# Что работает как в .NET

Большинство из них C# Язык и значительная часть .NETОсновные типы работают в нулевом режиме, как это происходит в .NETс .NETНа этой странице показаны те, чьи детали имеют значение: сколько они стоят здесь и где они отличаются. [пределы](limits.md) Перечислите то, что не работает, и
[Что использовать вместо](../from-dotnet/what-to-use-instead.md) карты .NETБиблиотеки на замену чему
Они.

<a id="records"></a>
## Записи

Записи работают как в .NETВ том числе и созданный `ToString`:

<!-- sample: samples/Records.cs records -->
```csharp
public record struct Point(int X, int Y);

public record Person(string Name, int Age);

public record Employee(string Name, int Age, string Team) : Person(Name, Age);
```

<!-- sample: samples/Records.cs record-use -->
```csharp
var a = new Point(1, 2);
var b = new Point(Opaque(1), 2);
Point moved = a with { Y = 5 };
Console.WriteLine(a.ToString());     // Point { X = 1, Y = 2 }
Console.WriteLine(moved.ToString()); // Point { X = 1, Y = 5 }
```

<a id="extension-members"></a>
## Члены продления

Участники расширения компилируют обычные статические методы, поэтому они ничего не стоят во время выполнения:

<!-- sample: samples/Core.cs extension-members -->
```csharp
public struct Vec
{
    public int X, Y;
}

public static class VecExtensions
{
    // Classic extension method: `this` on the first parameter.
    public static int Dot(this Vec a, Vec b) => a.X * b.X + a.Y * b.Y;

    // C# 14 extension block: properties and methods on a Vec value.
    extension(Vec v)
    {
        public int LengthSquared => v.Dot(v);
        public bool IsZero => v.X == 0 && v.Y == 0;
        public Vec Scale(int k) => new Vec { X = v.X * k, Y = v.Y * k };
    }

    // Static members, called as Vec.Zero and Vec.Of(1, 2).
    extension(Vec)
    {
        public static Vec Zero => default;
        public static Vec Of(int x, int y) => new Vec { X = x, Y = y };
    }

    // By reference: changes the caller's variable.
    extension(ref Vec v)
    {
        public void Translate(int dx, int dy)
        {
            v.X += dx;
            v.Y += dy;
        }
    }
}
```

<!-- sample: samples/Core.cs extension-calls -->
```csharp
Vec v = Vec.Of(Opaque(3), Opaque(4));
Check("extension method", v.Dot(Vec.Of(1, 1)) == 7);
Check("extension property", v.LengthSquared == 25);
Check("extension method in a block", v.Scale(2).LengthSquared == 100);
Check("static extension members", Vec.Zero.IsZero && !v.IsZero);
v.Translate(-3, -4);
Check("by-reference extension", v.IsZero);
```

<a id="unions"></a>
## профсоюзы

C# 15 **профсоюзы** Союз имеет ценность одного из перечисленных типов, и `switch` На нем должен быть улажен каждый из них, что делает его естественным способом возврата ошибки:

<!-- sample: samples/Core.cs union-declaration -->
```csharp
public struct Parsed { public int Value; }
public struct BadChar { public int Position; }

// A ParseResult holds either a Parsed or a BadChar, and a switch on it must
// handle both.
public union ParseResult(Parsed, BadChar);
```

<!-- sample: samples/Core.cs union-function -->
```csharp
static ParseResult ParseNumber(string text)
{
    int value = 0;
    for (int i = 0; i < text.Length; i++)
    {
        char c = text[i];
        if (c < '0' || c > '9')
            return new BadChar { Position = i };
        value = value * 10 + (c - '0');
    }
    return new Parsed { Value = value };
}

static int ValueOrMinusOne(string text) => ParseNumber(text) switch
{
    Parsed p => p.Value,
    BadChar => -1,
};
```

Союз сохраняет свою ценность в области типа. `object`, так что значение структуры упаковано: каждый `Parsed` or
`BadChar` Возвращается выше - это куча выделений, около 24 байтов, которые никогда не освобождаются.
Ошибка, которая случается один раз, но не для функции, называемой в цикле. Там, запишите союз вручную: структура, отмеченная `[Union]` который хранит свои дела в своих собственных полях, с конструктором и
`TryGetValue` Для каждого случая компилятор рассматривает его как союз (см.`return new BadChar { ... }`
в него превращается, и a `switch` разъединяют, ничего не выделяя.
[Построено для Commodore 64](../how-to/retro/build-for-c64.md#a-game) Есть одно: игра `Outcome`Сделано 50
раз в секунду.

<a id="casts-and-variance"></a>
## Отличия и дисперсии

Отличия от классов и интерфейсов работают как в .NETИ провальный `(T)x` бросать
`InvalidCastException`который а [`Catch.Run`](../how-to/errors/recover-from-errors.md) Маяки ковариантны, как в случае с .NET:
a `string[]` является `object[]`, и хранение в нем проверяет тип элемента.

Вы можете пройти A `List<string>` к методу взятия `IEnumerable<object>` Звони и позвони. `Count()` Среда выполнения сначала ищет точную реализацию, а затем проверяет интерфейс. `out` и `in` Это относится к неявным преобразованиям между типами ссылок. Проводимые слепки и тесты типов, которые требуют общей дисперсии, все еще могут остановить программу.

На Commodore 64, Commander X16 и Arduino Uno R4 этот дополнительный поиск по умолчанию отключен, чтобы сэкономить место. `<ZeroVariantDispatch>true</ZeroVariantDispatch>` в проекте SDK включить его, или использовать точный тип интерфейса. На других нативных мишенях, установленных
`<ZeroVariantDispatch>false</ZeroVariantDispatch>` Опустить его, когда все звонки используют точные типы.

<!-- sample: samples/Casts.cs interface-checks -->
```csharp
object circle = Opaque(new Circle { Radius = 2 });
object rect = Opaque(new Rect { W = 3, H = 4 });
object square = Opaque(new Square { W = 5, H = 5 });
object plain = Opaque(new Plain());
object? nothing = Opaque(null);

Check("class implementing it directly", circle is IShape);
Check("second interface of a class", rect is IScalable);
Check("not implemented", !(circle is IScalable));
Check("unrelated class", !(plain is IShape));
Check("unrelated interface", !(rect is IUnrelated));
Check("null is never an instance", !(nothing is IShape));
Check("through the base class", square is IShape && square is IScalable);
Check("through another interface", circle is INamed && square is INamed);
```

<a id="half-bitoperations-and-bitarray"></a>
## Половину. BitOperations и BitArray

`Half`, `BitOperations` и `BitArray` работать как в .NET. A `Half` округления до ближайшего значения, которое может
держись, делает свою арифметику в `float`и печатает самый короткий текст, который читается обратно как то же самое значение:

<!-- sample: samples/Bits.cs half -->
```csharp
Half pi = (Half)Opaque(3.14159f);
Check("float to Half rounds to nearest", (float)pi == 3.140625f);
Check("shortest text that reads back", pi.ToString() == "3.14");
Half product = (Half)Opaque(1.5f) * (Half)2.5f;
Check("arithmetic, rounded to Half", (float)product == 3.75f);
```

`BitOperations` использует собственные инструкции процессора, где цель имеет их: clz, rbit и cnt
на Arm64, bsr и bsf на x64, и lzcnt, tzcnt и popcnt с `-m x86-64-v3`. A `BitArray` 32 бита в каждый `int`; `foreach` по одной коробке в каждой `bool`, поэтому проиндексируйте его в горячей петле:

<!-- sample: samples/Bits.cs bitarray -->
```csharp
// A sieve of Eratosthenes: bit i says whether i is prime.
var primes = new BitArray(100, true);
primes[0] = primes[1] = false;
for (int i = 2; i * i < 100; i++)
    if (primes[i])
        for (int j = i * i; j < 100; j += i)
            primes[j] = false;
int count = 0;
foreach (object? bit in primes)
    if (bit is true)
        count++;
Check("25 primes below 100", count == 25 && primes[97] && !primes[91]);

var odd = new BitArray(100);
for (int i = 1; i < 100; i += 2)
    odd[i] = true;
var oddPrimes = new BitArray(primes).And(odd);
Check("And", !oddPrimes[2] && oddPrimes[3] && !oddPrimes[9]);
```

<a id="binary-formats-hex-and-base64"></a>
## Бинарные форматы, Hex и Base64

`BinaryPrimitives` читает и записывает числа в байт-пролете в заданном байт-порядке, как форматы файлов
Пролет не должен быть выровнен, каждая цель - маленькая эндианская, так что
`LittleEndian` Способы являются простой нагрузкой или хранилищем; `BigEndian` Добавить байтовый своп, один
Инструкция, где процессор имеет:

<!-- sample: samples/Bits.cs binary-primitives -->
```csharp
// A BMP file starts with "BM" and its size, little-endian.
ReadOnlySpan<byte> header = [0x42, 0x4D, 0x36, 0x00, 0x0C, 0x00];
Check("little-endian",
    BinaryPrimitives.ReadUInt16LittleEndian(header) == 0x4D42
    && BinaryPrimitives.ReadUInt32LittleEndian(header[2..]) == 0x000C0036);
Span<byte> packet = stackalloc byte[8];
BinaryPrimitives.WriteInt64BigEndian(packet, 0x0102030405060708);
Check("big-endian", packet[0] == 1 && packet[7] == 8);
Check("too short: TryRead says so",
    !BinaryPrimitives.TryReadInt32LittleEndian(header[..3], out _));
```

`Convert` иметь .NETМетоды шести и Базе64, которые возвращают строку или массив, выделяют его.
тот `Try` Они пишутся в пролет, который вы не предоставляете и не выделяете. Текст, который не является действительным, заканчивает программу, где .NET или брось, или сделай `Try` Способ возврата ложный:

<!-- sample: samples/Bits.cs hex-base64 -->
```csharp
byte[] data = { 0xDE, 0xAD, 0xBE, 0xEF };
Check("hex", Convert.ToHexString(data) == "DEADBEEF"
    && Convert.ToHexStringLower(data) == "deadbeef");
Check("from hex",
    Convert.FromHexString("deadBEEF") is [0xDE, 0xAD, 0xBE, 0xEF]);
Check("Base64", Convert.ToBase64String(data) == "3q2+7w==");
// Into a span: nothing allocated; whitespace is skipped.
Span<byte> decoded = stackalloc byte[16];
Check("Base64 into a span",
    Convert.TryFromBase64String("3q2+\n7w==", decoded, out int written)
    && written == 4 && decoded[3] == 0xEF);
```

`System.Buffers.Text.Base64` кодирует и декодирует из UTF-8 байтов, по частям за раз, если данные
Появляется в кусочках (`isFinalBlock: false`и говорит, как далеко он зашел с `OperationStatus`.

<a id="comparers"></a>
## Сравнительные приборы

`EqualityComparer<T>.Default` и `Comparer<T>.Default` работать как в .NET, и компилятор выбирает
каждый `T`Сравнитель, когда он строит программу, поэтому они не нуждаются в отражении.
`IEquatable<T>` or `IComparable<T>` сравнивается прямым призывом к собственному методу, не будучи
бокс (который в нулевом режиме выделяет память, которая никогда не освобождается):

<!-- sample: samples/Core.cs equatable-struct -->
```csharp
public readonly struct Point : IEquatable<Point>
{
    public readonly int X, Y;
    public Point(int x, int y) { X = x; Y = y; }
    public bool Equals(Point other) => X == other.X && Y == other.Y;
    public override int GetHashCode() => HashCode.Combine(X, Y);
}
```

<!-- sample: samples/Core.cs default-comparers -->
```csharp
// The comparer for Point calls Point.Equals(Point): no boxing.
var points = EqualityComparer<Point>.Default;
long before = GC.GetTotalAllocatedBytes();
bool same = points.Equals(new Point(1, 2), new Point(1, 2));
bool different = points.Equals(new Point(1, 2), new Point(2, 1));
Check("IEquatable<T> struct, compared without allocating",
    same && !different && GC.GetTotalAllocatedBytes() == before);
```

Все примитивные и `string` реализация `IComparable<T>`; строки сравниваются по коду символа (см.
[Что использовать вместо](../from-dotnet/what-to-use-instead.md#things-that-compile-but-behave-differently)).
Сравнение сумм по их стоимости и `Nullable<T>` Сначала ставит нулевую. `ArenaList<T>` и `RefList<T>` Сортировать по этим компараторам (см.[Выберите коллекцию](../how-to/memory/choose-a-collection.md#sort-and-iterate)).

<a id="caller-information-and-debugassert"></a>
## Информация о звонке и Debug.Assert

Атрибуты Caller-Info работают как в .NETКомпилятор передает константы с сайта вызова, поэтому они ничего не стоят во время выполнения:

<!-- sample: samples/Core.cs caller-info -->
```csharp
// The compiler fills in caller-info parameters with constants.
string? member = CallerMember();
int first = CallerLine();
int second = CallerLine();
Check("CallerMemberName", member == "Main");
Check("CallerLineNumber", first > 0 && second == first + 1);
Check("CallerFilePath", CallerFile()?.EndsWith("Core.cs") == true);
Check("CallerArgumentExpression", ArgumentText(first + 1) == "first + 1");
```

`Debug.Assert` и `Debug.Fail` Они построены на них. `DEBUG` SDK определяет его в
Debug builds, неудачное утверждение завершает программу с ее состоянием и тем, где она находится:

<!-- sample: samples/Guards.cs debug-assert -->
```csharp
static int DebugAssert(int count)
{
    System.Diagnostics.Debug.Assert(count > 0, "the queue is empty");
    return count - 1;
}
```

```text
Debug.Assert failed: count > 0: the queue is empty
  in DebugAssert at Guards.cs:988
```

Где? `DEBUG` не определен, как в сборках Release, компилятор удаляет каждый вызов вместе со своими аргументами.То есть решается, где компилируется вызов, поэтому утверждения находятся только в вашем собственном коде:
`lib/` Нулевой ярлык компилируется без `DEBUG`И их собственные чеки всегда на (см. ниже).
[Память без ГК](memory.md) для `Arena.DebugChecks`).

<a id="indices-and-ranges"></a>
## Индексы и диапазоны

`^1` Считает от конца и `a..b` Это диапазон, как в .NETНа а `Span<T>` or `ReadOnlySpan<T>` a
Диапазон является `Slice`На строке или массиве выделяется копия, которая в нулевом режиме никогда не освобождается (см. [Память без ГК](memory.md)), так что ломайте `text.AsSpan()` Вместо этого, где вы можете:

<!-- sample: samples/Core.cs index-range -->
```csharp
int[] numbers = { 10, 20, 30, 40, 50 };
Span<int> span = numbers;
Check("^1 is the last element", span[^1] == 50 && span[^5] == 10);
Check("a span's range is a Slice", span[1..^1].Length == 3);
Check("open ends", span[..2][1] == 20 && span[3..][0] == 40);
int[] copy = numbers[1..3];       // a new array
copy[0] = 0;
Check("an array's range copies", copy.Length == 2 && numbers[1] == 20);
string text = Opaque("hello world");
Check("a string's range copies", text[6..] == "world");
Check("a span of a string doesn't",
    text.AsSpan()[..5].SequenceEqual("hello"));
Index last = ^1;
Range middle = 1..^1;
Check("Index and Range print as written",
    last.ToString() == "^1" && middle.ToString() == "1..^1");
Check("GetOffsetAndLength", middle.GetOffsetAndLength(5) == (1, 3));
```

`lib/`'s `ArenaList<T>` Не имеет индекса, поэтому `list[^1]` не компилируется; `list.AsSpan()[^1]` Правда.

<a id="operatingsystem-and-clong"></a>
## OperatingSystem и Клонг

Код, который вызывает C, выбирает, что делать с системой и процессором, и передает C. `long`, размер которого изменяется с системой: 32 бита на Windows64 на Linux и macOS0 0 0 0 0 ответов как .NET Правда. `OperatingSystem.IsWindows()`, `IsLinux()`, `IsMacOS()`, `IsAndroid()`, `IsWasi()` и
`IsOSPlatform("...")` Спросите время выполнения программы, чтобы они стоили звонка, а не константы.
`RuntimeInformation.ProcessArchitecture` Это постоянная на x64 и arm64.

`CLong` и `CULong` Держите C `long` и `unsigned long`Их размер является частью структуры
макет и адреса вызова, поэтому он фиксируется при построении программы: SDK компилирует Windows и UEFI Программы против нуля, построенные с использованием `-d LLP64`где они составляют 32 бита.

<!-- sample: samples/Platform.cs clong -->
```csharp
// C: long labs(long value);
// safe: it takes and returns a number, nothing to point at.
[DllImport("libc")]
static safe extern CLong labs(CLong value);
```

On UEFIDOS, микроконтроллеры, C64 и X16, которые не являются .NETСистемы, каждая `Is` метод возвращает ложный, а процессор 6502 `Architecture.Mos6502`, имя 0-csharp добавляет. , симулятор iOS отвечает как macOSНет, нет, нет. `*VersionAtLeast` методы.

<a id="choosing-how-to-dispatch"></a>
## Как выбрать, как отправить

Интерфейсы и виртуальные методы работают, но они не стоят одинаково. Интерфейсный вызов компилятора не может разрешаться во время сборки проходит через небольшой кэш на сайте вызова: немного медленнее, чем виртуальный вызов, и снова медленнее на сайте, который видит более четырех классов.

Генетики со статическими абстрактными членами избегают вопроса. Они решаются во время компиляции, по одной специализированной копии на тип структуры, без выделения и косвенного вызова. Это подходит для горячих петель, таких как ядра вычислений в формате:

<!-- sample: samples/VirtualTest.cs static-abstract -->
```csharp
public interface IArea<TSelf> where TSelf : struct, IArea<TSelf>
{
    static abstract string Name { get; }
    static abstract int Area(in TSelf shape);
}

public struct Rect : IArea<Rect>
{
    public int W, H;
    public static string Name => "Rect";
    public static int Area(in Rect r) => r.W * r.H;
}
```

<!-- sample: samples/VirtualTest.cs generic-call -->
```csharp
static void PrintArea<T>(in T shape) where T : struct, IArea<T>
{
    Console.Write(T.Name);
    Console.WriteLine($" area: {T.Area(in shape)}");
}
```
