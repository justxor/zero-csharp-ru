> Машинный перевод · [Оригинал](../../../docs/get-started/install-with-dotnet.md)

---
title: Your first program index: 1
---

<a id="your-first-program"></a>
# Ваша первая программа

К концу этой страницы у вас будет собственная программа, которую вы создали, изменили и запустили самостоятельно, без каких-либо проблем. .NET Все, что ты устанавливаешь сам, это .NET SDK: все остальное приходит из NuGet, .NETПакетный сайт.

```text
 1. check the .NET SDK         dotnet --version
 2. make a project             dotnet new install ZeroCSharp.Templates
                               dotnet new zero -o Hello   (F#: -lang F#)
                               cd Hello
 3. run it                     dotnet run
 4. read it and change it      one line of Program.cs (or Program.fs)
 5. run the program by itself  bin/Debug/zero03/Hello (Hello.exe on Windows)
```

<a id="what-you-need"></a>

<a id="1-check-the-net-sdk"></a>
## 1. Проверь. .NET SDK

Тебе нужно **.NET SDK, версия 10.0.400 или новее** (a .NET 11 SDK работает также Linux (x64 или arm64), Windows (x64) или Mac с Apple Silicon. Проверьте версию:

```bash
dotnet --version
```

Если он напечатан 10.0.4xx или выше, перейдите к шагу 2.

If `dotnet` не найден, установить SDK из [Страница загрузки Microsoft](https://dotnet.microsoft.com/download) Сначала.

**Если он печатает что-либо старше 10.0.400**, сборка останавливается с ошибкой `ZERO014`Вперед.
Windows or macOS, установить текущий .NET 10 SDK со страницы загрузки выше. Linux Обычно это собственный пакет дистрибутива (Ubuntu). `apt install dotnet-sdk-10.0`Fedora's или RHEL's, которая является более старой линией 10.0.1xx; установите SDK Microsoft рядом с ней и поместите его первым на `PATH`:

```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash -s -- --channel 10.0
export PATH="$HOME/.dotnet:$PATH"
```

The `export` строка для этого терминала; добавьте ее в профиль оболочки (`~/.bashrc`Например, чтобы сохранить его.

**На Intel Mac** Программы не могут быть построены. **On Windows рука 64** Их пока не построить, но
Программа, построенная на другой машине для `win-arm64` Бежит туда
([Постройте для другой цели](../how-to/platforms/build-for-another-target.md)В любом случае,
Ты все еще можешь [Попробуйте образцы в вашем браузере](browser.md).

<a id="2-make-a-project"></a>
## 2. Создайте проект

Установите шаблоны проекта (один раз на машину), затем сделайте проект в новой папке.
`Hello`Выберите один язык:

```bash
dotnet new install ZeroCSharp.Templates

dotnet new zero -o Hello              # C#
dotnet new zero -lang F# -o Hello     # or F#

cd Hello
```

<a id="3-run-it"></a>
## 3. Беги.

```bash
dotnet run
```

Первый запуск скачать [тот Zero C# SDK](../concepts/glossary.md#the-sdk) (Перенаправлено с
`ZeroCSharp.Sdk` и его компилятор, bflat, из NuGetоколо 100 Мб, поэтому требуется
Программа просит вашего имени и приветствует вас:

```text
What's your name? Ann
Hello, Ann!
```

On Linux arm64, программа нуждается в ядре с 4 KB страницами памяти (`getconf PAGESIZE` отпечатки
4096); на ядре с 16 КБ или 64 КБ страниц оно не запускается, и программа должна быть
[построенный из репозитория](../concepts/targets.md#in-the-zero-csharp-repository) Вместо этого.

<a id="4-read-it-and-change-it"></a>
## 4. Прочитайте и измените

Открыть `Program.cs` (или) `Program.fs`Это вся программа:

<!-- sample: sdk/ZeroCSharp.Templates/content/zero/Program.cs file -->
```csharp
// A zero-mode program: no .NET runtime and no garbage collector. Console.Write
// and In.ReadLine write and read without allocating; the name is read into a
// stack buffer.
using System;

Console.Write("What's your name? ");
Span<char> buffer = stackalloc char[64];
int length = In.ReadLine(buffer);
// length is -1 at the end of input, and more than the buffer holds when
// the line didn't fit: then keep what did.
ReadOnlySpan<char> name = length switch
{
    <= 0 => "world",
    _ when length > buffer.Length => buffer,
    _ => buffer.Slice(0, length),
};
Console.Write("Hello, ");
Console.Write(name);
Console.WriteLine("!");
```

<div class="fs-alt"></div>

<!-- sample: sdk/ZeroCSharp.Templates/content/zero-fs/Program.fs file -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
open System

Out.Write "What's your name? "
let buffer = Array.zeroCreate<char> 64
let length = In.ReadLine(Span<char>(buffer))
Out.Write "Hello, "
if length <= 0 then Out.Write "world"
else Out.Write(ReadOnlySpan<char>(buffer, 0, min length buffer.Length))
Out.Line "!"
```

<div class="lang-text" data-lang="csharp">

In .NET Ты бы написал `string? name = Console.ReadLine();`Это делает новую строку и в нулевом режиме. [Ничто не освобождает его](index.md#the-biggest-difference)Один раз все хорошо, в цикле все складывается, и шаблон показывает привычку нулевого режима:

- `stackalloc char[64]` освобождает место для 64 символов в стеке, память получает метод
  Для локальных переменных, он возвращается сам по себе, когда метод заканчивается, здесь, когда
  Программа делает.
- `Span<char>` Вид на эту комнату: а [пролет](../concepts/glossary.md#span) точки в
  Персонажи, которые живут где-то в другом месте, поэтому чтение в нем не создает новой строки.
- `In.ReadLine(buffer)` Прочитал строку в комнате ()`In` - это входной класс библиотеки,
  [Вне и внутри](../concepts/glossary.md#out-and-in)) и возвращает длину линии, или `-1`
  когда нет больше входа. строка длиннее 64 символов все еще возвращает свой полный
  длина буфера: первый буфер держит 64, а остальные пропущены.
- The `switch` Выберите, что приветствовать: `world` для пустой строки или без ввода (`<= 0`Все 64
  символы, когда линия была слишком длинной, а в остальном просто заполненной частью.

</div>

<div class="lang-text" data-lang="fsharp">

In .NET Ты бы написал `let name = Console.ReadLine()`Это делает новую строку и в нулевом режиме.
[Ничто не освобождает его](index.md#the-biggest-difference)Однажды все хорошо, в петле
Итак, шаблон показывает привычку нулевого режима:

- `Array.zeroCreate<char> 64` Он оставляет место для 64 символов, как и любой массив или объект.
  До тех пор, пока программа не закончится, но она сделана один раз и может быть использована повторно для каждой прочитанной строки.
- `Span<char>(buffer)` Вид на эту комнату: а [пролет](../concepts/glossary.md#span)
  указывает на персонажей, которые живут где-то в другом месте, поэтому чтение в нем не создает новой строки.
- `In.ReadLine` читает строку в комнате и возвращает длину строки, или `-1` Когда там
  строка длиной более 64 символов все еще возвращает свою полную длину;
  Первый массив сохраняет свои 64, а остальные пропущены.
- `Out.Write` и `Out.Line` являются выходными функциями библиотеки
  ([Вне и внутри](../concepts/glossary.md#out-and-in)); `Out.Write` Отпечатки с пролета
  Персонажи прямо. Программа печатает `world` для пустой строки или без ввода, и
  В противном случае название вырезано на 64 символа.

</div>

Теперь сделай это своим. `"Hello, "` to `"Welcome, "`Сохраните и запустите его снова:

```bash
dotnet run
```

```text
What's your name? Ann
Welcome, Ann!
```

<a id="5-run-the-program-by-itself"></a>
## 5. Запуск программы сам по себе

`dotnet run` Создать программу и вставить ее в `bin/Debug/zero03/`Запустите этот файл напрямую:

```bash
./bin/Debug/zero03/Hello              # Linux or macOS
```

```powershell
.\bin\Debug\zero03\Hello.exe          # Windows PowerShell
```

Этот файл - вся программа. Другие файлы в папке - побочные продукты сборки: `Hello.dll`, IL компилятора (в F#, из чего bflat составил программу, `Hello.map` для именования функций в следах аварий и на Windows `Hello.pdb` Программа не нуждается в них.

Это сборка Debug, сделанная для поиска ошибок, поэтому она больше и медленнее, чем должна быть. Чтобы поделиться программой, создайте сборку Release:

```bash
dotnet publish                        # bin/Release/zero03/publish/Hello
```

Скопируйте этот файл на другой компьютер с той же операционной системой и процессором, и он будет работать там без каких-либо дополнительных функций. .NET установлена, используя только собственные библиотеки системы. Применяются некоторые ограничения: macOS 12 или более новых, Linux с глибком (для альпийских, [строить с мусликом](../how-to/platforms/build-for-another-target.md#build-a-static-linux-program)), и далее Linux arm64 ядро с 4 KB страницами памяти ([Цели](../concepts/targets.md) На Mac, копия, которая поступает скачиванием, AirDrop или почтовый ящик закрыт и заблокирован; `xattr -d com.apple.quarantine Hello` Пусть работает. LinuxЗагруженная копия может понадобиться `chmod +x Hello` Сначала.
[Как проект строит](../concepts/how-a-project-builds.md#debug-and-release) объяснять
Отладка и освобождение.

`zero03` на пути - целевая структура проекта, аналог нулевого режима
`net10.0`SDK устанавливает его для вас.[ноль](../concepts/glossary.md#zero03)Проект
Файлы, которые SDK в своем `<Project>` строка после комментария (an) F# Файл проекта также содержит список
`Program.fs`):

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
</Project>
```

<a id="next"></a>
## Следующий

- [Запустите свой первый временный диапазон](../how-to/memory/temporary-scopes.md).
  Замените приветствие петлей, которая насчитывает 1000 заказов и сохраняет только общую сумму.

- **[Постройте викторину](../tutorial/index.md).** Создайте один проект и продолжайте: читайте
  Ответы в буфер, который вы повторно используете, и решить, какие из них сохранить.
- **[Постройте для другой цели](../how-to/platforms/build-for-another-target.md)**таких как
  Windows or WebAssembly, из этого же проекта.
- **[Как проект строит](../concepts/how-a-project-builds.md):** Отладка и освобождение,
  папки, которые делает сборка, редакторы и что `dotnet build` - Снизу.

Если они понадобятся позже:

- [Свойства SDK](../concepts/sdk-properties.md)Каждое свойство, которое может установить проект, с
  Дефолты в Debug and Release.
- [Написать программу в F#](../how-to/fsharp/write-fsharp.md)построены таким же образом.
- [Создать многоразовую библиотеку](../how-to/libraries/create-a-library.md) с `dotnet new zerolib`.
- [Отладить программу](../how-to/errors/debug-a-program.md) VS Code: проект `.vscode`
  Для этого уже настроена папка.
- [Запуск языковой модели](../how-to/speed/run-a-language-model.md) с
  `dotnet new zerollama`или [Создайте полный список тодо](../how-to/web/todomvc.md).
- [Пишите программы с кодексом или кодом Клода](../how-to/write-with-claude-code.md)
  используя Zero мастерство, связанное с проверкой совместимости.

<script>
// Разделы, которые сдвинулись с этой страницы: старая ссылка на один из них переходит на новое место.
(функция () {)
  var перемещен = {
    'what-you-got': '../concepts/how-a-project-builds.html#what-the-project-holds',
    'build-for-another-target': '../how-to/platforms/build-for-another-target.html',
    'targets-that-download-tools': '../how-to/platforms/build-for-another-target.html#targets-that-download-tools',
    'debug-and-release': '../concepts/how-a-project-builds.html#debug-and-release',
    'editors': '../concepts/how-a-project-builds.html#editors',
    'details': '../concepts/how-a-project-builds.html',
    'what-dotnet-build-does': '../concepts/how-a-project-builds.html#what-dotnet-build-does',
    'editors-and-the-compiler-version': '../concepts/how-a-project-builds.html#editors',
    'where-it-is-tested': '../concepts/how-a-project-builds.html#where-it-is-tested',
    'changes-between-sdk-versions': '../concepts/how-a-project-builds.html#changes-between-sdk-versions',
    'write-programs-with-claude-code': '../how-to/write-with-claude-code.html'
  };
  var target = перемещенная[location.hash.slice(1);
  если (цель) - место (цель);
})();
</script>
