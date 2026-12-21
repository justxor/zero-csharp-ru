> Машинный перевод · [Оригинал](../../../../docs/how-to/web/build-for-webassembly.md)

---
title: Build for WebAssembly index: 2
---

<a id="build-for-webassembly"></a>
# Строить для WebAssembly

У вас есть счетчик слов. Вы хотите послать ему файл в терминале сегодня и запустить ту же логику подсчета на веб-странице позже. WebAssembly Модуль представляет собой скомпилированный файл, который может загружать хост. Хост предоставляет способы получения ввода и отображения результата.

Начнем с хостинга, который запускает модуль из вашего терминала. [Что меняется в браузере](#in-a-browser)Модуль нулевого режима работает без загрузки .NET Время выполнения.

В любом проекте, например, `Hello` из [Ваша первая программа](../../get-started/install-with-dotnet.md)Две команды создают модуль и запускают его с помощью [время](https://wasmtime.dev):

```bash
dotnet build -p:ZeroTarget=wasm     # bin/Debug/zero03/wasm/Hello.wasm
dotnet run -p:ZeroTarget=wasm
```

Эта страница идет дальше: программа, которая считывает свой ввод, проектный файл, файлы и аргументы, способы запуска модуля в браузере и все, что отличается от нативной сборки.

<a id="a-program-that-reads-its-input"></a>
## Программа, которая считывает свой вход

`WordCount` подсчитывает строки, слова и символы стандартного ввода, как `wc` Правда.
Пишется как для .NETЧитая персонажа в то время, когда `Console.Read`Для этого не нужно ничего выделять, а значит, и вводить в заблуждение.[Прочитать ввод](../text/read-input.md) Показать другие способы чтения:

<!-- sample: samples/WordCount.cs count -->
```csharp
public static int Main(string[] args)
{
    int lines = 0, words = 0, chars = 0;
    bool inWord = false;
    int c;
    while ((c = Console.Read()) >= 0)
    {
        chars++;
        if (c == '\n')
            lines++;
        if (char.IsWhiteSpace((char)c))
            inWord = false;
        else if (!inWord)
        {
            inWord = true;
            words++;
        }
    }
    Console.WriteLine($"{lines} lines, {words} words, {chars} chars");
    return chars == 0 ? 1 : 0;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/WordCount.fs count -->
```fsharp no-check reason="the SDK tests run this sample natively and with wasmtime"
open System

[<EntryPoint>]
let main _ =
    let mutable lines = 0
    let mutable words = 0
    let mutable chars = 0
    let mutable inWord = false
    let mutable c = Console.Read()
    while c >= 0 do
        chars <- chars + 1
        if char c = '\n' then lines <- lines + 1
        if Char.IsWhiteSpace(char c) then
            inWord <- false
        elif not inWord then
            inWord <- true
            words <- words + 1
        c <- Console.Read()
    printfn "%d lines, %d words, %d chars" lines words chars
    if chars = 0 then 1 else 0
```

<details class="lesson">
<summary>Сколько слов, слов и символов в <code>Привет всем</code> с двумя пробелами и без финальной линии?</summary>

Результатом является `0 lines, 2 words, 7 chars`Счетчик увеличивается `lines` Только когда он читает новую строку. `words` когда он войдет в слово, так что второе пространство добавляет символ, но не добавляет слова. Добавьте последнюю новую линию и вы получите `1 lines, 2 words, 8 chars`.

</details>

Из SDK 0.22.0 проект построен для WebAssembly с `ZeroTarget=wasm`- Используй. [`samples/WordCount.cs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/WordCount.cs) с `WordCount.csproj`или [`samples/WordCount.fs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/WordCount.fs) с `WordCount.fsproj`.Копировать источник рядом с файлом проекта. F#Держи.
`Compile` Это позволяет компилятору видеть файл.

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroTarget>wasm</ZeroTarget>
  </PropertyGroup>
  <ItemGroup Condition="'$(MSBuildProjectExtension)' == '.fsproj'">
    <Compile Include="WordCount.fs" />
  </ItemGroup>
</Project>
```

С этим `notes.txt` Рядом с проектом:

```text
the quick brown fox
  jumps over

the lazy dog
```

Создайте и запустите его:

```bash
dotnet build                          # bin/Debug/zero03/wasm/WordCount.wasm
dotnet run < notes.txt                # runs it with wasmtime
```

```text
4 lines, 9 words, 47 chars
```

`dotnet run` запускает модуль с помощью безвременья и передает его выходной код.
[F#](../fsharp/write-fsharp.md)как код верхнего уровня, так и `[<EntryPoint>]` Функциональная работа.

Первые сборки скачать NativeAOT-LLVM и WASI SDK, и первый `dotnet run` ↑ «Было время: на Mac нужен Docker»
([Цели, которые загружают инструменты](../platforms/build-for-another-target.md#targets-that-download-tools)).

<a id="arguments-files-and-other-runtimes"></a>
## Аргументы, файлы и другие среды выполнения

**Аргументы.** Программа, которая работает с `dotnet run -p:ZeroTarget=wasm -- one two` получающие `one`
и `two` как свои аргументы.

**Файлы.** A [Вази](../../concepts/glossary.md#wasi) Модуль видит только папки, его
Время выполнения дает это. `dotnet run` Запускает его в папке проекта и предоставляет эту папку, чтобы программа могла читать и писать файлы там. `File.ReadAllText("notes.txt")` работы в `wasmtime run --dir=. ...`И не справляется с файлом, не найденным без него.

**Другие периоды.** Модуль является программой WASI 0.1, поэтому его может запускать другая среда выполнения WASI 0.1.
Также, хотя в тестах используется именно samtime:

```bash
wasmtime run bin/Debug/zero03/wasm/WordCount.wasm < notes.txt
```

<a id="in-a-browser"></a>
## В браузере

Браузер не имеет собственного WASI, поэтому есть два способа запуска модуля:

| | Программа WASI как она есть | Модуль страницы |
|---|---|---|
| строить | `ZeroTarget=wasm` | `ZeroTarget=wasm` и `ZeroWasmModule=page` |
| Что управляет | JavaScript Это обеспечивает функции WASI. | `zero-dom.js`, который загружает модуль |
| пожизненный | бежит от `Main` до конца | Загружается, пока страница открыта |
| Страница называет свои функции | no | да |
| Пример | Сайт этого [пробник](../../get-started/browser.md) | [Создавайте веб-компоненты](make-web-components.md) |

A [модуль страницы](../../concepts/glossary.md#page-module) Это способ написания собственного кода страницы в C# or F#. [Создавайте веб-компоненты](make-web-components.md) Строить с помощью Lit и in C# or F# один. [Создайте полный список тодо](todomvc.md) Добавляет нативный сервер и базу данных.

`dotnet run` модуль страницы останавливается с ошибкой, которая говорит, чтобы подавать его папку
(`bin/Debug/zero03/wasm/` в сборке Debug) с веб-сервера и открыть страницу в браузере.

<a id="whats-different"></a>
## Что отличается

Большинство кодов работает так же, как и в оригинале.

| | On WebAssembly |
|---|---|
| указатели | 32 бита |
| нити | Один; никаких волокон |
| симп | `Vector128<T>` работает на скалярной скорости; `TensorPrimitives` Ядра используют simd128 |
| Поймать `throw` | SDK 0.26.0 или более поздней версии, см. [Исключения](#exceptions) |
| Файлы | Только папки, которые предоставляет Runtime |
| Сеть | HTTP с Fetch на страницах; нет сокетов |
| Начало программ | no |
| Коды выхода | проходя через |
| стек | 1 Мб плюс 1 Мб теневой стек |

**32-битные указатели.** Структуры, которые содержат указатели, меньше, поэтому код, который печатает размеры, печатает.
Меньшие числа.Наборы байтов арены, напечатанные образцами Арены и Коллекции, отличаются от родной сборки, например.

**Одна нить.** Библиотека WebAssembly билдинг — это однопоточная 32-битная сборка.

**Никаких волокон.** Метод асинхронизации может ждать выполненных заданий.
бегать [волокно](../../concepts/glossary.md#fiber), а использование таймеров и каналов, зависящих от волокон, не поддерживается.

**Симд.** `Vector128<T>` код работает: каждая операция выполняется C# тело, элемент за элементом, так что
Результаты верны, а скорость скалярная. NativeAOTLLVM не может компилировать векторные инструкции для WebAssemblyТак C# не получает инструкций simd128 и наборов, специфичных для процессора (`Sse2`, `AdvSimd`) доклад `IsSupported == false`. `TensorPrimitives` и библиотекой
[ядра](../speed/use-simd.md#use-the-ready-made-kernels) ↑ Call simd128 Ядра, записанные в
Вместо этого, сзади `PackedSimd.IsSupported`Каждый текущий движок работает на simd128 (Chrome 91, Firefox 89, Safari 16.4, Node 16.4, wasmtime).

**Фиксированные счета раскрутить.** LLVM оптимизирует код здесь, и он разворачивает цикл, чей счет он
Он знает, когда программа построена. Он знает длину `[InlineArray(5)]` не изготовляемый, но изготовляемый из `new Body[5]`В моделировании n-тела над пятью телами
`InlineArray` Версия работает примерно на 20% быстрее в режиме реального времени (1,9 с против 2,4 с; Rust's берет
1.75 с. Сборка дает LLVM больший бюджет на развертывание, чем у LLVM. `-O2`Для этого, который растет
Модули всего около 2%.

<a id="exceptions"></a>

**Исключения.** SDK 0.26.0,
[`Catch.Run`](../errors/recover-from-errors.md) использует стандарт WebAssembly обработка исключений
(`try_table`На старых версиях узлов вам может понадобиться `--experimental-wasm-exnref`- Связующий
- отбрасывает помощника и его личный тег, когда он не используется. `throw` Возвращение в ближайший
`Catch.Run`Пропуск промежуточного `finally` блоки и `using` За исключением принимающих сторон
и WebAssembly Ловушки все еще вырываются. В СДК 0,25.0 а `throw` Закончит программу.

**Обратные звонки.** Страница может называться C# or F# модуль `UnmanagedCallersOnly` экспорт после
Возврат вызова в работающий модуль перезаписывает кадры вызывающего вызова на один [Теневой стек](../../concepts/glossary.md#shadow-stack)Страница загрузчика очередей пользовательских элементов жизненного цикла обратных вызовов и обработчиков, зарегистрированных `Dom.Listen`С по умолчанию заряжающим, [Отложить прямые звонки от слушателей мероприятия](make-web-components.md#what-to-watch-out-for) Сама.

**Файлы.** Модуль видит только каталоги, которые предоставляет ему время выполнения.
[`File`](../system/read-and-write-files.md) работы в папках, предоставленных `--dir`и
под `dotnet run` В папке проекта, пробник браузера не дает никаких данных, поэтому открытие файла не удается.

**Сеть.** Страницы могут использовать [HttpClient с Fetch](../libraries/optional-libraries.md#webassembly-pages).
У команд WASI нет хоста Fetch. [Стартовая программа](../system/start-programs.md) Они не поддерживаются.

**Коды выхода.** Модули связаны с WASI 0.1 (`wasm32-wasip1`), который передает коды выхода
WASI 0.2 сообщает только об успехе или неудаче, а образцы сообщают о неудачных проверках в коде выхода.

**Стэкс.** Ссылка устанавливает стек объемом 1 МБ, а время выполнения резервирует теневой стек объемом 1 МБ, где
Управляемый код удерживает местных жителей WebAssemblyСобственный стек не может адресоваться.

<a id="debug-a-page-in-vs-code"></a>
## Отладка страницы в VS Code

1. Построить C# страница с `dotnet build -p:ZeroWasmDebug=true`.
2. Подавать полученную папку локально.
3. Установить Microsoft WebAssembly Расширение DWARF отладки в VS Code.
4. Запустите страницу с помощью отладчика Chrome (`"type": "chrome"`, `"enableDWARF": true`).
5. Установите точку останова внутри C# Метод, который называется JavaScriptТочка разрыва связывается, когда
   Браузер загружает модуль.

`ZeroWasmDebug` Отключает оптимизацию C# код и встраивание информации отладки DWARF,
Включая локальные исходные пути. Оставьте его для развертывания. Символы полос сборки по умолчанию даже в конфигурации Debug.

<a id="how-it-works"></a>
## Как это работает

Каждый модуль проходит через три компилятора:

```text
 your C# or F#
      |  the C# or F# compiler
      v
 IL (.NET bytecode)
      |  NativeAOT-LLVM, against the library's WebAssembly build
      v
 LLVM bitcode
      |  the WASI SDK's clang: compiles, links the small C runtime
      v  and WASI's C library
 module.wasm
```

`[DllImport("libc")]` и `[DllImport("libm.so.6")]` В момент соединения с WASI's C
Библиотека, так `Console`, `In` и функции С, такие как `puts` У небольшого C-раньго есть точка входа, теневой стек и переходы. NativeAOT- Звонки кода LLVM. Распределение, касты и вызовы интерфейса - это библиотеки C#Тот же код, что и на Linux.

Библиотека звонит `clock_gettime` с Linux- число часов, 0 для настенных часов и 1 для монотонных. В библиотеке WASI C идентификатор часов - указатель, поэтому время выполнения имеет свой собственный
`clock_gettime`, связанная перед библиотекой, которая принимает номера.

[Как работают цели](../../concepts/targets.md#webassembly) У него больше, и
[Построение для DOS](../retro/build-for-dos.md) начинается с того же бит-кода.
[пределы](../../concepts/limits.md).

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой, с клоном хранилища.

<a id="get-the-toolchain"></a>
### Получить инструментарий

`build.sh --wasm` Составляю нулькор, `lib/` и образец для IL с вилкой bflat, так что
Вилка должна быть установлена как для родной сборки. Последние шаги используют другие инструменты. Загрузите их один раз:

```bash
./setup.sh --wasm
```

В результате три инструмента в `tools/wasm`Застрявший в `env.sh`:

| Инструмент | Версия | Работа |
|---|---|---|
| NativeAOT- LLVM | 10.0.0-rc.1.26357.1 | Компиляция IL в LLVM bitcode |
| WASI SDK | 34.0 | его кланг компилирует бит-код и связывает модуль |
| время | 50.0.1 | Запуск модуля |

Они занимают около 900 МБ в неупакованном виде, в основном WASI SDK. Linux построены; на macOS Они работают в контейнере сборки, как бфлат, чтобы держать их в другом месте, установить `WASM_TOOLS`; on macOS Это должен быть каталог внутри хранилища, иначе контейнер не сможет его увидеть.

<a id="build"></a>
### строить

```bash
./build.sh --wasm          # every sample, into bin/wasm/*.wasm
./build.sh --wasm Arena    # just one
```

1. **бледный** Составление выборки в IL против `bin/BflatLib.dll`Точнее, как для местного строительства.
2. **NativeAOT- LLVM** компилирует бит-код IL-LLVM против zerocore WebAssembly звероскоп
   Составленный с `-d WASM`).
3. **Скриншоты WASI SDK** Собирает бит-код и связывает его с `wasm/runtime.c` WASI's C
   Библиотека. `runtime.c` Нулевой ядро наполовину на WebAssemblyВ том числе и собственные
   `clock_gettime`Ядра simd128 находятся в `wasm/simd.c`.

Модули раздеваются. Они варьируются от около 17 КБ (Тини) до около 180 КБ (Коллекционеры) и 300 КБ.
(струны) и около 1 МБ для образцов с данными о культуре и коллационировании; `build.sh` Отпечатки каждого
Размер модуля, когда он заканчивается. Оптимизированный C# Модуль, построенный `./build.sh --wasm WordCount` 22 Кбайт.

`build.sh` Создает программы, перечисленные в его `ALL_SAMPLES`кроме тех, которые находятся в `NOT_WASM`; `test.sh`
Оставьте тот же список. `build.sh` Это дает LLVM больший бюджет, как и SDK.

<a id="run"></a>
### Беги.

```bash
./run.sh --wasm Arena
./run.sh --wasm Quiz < answers.txt
```

`run.sh --wasm` бегать `bin/wasm/<Sample>.wasm` с момента его появления `tools/wasm`с `--dir=.`,
- передача любых дополнительных аргументов программе. Стандартный вход достигает программы, так что `In.ReadLine` - Это работает как нативный код.

Проверить каждый образец по отношению к нативному выходу:

```bash
./test.sh --wasm
```

Количество байтов на арене и коллекции различаются по WebAssemblyТак `test.sh` Проверяет только коды выхода. После установки узла он снова запускает образцы через страницу браузера сайта docs (`docs/content/run-wasm.js`через `scripts/run-in-page.mjs`), поэтому модуль, который не может загрузить страница, не проходит тест вместо сайта.

<a id="run-without-runsh"></a>
### Бегите без run.sh

Модуль связан для WASI 0.1 с библиотекой WASI C, поэтому ему требуется время выполнения с WASI 0.1. Репозиторий запускает модули только с besmtime 50.0.1 (в разделе «Модули репозитория»). `run.sh` и `test.sh`), так что это тот, который проверяется. Linux Вы можете назвать это без `run.sh`; `<arch>` is `x86_64` or `aarch64`:

```bash
tools/wasm/wasmtime-v50.0.1-<arch>-linux/wasmtime run bin/wasm/Arena.wasm
```

<a id="treat-the-versions-as-a-set"></a>
### Относитесь к версиям как к набору

`wasm/runtime.c` и нулевой NativeAOT-Внутренние функции Runtime LLVM
(`RhpNewArray`, `RhpResolveInterfaceDispatch` и другие, чьи имена и подписи были прочитаны
Из-за того, что на выходе компилятора не документация, измененная подпись не работает, потому что
`build.sh` поворот `wasm-ld`"Сигнатурные предупреждения об ошибках". Измененное значение указывает только на то, что
После изменения любой версии в `env.sh`, повторное повторение образцов и сравнение их выхода с родной сборкой.
