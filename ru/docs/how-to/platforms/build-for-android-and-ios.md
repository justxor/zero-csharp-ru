> Машинный перевод · [Оригинал](../../../../docs/how-to/platforms/build-for-android-and-ios.md)

---
title: Build for Android and the iOS simulator index: 7
---

<a id="build-for-android-and-the-ios-simulator"></a>
# Создайте для Android и симулятора iOS

On .NET, a C# Программа для телефона - это приложение MAUI: APK или IPA с окном, временем выполнения и приложением вокруг вашего кода. Программа с нулевым значением для Android или iOS - это что-то меньшее: **программа командной строки**, вид `adb shell` На Android работает тестовый бегун, или он начинается в симуляторе iOS. Здесь нет APK, IPA, окна и магазина приложений. То, что вы получаете, - это способ запуска и тестирования того же самого. C# на собственных библиотеках Android и iOS, в несколько килобайт.

| | Android | iOS симулятор |
|---|---|---|
| `ZeroTarget` | `android-arm64` | `iossimulator-arm64` |
| строить на | Linux, Windows x64, Apple Silicon Macs | то же самое |
| Бежит дальше | телефон или эмулятор, через adb | Симулятор на Apple Silicon Mac с Xcode |
| Настоящее устройство | телефоны с отладкой USB | Нет: только подписанное приложение работает на iPhone |

<a id="android"></a>
## Android

An `android-arm64` Программа построена на любой машине, как Linux Один из них: bflat связывает его с библиотекой Android C, Bionic, которую несет пакет bflat, поэтому Android NDK не нужен. Он позиционно-независим, как требует Android, и выровнен для 16 страниц KB новых телефонов.

```bash
dotnet build -p:ZeroTarget=android-arm64       # bin/Debug/zero03/android-arm64/Hello
dotnet run -p:ZeroTarget=android-arm64 -- some arguments
```

`dotnet run` копирует программу на `/data/local/tmp/zero` на телефоне (с отладкой USB) или
Эмулятор, который находит adb, где adb может запускать программы, и запускает его там. Его аргументы, стандартный вход и выход и код выхода проходят через. Программа запускается в этой папке на устройстве, поэтому относительный путь именует файл там, а не в проекте.

Адб приходит из `ANDROID_HOME`или папка Android Studio устанавливает его в, или `PATH`;
`ZeroAdb` Имена других, и собственные имена `ANDROID_SERIAL` выбрать одно из нескольких устройств. Без рекламы или
устройство, `dotnet run` Сказал, что пропало. Windows, `dotnet run` Он приводит аргумент с пространством в нем как два.

<a id="the-ios-simulator"></a>
## Симулятор iOS

An `iossimulator-arm64` Программа построена так же, как и macOS Первая, на любой машине: iOS запускает один и тот же код arm64, и lld пакета связывает его со списком функций C, которые именуют обе системы. На Apple Silicon Mac с платформой iOS Xcode, `dotnet run` запускает его в симуляторе, который загружен, или в первом симуляторе iPhone, который он загрузит, через `xcrun simctl spawn`:

```bash
dotnet build -p:ZeroTarget=iossimulator-arm64  # bin/Debug/zero03/iossimulator-arm64/Hello
dotnet run -p:ZeroTarget=iossimulator-arm64 -- some arguments
```

Программа начинается в папке проекта, как и в случае с другими целями, получает свои аргументы, а ее выходной код — это `dotnet run`'s. `ZeroIosSimulator` Выберите симулятор по имени (`iPhone 16`или UDID, и
`ZeroIosMinimum` Старейшая iOS начинается по умолчанию (17.0).

Программа-симулятор — это процесс Mac с библиотекой iOS C: прохождение там показывает, что код работает на iOS, а не на iPhone, где работает только подписанное приложение, внутри собственной папки, со стеком объемом 1 МБ на главной нити.

<a id="what-neither-has"></a>
## Что ни у кого нет

- **Нет приложения, окна или прикосновения.** Программа читает стандартный вход и записывает стандартный выход.
  Окно, смотрите [Создайте игровое окно](make-a-game-window.md), которая охватывает десктопы.
- **Только программы.** Нет родных библиотек ()`NativeLib=Shared`) и нет `ZeroGpu`.

<a id="in-this-repository"></a>
## В этом репозитории

`./build.sh --android` и `./build.sh --ios` Собрать образцы и `./run.sh` Проводит их:

```bash
./build.sh --android Core     # bin/android/Core
./run.sh --android Core       # on the connected phone or emulator
./build.sh --ios Core         # bin/ios/Core, on a Mac
./run.sh --ios Core           # in the booted simulator, or the first iPhone
```

без подключенного устройства, `./run.sh --android` Запущено первое виртуальное устройство Android Studio
(`ANDROID_AVD` - выбивает другой, без окна. `ANDROID_RUN=container`Программы, которые работают в
рука 64 Linux Вместо этого контейнер с загрузчиком Android и библиотекой C `android/sysroot/`Вот как CI запускает их без эмулятора. `ios/launch.c`, небольшая программа-симулятор, переходит в каталог вызывающего абонента и затем становится программой, поскольку `simctl spawn` Запуск программ в другом месте и симулятор не имеет оболочки. `IOS_SIMULATOR` Выберите симулятор. `./test.sh --android` и
`./test.sh --ios` Проверь каждый образец.

См. также: [Цели](../../concepts/targets.md#android).
