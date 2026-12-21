> Машинный перевод · [Оригинал](../../../docs/concepts/sdk-properties.md)

---
title: SDK properties index: 10
---

<a id="sdk-properties"></a>
# Свойства SDK

Свойства MSBuild a `ZeroCSharp.Sdk` Проект может быть установлен. Установите их в командной строке `-p:`или в файле проекта. `dotnet build -v:n` В нем показаны аргументы Блат на `bflat arguments:` линия.
[Как проект строит](how-a-project-builds.md) Он объясняет, что такое Debug и Release и что такое сборка.

<a id="target"></a>
## Цель

| Собственность | ценности | по умолчанию |
|---|---|---|
| `ZeroTarget` | `linux-x64`, `linux-arm64`, `win-x64`, `win-arm64`, `osx-arm64`, `iossimulator-arm64`, `android-arm64`, `uefi-x64`, `uefi-arm64`, `wasm` (из SDK 0.22.0 on), `c64`, `cx16`, `pico2`, `r4`, `dotnet` ([Цели](targets.md)) | Строительная машина |
| `ZeroTargets` | Некоторые из них построены одним `dotnet build` ([Построение для нескольких целей](../how-to/platforms/build-for-several-targets.md)) | ни одного |
| `ZeroWasmModule` | `page`: a `wasm` модуль, который остается загруженным на веб-странице ([Создавайте веб-компоненты](../how-to/web/make-web-components.md)); от SDK 0.22.0 on | Программа WASI |
| `ZeroWasmDebug` | `true` - сохраняет местоположение источника DWARF в модуле для [отладка браузера](../how-to/web/build-for-webassembly.md#debug-a-page-in-vs-code) (SDK 0.26.0 или более поздний) | `false` |
| `ZeroGpu` | `Metal` (с) `osx-arm64`) или `Cuda` (с) `linux-x64` or `linux-arm64`Экспериментальный: программа `[RuntimeExport]` Ядра также компилируются для GPU ([Запуск кода на GPU](../how-to/speed/run-code-on-the-gpu.md)) | ни одного |
| `ZeroIosMinimum` | Старейшая iOS-версия `iossimulator-arm64` Программа начинается с | `17.0` |
| `ZeroIosSimulator` | тренажер `dotnet run` бежит `iossimulator-arm64` программа в названии (`iPhone 16`) или UDID | Загрузка одного, а другой первого iPhone |
| `ZeroAdb` | реквизит `dotnet run` бежит `android-arm64` Программа через | `ANDROID_HOME`S, Android Studios, другие `adb` on `PATH` |
| `ZeroRun` | `board`: `dotnet run` бежит `pico2` Реальный Pico 2 (фильм)[Строится для микроконтроллеров](../how-to/platforms/build-for-microcontrollers.md#with-dotnet-build)) | `qemu` |
| `NativeLib` | `Shared`с `OutputType` `Library`Родная библиотека в `native/` Вместо библиотеки с нулевым числом[Построить родную библиотеку](../how-to/libraries/build-a-native-library.md)) | ни одного |

Собственные свойства C64 и X16`ZeroC64ShadowStack`, `ZeroC64StackReserve`,
`ZeroC64FastMultiply`, `ZeroCx16Heap`) находятся в [Вместимость 50 КБ](../how-to/retro/fit-in-50-kb.md) и
[Постройка для Commander X16](../how-to/retro/build-for-cx16.md).

<a id="code-and-size"></a>
## Код и размер

