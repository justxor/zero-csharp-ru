> Машинный перевод · [Оригинал](../../../../docs/how-to/platforms/build-from-the-repository.md)

---
title: Build from the repository index: 9
---

<a id="build-from-the-repository"></a>
# Построить из репозитория

Большинство программ требуют только .NET SDK: [Ваша первая программа](../../get-started/install-with-dotnet.md) Эта страница создает клона [хранилище](../../concepts/glossary.md#the-repository) Для создания программ с собственными скриптами. Нужно только для создания DOS или RISC-V, или для работы над самой нулевой четкостью.

Установка имеет четыре шага:

```text
 1. clone the repository      the library, the samples, the scripts
 2. build the bflat fork      the compiler, in ../bflat next to it
 3. install the prerequisites Docker on macOS, binutils on Linux
 4. ./setup.sh, then Hello    checks it all and builds a first program
```

Компилятор - это только компилятор. Библиотеки, которые используют ваши программы, собраны из источника в хранилище.

<a id="1-clone-the-repository"></a>
## 1. Клонировать репозиторий

```bash
git clone https://github.com/OnurGumus/zero-csharp.git
cd zero-csharp
```

<a id="2-build-the-bflat-fork"></a>
## 2. Постройте вилку Bflat

Программы нуждаются [OnurGumus/flat](https://github.com/OnurGumus/bflat)ветвь `master`, вилкой из [бледный](../../concepts/glossary.md#bflat) Вверх по течению не будет:
[Чем отличается форк](#how-the-fork-differs) Сказал почему.

Вилка еще не выпущена для загрузки, поэтому вы создаете ее:

1. Сделай GitHub слияние с **только** тот `read:packages` Упаковки Bflat живут на
   GitHub Пакеты, которые в них нуждаются.
2. Спасти токен в `~/.config/bflat/packages-token`.
3. Построить в x64 .NET 10 контейнеров, рядом с хранилищем:

```bash
git clone https://github.com/OnurGumus/bflat.git ../bflat
cd ../bflat
docker run --rm --platform linux/amd64 -v "$PWD:/src" -w /src \
  -v ~/.config/bflat/packages-token:/run/token:ro \
  mcr.microsoft.com/dotnet/sdk:10.0 bash -c \
  'BFLAT_PACKAGES_TOKEN=$(cat /run/token) dotnet build src/bflat/bflat.csproj -t:BuildLayouts -c Release'
```

Файл токена монтируется только для чтения, поэтому токен никогда не появляется в командной строке. На сборку уходит около 15 минут под эмуляцию и производится:

```text
../bflat/layouts/
  linux-glibc-x64/     linux-glibc-arm64/
  windows-x64/         windows-arm64/
```

`build.sh` Ищите компилятор в `../bflat/layouts/linux-glibc-<arch>`Если вы положите
Вилка в другом месте, набор `BFLAT_DIR`.

<a id="3-install-the-prerequisites"></a>
## 3. Установите предпосылки

| строить на | Тебе нужно |
|---|---|
| macOS | Докер. Блэт - это Linux Программа, поэтому она работает в Linux Контейнер собственной архитектуры Mac (нативный для Apple Silicon), а также программ, которые он создает. `./build.sh --mac`Для создания программ, работающих на самом Mac, также необходим Xcode или его инструменты командной строки. |
| Linux | сборщик (сборщик)`as`, из бинутилов) для сборки нулькора: `sudo apt install binutils`.. линкеру Бфлата больше ничего не нужно. |
| Windows | Пока не поддерживается: `setup.ps1` и `build.ps1` Они существуют, но не проверены. Windows Программы из Linux or macOS с `./build.sh --win` (см. [Цели](../../concepts/targets.md)), который также нуждается в clang (Xcode's on macOS). |

<a id="4-check-the-setup-and-build-hello"></a>
## 4. Проверьте настройки и создайте Hello

Позволь `setup.sh` Проверьте предпосылки. macOS Также создается образ контейнера:

```bash
./setup.sh
```

Затем из корня репозитория:

```bash
./build.sh Hello
./run.sh Hello
```

```text
Hello from zero-mode!
```

Проверьте эту строку, прежде чем добавлять свой собственный образец.

Следующий, [Построить викторину](../../tutorial/index.md) использование образцов в репозитории.

<a id="targets-that-need-more-tools"></a>
## Цели, которым нужно больше инструментов

Некоторые цели нуждаются в собственных инструментах, которые `setup.sh` скачать:

| Цель | Командование | Страница |
|---|---|---|
| WebAssembly | `./setup.sh --wasm` | [WebAssembly](../web/build-for-webassembly.md) |
| ДОС | `./setup.sh --dos` | [ДОС](../retro/build-for-dos.md) |
| Коммодор 64 | `./setup.sh --c64` | [Построено для Commodore 64](../retro/build-for-c64.md) |
| микроконтроллеры | `./setup.sh --arm` | [Строится для микроконтроллеров](build-for-microcontrollers.md) |

Остальные цели находятся в [Цели](../../concepts/targets.md).

<a id="adding-a-program-of-your-own"></a>
## Добавление собственной программы

В своем проекте, любой `.cs` Файл рядом с Файлом `.csproj` является частью программы, как
.NETВ хранилище, `build.sh` и `test.sh` Используйте и проверяйте образцы, которые они перечисляют.
В обоих списках появляется новый образец, на выходе которого он должен напечатать
`tests/expected/<Sample>.txt`.
[CONTRIBUTING.md](https://github.com/OnurGumus/zero-csharp/blob/master/CONTRIBUTING.md#tests)
Он рассказывает, как тест проверяет его.

<a id="details"></a>
## Подробности

<a id="how-the-fork-differs"></a>
### Чем отличается форк

Вилка отличается от верхнего bflat тем, от чего зависит хранилище:

- Составляет C# 15 и может включать обновленные правила безопасности памяти.
- Он связывает SIMD-собственники.
- Он рассматривает наборы инструкций за пределами базового уровня как доступные только тогда, когда они даны с помощью
  `-m`.

<a id="old-layouts"></a>
### Старые макеты

Складки, построенные до того, как вилка перешла на LLVM 20's lld, на 2026-11-21, необходимо
`libtinfo.so.5` on LinuxВместо этого их восстанавливают.
