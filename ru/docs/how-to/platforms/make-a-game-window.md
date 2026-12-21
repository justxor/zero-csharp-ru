> Машинный перевод · [Оригинал](../../../../docs/how-to/platforms/make-a-game-window.md)

---
title: Make a game window index: 3
---

<a id="make-a-game-window"></a>
# Создайте игровое окно

On .NET, a C# Игра получает окно из MonoGameRaylib-cs или шелк.NET- привязки к библиотеке C, с .NETВремя выполнения под ними. `ZeroCSharp.SDL3` Пакет делает то же самое для программы с нулевым значением: он открывает окно, рисует на нем и читает клавиатуру и мышь с помощью [SDL 3](https://libsdl.org), библиотека C, на которой построено много игр (и одна из этих привязок также может использоваться). Программа по-прежнему является небольшой родной, без каких-либо дополнительных функций. .NET Время выполнения: SDL делает окно, ваше C# Остальное делает.

В этом руководстве используется .NET Пакеты SDK ([Ваша первая программа](../../get-started/install-with-dotnet.md)- Это [Последний раздел](#bindings-for-another-c-library) Показывает, как упакован пакет, для обертывания собственной библиотеки C.

<a id="get-sdl"></a>
## Получить SDL

On **Windows x64** Установка не требуется: пакет несет собственные SDL `SDL3.dll`и его сборка копирует его рядом с вашей программой. **Windows На гербе 64**: a `win-arm64` Для работы с программой понадобится SDL arm64 `SDL3.lib` in `ZeroLibraryPath` и его `SDL3.dll` Кроме программы, которая не была опробована.

On **macOS** и **Linux**Программа связывается с SDL 3 системы, который не несет пакет.

```bash
brew install sdl3
```

On LinuxSDL 3: Debian 13, Ubuntu 25.04 и Fedora 41, а также более поздние версии каждого.

```bash
sudo apt install libsdl3-dev       # Debian 13, Ubuntu 25.04
sudo dnf install SDL3-devel        # Fedora 41
```

**У Ubuntu 24.04 и Debian 12 нет этой функции.** Там, построить SDL из источника: установить сборку
зависимости, которые [SDL Linux руководство](https://wiki.libsdl.org/SDL3/README-linux#build-dependencies) Список для вашего дистрибутива (настройка SDL пошаговых имен любых, которые отсутствуют), затем:

```bash
git clone --depth 1 -b release-3.4.20 https://github.com/libsdl-org/SDL
cmake -S SDL -B SDL/build -DCMAKE_BUILD_TYPE=Release
cmake --build SDL/build
sudo cmake --install SDL/build && sudo ldconfig
```

Это устанавливает его в `/usr/local/lib`Без SDL 3 сборка останавливается с ошибкой ZERO010 и папками, в которые она заглянула. Linux, программа [для Windows](#ship-it) Строится без SDL.

Сборка находит SDL в папке Homebrew или в обычных папках библиотеки на LinuxЕсли это где-то еще, добавьте папку к `ZeroLibraryPath` (см. [ниже](#where-a-library-is-found)).

<a id="make-the-program"></a>
## Сделайте программу

```bash
dotnet new zerosdl -o Game
cd Game
dotnet run
```

Открывается окно квадратом, по которому перемещаются клавиши стрелки; увольняется Escape, или закрывающее окно. Проект представляет собой программу, которая ссылается на пакет:

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="ZeroCSharp.SDL3" Version="0.27.0" />
  </ItemGroup>
</Project>
```

<a id="the-code"></a>
## Код

Программа запускает SDL, открывает окно и делает рендер 2D-рисунок SDL для этого окна. Каждый шаг может выйти из строя (не отображается, скажем) и `SDL.GetError()` Сказал почему:

<!-- sample: sdk/ZeroCSharp.Templates/content/zerosdl/Program.cs open -->
```csharp
if (!SDL.Init(InitFlags.Video))
    return Fail("SDL_Init failed: ");
Window window = SDL.CreateWindow("Zero C# and SDL 3"u8, 640, 480);
if (window.IsNull)
    return Fail("no window: ");
Renderer renderer = SDL.CreateRenderer(window);
if (renderer.IsNull)
    return Fail("no renderer: ");
SDL.SetRenderVSync(renderer, 1);
```

Текст для SDL - UTF-8: a `u8` Буквально или любой `ReadOnlySpan<byte>`С vsync на, представляя кадр ждет дисплея, так что цикл работает один раз на обновление экрана.

Каждый кадр, цикл принимает события ожидания (закрытие окна, ключ спуска), затем читает, какие ключи проводятся сейчас. `IsKeyDown` Это движение, которое длится, пока держится ключ:

<!-- sample: sdk/ZeroCSharp.Templates/content/zerosdl/Program.cs loop -->
```csharp
float x = 300, y = 220;
bool running = true;
int frame = 0;
while (running && frame != frames)
{
    while (SDL.PollEvent(out Event e))
    {
        if (e.Type == EventType.Quit)
            running = false;
        if (e.Type == EventType.KeyDown
            && e.Scancode == Scancode.Escape)
            running = false;
    }
    if (SDL.IsKeyDown(Scancode.Left)) x -= 4;
    if (SDL.IsKeyDown(Scancode.Right)) x += 4;
    if (SDL.IsKeyDown(Scancode.Up)) y -= 4;
    if (SDL.IsKeyDown(Scancode.Down)) y += 4;
```

Затем он рисует раму: очищает цвет, рисует и представляет то, что было нарисовано:

<!-- sample: sdk/ZeroCSharp.Templates/content/zerosdl/Program.cs draw -->
```csharp
    SDL.SetRenderDrawColor(renderer, 24, 24, 40);
    SDL.RenderClear(renderer);
    SDL.SetRenderDrawColor(renderer, 240, 180, 40);
    SDL.RenderFillRect(renderer, new FRect(x, y, 40, 40));
    SDL.RenderPresent(renderer);
    frame++;
}
```

`Event` и `FRect` Это структуры, а окно и рендерер - ручки, поэтому петля работает на
В конце программа возвращает ресурсы SDL:

<!-- sample: sdk/ZeroCSharp.Templates/content/zerosdl/Program.cs close -->
```csharp
SDL.DestroyRenderer(renderer);
SDL.DestroyWindow(window);
SDL.Quit();
```

<a id="what-the-package-has"></a>
## Что имеет пакет

Связывания тонкие: каждый метод является функцией SDL с тем же названием без использования SDL. `SDL_` приставку.

| район | Методы и типы |
|---|---|
| Начать и остановиться | `Init`, `Quit`, `GetError` |
| Windows | `CreateWindow`, `DestroyWindow`, `SetWindowTitle`; `Window`, `WindowFlags` |
| Рисование | `CreateRenderer`, `DestroyRenderer`, `SetRenderVSync`, `SetRenderDrawColor`, `RenderClear`, `RenderFillRect`, `RenderRect`, `RenderLine`, `RenderPresent`; `Renderer`, `FRect` |
| Ввод | `PollEvent`, `IsKeyDown`; `Event` (`Type`, `Scancode`, `Down`, `Repeat`, `X`, `Y`, `Button`), `EventType`, `Scancode` |
| Время | `GetTicks`, `Delay` |

SDL имеет гораздо больше (текстуры, аудио, игровые контроллеры). [Последний раздел](#bindings-for-another-c-library) Показывает, как написана привязка, чтобы добавить то, что нужно в собственный проект.

<a id="run-it-without-a-display"></a>
## Запустите его без дисплея

SDL выбирает видеодрайвера из `SDL_VIDEO_DRIVER`Для тестов и CI, где нет дисплея, шаблон `--frames` опция останавливается после этого множества кадров:

```bash
SDL_VIDEO_DRIVER=dummy SDL_RENDER_DRIVER=software dotnet run -- --frames 30   # Windows
SDL_VIDEO_DRIVER=offscreen dotnet run -- --frames 30                          # Linux
```

On macOSSDL внеэкранный драйвер OpenGLЧто Мак не дает: беги с настоящим окном.

<a id="ship-it"></a>
## Отправь его.

`dotnet publish` помещает программу в папку публикации, и на Windows `SDL3.dll` рядом с ним: копия
В папке. Linux or macOS Программе нужен SDL 3, установленный на машине, которая его запускает, как и на той, которая его построила.

Работает и строительство другой системы. Windows Программа строит в любом месте, так как SDL для Windows находится в упаковке:

```bash
dotnet publish -p:ZeroTarget=win-x64
```

Для Linux or macOS из другой системы, сборка нуждается в файле библиотеки SDL этой системы в
`ZeroLibraryPath`.

<a id="bindings-for-another-c-library"></a>
## Обязательства для другой библиотеки C

`ZeroCSharp.SDL3` Это обычный [нулевая библиотека](../libraries/create-a-library.md)Две вещи делают его обязательным:
его импорт, и библиотека С, с которой он сообщает программы для связи.

<a id="the-imports"></a>
### Импорт

Zero Режим связывает каждый `[DllImport]` (и) `[LibraryImport]`, который SDK превращается в один) при подключении программы: нет загрузки во время выполнения и нет маршаллинга
([Библиотеки C Call C](call-c-libraries.md)Так что каждая подпись является блиттлированной, с указателями, цифрами и структурами. `bool`
Один байт, поэтому импорт возвращается. `byte`:

<!-- sample: sdk/ZeroCSharp.SDL3/SDL.cs imports -->
```csharp
[DllImport(Lib)] static safe extern byte SDL_Init(InitFlags flags);
```

Общественный метод превращает его в C# `bool`:

<!-- sample: sdk/ZeroCSharp.SDL3/SDL.cs wrappers -->
```csharp
public static bool Init(InitFlags flags) => SDL_Init(flags) != 0;
```

Функция, которая принимает указатель, является `unsafe`И его обертка проходит по местному адресу, который не может пережить звонок:

<!-- sample: sdk/ZeroCSharp.SDL3/SDL.cs imports-pointer -->
```csharp
[DllImport(Lib)]
static unsafe extern byte SDL_RenderFillRect(Renderer renderer, FRect* rect);
```

<!-- sample: sdk/ZeroCSharp.SDL3/SDL.cs wrapper-pointer -->
```csharp
public static bool RenderFillRect(Renderer renderer, FRect rect)
{
    unsafe
    {
        // SAFETY: rect is a local; SDL reads it during the call.
        return SDL_RenderFillRect(renderer, &rect) != 0;
    }
}
```

Ручки как `SDL_Window*` является структурой с одним `nint` поле, которое проходит как указатель и не может быть смешано с другим типом ручки. `SDL_Event` является структурой с
`[StructLayout(LayoutKind.Explicit, Size = ...)]` И все их поля, в каждой из них, отмечены
`safe`.

Для C-структуры или союза вы также можете использовать .NET 11's
`[ExtendedLayout(ExtendedLayoutKind.CStruct)]` or `CUnion`Положи поля в
необычный, неуправляемый C# Декларация структуры. Используйте блиттируемые поля повсюду, в том числе в вложенных структурах. Для однобайтового флага или двухбайтного символа используйте
`byte` or `ushort` Потому что снижение `bool` or `char` может изменяться в локации в
Нативная граница вызова. `build.sh` Дайте нативному компилятору последовательную структуру или явную структуру с каждым полем при нулевом смещение. `ZeroTarget=dotnet` использование .NETЕсли тип вне этого подмножества достигает компилятора, который не может его выложить, сборка сообщает `ZERO022` Неиспользованное заявление может оставаться в общем источнике.

Чтобы проверить связывание, используйте `Marshal.SizeOf<T>()` и
`Marshal.OffsetOf<T>(nameof(T.Field))` с конкретным типом, как в
[`SmallLayouts`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/SmallLayouts.cs).
Zero Режим разрешает прямой C# - вызовы в момент сборки. Используйте постоянное название поля и необычную структуру, заявленную в проекте с помощью блефовых полей, таких как целые числа, числа с плавающей запятой или указатели. Упаковка, явные смещения и вложенные структуры подсчета. Указатель принимает ширину цели.
`CLong` и `CULong` Набрать четыре байта Windows и UEFIДаже на 64-битных мишенях.

`Marshal.SizeOf<bool>()` 4 и является `Marshal.SizeOf<char>()` 1. Это
Нативные размеры. Для байтов, хранящихся в программе, используйте `Unsafe.SizeOf<T>()`Обычные структуры с `bool` or `char` поля нуждаются в сортировке, как и поля с `[MarshalAs]`. Zero Режим сообщения `ZERO033` Неподдерживаемые запросы.

<a id="linking-zerolinklibrary"></a>
### Связывание: ZeroLinkLibrary

Проект называет библиотеку C с помощью `ZeroLinkLibrary` пункт:

```xml
<ItemGroup>
  <ZeroLinkLibrary Include="SDL3" />
</ItemGroup>
```

Имя делает две вещи: программа связывается с `libSDL3.so`, `libSDL3.tbd` or `libSDL3.dylib`или
`SDL3.lib`какой бы ни была цель, и `[DllImport("SDL3")]` функции связаны с ним.
Этот элемент передается в каждую программу, которая использует библиотеку, через `ProjectReference`и через а
`PackageReference`: `dotnet pack` Запишите это в пакет.

Также может быть файл, с `DllImport` Импорт, который он связывает. `ZeroTarget` делает пункт подсчета только для одной цели, и там он занимает место имени. `RuntimeFile` файл, который нужен программе во время выполнения, скопирован рядом с ней и опубликован вместе с ней. Вот как пакет приносит SDL для Windows:

```xml
<ZeroLinkLibrary Include="native/win-x64/SDL3.lib" DllImport="SDL3"
                 ZeroTarget="win-x64" RuntimeFile="native/win-x64/SDL3.dll" />
```

`dotnet pack` Упаковывает файлы внутри проекта с ним (в) `native/win-x64/` и программ, использующих
Файл вне проекта не упакован: предупреждение ZERO011.

<a id="where-a-library-is-found"></a>
### Где находится библиотека

Имя искали в папках `ZeroLibraryPath` (разделяется `;`), затем, когда программа предназначена для машины, которая ее строит, где эта система хранит библиотеки: `/usr/local/lib`,
`/usr/lib/<architecture>-linux-gnu`, `/usr/lib64` и `/usr/lib` on Linux; `/opt/homebrew/lib` и
`/usr/local/lib` on macOS. A Windows Программа, или одна для другой системы, имеет только `ZeroLibraryPath`.
Не найденная библиотека — это ошибка ZERO010, в которой перечислены папки, в которых она заглядывала.

<a id="what-to-watch-out-for"></a>
## На что обратить внимание

- **Каждый импорт должен быть связан.** В библиотеке, которая не находится в `ZeroLinkLibrary` or
  `ZeroDllImports` Не удается связать `undefined symbol`.
- **Не маршал.** Zero Модуль ничего не преобразует между C# и С, так что держите подписи на числах,
  Показания и их уточнения: `byte*` Текст вместо текста `string`, `byte` Для C `bool`, a
  Для длинны и длинны, для длинны и `delegate* unmanaged` - для обратного звонка.
- **Название собрания переплетов.** On WindowsФайлы игнорируют случай: библиотека `Sdl3` был бы
  имеет `Sdl3.dll` сталкиваться с `SDL3.dll` рядом с программой. Пакет `ZeroCSharp.SDL3`.
