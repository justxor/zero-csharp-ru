> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/build-a-native-library.md)

---
title: Build a native library index: 2
---

<a id="build-a-native-library"></a>
# Построить родную библиотеку

Проект с нулевым результатом может создать общую библиотеку вместо программы: `.so` on Linux, a `.dylib` on macOS, a `.dll` on WindowsДругие программы называют свои функции так, как они называют библиотеку, написанную на языке C. Это означает, что .NET применение через `[DllImport]`или программа C. Библиотека не имеет
.NET Время выполнения внутри него: он загружается мгновенно, и он маленький.

В этом руководстве используется .NET Пакеты SDK ([Ваша первая программа](../../get-started/install-with-dotnet.md)Его код исходит из тестов SDK, которые строят библиотеку для каждой цели и вызывают ее из .NET и от С.

<a id="make-the-library"></a>
## Создайте библиотеку

Начните с проекта библиотеки и добавьте одно свойство. `NativeLib`с NativeAOTНазвание для него:

```bash
dotnet new zerolib -o MathLib
```

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Library</OutputType>
    <NativeLib>Shared</NativeLib>
  </PropertyGroup>
</Project>
```

Без `NativeLib`Библиотека является [нулевая библиотека](create-a-library.md)IL, что другие нулевые проекты компилируются в, упакованы для NuGetС его помощью сборка создает собственный код, а проект не упаковывается.

<a id="export-functions"></a>
## Экспортные функции

Библиотека экспортирует каждый `static` метод, обозначенный `[UnmanagedCallersOnly]` с ан `EntryPoint`Под этим именем (A) F# библиотечные метки модуля функционируют одинаково; см.
[Построить родную библиотеку в F#](../fsharp/write-fsharp.md#build-a-native-library)):

<!-- sample: sdk/test/fixtures/nativelib/Exports.cs exports -->
```csharp
public static class Exports
{
    [UnmanagedCallersOnly(EntryPoint = "nl_add")]
    public static int Add(int a, int b) => a + b;

    [UnmanagedCallersOnly(EntryPoint = "nl_mul_long")]
    public static long MulLong(long a, long b) => a * b;

    [UnmanagedCallersOnly(EntryPoint = "nl_scale")]
    public static double Scale(double x, double f) => x * f;

    [UnmanagedCallersOnly(EntryPoint = "nl_sum")]
    public static unsafe long Sum(int* values, int count)
    {
        long sum = 0;
        for (int i = 0; i < count; i++)
        {
            // SAFETY: the caller passes count readable ints.
            unsafe { sum += values[i]; }
        }
        return sum;
    }

    [UnmanagedCallersOnly(EntryPoint = "nl_offset")]
    public static Point Offset(Point p, int d)
        => new Point { X = p.X + d, Y = p.Y + d };
```

Больше ничего не экспортируется:
- Метод без какого-либо `EntryPoint`;
- библиотеки с нулевым числом ссылок на проект, даже если они имеют `[UnmanagedCallersOnly]` методы
  собственные (включите экспорт в сам проект);
- Собственные функции Runtime.

Только C-совместимые типы пересекают границу: числа, указатели и структуры, сделанные из них.
`Point` Выше приведен один:

<!-- sample: sdk/test/fixtures/nativelib/Exports.cs point -->
```csharp
public struct Point
{
    public int X;
    public int Y;
}
```

Струны, массивы, объекты и `bool` Не пересекай. Передай текст и массивы как указатель и длину, и флаг как `int`.

Статические поля и куча работают как в программе. Библиотека устанавливает свои статические поля, когда она загружена, и объекты, сделанные с помощью программы. `new` Оставайтесь в живых между звонками:

<!-- sample: sdk/test/fixtures/nativelib/Exports.cs remember -->
```csharp
[UnmanagedCallersOnly(EntryPoint = "nl_remember")]
public static int Remember(int value)
{
    int[] old = History.Values ?? new int[0];
    int[] next = new int[old.Length + 1];
    for (int i = 0; i < old.Length; i++)
        next[i] = old[i];
    next[old.Length] = value;
    History.Values = next;
    return next.Length;
}
```

<a id="build-it"></a>
## Постройте его

```bash
dotnet build                               # bin/Debug/zero03/native/MathLib.so (or .dylib, .dll)
dotnet build -p:ZeroTarget=win-x64         # bin/Debug/zero03/win-x64/native/MathLib.dll
dotnet build -p:ZeroTarget=osx-arm64       # bin/Debug/zero03/osx-arm64/native/MathLib.dylib
dotnet publish                             # MathLib.so in the publish folder
```

Библиотека находится в `native/` папка, как NativeAOT Положи. Windows который отделяет его от Ил `MathLib.dll` Каждый компилятор создает каждый строитель для каждой цели, как и для программ. `dotnet run` Отказывается от библиотеки.

<a id="call-it-from-net"></a>
## Назовите это от .NET

Библиотека также пишет свои .NET переплет, `bin/MathLib.Interop.cs` (и то же самое в F#Ниже). Это C# с а `[LibraryImport]` для каждого экспорта, под его наименованием метода, и копия каждой структуры и перечня использования экспорта, с теми же полями и планировкой. .NET Программа компилирует этот файл и вызывает библиотеку, как любой класс:

<!-- sample: sdk/test/fixtures/nativelib-app/App/Program.cs call -->
```csharp
public static void Main()
{
    Console.WriteLine($"add {MathLib.Add(2, 3)}");
    Point moved = MathLib.Offset(new Point { X = 1, Y = 12 }, 10);
    Console.WriteLine($"offset {moved.X},{moved.Y}");
}
```

Файл проекта программы ссылается на библиотеку и компилирует привязки:

```xml
<PropertyGroup>
  <!-- [LibraryImport] needs it. -->
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
<ItemGroup>
  <ProjectReference Include="../MathLib/MathLib.csproj"
                    ReferenceOutputAssembly="false"
                    SkipGetTargetFrameworkProperties="true"
                    Targets="ZeroNativeLibraryFiles"
                    OutputItemType="Content" />
  <Compile Include="../MathLib/bin/MathLib.Interop.cs" />
</ItemGroup>
```

Ссылка сначала строит библиотеку и копирует ее рядом с программой. `dotnet publish` Также копирует его в папку публикации. .NET Затем он находит его по имени. Метаданные делают это:

- `ReferenceOutputAssembly="false"` Не допускает IL библиотеки в программу.
- `SkipGetTargetFrameworkProperties="true"` пускать `net10.0` Ссылка на проект `zero03` Один.
- `Targets="ZeroNativeLibraryFiles"` и `OutputItemType="Content"` Вернуть библиотеку как
  Файл для копирования.

Visual Studio строит саму библиотеку и запрашивает ссылку только для своего выходного файла; библиотека отвечает там своим родным файлом, поэтому копия работает так же.

`[LibraryImport]` иметь .NETгенератор источника записывает каждый вызов, когда программа компилирует
NativeAOT и обрезка предпочтительнее. .NET 7 и более поздние, и `[DllImport]` До этого, чтобы иметь `[DllImport]` В любом случае, определите `ZERO_INTEROP_DLLIMPORT` в программе
(`<DefineConstants>$(DefineConstants);ZERO_INTEROP_DLLIMPORT</DefineConstants>`; программа может быть
уходить `AllowUnsafeBlocks` Когда ни один из библиотечных экспонатов не берет указателей.

Проект с нулевым значением не может ссылаться на родную библиотеку таким образом: ссылка, которая компилирует ее IL, является ошибкой.

Класс получил название библиотеки: `MathLib` здесь или `My.Native` как класс `Native` в пространстве имен
`My`Установить `ZeroInteropClass` в проекте библиотеки, чтобы назвать его самостоятельно (`Shapes.Native`Два.
экспорт с одинаковым названием и параметрами из двух классов вместо этого берет имена точек входа. Привязки пишутся только при их изменении, поэтому неизмененная библиотека не перестраивает программу, и `ZeroInterop=false` Выключает их.

В привязках копируются структуры с последовательной или явной компоновкой, перечни, буферы фиксированного размера и структуры, которые указывают на себя. Они объявляют экспорт, который принимает указатели функций (`delegate* unmanaged`Экспорт, использующий структуру из другой сборки, например, из `lib/`Оставлено с предупреждением `ZERO008`Библиотека продолжает строить и экспортировать ее, и вы сами об этом заявляете.

<a id="call-it-from-f"></a>
### Назовите это от F#

В билде записаны те же самые привязки в F#, `bin/MathLib.Interop.fs`: модуль из `extern` функций, а также структур и энумов как `[<Struct>]` Типы с `val mutable` поля. F# Программа ссылается на библиотеку таким же образом и компилирует файл перед своим собственным:

```xml
<ItemGroup>
  <ProjectReference Include="../MathLib/MathLib.csproj"
                    ReferenceOutputAssembly="false"
                    SkipGetTargetFrameworkProperties="true"
                    Targets="ZeroNativeLibraryFiles"
                    OutputItemType="Content" />
</ItemGroup>
<ItemGroup>
  <!-- Before the files that use it. -->
  <Compile Include="../MathLib/bin/MathLib.Interop.fs" />
  <Compile Include="Program.fs" />
</ItemGroup>
```

<!-- sample: sdk/test/fixtures/nativelib-fsapp/App/Program.fs fsharp-call -->
```fsharp no-check reason="uses the generated bindings: the SDK tests build and run it"
let mutable point = Point()
point.X <- 1
point.Y <- 12
let moved = MathLib.Offset(point, 10)
printfn "add %d" (MathLib.Add(2, 3))
printfn "offset %d,%d" moved.X moved.Y
```

F# не имеет буферов фиксированного размера или типов указателей функций, поэтому F# Связывания различаются в двух местах:

- Буфер фиксированного размера представляет собой структуру размера буфера, `Name_BytesBuffer`, первый элемент которого
  `Element0`Возьмите его адрес для указателя на элементы.
- A `delegate* unmanaged` параметром является a `nativeint`Пасс. `Marshal.GetFunctionPointerForDelegate`'s
  В результате делегат остается жив, а библиотека может его вызвать.

Пойнтеры - это `nativeptr<_>` в полях и `T*` в `extern` Декларациями, как F# Пишет им.

An F# Библиотека получает оба файла одинаково, сделанные из своего IL.

<a id="declare-the-exports-yourself"></a>
### Заявляйте об экспорте самостоятельно

Без ссылки (библиотека, построенная в другом месте или загруженная с дорожки) объявляйте экспорт с помощью
`[DllImport]`с одинаковыми подписями:

<!-- sample: sdk/test/fixtures/nativelib-caller/Program.cs imports -->
```csharp
[StructLayout(LayoutKind.Sequential)]
public struct Point
{
    public int X;
    public int Y;
}

public static unsafe class Native
{
    private const string Lib = "nativelib";

    [DllImport(Lib)] public static extern int nl_add(int a, int b);
    [DllImport(Lib)] public static extern long nl_mul_long(long a, long b);
    [DllImport(Lib)] public static extern double nl_scale(double x, double f);
    [DllImport(Lib)] public static extern long nl_sum(int* values, int count);
    [DllImport(Lib)] public static extern Point nl_offset(Point p, int d);
    [DllImport(Lib)] public static extern void nl_negate(Point* p);
    [DllImport(Lib)] public static extern int nl_remember(int value);
    [DllImport(Lib)] public static extern int nl_cctor_value();
    [DllImport(Lib)] public static extern int nl_slow_value();
    [DllImport(Lib)] public static extern int nl_slow_runs();
}
```

.NET Ищите библиотеку по имени рядом с приложением: `nativelib.so` or `libnativelib.so`
(`.dylib` on macOS, `.dll` on WindowsЧтобы загрузить его из другого места, дайте .NET Путь свой с
`NativeLibrary.SetDllImportResolver`.

<a id="call-it-from-c"></a>
## Назовите это C

Напишите прототипы самостоятельно; Типы карты, как это:

| C# | C |
|---|---|
| `int`, `uint` | `int32_t`, `uint32_t` |
| `long`, `ulong` | `int64_t`, `uint64_t` |
| `short`, `byte` | `int16_t`, `uint8_t` |
| `double`, `float` | `double`, `float` |
| `nint` | `intptr_t` |
| `T*` | `T*` |
| а структура этих | Структура с одинаковыми полями в одном и том же порядке |
| `bool` | Не использовать: Use `int` |

Загрузите библиотеку во время работы:

```c
#include <dlfcn.h>      /* Windows: LoadLibraryA and GetProcAddress */
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    void *library = dlopen("./MathLib.so", RTLD_NOW);
    int32_t (*add)(int32_t, int32_t) = (int32_t (*)(int32_t, int32_t))dlsym(library, "nl_add");
    printf("%d\n", add(2, 3));
    return 0;
}
```

Или ссылка против него. Библиотека называет себя `MathLib.so` (Включено) macOS, `@rpath/MathLib.dylib`), так что дайте программе путь к ее папке:

```bash
cc main.c path/to/MathLib.so -Wl,-rpath,path/to         # Linux
cc main.c path/to/MathLib.dylib -Wl,-rpath,path/to      # macOS
```

<a id="threads"></a>
## нити

Программа-хозяин может вызывать библиотеку сразу из нескольких потоков. Статические конструкторы там в безопасности: первый поток, чтобы достичь типа, запускает свой конструктор, а остальные ждут, пока он закончит. Ждущие потоки отдают процессор, пока они ждут, но они все еще ждут, поэтому сохраняйте статичность. Ваши собственные статические поля, арены и коллекции так же безопасны, как и код, который их использует, как и в программе.

<a id="limits"></a>
## пределы

Они приходят из нулевого режима:

- **Паника завершает программу.** Неудачные чековые звонки `abort`который завершает весь процесс, а не
  Ошибки возврата как ценности.
- **Выделения по умолчанию переживают вызов.** Для расчета, который
  Вернуть номер, попробовать [временный охват](../memory/temporary-scopes.md)
  Если хозяин сохраняет буфер результата, согласитесь
  - о том, кто владеет им и когда его освободить указатель в закрытом диапазоне недействителен.
- **Каждая библиотека имеет свою собственную среду выполнения.** Две нулевые библиотеки в одном процессе, или нулевая библиотека и одна библиотека в одном процессе.
  Нулевая программа, держитесь порознь: их объекты не могут быть переданы между ними.
- **Не разгружай.** `dlclose` or `FreeLibrary` не возвращает память, выделенную библиотекой.
- **No `[ModuleInitializer]`.** Он работает в нулевой программе, до того, как `Main`Но только не в библиотеке.

`NativeLib` работать для `linux-x64`, `linux-arm64`, `win-x64`, `win-arm64` и `osx-arm64`Другие цели
не имеют общих библиотек такого рода: сборка останавливается с ошибкой для iOS-симулятора, Android, UEFIC64 и микроконтроллеры, а также WebAssembly DOS (построенный репозиторием)
`build.sh`Но и у SDK их нет.
