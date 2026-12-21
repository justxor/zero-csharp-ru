> Машинный перевод · [Оригинал](../../../../docs/how-to/platforms/build-for-several-targets.md)

---
title: Build for several targets index: 1
---

<a id="build-for-several-targets"></a>
# Построение для нескольких целей

Один проект можно построить для Linux, WindowsКоммодор 64 и .NETНо `-p:ZeroTarget` Выберите одну цель на `dotnet build`Создание всех этих команд означает одну команду на цель, а библиотека предназначена для нулевых программ и программ. .NET Программам нужны два пакета, или пакет, собранный вручную.

`ZeroTargets` В нем перечислены цели проекта, и одна из них `dotnet build` Делает их все:

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroTargets>linux-x64;win-x64;c64;dotnet</ZeroTargets>
  </PropertyGroup>
</Project>
```

```bash
dotnet build
bin/Debug/zero03/linux-x64/MyApp
bin/Debug/zero03/win-x64/MyApp.exe
bin/Debug/zero03/c64/MyApp.prg
dotnet bin/Debug/net11.0/MyApp.dll
```

Любой [цель](../../concepts/targets.md) хост-билдинг может быть в списке, и `dotnet` is
[тот .NET цель](build-for-dotnet.md).

<a id="one-compile-for-the-native-targets"></a>
## Один компилятор для нативных целей

Нативные цели отличаются только на последнем этапе, где IL становится программой для одной машины.Код перед ним — один и тот же IL для всех, поэтому сборка компилирует его один раз и запускает только нативный шаг для каждой цели. `dotnet` отличается: он составляется против .NETбиблиотек, как своего собственного`net11.0`), рядом с нулем (`zero03`):

```text
                         dotnet build
                        /            \
          zero03 (compiled once)     net11.0 (ZERO_DOTNET)
           /        |        \              |
   linux-x64     win-x64     c64        .NET program
   native step   native step native step
```

Так что у нативной цели нет `#if` код только один из них должен бежать идет за проверкой, которую родной шаг решает для своей цели, такой как классы SIMD [`IsSupported`](../speed/use-simd.md) or `Mos6502.IsSupported` На C64, а код, который не используется, не включен в программу. `#if ZERO_DOTNET` работает, потому что .NET Для этого нужно построить собственный проект. `#if` Каждая нативная цель строит их по одному за раз, каждый со своим собственным.
`DefineConstants`.

<a id="sharing-code-with-a-plain-net-project"></a>
## Обмен кодом с простым .NET проект

Файл также может быть составлен проектом, который не использует этот SDK, например, .NET библиотека на
`Microsoft.NET.Sdk`Код, написанный для нулевого режима, может не компилироваться там: арены и `Catch.Run` есть
Либс, не .NETКаждая сборка с этим SDK определяет `ZERO`и тот .NET Целевой добавляет
`ZERO_DOTNET`Таким образом, каждое здание можно разделить:

```text
  build                              defines            test
  ---------------------------------  -----------------  ------------------------
  Microsoft.NET.Sdk, no zero SDK     (nothing)          #if !ZERO
  ZeroCSharp.Sdk, a native target    ZERO               #if ZERO && !ZERO_DOTNET
  ZeroCSharp.Sdk, ZeroTarget=dotnet  ZERO, ZERO_DOTNET  #if ZERO_DOTNET
```

`ZERO` - говорит, что файл построен с помощью SDK, который всегда приносит lib. .NET Проект может
Также используйте пакет, который зависит от `ZeroCSharp.Dotnet` (Библиотека нулевая) `net11.0` строит, но не получает `ZERO`Он определяет себя, если его код нуждается в lib. C# и F# Оба получают символы.

<a id="one-target-at-a-time"></a>
## Одна цель за один раз

A `ZeroTarget` в командной строке или в `Directory.Build.props`Построение этой цели из списка. `dotnet run` и `dotnet publish` Для этого нужно взять одну цель (ошибка ZERO018):

```bash
dotnet build -p:ZeroTarget=c64
dotnet run -p:ZeroTarget=linux-x64
dotnet run -p:ZeroTarget=dotnet
dotnet publish -p:ZeroTarget=win-x64
```

`dotnet clean` Удалить программу каждой цели.

<a id="a-library-for-zero-and-net"></a>
## Библиотека для нулевых и .NET

У библиотеки нет нативного шага: в ее пакете есть IL, который каждая программа компилирует в себя. Для библиотеки важно, для нулевых программ ли это, .NET программы или и то, и другое.
`TargetFrameworks`Как и в любом .NET Проект с нулевой структурой и .NET's:

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Library</OutputType>
    <TargetFrameworks>$(ZeroFramework);net11.0</TargetFrameworks>
  </PropertyGroup>
</Project>
```

(Проектные наборы `ZeroTargets` or `TargetFrameworks`Не оба. `dotnet pack` Затем делает один
пакет с `lib/zero03/` для нулевых программ, для каждой цели и `lib/net11.0/` для .NET программы, в которых указан пакет `lib/` для .NET Это необходимо (`ZeroCSharp.Dotnet`или
`ZeroCSharp.Dotnet.Net` с `ZeroDotnetTypes=Net`). NuGet Каждый проект дает
папка для ее фреймворка: программа с нулевым значением, программа, построенная с использованием `ZeroTargets` (каждая половина своей) и равнина .NET Проект, который не использует нулевой SDK, может все установить.

The .NET половина из них [тот .NET Правила целевой аудитории для библиотек](build-for-dotnet.md#libraries): F# Библиотека работает в обоих режимах, а также C# Библиотека нуждается в `ZeroDotnetTypes=Net`.

<a id="frameworks-the-sdk-takes"></a>
## Рамки, которые принимает SDK

`TargetFrameworks` В нулевом проекте может быть назван `zero03` и .NET 11 или более. Что-нибудь еще, такое
as `net8.0` (`lib/` для .NET потребности .NET 11) или `netstandard2.0`, останавливает сборку с помощью ZERO001.
`TargetFramework` or `TargetFrameworks` в хранилище `Directory.Build.props`предназначенный для его
другой .NET Проекты не меняют нулевой проект: он остается нулевым проектом, как и раньше.