| Собственность | ценности | по умолчанию |
|---|---|---|
| `ZeroOptimizeFor` | `None` (Блат) `-O0`), `Speed`или `Size` (Блат) `-Os`) | `None` в Дебаге, `Speed` иначе; `wasm`, `c64`, `cx16`, `pico2` и `r4` Оптимизированы в любом случае |
| `ZeroReflection` | `None`, `Automatic` or `Full` для C# и F# Исполняемые. [Используйте отражение в нулевом режиме](../how-to/libraries/use-reflection.md) Объясняет выбор типа и размер затрат. Экспериментальный с SDK 0.27.0. | `None` |
| `ZeroInstructionSet` | Перейти в Bflat как `-m`, e.g. `x86-64-v3` or `dotprod` ([Используйте SIMD](../how-to/speed/use-simd.md)) | ни одного |
| `ZeroStripSymbols` | `true`- нет информации о отладке и нет таблицы символов, около половины Linux or macOS программа; а Linux Программа также оставляет заголовки разделов (около 2,5 Кб), которые требуются для инструментов, которые меняют программу после ее создания (patchelf, objcopy, strip), и ее таблицы разветвления (см. `ZeroUnwindTables`); `false` Держите их все, для отладчика или этих инструментов. | `false` в Дебаге, `true` иначе |
| `ZeroUnwindTables` | Linux программы с `ZeroStripSymbols`: `false` - не включает таблицы раскрутки (от 15 до 20% программы), которые считывают только следы аварии; `true` Незащищенные, они не замечаются, если только `StackTraceSupport` is `true` или программа связывает библиотеку C (`ZeroLinkLibrary`), чей код C++ может нуждаться в собственном | незавершенный |
| `ZeroIdeographOrders` | `false`Оставьте в стороне собственные китайские, японские и корейские идеографы (пиньин, штрихи, японский, ханджа), около 300 КБ программы, которая сравнивается с этими культурами; они затем сортируют идеографы радикальными и штрихами, как это делают другие культуры.[Струны](strings.md)) | `true` |

<a id="c-libraries"></a>
## Библиотеки C

| Собственность | ценности | по умолчанию |
|---|---|---|
| `ZeroDllImports` | библиотек, которые `[DllImport]`s связаны при соединении, кроме `libc` и `libm.so.6`которые всегда являются | ни одного |
| `ZeroLibraryPath` | папки, разделенные `;`Сначала искали библиотеки C `ZeroLinkLibrary` имена | ни одного |

`ZeroLinkLibrary`, `ZeroNativeInput` и `ZeroNativeSource` Это предметы, а не свойства:
[Библиотеки C Call C](../how-to/platforms/call-c-libraries.md) и
[Написать C и сборку](../how-to/libraries/write-c-and-assembly.md).

<a id="checks-and-reports"></a>
## Проверки и отчеты

Строить байк (что это такое) `dotnet build` и `dotnet run` Включает больше проверок, чем выпускной, на цели, где они достаточно дешевы.

| Собственность | ценности | по умолчанию |
|---|---|---|
| `ZeroDebugChecks` | `true`: `Arena.DebugChecks` на первой арене программы ([Поймать ошибки арены](../how-to/memory/catch-arena-mistakes.md)) | `true` В Debug for Linux, macOS, Windows, симулятор iOS, Android и .NET, `false` иначе |
| `ZeroGuardPages` | `true`: `Arena.PageProtection` устанавливать `UseAfterFree` Первая арена программы | `true` В Debug for Linux, macOS, Windows и симулятор iOS, кроме нативных библиотек; `false` иначе |
| `ZeroLeakReport` | `true`когда `Main` возвраты, стандартные списки ошибок арены никогда не уничтожаются, объекты никогда не удаляются и `NativeMemory` блоки, которые никогда не освобождаются, изготовленные более одного раза из одного и того же места ([Найти утечки](../how-to/memory/find-memory-leaks.md#read-the-exit-report)) | `true` В окне для Arm64 Linux, macOS, симулятор iOS и Android; `false` иначе |
| `ZeroAllocationReport` | `true`Когда программа заканчивается, стандартная ошибка ранжирует места, где `new` никогда не освобождался ([Найти, где находятся области](../how-to/memory/find-memory-leaks.md#objects-that-pile-up-on-the-heap)) | `false` |
| `StackTraceSupport` | `true`: программа, которая останавливается на ошибке, печатает, под почему, строку адресов, говорящую, где это было, и сборка пишет карту линкера рядом с ней, которая `dotnet run` и `ZeroNameTrace` Назовите их по имени (от)[Отладить программу](../how-to/errors/debug-a-program.md)около 1,4 Кб на Linux600 байт на macOS | `true` в Дебаге, `false` иначе |
| `ZeroTraceNames` | `false`: `dotnet run` запускает программу напрямую, не называя методов ее отслеживания; | `true` |
| `ZeroHandlersCheck` | `false`- без предупреждения ZERO027 для обработчика прерываний или `[NoAlloc]` or `[NoLock]` метод, который выделяет или ожидает ([Убедитесь, что метод никогда не выделяет и не ждет](../how-to/memory/check-a-method-never-allocates.md)); от SDK 0.22.0 on | `true` |
