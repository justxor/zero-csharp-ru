> Машинный перевод · [Оригинал](../../../../docs/how-to/platforms/build-for-another-target.md)

---
title: Build for another target index: 0
---

<a id="build-for-another-target"></a>
# Постройте для другой цели

Ты разрабатываешь на Mac, и коллега должен бежать. `Hello` на Windows x64 компьютер. Отправка исполняемого файла Mac не сработает. Вы можете сохранить источник и создать Windows Исполняемый из того же проекта.

The **ведущий** Это то, где ты строишь. **цель** где будет работать результат. В этом примере хост - это ваш Mac, а цель - это `win-x64`Первая команда ниже производит `Hello.exe`Отправьте этот файл своему коллеге и протестируйте его на машине назначения.

В папке проекта назовите цель в командной строке. Каждая цель, которую вы называете, получает свою папку под `bin/Debug/zero03/`Так что программы для нескольких целей сидят бок о бок.
`wasm` и `c64` Скачайте строки инструментов на их первой сборке, а на Mac им нужен Docker
бегать[ниже](#targets-that-download-tools)):

```bash
dotnet build -p:ZeroTarget=win-x64        # bin/Debug/zero03/win-x64/Hello.exe
dotnet build -p:ZeroTarget=wasm           # bin/Debug/zero03/wasm/Hello.wasm
dotnet build -p:ZeroTarget=linux-arm64    # bin/Debug/zero03/linux-arm64/Hello
dotnet build -p:ZeroTarget=osx-arm64      # bin/Debug/zero03/osx-arm64/Hello
dotnet build -p:ZeroTarget=uefi-x64       # bin/Debug/zero03/uefi-x64/Hello.efi
dotnet build -p:ZeroTarget=c64            # bin/Debug/zero03/c64/Hello.prg
```

Строка, которая не называет цели для вашей собственной машины и входит в `bin/Debug/zero03/`Назовите свою собственную машину (`-p:ZeroTarget=linux-x64` on Linux x64) помещает его в папку, как и остальные. `dotnet` Цель — исключение: она делает обыденным .NET программа, в
`bin/Debug/net11.0/`Построить несколько целей с одной командой, см.
[Построение для нескольких целей](build-for-several-targets.md).

Вы можете строить на Linux (x64 или arm64), Windows x64 и Mac с Apple Silicon. Каждый из них строит для каждой цели в таблице ниже, за двумя исключениями: Linux Arm64 не может быть построена
`c64` or `cx16`потому что у llvm-mos нет для этого никакого основания, и `dotnet` строится только на Linux и
macOSС этим .NET SDK 11.0.100 или новее.

| `ZeroTarget` | Делает | Больше |
|---|---|---|
| `linux-x64`, `linux-arm64` | a Linux Программа, использующая Glibc системы | [Цели](../../concepts/targets.md#native-linux) |
| `linux-musl-x64`, `linux-musl-arm64` | статический Linux Программа для альпийской, скретч- или глибк-системы | [статический Linux](#build-a-static-linux-program) |
| `osx-arm64` | a macOS Программа для Apple Silicon macOS 12 или новее; для его создания не требуется Mac или Xcode | [Цели](../../concepts/targets.md#macos-on-apple-silicon) |
| `win-x64`, `win-arm64` | a Windows программа | [Цели](../../concepts/targets.md#windows-x64-and-arm64) |
| `iossimulator-arm64`, `android-arm64` | программа командной строки для симулятора iOS или Android | [Создайте для Android и симулятора iOS](build-for-android-and-ios.md) |
| `uefi-x64`, `uefi-arm64` | программа, с которой начинается прошивка машины, без операционной системы | [Строить для UEFI](build-for-uefi.md) |
| `wasm` | a WebAssembly модуль, для [Вази](../../concepts/glossary.md#wasi) , как и в случае с , или с `ZeroWasmModule=page`Для веб-страницы | [Строить для WebAssembly](../web/build-for-webassembly.md) |
| `c64`, `cx16` | Программа для Commodore 64, или Commander X16 (сохраняется в сообществе) | [Построено для Commodore 64](../retro/build-for-c64.md), [Постройка для Commander X16](../retro/build-for-cx16.md) |
| `pico2`, `r4` | программа для Raspberry Pi Pico 2 (в QEMU или на реальной доске) или Arduino Uno R4 (только в QEMU); `dotnet run` Запускает его в QEMU, эмуляторе, который вы устанавливаете самостоятельно. | [Строится для микроконтроллеров](build-for-microcontrollers.md) |
| `dotnet` | Обычный .NET Программа, управляемая .NETвремя выполнения | [Строить для .NET](build-for-dotnet.md) |

- Выберите цель с `ZeroTarget` (или несколько с `ZeroTargets`SDK отказывается .NET's
  В общем, `-r` or `RuntimeIdentifier`с ошибкой `ZERO030`.
- DOS и RISC-V не могут быть созданы с помощью `dotnet build`:
  [Создавать программы DOS из репозитория](build-from-the-repository.md)RISC-V как
  [Строится для микроконтроллеров](build-for-microcontrollers.md#risc-v) шоу.
- Ядра GPU построены с другим свойством, `ZeroGpu`
  ([Запуск кода на GPU](../speed/run-code-on-the-gpu.md)).

[Цели](../../concepts/targets.md) Сравнение целей: что работает на каждом и как каждый
Один из них тестируется.

<a id="build-a-static-linux-program"></a>
## Постройте статический Linux программа

Используйте цели музла, когда в пункте назначения нет библиотеки C или используется Alpine. SDK включает музл 1.2.5 и LLVM компилятор-rt для каждой архитектуры. C# и F#.

```bash
dotnet build -c Release -p:ZeroTarget=linux-musl-x64
dotnet build -c Release -p:ZeroTarget=linux-musl-arm64
```

Копировать исполняемый от `bin/Release/zero03/linux-musl-x64/` or
`bin/Release/zero03/linux-musl-arm64/`Например, Dockerfile для
x64 сборка из `Hello` Они могут содержать только эти линии.

```dockerfile
FROM scratch
COPY bin/Release/zero03/linux-musl-x64/Hello /Hello
ENTRYPOINT ["/Hello"]
```

Программа не нуждается в динамическом загрузчике. Поставляйте любые файлы данных, которые использует ваша программа, такие как сертификаты CA для HTTPS. На руке 64 ядро должно использовать 4 страницы KB. На x64 у музла нет `backtrace`, поэтому сообщения о сбоях не имеют кадров стека. Arm64 использует свой собственный ходок стека.

Чтобы использовать свой собственный музл, точка `ZeroMuslDir` в библиотеке, должна содержать `crt1.o`, `crti.o`, `libc.a` и `crtn.o` Для ЦП цели. Относительный путь начинается в директории проекта. SDK по-прежнему обеспечивает время выполнения компилятора. Для проекта, который строит обе архитектуры, используйте каталог для цели.

```xml
<PropertyGroup>
  <ZeroTargets>linux-musl-x64;linux-musl-arm64</ZeroTargets>
  <ZeroMuslDir>vendor/$(ZeroTarget)/lib</ZeroMuslDir>
</PropertyGroup>
```

Для других библиотек, дайте [`ZeroLinkLibrary`](call-c-libraries.md) статический `.a` Архив, созданный для мусла или набора `ZeroLibraryPath` в папку, содержащую `lib<name>.a`Эти цели строят только исполняемые файлы.
`NativeLib=Shared` Динамические связи не поддерживаются.

Пакет SDK включает в себя `musl-COPYRIGHT.txt` и `compiler-rt-LICENSE.txt`Сохраняйте уведомления с вашим распределением.

<a id="targets-that-download-tools"></a>
## Цели, которые загружают инструменты

Большинство целей требуют только [бледный](../../concepts/glossary.md#bflat), компилятор SDK загружается на вашу первую сборку. `wasm`, `c64`, `cx16`, `pico2` и `r4` Нужны еще два инструмента. Второй компилятор, который все пять разделяют.
[NativeAOT- LLVM](../../concepts/glossary.md#nativeaot-llvm-and-the-bitcode-targets)повороты
Программа превращается в бит-код LLVM, а C-инструментальная цепочка для этой машины превращает бит-код в программу: WASI SDK (компилятор C и библиотека C для WASI) для `wasm`, [llvm-mos](https://llvm-mos.org/) для
`c64` и `cx16`и [Arm Toolchain для встроенных](https://github.com/arm/arm-toolchain) для
`pico2` и `r4`- Бегите по кругу. `wasm` Программа с `dotnet run` Также скачать игру Wasmtime.

Первая сборка для такой цели загружает необходимые инструменты из экспериментального приложения Microsoft.
.NET упаковочный кормNativeAOT-LLVM) и собственные релизы других инструментов. Это примерно 140 Мб.
(`c64` on Linux) до примерно 700 МБ (`wasm`, `pico2` or `r4` on Windows), и еще раз распакованы.
Каждый инструмент проверяется на хэш-названия SDK. Инструменты заходят в кэш, который разделяет каждый проект, и обновление SDK, которое закрепляет более новую версию инструмента, загружает его рядом со старой, которая остается, пока вы не удалите его:

| Система | Кашечная папка |
|---|---|
| любой | папка в `ZERO_TOOLS_CACHE`Когда устанавливается |
| Linux, macOS | иначе `$XDG_CACHE_HOME/zerocsharp/tools` когда `XDG_CACHE_HOME` установлен, другой `~/.cache/zerocsharp/tools` |
| Windows | иначе `%LOCALAPPDATA%\ZeroCSharp\tools` |

**На Mac должен работать Docker.** Microsoft не публикует NativeAOTLVM для Apple
Кремний, так что сборка запускает его Linux В контейнере, и для `pico2` и `r4` И инструментарий для рук. В первый раз Докер тоже тянет за собой `ubuntu:24.04` изображение, которое они запускают, по его тегу, без проверки хэша. Docker Desktop работает, и так же делают бесплатные альтернативы, такие как
[Колима](https://github.com/abiosoft/colima) (`brew install colima docker`Тогда
`colima start`) или Подман с а `docker` Ссылка. Проект, NuGet пакетный кэш и
Кэш инструментов должен быть в папках, которые может установить контейнер.
