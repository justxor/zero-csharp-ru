> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/create-a-library.md)

---
title: Create a reusable library index: 1
---

<a id="create-a-reusable-library"></a>
# Создать многоразовую библиотеку

Программа рисования и оценка стоимости требуют области круга. Сохранить формулу в двух проектах и исправить в одном, чтобы другой сообщил другую область. Поместить формулу в третий проект, называемый `Geometry` Обе программы могут использовать одну и ту же реализацию.

A **библиотека** Содержит код для другой программы, которую нужно вызвать.
`Geometry` входить в `.dll` и ссылаться на него из программы с
`<ProjectReference>`Для проекта в другом репозитории вы можете
[Собери библиотеку](#share-it-as-a-package) и использовать `<PackageReference>`.

В нативной нулевой сборке компилятор включает части, которые каждая программа использует в своем исполняемом файле. `Geometry.dll` Начни с того, что [SDK](../../get-started/install-with-dotnet.md) или посмотреть
[Примеры в этом репозитории](#in-this-repository).

<a id="make-the-library"></a>
## Создайте библиотеку

```bash
dotnet new zerolib -o Geometry
```

(`dotnet new zerolib -lang F#` Включает в себя F#; см. [Используйте библиотеки](../fsharp/write-fsharp.md#use-libraries).)

В файле проекта SDK указано, что это библиотека:

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Library</OutputType>
    <Version>1.0.0</Version>
  </PropertyGroup>
</Project>
```

Библиотека не имеет `Main`Дайте ему собственное пространство имен, чтобы его имена не сталкивались с именами программ. Это типы библиотеки примеров, `libs/Geometry` В репозитории:

<!-- sample: libs/Geometry/Shapes.cs types -->
```csharp
public interface IShape
{
    double Area { get; }
    double Perimeter { get; }
}

public record struct Point(double X, double Y);

public record struct Circle(double Radius) : IShape
{
    public double Area => Math.PI * Radius * Radius;
    public double Perimeter => 2 * Math.PI * Radius;
}

public record struct Rect(double Width, double Height) : IShape
{
    public double Area => Width * Height;
    public double Perimeter => 2 * (Width + Height);
}
```

Библиотека может использовать все, что может программа: нулевой ядро, `lib/` (`Arena`, `ArenaList`, `Console` и другие библиотеки, на которые он ссылается. `dotnet build` Проверяйте и делайте `Geometry.dll`, оптимизированы: программы компилируются из его IL, поэтому SDK всегда оптимизирует библиотеку, в Debug тоже. Будь то родной код, сделанный из него оптимизирован, зависит от сборки программы: не в Debug, да в Release.

<a id="use-it-from-a-program"></a>
## Используйте его из программы

Ссылка на проект библиотеки:

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Geometry/Geometry.csproj" />
  </ItemGroup>
</Project>
```

Затем `using` Это все, что нужно коду:

<!-- sample: samples/Shapes.cs use -->
```csharp
Span<Rect> rooms = stackalloc Rect[]
{
    new Rect(4, 3), new Rect(2.5, 2), new Rect(5, 4),
};
Console.WriteLine($"Floor area: {Measure.TotalArea<Rect>(rooms):F2}");

var table = new Circle(0.5);
Console.WriteLine($"Table: area {table.Area:F2}, "
    + $"perimeter {table.Perimeter:F2}");

Arena arena = Arena.Create(1024, "shapes");
ArenaList<Point> corners = Measure.Corners(rooms[0], arena);
for (int i = 0; i < corners.Count; i++)
    Console.WriteLine(corners.Get(i).ToString());
unsafe { arena.Destroy(); } // SAFETY: corners isn't used after this.
```

`dotnet build` Сначала библиотека, потом программа:

```text
Floor area: 37.00
Table: area 0.79, perimeter 3.14
Point { X = 0, Y = 0 }
Point { X = 4, Y = 0 }
Point { X = 4, Y = 3 }
Point { X = 0, Y = 3 }
```

Измените библиотеку и создайте программу снова: bflat работает снова, потому что библиотека работает снова. `.dll` библиотека компилируется без какой-либо цели в частности, так что `.dll` Служит каждому `ZeroTarget`.

<a id="share-it-as-a-package"></a>
## Поделитесь им как пакетом

`dotnet pack` ставить `.dll` в NuGet Пакет IDs доступен всем на nuget.org
(Уже есть несвязанный) `Geometry`), так что дайте ваш префикс свой собственный в файле проекта,
`<PackageId>Acme.Geometry</PackageId>`Тогда:

```bash
dotnet pack Geometry -o feed
```

Пакет держит `lib/zero03/Geometry.dll`.Опубликовать его на nuget.org, или в папку, которая
`nuget.config` Список и программы ссылаются на него, как на любой пакет:

```xml
<ItemGroup>
  <PackageReference Include="Acme.Geometry" Version="1.0.0" />
</ItemGroup>
```

`zero03` - целевой фреймворк каждого проекта, выполненного с SDK 0.3 и более поздней версии, до момента создания библиотеки;
изменения формата (что такое нулькор и нулькор) `lib/` Предлагаю и как программы их называют. Это делает две вещи. NuGet Не добавляйте обыкновенного .NET пакета до нулевого проекта, поскольку такой пакет построен для
.NETБиблиотеки, в которых нет программы с нулевым числом:

```text
error NU1202: Package Newtonsoft.Json 13.0.3 is not compatible with zero03 (zero03,Version=v0.0).
```

И нулевая библиотека, построенная для другого формата библиотеки (чей нулевой ядро может отличаться), отклоняется таким же образом, называя оба:

```text
error NU1202: Package Acme.Geometry 1.0.0 is not compatible with zero03 (zero03,Version=v0.0).
Package Acme.Geometry 1.0.0 supports: zero02 (zero02,Version=v0.0)
```

Библиотеки, упакованные по 0,1 или 0.2 (`zero01`, `zero02`) необходимо повторно упаковать 0,3.

В рамках одной структуры новый SDK может добавить к нулькору и `lib/`Таким образом, библиотека записывает упакованную версию SDK, а программа, построенная с использованием старого SDK, отказывается от него:

```text
error ZERO002: Acme.Geometry was built with ZeroCSharp.Sdk 0.25.1, newer than this project's 0.25.0:
update ZeroCSharp.Sdk in the project's Sdk attribute.
```

Библиотеки из той же версии SDK или более старой — это нормально.

<a id="how-its-built"></a>
## Как он построен

Здание библиотеки является C# Компилятор, против нуля и `lib/` вместо того, чтобы .NETбиблиотеки; его выход - IL, а не машинный код, и его метаданные заменяют заголовок C. Строение программы дает это `.dll` Чтобы слиться с `-r`bflat компилирует код библиотеки вместе с собственным кодом программы для целей программы и `-m` Флаги и опущение того, что программа не называет: программа, использующая одну функцию большой библиотеки, получает эту функцию и то, что она называет.

<a id="design-the-library-for-zero-mode"></a>
## Дизайн библиотеки в режиме нулевого

Библиотека работает внутри программ без мусоросборщика, где `throw` завершает программу, если вызывающий не обернет вызов в `Catch.Run`Некоторые привычки облегчают его использование.

**Сделайте общий код принимать структуры.** Общий метод с a `struct` Ограничение снова скомпилировано
Для каждого типа программа вызывает его, поэтому вызовы к членам интерфейса являются прямыми вызовами, и ничего не упаковано:

<!-- sample: libs/Geometry/Measure.cs generic -->
```csharp
// Compiled again, for each T, into the program that calls it: no boxing,
// no interface calls.
public static double TotalArea<T>(ReadOnlySpan<T> shapes)
    where T : struct, IShape
{
    double total = 0;
    foreach (T shape in shapes)
        total += shape.Area;
    return total;
}
```

**Пусть звонящий скажет, откуда приходит память.** Ничто не освобождается, если только арена не освобождает его.
Звонящий знает, сколько должен прожить результат, поэтому функция, результат которой переживет вызов, требует
`Arena` И они там, вместо того чтобы звонить. `new` Или же сохранить свою собственную арену:

<!-- sample: libs/Geometry/Measure.cs arena -->
```csharp
// The corners of a rectangle with its lower left corner at the origin,
// counter-clockwise, in a list that lives in the caller's arena.
public static ArenaList<Point> Corners(Rect rect, Arena arena)
{
    ArenaList<Point> corners = ArenaList<Point>.Create(arena, 4);
    corners.Add(new Point(0, 0));
    corners.Add(new Point(rect.Width, 0));
    corners.Add(new Point(rect.Width, rect.Height));
    corners.Add(new Point(0, rect.Height));
    return corners;
}
```

**Ошибки возврата, не выбрасывайте их.** A `throw` В библиотеке заканчивается программа, которая называется, если только
Программа выполняет вызов в [`Catch.Run`](../errors/recover-from-errors.md)который стоит дороже кода и пропускает `finally` - Верните блоки между ними. `bool` с ан `out` ценность, или а
[профсоюз](../../concepts/what-works.md#unions) Результат и ошибка, и пусть программа решает.

**Держите помощников `internal`.** Программы не могут видеть `internal` Библиотека может изменить их
Не нарушая никого:

<!-- sample: libs/Geometry/Measure.cs internal -->
```csharp
// Whether two areas are equal to within rounding. internal: programs
// can't call it, so the library can change it freely.
internal static bool Near(double a, double b)
    => Math.Abs(a - b) < 1e-9 * (1 + Math.Abs(a));

public static bool SameArea<A, B>(in A a, in B b)
    where A : struct, IShape
    where B : struct, IShape
    => Near(a.Area, b.Area);
```

Статические поля библиотеки работают как в программе: по одной копии на программу, настроенную статическими конструкторами как обычно.У программы нет другой копии библиотеки, чтобы поделиться ими.

<a id="use-one-library-from-another"></a>
## Используйте одну библиотеку из другой

Библиотека ссылается на другой так же, как программа делает, с `<ProjectReference>` or
`<PackageReference>`Ссылки не могут идти по кругу: если две библиотеки нужны друг другу, они одна
Библиотека.

<a id="in-this-repository"></a>
## В этом репозитории

Работая в клоне этого хранилища, без SDK, `build.sh` имеет свою собственную конвенцию: каждая папка в `libs/` Это библиотека. `build.sh` Каждый из них компилируется в `bin/libs/<folder>.dll`, в порядке имени (чтобы каждый мог использовать те, что перед ним), и каждый образец ссылается на все из них:

```bash
bflat build-il libs/Geometry/*.cs -O --target Shared --stdlib:none \
    -r bin/System.Private.CoreLib.dll -r bin/BflatLib.dll \
    --langversion preview --compiler-feature updated-memory-safety-rules \
    -o bin/libs/Geometry.dll
```

`-O` Здесь важно: `build-il` Не оптимизируется, если не попросят. `samples/Shapes.cs` использование
`libs/Geometry` Так, в родном и на macOS, WebAssemblyDOS и микроконтроллеры:

```bash
./build.sh Shapes
./run.sh Shapes
```

<a id="what-a-library-isnt"></a>
## Какой библиотеки нет

Библиотека компилируется в каждую программу, которая ее использует. Она не загружается во время выполнения: нет времени выполнения, чтобы загрузить ее. Чтобы сделать нативную общую библиотеку (`.so`, `.dylib`, `.dll`) что программы С и .NET Позвоните вместо этого, посмотрите [Построить родную библиотеку](build-a-native-library.md)Библиотека, предназначенная для .NET Программы, а также нулевые пакеты для обоих фреймворков: см.
[Библиотека для нулевых и .NET](../platforms/build-for-several-targets.md#a-library-for-zero-and.net).
