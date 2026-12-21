> Машинный перевод · [Оригинал](../README.md)

<a id="zero-c--нативный-c-без-сборщика-мусора"></a>
# Zero C# • Нативный C# без сборщика мусора

**12 КБ** занимает Hello World с `Console.WriteLine` на Linux x64 по замерам авторов. А в 1,1 МБ они уместили программу с языковой моделью, которая генерирует рассказ даже в DOS.

[Быстрый старт](#старт) · [Практикум](#практикум) · [Память](#память) · [Каталог](#каталог) · [английский](#zero-c) · [Документация](https://onurgumus.github.io/zero-csharp/)

![Пример на F# с Thoth.Json и результат на Raspberry Pi Pico 2](../pico-thoth.png)

Русская редакция [OnurGumus/нулевая оболочка](https://github.com/OnurGumus/zero-csharp). Компилятор bflat в режиме zero превращает C# и F# в машинный код. Для запуска нативной сборки устанавливать .NET не нужно. Для сборки по инструкции ниже понадобится SDK.

<a id="старт"></a>
## Старт

На Linux, Windows или Mac с Apple Silicon установите [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). Для первого опыта достаточно шаблона из NuGet.

```sh
dotnet new install ZeroCSharp.Templates
dotnet new zero -o Hello
cd Hello
dotnet build
```

Откройте `bin/Debug/zero03/` и запустите собранный файл из терминала. Введите имя. Шаблон читает строку в буфер на стеке из 64 элементов `char`. Посмотрите в `Program.cs`, как он обрабатывает пустой ввод и длину больше размера буфера.

Для F# замените команду создания проекта на `dotnet new zero -lang F# -o Hello`. Версия шаблона из NuGet может отставать от исходников в этой ветке.

<a id="практикум"></a>
## Практикум

<a id="считаем-ошибки-сервера-без-split-и-substring"></a>
### Считаем ошибки сервера без Split и Substring

В журнале лежат трёхзначные HTTP-коды через запятую. Нужно посчитать ответы 500–599. Договоримся пропускать пустые поля и всё, кроме трёх цифр. Замените содержимое `Program.cs` и снова выполните `dotnet build`.

```csharp
using System;

ReadOnlySpan<char> log = "200,503,,500,404,5xx,599,5000";
int errors = 0;
int start = 0;
for (int i = 0; i <= log.Length; i++)
{
    if (i < log.Length && log[i] != ',') continue;

    var code = log.Slice(start, i - start);
    if (code.Length == 3 && code[0] == '5'
        && code[1] >= '0' && code[1] <= '9'
        && code[2] >= '0' && code[2] <= '9')
        errors++;

    start = i + 1;
}
Console.WriteLine(errors);
```

Ожидаемый вывод — **3**. Срез ссылается на участок исходной строки. Массив подстрок не нужен. Условие `i <= log.Length` даёт циклу ещё один шаг для последнего поля. Проверка перед чтением `log[i]` исключает выход за границу.

| Замените log на | Результат | Что проверяем |
|---|---:|---|
| `"500"` | 1 | Последнее поле без запятой |
| `",,,"` | 0 | Пустые поля |
| `"499,500,599,600"` | 2 | Обе границы диапазона |
| `"50,5x0,5000, 503"` | 0 | Строгий формат без пробелов |

**Задача для ревью.** Коллега предлагает считать только первую цифру. Какие тесты сломаются?

<details><summary>Разбор</summary>

При сохранении проверки длины пройдёт ошибочное поле `5x0`. Если убрать и длину, то `50` и `5000` тоже попадут в счётчик, а доступ к первому символу пустого поля станет недопустимым. В zero это может завершить весь процесс.

</details>

<a id="память"></a>
## Память

Представьте, что обработчик запроса создаёт 64 КиБ обычных объектов. За 10 000 запросов это 625 МиБ выделений без учёта накладных расходов. В нативном zero обычная куча вне специальных областей сама их не вернёт. Выход локальной переменной из области видимости этого не меняет.

| Срок жизни | Что выбрать | Где искать ошибку |
|---|---|---|
| Один вызов | Небольшой `stackalloc` или срез входа | Большой буфер на стеке, повторный `stackalloc` внутри цикла |
| Одна итерация | `using var scope = Temporary.Open();` внутри тела цикла | Область открыта до цикла и живёт до конца обработки |
| Кадр или пакет | Явная арена и `OpenScope()` | Ссылка на временную строку осталась в долгоживущем словаре |
| Весь процесс | Обычные объекты для неизменяемой конфигурации | Кэш без ограничения размера |

**Эксперимент.** Возьмите [генератор 1000 отчётов](docs/from-dotnet/first-port.md#step-2-free-each-round). Сначала соберите исходный вариант, затем откройте временную область внутри цикла. Сравните пиковую память при одинаковом числе отчётов и проверьте, что их итоговый размер совпал. В Linux с GNU time используйте `/usr/bin/time -v ./Hello` из каталога бинарника, смотрите Maximum resident set size. RSS включает и другие страницы процесса, поэтому он не обязан уменьшиться ровно на объём выделений.

Из временной области удобно вернуть число. Для строки нужна копия в памяти, которая переживёт область. Ручной `Reset()` требует `unsafe` — все прежние ссылки в арену после сброса считайте недействительными. Синхронную область закройте до `await`.

[Пример с Temporary](docs/how-to/memory/temporary-scopes.md) · [Асинхронный обработчик](docs/how-to/memory/temporary-async.md) · [Код аллокатора](../lib/Arena.cs)

<a id="что-придётся-поменять-в-привычном-c"></a>
## Что придётся поменять в привычном C#

- **Ошибки.** Используйте `TryParse` и явный результат. Перехватить исключение как в .NET не получится. После `throw` блоки `finally` не выполняются.
- **Запросы.** Для `Where` и `Select` смотрите [Seq.cs](../lib/Seq.cs). Стандартного LINQ здесь нет.
- **Типы.** Дженерики, интерфейсы, записи, делегаты и лямбды остаются. Замыкание с захватом переменной может выделить память. Экспериментальный Zero.Reflection работает с типами, выбранными при сборке.
- **Параллелизм.** Для CPU смотрите Parallel.For с отдельной ареной на поток. Для ожидания ввода-вывода есть Task, ValueTask и отмена на базе fibers.

Если проект зависит от динамической загрузки плагинов, полной рефлексии или стороннего фреймворка, начните с переноса одной чистой функции. [Список ограничений](https://onurgumus.github.io/zero-csharp/concepts/limits.html).

<a id="куда-собрать"></a>
## Куда собрать

В созданном проекте выполните, например, `dotnet build -p:ZeroTarget=linux-x64`. Для отдельных платформ нужны дополнительные инструменты.

| Платформа | ZeroTarget или способ сборки |
|---|---|
| Linux | `linux-x64`, `linux-arm64`, статические варианты `linux-musl-x64` и `linux-musl-arm64` |
| Windows | `win-x64`, `win-arm64` |
| Apple Silicon | `osx-arm64` |
| Прошивка без ОС | `uefi-x64`, `uefi-arm64` |
| Микроконтроллеры | `pico2`, `r4` и шаблон `dotnet new zeropico` |
| Коммодор 64 | `c64`, проверьте, помещается ли программа в память |
| Контрольная сборка с GC | `dotnet` для .NET 11 |

Для сравнения двух вариантов добавьте в существующую группу `PropertyGroup` проекта строку `<ZeroTargets>linux-x64;dotnet</ZeroTargets>`. Сравнивайте вывод на одних данных. Успешный прогон с GC ещё ничего не говорит о времени жизни объектов в zero.

[WebAssembly](wasm/) · [ДОС](dos/) · [UEFI](efi/) · [ГПУ](gpu/) · [Сборка нативной библиотеки](https://onurgumus.github.io/zero-csharp/how-to/libraries/build-a-native-library.html)

<a id="каталог"></a>
## Каталог

[Исходники примеров](samples/) · [Библиотека](lib/) · [Ядро](zerocore/README.md) · [SDK](sdk/) · [Тесты](tests/) · [Документация](docs/)

Для первого знакомства пройдите Hello → Quiz → Strings → Arena. Если пишете бэкенд, начните с Pipe → Queries → Fibers. Для ML посмотрите TensorTypes Ядра - Лама.

| Пример | Что изучить | Размер по данным авторов (Linux x64, если не указано иное) |
|---|---|---|
| `Tiny` | Минимальная сборка с -Os | 6 КБ |
| `Minimal` | Вывод через puts | 11 КБ |
| `Hello` | Вывод через Console.WriteLine | 12 КБ |
| `Arena` | Выравнивание, рост арены и восстановление позиции | 109 КБ |
| `Collections` | Словари, частоты слов и сортировка | 133 КБ |
| `VirtualTest` | Три варианта полиморфизма | 15 КБ |
| `Casts` | Приведение типов и упаковка | 40 КБ |
| `Core` | Математика, MathF и Interlocked | 86 КБ |
| `Atomics` | Атомарные операции | 35 КБ |
| `Simd` | Векторные инструкции | 21 КБ |
| `Kernels` | Softmax, SiLU, RMSNorm и скалярное произведение int8 | 29 КБ |
| `Avx2Ops` | Сверка каждой полосы AVX2 со скалярным расчётом | 32 КБ |
| `Strings` | Срезы, парсинг, интерполяция и StrBuilder | 271 КБ |
| `Quiz`, `QuizStep1` – `QuizStep3` | Консольная викторина по шагам | 13 - 26 КБ |
| `Guards` | Ошибки порядка восстановления меток арены | 301 КБ |
| `Queries` | Цепочки запросов без выделений | 450 КБ |
| `Threads` | Parallel.For с ареной на поток | 49 КБ |
| `Fibers` | Каналы и переключение между fibers | 147 КБ |
| `Timers` | Периодические и одноразовые таймеры | 151 КБ |
| `Files` | Чтение, запись и перемещение по файлу | 58 КБ |
| `Dice` | Воспроизводимые броски кубика и часы | 38 КБ |
| `Env` | Переменные окружения и завершение процесса | 18 КБ |
| `Pipe` | Побайтовая проверка stdin | 24 КБ |
| `Records` | Записи, with и анонимные типы | 44 КБ |
| `Refs` | Передача структур по ссылке | 31 КБ |
| `TensorTypes` | Представления тензоров и умножение матриц | 121 КБ |
| `Llama` | Генерация рассказа на stories260K | 1.1 Мб |
| `Vga` | Игра в режиме 320×200 с палитрой 256 цветов | 35 КБ (англ.)UEFI x64) - 44 КБ (DOS) |
| `SmallFibers`, `SmallChannels`, `SmallScratch`, `SmallScratchBuffer` | Каналы и временные буферы при малом объёме памяти | 28-33 КБ |
| `SmallStrings`, `SmallIntegers`, `SmallObjects` и ещё 35 | Компактные операции над строками, числами и объектами | 13-59 КБ |
| `C64Demo` | Спрайты и растровые полосы | 35 КБ (C64) |
| `Paddles` | Игра против компьютера со звуком SID | 32 КБ (C64) |
| `C64Reu` | Расширение памяти REU | 23 КБ (C64) |
| `C64RomOut` | Доступ к ОЗУ под ПЗУ KERNAL | 25 КБ (C64) |
| `Gpu` | Сверка вычислений GPU и CPU | 182 КБ (англ.)macOS) |
| `Blink` | Мигание светодиодом из обработчика прерывания | 28 KB флеш-памяти (Pico 2) |

<a id="zeroscript"></a>
## ZeroScript

[Правила](docs/zeroscript/index.md) можно [встроить](libs/Script/README.md) в приложение на .NET или Zero C#. Хост задаёт доступные данные, функции и лимит работы. Есть [расширение VS Code](editors/vscode/README.md).

<a id="авторы-и-лицензии"></a>
## Авторы и лицензии

Основа проекта — [OnurGumus и участники Zero C#](https://github.com/OnurGumus/zero-csharp/graphs/contributors). Сохранены [Лицензии](../LICENSE), уведомления [нулевой ядро](../zerocore/THIRD-PARTY-NOTICES.txt) и оригинальное руководство с условиями для отдельных платформ.

---

<a id="zero-c"></a>
# Zero C#

![F# и Thoth.Json на Raspberry Pi Pico 2: код, плата и ее выход, такой же, как на настольном компьютере .NET](../pico-thoth.png)

C# и F# скомпилированы для небольших нативных программ без .NET Время работы и никакого сборщик мусораа. Linux Мир приветов 12 КБ. Он построен на [бледный](https://flattened.net/)Режим нулевой, использует C# 15 с обновленными правилами безопасности памяти, и работает на Linux, macOS, Windows, WebAssemblyDOS на 386, и UEFI Программы, которые достаточно малы, работают на Commodore 64.

Ты держишь C#синтаксис, дженерики, пролеты, интерфейсы и лямбда, и F#союзы, соответствие образцам,
`async` и `task` (см. [F#](#f) Ты потеряла сборщик мусораа,
Достижимые исключения, общего назначения .NET Отражение и почти вся библиотека базового класса. Начни с обычного `Main`Для петли, а [временная область](docs/how-to/memory/temporary-scopes.md) Позволь Zero SDK проверяет, когда он может восстановить группу объектов вместе.

Экспериментальный SDK [Zero.Размышления](docs/how-to/libraries/use-reflection.md) пускать C# и F# программы проверяют и вызывают членов типов, выбранных в момент сборки. Для этого требуется SDK 0.27.0 или более поздней.

Документация: <https://onurgumus.github.io/zero-csharp/>

<a id="try-it"></a>
## Попробуй.

С помощью .NET 10 SDK включительно Linux, Windows Apple Silicon Mac:

```bash
dotnet new install ZeroCSharp.Templates
dotnet new zero -o Hello
cd Hello
dotnet build
```

Это дает вам родную программу в `bin/Debug/zero03/`Шаблон `Program.cs`:

```csharp
using System;

Console.Write("What's your name? ");
Span<char> buffer = stackalloc char[64];
int length = In.ReadLine(buffer);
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

Для F#, `dotnet new zero -lang F# -o Hello` В рамках этой программы осуществляется аналогичный `Program.fs`.

Для примера с полным стеком, [TodoMVC](web/TodoMvc/README.md) В паре с литой и WebAssembly страница с нативным HTTP-сервером и SQLite. В состав репозитория входит `dotnet new zerotodo` для C# и `dotnet new zerotodo -lang F#` для F#.

Добавить `-p:ZeroTarget=win-x64` (или) `win-arm64`, `linux-x64`, `linux-arm64`, `linux-musl-x64`, `linux-musl-arm64`, `osx-arm64`, `uefi-x64`, `uefi-arm64`) для создания другой системы или `c64`, `pico2` (Raspberry Pi Pico 2) `r4` (Arduino Uno R4) для машины без него; `dotnet new zeropico` Запуск проекта микроконтроллера. `-p:ZeroTarget=dotnet` Создает тот же источник, что и обычный .NET 11 программа и `<ZeroTargets>linux-x64;c64;dotnet</ZeroTargets>` Построение нескольких целей из одной `dotnet build`Проект библиотеки с `<NativeLib>Shared</NativeLib>` строить `.so`, `.dylib` или `.dll` это .NET И программы на Си могут звонить. Проект поставляется с VS-кодом для отладки. На Apple Silicon Mac, `dotnet new zerogpu` Создать программу, которая C# Ядра работают на GPU, через Metal (`<ZeroGpu>Metal</ZeroGpu>`; ему нужен Xcode, его Metal Toolchain и Docker. Linux,
`<ZeroGpu>Cuda</ZeroGpu>` Вместо этого он запускает их на графических процессорах NVIDIA (экспериментальный; ему нужен 18-кланг или более поздний).

Больше: [из .NET](https://onurgumus.github.io/zero-csharp/from-dotnet/index.html),
[Ваша первая программа](https://onurgumus.github.io/zero-csharp/get-started/install-with-dotnet.html),
[учебник](https://onurgumus.github.io/zero-csharp/tutorial/index.html),
[Построить родную библиотеку](https://onurgumus.github.io/zero-csharp/how-to/libraries/build-a-native-library.html),
[Отладить программу](https://onurgumus.github.io/zero-csharp/how-to/errors/debug-a-program.html).
Для Claude Code это хранилище представляет собой рынок плагинов, плагин которого учит его правилам нулевого режима и где читать документы: `/plugin install zero-csharp --marketplace OnurGumus/zero-csharp`
([Писать программы с помощью Claude Code](https://onurgumus.github.io/zero-csharp/how-to/write-with-claude-code.html)).

<a id="targets"></a>
## Цели

| Цель | Постройте из этого репо | Размеры программ |
|---|---|---|
| Linux x64 и arm64 | `./build.sh` | 6 КБ (тонкий) до 133 КБ (коллекционные) на x64, 7 до 137 КБ на arm64 |
| macOSApple Silicon | `./build.sh --mac`На одном Mac | от 50 КБ |
| Симулятор iOS, Apple Silicon | `./build.sh --ios`На Mac с Xcode | от 50 КБ |
| Android arm64 (программы командной строки) | `./build.sh --android` | 12 КБ (Тинни) - 150 КБ (коллекционные) |
| macOS с C# Ядра на GPU (Metal), экспериментальные | `./build.sh --gpu`На одном Mac | 182 КБ (образец Gpu) |
| Linux с C# ядра на графических процессорах NVIDIA (CUDAЭкспериментальный: никогда не запускайте на реальном графическом процессоре NVIDIA | `./build.sh --cuda` | 133 КБ (образец Gpu, arm64) |
| Windows x64 | `./build.sh --win`, от Linux или macOS | 17 КБ (Тинни) - 130 КБ (Коллекции) |
| Windows рука 64 | `./build.sh --win-arm64`, от Linux или macOS | 13 КБ (Тинни) - 134 КБ (Коллекции) |
| WebAssembly (WASI) | `./build.sh --wasm` | 17 КБ (Тинни) - 178 КБ (Коллекционные) |
| DOS 386 с 387 | `./build.sh --dos` | 23 КБ (Тинни) - 200 КБ (Коллекции) |
| UEFI x64 и arm64 без ОС | `./build.sh --uefi` | 12 КБ (Тинни) - 132 КБ (Коллекции) |
| Коммодор 64 | `./build.sh --c64` | 6 КБ до 47 КБ, из 50 КБ есть |
| Commander X16 (65C02, 38 КБ фиксированной ОЗУ), в x16emu, с `lib/CX16.cs` и более: текст, графика, спрайты, мышь, звук; поддерживается сообществом | `./build.sh --cx16` | 5 КБ до 34 КБ |
| Raspberry Pi Pico 2 (Cortex-M33) в КЭМУ | `./build.sh --pico2` | 8 КБ (Тинни) - 135 КБ (Коллекции) вспышки |
| Arduino Uno R4 (Cortex-M4, 32 Кб оперативной памяти), в QEMU | `./build.sh --r4` | 8 КБ (тонкий) до 252 КБ (стражи) вспышки |
| 32-разрядный RISC-V (ядра Hazard3 Pico 2) в QEMU | `./build.sh --riscv` | 20 КБ (Тинни) - 168 КБ (Коллекции) вспышки |
| .NET 11 (CoreCLRИсточник: тот же, что и .NET программа | `dotnet/test.sh` Прогоняет каждый образец | Обычный .NET сборка |

Размеры — это примеры, а не границы: крошечная, самая маленькая программа и коллекции, среднего размера.
(для Commodore 64, Commander X16 и R4, самого маленького и самого большого, которые строят там).
Программы, которые используют больше библиотеки, больше: запросы 450 Кбайт на Linux x64, образцы с данными о культуре и коллапсе (Культура, Локальные культуры, Сортировка) около 1 МБ, а Llama, которая несет свою модель, около 1,1 МБ. Windows Программы создаются и тестируются под Wine, а затем CI снова запускает их на Windows Сама по себе, с кучей страниц, проверяющей каждый кучу доступа. Windows Программы arm64 работают только на Windows Сама, на бегуне CI 64. WebAssemblyDOS и Commodore 64 будут доступны [NativeAOT- LLVM](https://github.com/dotnet/runtimelab/tree/feature/NativeAOT-LLVM) Вместо генератора кода bflat сборка DOS работает под расширителем HX DOS и тестируется на эмулируемом 386 с 4 МБ. UEFI Программа запускается прошивкой ПК, с USB-накопителя или в QEMU, и не имеет под ней операционной системы или библиотеки C.
[Строить для UEFI](https://onurgumus.github.io/zero-csharp/how-to/platforms/build-for-uefi.html) Как показывает.
Commodore 64 переписывает тот же бит-код на 16-битные адреса и компилирует его
[llvm-mos](https://llvm-mos.org/); образцы, которые вписываются в его память, запускаются там, в эмуляторе VICE
([Построено для Commodore 64](https://onurgumus.github.io/zero-csharp/how-to/retro/build-for-c64.html)- Это
Микроконтроллеры берут тот же бит-код на свой собственный хэш, и работают в QEMU на данный момент.
([Строится для микроконтроллеров](https://onurgumus.github.io/zero-csharp/how-to/platforms/build-for-microcontrollers.html)).
Цель GPU составляет программу дважды: цель, для macOSи его ядра (C# методы, отмеченные
`[RuntimeExport("Name")]`) через NativeAOT-LLVM's bitcode into AIR, LLVM-диалект Apple
Компилятор металла читает (`zero-bitcode ll2air`); `lib/Gpu.cs` Нужна металлическая цепочка инструментов Apple.
(`xcodebuild -downloadComponent MetalToolchain`AIR не задокументирован Apple, поэтому новый Xcode может сломаться
Ядро может использовать буферы и значения, 2D-решения, память нитевой группы, барьеры и атомы, и ничего, что нуждается в времени выполнения: никакого распределения, строки, `double` или призывы к другим методам.
`./build.sh --cuda` принимает те же ядра в PTX для графических процессоров NVIDIA (`zero-bitcode ll2ptx`в а Linux
Программа, которая загружает CUDAВодитель во время бега; CI проверяет PTX `ptxas`RISC-V повторно использует бит-код микроконтроллеров и работает в QEMU, пока нет реальной платы или цели SDK. .NET, `lib/` скомпилируется в программу и сохраняет свои типы (`ZeroDotnetTypes=Net` своп в .NETs), так что программа может быть проверена на CoreCLRПод движущейся ГК (')dotnet/test.sh
-гц-стресс`), against the same expected output; `dotnet/known-differences*.txt' lists where .NET
Ответы по-разному (...)[Строить для .NET](https://onurgumus.github.io/zero-csharp/how-to/platforms/build-for-dotnet.html)).
[Цели](https://onurgumus.github.io/zero-csharp/concepts/targets.html) Объясняет, как каждый из них построен.

<a id="what-works"></a>
## Что работает

- Классы, структуры, интерфейсы (с методами по умолчанию), виртуальные вызовы, дженерики и статические абстрактные
  интерфейсные члены
- `Span<T>`- массивы, `stackalloc`, указатели и указатели функций
- Струны с `==`, `+` и `switch`, обшивка и `StringComparison`- Цифры. `ToString(format)`,
  `Parse` и `TryParse`; `lib/` Добавлены строки арены и операции пролета
- `CultureInfo` с инвариантной культурой и около 80 встроенных (числа, даты, имена, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия, названия,
  Турецкий корпус, сортировка в порядке каждого языка, и собственные форматы
- Касты (`is`, `as`, `(T)x`), бокс, записи, анонимные типы, кортежи
- Ламбдас и делегаты, `try`/`finally`, `using` (после) `throw`, `finally` Блоки не работают
- Статические поля и статические конструкторы, `Main(string[] args)`Заявления на высшем уровне
- P/Призыв и `[UnmanagedCallersOnly]` обратный звонок
- `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`, `TimeSpan`, `TimeZoneInfo` и `Stopwatch`,
  с местным временем из зоны системы
- Файлы и семенные случайные числа, от `lib/`На каждую цель
- SIMD-собственники (NEON, AVX2, FMA), `Interlocked`, `Volatile`, нити через `Parallel.For`, и зеленые нити (волокна) с каналами
- `async`/`await` с `Task`, `ValueTask` и аннулирование, на волокнах; розетки и файлы асинхронизации
- Начать программы с .NET 11's `Process.Run`, `RunAndCaptureText` и `Process`их стандарт
  потоки, тайм-ауты, сигналы и трубы между ними (Linux, macOSAndroid, Windows)

Каждый `new` это `calloc` Это никогда не освобождается. Нет никакого LINQ от .NET (`lib/Seq.cs` иметь `Where`, `Select` и друзей без выделения), и касты, нуждающиеся в дисперсии, останавливают программу. [пределы](https://onurgumus.github.io/zero-csharp/concepts/limits.html) Имеет полный список.

<a id="f"></a>
### F#

An `.fsproj` с `ZeroCSharp.Sdk` Построена так же, против небольшого FSharp.Core, выполненного в нулевом режиме:

- Записи, союзы (структурные тоже), сопоставление шаблонов, активные шаблоны и единицы измерения
- `option`, `Result`Списки, `Map` и `Set`, `seq { }` И в этом есть и смысл, и смысл, и смысл.
  `Seq`, `List`, `Array` и `String` модули
- `printfn`, `sprintf`, `failwithf` и остальная часть printf, проверенная и построенная в момент компиляции
- `async`, `task` и `MailboxProcessor`, на `lib/`Задачи и волокна, с `try ... with` Внутри них
- `temporary { }` для проверенных областей, `arena frame { }` для арены, которую вы предоставляете, и декодеров, кодеков и кодеков Thoth.Json
- Остальная часть `lib/` (коллекции, файлы, розетки, JSON, даты, культуры) F# как из C#

Пока нет: `%A` (нужно подумать), `dict` (`ResizeArray` и
`Dictionary` Они там есть, и `try ... with` снаружи `async` и `task` (составляет, но поднимает)
Исключением заканчивается программа; `Catch.result` Вернуть его обратно.
[Написать программу в F#](https://onurgumus.github.io/zero-csharp/how-to/fsharp/write-fsharp.html) имеет
Подробности.

<a id="memory"></a>
## Память

За один пробег обычные куча предметов может жить до выхода. За повторную работу ставят `using var scope = Temporary.Open();` внутри петли или использовать
`temporary { ... }` in F#Держите конфигурацию снаружи и извлекайте значение
Родной SDK в этом кассовом чеке проверяет каждый поддерживаемый диапазон без C# `unsafe` или F# `[<Safety>]`Видишь?
[Освобождение памяти в конце каждой итерации](docs/how-to/memory/temporary-scopes.md)
Для полного C# или F# программа, как сохранить строку и что проверяет SDK.
[Ваш первый порт](docs/from-dotnet/first-port.md#step-2-free-each-round) меры
Разница в 1000 персонализированных копий отчета.

Если запросу нужен список по всей `await` или F# `let!`Подготовьте a
[`Temporary.AsyncHandler`](docs/how-to/memory/temporary-async.md)
Этот экспериментальный API обрабатывает целые запросы и присоединяется к зарегистрированным детям. Синхронные области все еще закрываются перед ожиданием.

<a id="choose-the-arena-yourself"></a>
### Выберите арена самостоятельно

Краткосрочные данные идут в арену: память, передаваемая путем перемещения указателя вперед и освобождаемая в один звонок.
`lib/Arena.cs` Он является распределителем, а коллекции и строки в `lib/` Арена для выделения
в:

```csharp
Arena app = Arena.Create();                  // lives as long as the program
Arena frame = Arena.Create(64 * 1024);       // reset after every frame or request

var names = ArenaList<int>.Create(app);           // collections live in the arena you give them
string line = Str.Format(frame, $"{x}, {y}");

unsafe { frame.Reset(); }                    // SAFETY: line is not used after this
```

Ручное перезагрузка арены `unsafe`Потому что это то, что может оставить указатель на болтовне. `OpenScope()` Что освобождает а
`using` выделенный блок.

<a id="ordinary-new-in-an-arena"></a>
### Обычный `new` На арене

Код, который не был написан для арен, выделяет обычный способ: `new`лямбда, которая захватывает переменную, `a + b` без ГК, каждый из них является `calloc` Внутри области объекта они все выходят на арену, поэтому один и тот же код перестает просачиваться:

```csharp
Arena scratch = Arena.Create(4096);
for (int round = 0; round < 1000; round++)
{
    Arena.ObjectScope objects;
    // SAFETY: nothing created inside is used after the block.
    unsafe { objects = scratch.OpenObjectScope(); }
    using (objects)
    {
        int[] cells = new int[16];               // an array
        int offset = round;
        Func<int, int> shift = x => x + offset;  // a closure and delegate
        string text = Name() + "!";              // a new string
        Use(cells, shift, text);
    }   // cells, shift and text are freed here
}
```

Блок может называть код, который вы не написали, и его объекты приземляются на арене тоже. Тысяча раундов оставляют кучу там, где она была, и арена на одном блоке. `AllocateObjectsHere()` Делает то же самое, не освобождая, когда блок заканчивается, для арены вы `Reset` Прицел распространяется только на нить, открывающую его, поэтому каждая нить параллельной петли может использовать собственную арену.

<a id="catching-mistakes"></a>
### Ловить ошибки

Начни с пробежки отладчика. Linux, macOS, Windows и симулятор iOS, программы SDK уже используют стандартные проверки арены. Они ловят устаревшие коллекции и защищают освобожденные страницы, поэтому устаревший указатель, пролет или объект останавливает программу при оскорбительном доступе.

Чтобы исследовать переполнение буфера, установите `Arena.Diagnostics = ArenaDiagnostics.Overruns` Перед созданием арен. `Underruns` в отдельном пробеге для ловли доступа перед буфером. [Поймать ошибки арены](https://onurgumus.github.io/zero-csharp/how-to/memory/catch-arena-mistakes.html) охватывает предустановки, независимые элементы управления и дефолты платформы.

Чтобы найти применение буфера после его снятия, [Проверить право собственности и заимствования](docs/how-to/memory/check-ownership.md) с `[Owned]`, `[Borrowed]` и `[BorrowedMut]` in C# или F#Для ссылок, находящихся за пределами предметного объема, [NoEscape](https://onurgumus.github.io/zero-csharp/how-to/errors/prove-with-contracts.html#check-row-lifetimes-with-noescape) пускать DotNetProve Проверяйте метод без его запуска.
[Найти утечки памяти](https://onurgumus.github.io/zero-csharp/how-to/memory/find-memory-leaks.html)
or [Тестирование памяти](https://onurgumus.github.io/zero-csharp/how-to/memory/test-memory-usage.html) вокруг петли.

Видишь? [Память без ГК](https://onurgumus.github.io/zero-csharp/concepts/memory.html) и
[Строки без GC](https://onurgumus.github.io/zero-csharp/concepts/strings.html).

<a id="zeroscript"></a>
## ZeroScript

[Установить автономное правило](docs/zeroscript/index.md),
[Отредактировать его в VS Code](editors/vscode/README.md)или
[встраивать ZeroScript](libs/Script/README.md) в .NET 8, 10 или 11 приложение
или Zero C# Хост выбирает, какие данные может прочитать правило, какие функции он может назвать и сколько работы он может сделать.

<a id="in-this-repository"></a>
## В этом репозитории

| папка | Что? |
|---|---|
| [`zerocore/`](zerocore/README.md) | Основная библиотека: `object`, `string`- отливки, выделения. - Около 2400 линий C#MIT лицензируется |
| [`lib/`](lib/) | Арены, коллекции, строки, вход и выход, файлы, часы, случайные числа, ядра SIMD, `Parallel.For`волокна (зеленые нити) и каналы, таймеры на волокнах (`System.Timers.Timer`, `System.Threading.Timer`, `PeriodicTimer`), ДОС и UEFI графика, экран и спрайты Commodore 64, светодиод панели микроконтроллера, регистры и прерывание таймера, буферы GPU и запуски ядра ([ссылка](https://onurgumus.github.io/zero-csharp/reference/index.html)) |
| [`samples/`](samples/) | Программы ниже |
| [`sdk/`](sdk/) | The `ZeroCSharp.*` NuGet пакеты |
| [`docs/`](docs/) | Сайт документации |
| `mac/`, `win/`, `wasm/`, `dos/`, `efi/`, `c64/`, `arm/` | Точка входа каждой цели и необходимые функции С (`efi/libm/` Из мусла, Массачусетский технологический институт |
| `gpu/` | Цель GPU: металл за функциями C `lib/Gpu.cs` звонки`metal.m`); `sdk/ZeroCSharp.Bitcode/Air.cs` поворот C# Ядра в воздух |

Программы не используют собственную библиотеку нулевого режима bflat, zerolib, которая является AGPL. zerocore заменяет ее, поэтому AGPL не связан с ними.

<a id="samples"></a>
## Образцы

| Образец | Показ | Размер ()Linux x64) |
|---|---|---|
| `Tiny` | Самая маленькая программа (...)`-Os`) | 6 КБ |
| `Minimal` | Hello World Through (альбом) `puts` | 11 КБ |
| `Hello` | Hello World Through (альбом) `Console.WriteLine` | 12 КБ |
| `Arena` | Арена распределитель: рост, выравнивание, `Save`/`Restore`, прицелы, объекты на арене, проверки отладки | 109 КБ |
| `Collections` | `ArenaList`, `Dict`, `RefList`, `StrDict`, `RefDict`: количество слов, сортировка, `foreach`, `Clone` | 133 КБ |
| `VirtualTest` | Полиморфизм тремя способами: функционально-поисковые таблицы, статические абстрактные интерфейсы, виртуальные методы | 15 КБ |
| `Casts` | 41 Проверка `is`, `as`, `(T)x`бокс, интерфейсные звонки и делегаты | 40 КБ |
| `Core` | 32 Проверки `Math`, `MathF`, `Interlocked`, `Volatile` и интерфейсная диспетчеризация | 86 КБ |
| `Atomics` | 11 Проверки `Interlocked` за пределы `int`, `long` и `nint`- ссылки, дженерики, 8- и 16-битные переменные рядом с соседними; `And`/`Or`, , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , , | 35 КБ |
| `Simd` | Точечный продукт с NEON или AVX и FMA, в 12 раз быстрее скалярного на Apple Silicon | 21 КБ |
| `Kernels` | `lib/Kernels.cs`: exp, softmax, SiLURMSNorm, матрица-вектор, продукт int8 dot; softmax в 7 раз быстрее, чем скалярный лимб на Apple Silicon | 29 КБ |
| `Avx2Ops` | AVX2 целые операции (16- и 32-битная арифметика, расширяющиеся нагрузки, насыщенные пакеты, перестановки), каждая проверенная полоса за полосой против скалярного кода | 32 КБ |
| `Strings` | 140 проверок операций пролета, парсинга, `$"..."` форматирование, арены строк и `StrBuilder` | 271 КБ |
| `Quiz`, `QuizStep1` to `QuizStep3` | Викторина, которая читает ответы `In.ReadLine`и шаги, которые ведет к нему | 13-26 КБ |
| `Guards` | Одна ошибка в беге, `lib/` останавливает программу, например, знаки, восстановленные вне порядка | 301 КБ |
| `Queries` | LINQ-стиль запросов `lib/Seq.cs`Проверено, чтобы ничего не выделять | 450 КБ |
| `Threads` | `Parallel.For` с одной арены на нить | 49 КБ |
| `Fibers` | `lib/Fibers.cs`Зеленые нити, по очереди, каналы, сон, 2000 волокон одновременно (6 на DOS или микроконтроллере) и стоимость переключателя | 147 КБ |
| `Timers` | `lib/Timers.cs`: `System.Timers.Timer`, `System.Threading.Timer` и `PeriodicTimer` на волокнистых, и `TimeSpan`повторяющиеся и однократные таймеры, остановка и перезапуск с обработчика, изменение интервала | 151 КБ |
| `Files` | `lib/File.cs`целые файлы, а открытый файл читается, записывается и перемещается | 58 КБ |
| `Dice` | `lib/SeededRandom.cs` и `lib/Clock.cs`: сеяные броски костей, которые соответствуют каждой цели, продолжительности, дате | 38 КБ |
| `Env` | `System.Environment`переменные, `Exit` В любом месте (написано, что) `Console` трюм, количество процессоров | 18 КБ |
| `Pipe` | `In.Read`: стандартный вход в виде байтов, проверенный байт на байт через трубу | 24 КБ |
| `Records` | `record struct` и `record class`, `with`, `ToString`, `typeof`Анонимные типы | 44 КБ |
| `Refs` | Конструкции на арене прошли и вернулись `ref` | 31 КБ |
| `TensorTypes` | `Tensor<T>` и `TensorSpan<T>` как бы .NET: вещание, просмотры, матричный продукт из `Dot`, SoftMax на один ряд, временно освобожденные с ареной | 121 КБ |
| `Llama` | Языковая модель Karpathy 260K, собранная в программу; она рассказывает одну и ту же историю о каждой цели, DOS и других. UEFI включенный | 1.1 Мб |
| `Vga` | DOS и UEFI Только: небольшая игра в 320x200 с 256 цветами | 35 КБ (англ.)UEFI x64) - 44 КБ (DOS) |
| `SmallFibers`, `SmallChannels`, `SmallScratch`, `SmallScratchBuffer` | Волокна, каналы и память царапин размером с небольшую машину, Commodore 64 включали: по очереди, сон, два волокна, ожидающие внутри одной и той же функции, трубопровод, арену царапин на волокно, память царапин в буфере программы. | 28-33 КБ |
| `SmallStrings`, `SmallIntegers`, `SmallObjects` и еще 35 | Тесты размером с небольшую машину: что проверяют Струны, Литые, Коллекции и другие, в кусочках, которые каждый помещает в Commodore 64 | 13-59 КБ |
| `C64Demo` | Commodore 64: текст, спрайт и растровые полосы, с объектами, списком и лямбдой за ними | 35 КБ (C64) |
| `Paddles` | Commodore 64: игра в весло и мяч против компьютера, со спрайтами, звуком SID, записями и союзами | 32 КБ (C64) |
| `C64Reu` | Commodore 64: RAM Expansion Unit и часы с прерыванием KERNAL | 23 КБ (C64) |
| `C64RomOut` | Commodore 64: 8 Кб оперативной памяти под КЕРНАЛЬНЫМ ПЗУМом, с печатью, входом и часами, все еще работающими | 25 КБ (C64) |
| `Gpu` | Только GPU (только)`--gpu`): ядра для добавления, Collatz, SAXPY, редукции, умножения матрицы (простые и плиточные, а также на тензорах), гистограммы и поплавковые атомы, каждый из которых проверен против процессора и синхронизирован с простым C# цикл на одном ядре | 182 КБ (англ.)macOS) |
| `Blink` | Только микроконтроллеры: светодиод платы, моргающий C# Обработчик прерываний и проверка того, что занятый обработчик оставляет ссылки на прерванный код в покое | 28 КБ вспышки (пико 2) |

И один проект, построенный с помощью SDK, а не `build.sh`:
[`samples/C64Llm`](samples/C64Llm/README.md)Языковая модель Karpathy 260K на Commodore 64
с расширением RAM, в F#, только целые числа: около минуты токена на 1 МГц.

Размеры для Linux x64. `build.sh` - не включает информацию об отладке, таблицу символов и заголовки разделов и отключает независимый от позиции код, который наполовину уступает большинству программ; `Tiny`, построенный без следа аварии, также оставляет незакрытые столы. `KEEP_SYMBOLS=1 ./build.sh` Все они будут сохранены для GDB или PERF.

Чтобы построить их, клонируйте это хранилище и постройте вилку рядом с ним.
([Построить из репозитория](https://onurgumus.github.io/zero-csharp/how-to/platforms/build-from-the-repository.html)затем:

```bash
./setup.sh            # checks prerequisites; on macOS, builds the container image bflat runs in
./build.sh            # every sample, into bin/
./run.sh Arena        # one of them
./test.sh             # build and check everything
```

[CONTRIBUTING.md](CONTRIBUTING.md) охватывает сборку, тесты и настройку редактора.

<a id="license"></a>
## Лицензия

МТИ (МТ)[`LICENSE`](../LICENSE)), в том числе `zerocore/` и `ZeroCSharp.Sdk` и `ZeroCSharp.Templates` 0core держит код из .NET (MIT) и, в трех тензорных функциях, от AMD (BSD 3-Clause):
[`zerocore/THIRD-PARTY-NOTICES.txt`](../zerocore/THIRD-PARTY-NOTICES.txt). `lib/`AES-GCM портируется из
BearSSL (МИТ): [`lib/THIRD-PARTY-NOTICES.txt`](../lib/THIRD-PARTY-NOTICES.txt)0.0core не был написан в чистой комнате: читать [его чтение](zerocore/README.md) перед отправкой на него коммерческого продукта.

бледный и [вилка](https://github.com/OnurGumus/bflat) AGPL-3.0, и они также являются
`ZeroCSharp.Bflat.*` Пакеты, которые несут его. Они используются как компилятор, и от них ничего не
Каждая программа связывает библиотеку C своей целевой системы, по лицензии этой библиотеки.

<a id="how-can-this-be-mit-if-bflat-is-agpl"></a>
### Как это может быть MIT, если bflat AGPL?

Форк не MIT: он остается AGPL-3.0, и его источник является общедоступным. MIT - это хранилище, которое использует вилку так, как вы используете любой компилятор. AGPL покрывает собственный код компилятора, а не программы, которые он компилирует, если только его код не попадает в них.

В режиме нулевого уровня bflat часть кода будет находиться внутри них: его базовая библиотека, zerolib, является AGPL и подключается к каждой программе. Так что этот проект не использует zerolib. Он приносит свою собственную базовую библиотеку, [`zerocore/`](zerocore/README.md)написаны для этого репозитория из источников MIT (.NET's NativeAOT библиотек) и требований компилятора, и строит с `--stdlib:none` Поэтому Bflat не добавляет собственную библиотеку.

Что же содержит программа, то:

```
your program  ──  your code                       yours
              ──  zerocore, lib/                  MIT (with .NET's MIT notices)
              ──  target runtime (win/, dos/, …)  MIT
              ──  C library and start files       the target system's license
              ──  shcrt.lib (Windows only)        MIT, from bflattened/runtime
```

On LinuxБлестящий с `--stdlib:none` Ничего не добавляет, кроме стартовых файлов системы и библиотеки Си. Windows Он также добавляет `shcrt.lib`, построенный из bflattened/runtime (форк дотнет/runtime, MIT). zerocore сравнивали с zerolib механически; [его чтение](zerocore/README.md#where-the-code-comes-from-and-the-license) Он говорит, как и что совпало.

<a id="can-i-ship-a-closed-source-app-built-with-this"></a>
### Могу ли я отправить приложение с закрытым исходным кодом, созданное с помощью этого?

Да, в программу не входит AGPL или GPL, так что вам никогда не придется публиковать свой источник. То, что вы должны, - это обычная любезность разрешительных лицензий: отправлять свои уведомления с программой, в файл рядом с ней, ее документацию или коробку.

Каждая программа нуждается в нулевом ядре [`LICENSE`](../zerocore/LICENSE) и
[`THIRD-PARTY-NOTICES.txt`](../zerocore/THIRD-PARTY-NOTICES.txt) (.NETMIT-уведомление, и BSD-уведомление AMD, если
Вы используете тензорные функции `SinPi`, `CosPi` или `TanPi`). `lib/` и время выполнения цели под той же лицензией MIT. Кроме того, это зависит от цели:

| Цель | Также в программе | Что ты делаешь |
|---|---|---|
| Linux (по умолчанию) | glibc, динамически связанные (LGPL) и стартовые файлы gcc (исключение библиотеки времени выполнения GCC) | ничего |
| Linux (статический мусл) | Musl и LLVM компилятор-rt | включать [Замечание мусла](../musl/musl-COPYRIGHT.txt) и [лицензия компилятора-rt](../musl/compiler-rt-LICENSE.txt) |
| Windows, macOSiOS, Android | Библиотека системы C | ничего |
| WebAssembly | Wasi-libc (MIT, Apache 2.0, BSD) | включить в свое уведомление |
| UEFI | Математические функции мусла в `efi/libm` (МИТ) | включать [`efi/libm/COPYRIGHT`](../efi/libm/COPYRIGHT) |
| Pico 2, Uno R4 | Пиколибк (BSD-стиль) | включать в себя его уведомления |
| Коммодор 64 | Библиотека C llvm-mos (Apache 2.0 с исключением LLVM) | ничего |
| ДОС | Расширитель HX DOS, необходимый рядом с программой | HX позволяет свободно распространять его с любым приложением |

Библиотеки, которые вы добавляете, сохраняют свои собственные лицензии (лицензия zlib SDL3 ничего не требует в двоичном коде).

Компилятор bflat и `ZeroCSharp.Bflat.*` Пакеты остаются на вашей машине в качестве инструментов, поэтому их AGPL не дойдет до вашей программы.
