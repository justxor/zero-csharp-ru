> Машинный перевод · [Оригинал](../../../../docs/superpowers/plans/2026-11-22-windows-host.md)

<a id="zero-c-sdk-02-windows-host-implementation-plan"></a>
# Zero C# SDK 0.2: Windows Хост-план реализации

> **Для агентских работников:** РЕКУЛИРОВАННЫЙ СУБ-СКИЛЛ: Используйте суперспособности: управляемое с помощью подложных средств развитие (рекомендуется) или суперспособности: выполнение планов для выполнения этой задачи по заданию. Шаги используют флажок ()`- [ ]`) синтаксис для отслеживания.

**Цель:** `dotnet new zero` + `dotnet build` on Windows x64 делают родные программы для win-x64, linux-x64 и linux-arm64, опубликованные в качестве ZeroCSharp 0.2.0 с фреймворком `zero02`.

**Архитектура:** Вилка для бфлэта Windows LLVM 20.1.8 официально представлен `lld.exe` через существующую накладку lld-релиза. `ZeroCSharp.Bflat.win-x64` пакет содержит обрезанную копию, список файлов которой отображается из Linux След x64. SDK учится Windows Хозяин`.exe` имена, отсутствие chmod, аргументы bflat в качестве файла ответа, и CI запускается `sdk/test/run.sh` В Git Bash On `windows-latest`.

**Tech Stack:** Проект MSBuild SDK, bash (Git Bash on) Windows), GitHub Действия, вилка bflat (C#), C (`win/runtime.c`).

**Спектакль:** `docs/superpowers/specs/2026-11-22-windows-host-design.md`

<a id="global-constraints"></a>
## Глобальные ограничения

- Ведущие: Linux x64, Linux Арм64, Windows x64. macOS Сохраняет свою ошибку: "Zero C# Не может создавать собственные программы на macOS В то же время, опираясь на Linux или Windowsили использовать репозиторий build.sh."
- Цели от каждого хоста: linux-x64, linux-arm64, win-x64. Цель по умолчанию принадлежит хосту (win-x64 на хосте). Windows).
- Версия 0.2.0`sdk/version.props`); рамки `zero02`, полученной из версии, как и ранее.
- `lld.exe` LLVM 20.1.8, от `clang+llvm-20.1.8-x86_64-pc-windows-msvc.tar.xz`Импортные товары являются Windows Только DLL системы.
- Каждый пакет bflat называет точный 40-гексовый фикс (AGPL) и остается менее 100 МБ.
- Слияние, пометка и публикация нужны пользователю, а муфте форка - мастеру. Файлы по именам: `docs/llama-plan.md` никогда не совершается.
- Windows поведение доказано только на GitHub's `windows-latest`Красный / зеленый для Windows- только тесты считываются из журналов CI.

<a id="review-focus"></a>
## Обзор Focus

1. A Windows папка профиля пользователя или пакетов с пробелами или символами, не относящимися к ASCII (`C:\Users\Zoë Ann\.nuget\packages`): Налаживает работу. Испытание: `windows_unusual_packages_folder` (Задача 4).
2. Проект с большим количеством исходных файлов с длинными путями (предел 8191 символа cmd.exe): строит работу. Тест: `long_command_line` (Задание 2).
3. Вводимая из PowerShell CMD заканчивает строки в `\r\n`: `In.ReadLine` не возвращает обратно `\r`Тест: `crlf_input` (Задание 6).
4. `dotnet clean` on Windows Пока ничто не держит программу: программа каждой цели удаляется. `targets_side_by_side`который распространяется на Windows (Задание 5).
5. A Linux Программа, построенная на Windows является действительным ELF для своей архитектуры, и та же программа построена на Linux Интерьер: покрытый `cross_targets` и `windows_builds_linux` (Задачи 4 и 5).

---

<a id="task-1-windows-lldexe-in-the-forks-lld-release-and-layout-repo-bflat"></a>
### Задача 1: Windows lld.exe в релизе lld и макете форка (repo: ../bflat)

**Файлы:**
- Изменить: `../bflat/.github/workflows/lld.yml` (добавить) `win-x64` Работа и загрузка `lld-win-x64.tar.gz` in `release`)
- Создать: `../bflat/tools/check-lld-win.sh`
- Изменить: `../bflat/src/bflat/bflat.csproj` (Перенаправлено с `LldRid`/`LldFile` группа и наложение `Exec`, около линий 68-95 и 208-210

**Интерфейсы:**
- Производитель: The Release Asset `lld-win-x64.tar.gz`Держаться `lld.exe` Наверху. `windows-x64` макет `bin/lld.exe` LLVM 20.1.8.

- [ ] **Шаг 1: Напишите `tools/check-lld-win.sh <lld.exe>`.** Не удаётся (выход 1), если `objdump -p` Список только DLLs, соответствующих `^(KERNEL32|ADVAPI32|ntdll|ole32|OLEAUT32|SHELL32|USER32|VERSION|WS2_32|bcrypt|api-ms-win-.*|ucrtbase)\.dll$` (case-insensitive), и строки версии файла содержат `20.1.8`Он выходит из 2, когда объект отсутствует, как `check-lld.sh`.
- [ ] **Шаг 2: Беги против капель MinGW `layouts/windows-x64/bin/lld.exe`.** Ожидаемый: провал. Это нужно Ллд `libwinpthread-1.dll` И это не 20.1.8.
- [ ] **Шаг 3: Добавить `win-x64` работа `lld.yml` on `ubuntu-latest`.** Загружает архив LLVM, выдержки `*/bin/lld.exe`И бежит `tools/check-lld-win.sh`Тогда он упаковывает `lld-win-x64.tar.gz` (`-C dir lld.exe`) и загружает его. `release` загружать `lld-*.tar.gz`.
- [ ] **Шаг 4: Добавить `win-x64` К ЦПЗУ.** Настройка `<LldRid Condition="'$(CompilerHost)' == 'windows-x64'">win-x64</LldRid>`Накладные экстракты `lld.exe` Для этого МПОГ и `lld` Для остальных. `bin/libwinpthread-1.dll` В Windows-x64 только в том случае, если в `bin/` импортировать (проверить) `llvm-objcopy.exe` с обждумом.
- [ ] **Шаг 5: Нажмите на ветку вилки (спросите пользователя, прежде чем нажимать мастер).** The `lld` Рабочий процесс идет по пути изменения. Ожидаемый: релиз имеет `lld-win-x64.tar.gz`, и в журнале шага проверки показаны только системные DLL.
- [ ] **Шаг 6: Создайте макеты локально.** Беги. `dotnet build src/bflat/bflat.csproj -t:BuildLayouts -c:Release` (см. записку памяти об удалении) `obj/Release` Сначала беги. `tools/check-lld-win.sh layouts/windows-x64/bin/lld.exe`Ожидаемый: PASS.
- [ ] **Шаг 7: Совершайте вилку.** Слиться, чтобы освоить после пользовательского ОК.

<a id="task-2-zero02-and-bflats-arguments-as-a-response-file-linux-observable"></a>
### Задача 2: 002 и аргументы bflat в качестве файла ответа (Linux- наблюдаемый

**Файлы:**
- Изменить: `sdk/version.props` (0.2.0), `sdk/ZeroCSharp.Sdk/Sdk/Sdk.targets` (ZeroNativeBuild's `Exec`), `sdk/ZeroCSharp.Sdk/Sdk/Sdk.props:4` (комментарий)
- Изменить: `sdk/test/run.sh` (название устройства с разновидностями версий; новое) `long_command_line` испытание
- Изменить: `docs/get-started/install-with-dotnet.md`, `docs/how-to/create-a-library.md`001 → 002 и примеры NU1202
- Создать: `sdk/test/fixtures/manyfiles/` (проект, чей `Program.cs` вызывает 40 классов, каждый в своем файле под 120-символьным именем каталога; написан тестом, не проверенным в

**Интерфейсы:**
- Производитель: Bflat Runs As `"<bflat>" build @"<obj>/zero-native[.<target>].args"`.Файл args записывается по одному аргументу за строку, котировки хранятся такими, какие они есть сегодня. Повышенные входные данные неизменны.

- [ ] **Шаг 1: Напишите `test_long_command_line`.** Это делает `manyfiles` под `$WORK/` 40 источников, так что аргументы проходят мимо 8191 символов, затем строится. Утверждения: сборка удалась, программа печатает `40`, и логарифмические совпадения `tools/bflat/bflat(\.exe)?" build @`.
- [ ] **Шаг 2: Покажите тест на несоответствие версии на другой платформе.** Изменение `test_version_mismatch` делать `lib/zero01/` (фреймворк другой версии, теперь, когда наша версия 002) и граппе для `zero01`.
- [ ] **Шаг 3: Bump `sdk/version.props` 0.2.0 и проводить оба теста Linux.** Беги! `ZERO_HOSTS=linux-arm64 sdk/test/linux.sh long_command_line version_mismatch`Ожидаемый: `long_command_line` Неудачи в `@` утверждение; `version_mismatch` Проходит.
- [ ] **Шаг 4: Бегите с блатом `@file`.** In `Sdk.targets`, запишите args в файл args по одной строке и пропустите `@"$(ZeroNativeArgsFile)"`Проверьте, как работает система.CommandLine beta4 разделяет строки ответов-файлов: если он разделяется на пространства внутри строки, запишите каждый токен на свою собственную строку и выбросьте цитаты.
- [ ] **Шаг 5: Запустите полный Linux люкс.** Беги! `ZERO_HOSTS=linux-arm64 sdk/test/linux.sh`Ожидаемый: все проходит, с macOS Тест пропущен.
- [ ] **Шаг 6: Обновите документы для 002.** На странице установки и в руководстве библиотеки изменить `zero01` Пути и тексты к `zero02`.Сделать в примере NU1202 надпись "поддержка: 001". Добавить на страницу установки: "Библиотеки, упакованные с 0.1 (`zero01`) необходимо повторно упаковать 0,2".
- [ ] **Шаг 7: Совершайте** `[sdk] 0.2: framework zero02; bflat gets its arguments from a response file`.

<a id="task-3-runsh-portable-to-git-bash"></a>
### Задача 3: run.sh Портативный Git Bash

**Файлы:**
- Изменить: `sdk/test/run.sh` (обнаружение хозяина, помощников по нативной программе, `nuget.config` кормовой путь

**Интерфейсы:**
- Производит, для последующих задач:
  - `HOST_RID`linux-x64, linux-arm64 или win-x64.
  - `can_build <name>`: заменяются `linux_only`; истинно на Linux и Windows.
  - `exe <path-without-ext>`: путь программы для целевой хоста по умолчанию (добавляет) `.exe` on Windows).
  - `is_elf <file> <aarch64|x86-64>` и `is_pe <file>`: Проверка заголовка с `head -c` и `od`Так как у Гит Баша нет `file`.
  - `native_path <path>`: `cygpath -w` on Windows, путь сам в другом месте. Он используется для подачи в `nuget.config`.

- [ ] **Шаг 1: Перепишите обнаружение хоста и добавьте помощников.**
  - Обнаружение хоста: `uname -s` MINGW*/MSYS* означает WindowsДля игры HOST_RID win-x64.
  - Помощники: пять из перечисленных в блоке Интерфейсов.
  - Заменить каждый `file ... | grep ELF` с `is_elf` и каждый `head -c 2 ... MZ` с `is_pe`.
  - Использовать `exe` Где тест выполняет программу по умолчанию.
  - `test_trimmed_layout_builds`, `test_read_only_packages_folder` и `test_host_packages`'s Linux Проверка не проводится WindowsСказать почему.
- [ ] **Шаг 2: Запустите полный пакет Linux И на Mac.** Ожидаемые результаты: те же, что и до изменения (Linux 34+ проход; Mac 11 проход.
- [ ] **Шаг 3: Совершайте** `[sdk/test] run.sh runs under Git Bash`.

<a id="task-4-sdk-on-a-windows-host"></a>
### Задача 4: SDK на a Windows ведущий

**Файлы:**
- Изменить: `sdk/ZeroCSharp.Sdk/Sdk/Sdk.props` (ZeroHostRid), `sdk/ZeroCSharp.Sdk/Sdk/Sdk.targets` (ZeroBflatDir тропинки, состояние Хмода, ZeroCheckNativeHost сообщение RunCommand)
- Изменить: `sdk/test/run.sh` (тесты) `windows_builds_linux`, `windows_unusual_packages_folder`)

**Интерфейсы:**
- Потребители: помощники задачи 3.
- Производит:
  - `ZeroHostRid` is `win-x64` on Windows x64.
  - `ZeroBflatExe` is `$(ZeroBflatDir)bflat.exe` on Windows и `$(ZeroBflatDir)bflat` В другом месте.
  - Чмод `Exec` только тогда, когда `'$(OS)' != 'Windows_NT'`.
  - На другом хосте (например, Windows arm64), ошибка гласит: "Zero C# Не могу сделать нативных программ на этой машине пока; построить на Linux (x64 или arm64) или Windows x64."

- [ ] **Шаг 1: Напишите `test_windows_builds_linux`.** Он работает только на Windows и проскальзывает в другое место. `native` крепление `-p:ZeroTarget=linux-x64` и затем `linux-arm64`Утверждения: `is_elf bin/Debug/$TFM/linux-x64/native x86-64` и `is_elf .../linux-arm64/native aarch64`.
- [ ] **Шаг 2: Напишите `test_windows_unusual_packages_folder`.** Он продолжает Windows и LinuxОн строит `native` с `NUGET_PACKAGES="$WORK/pkgs Zoë Ann"`Утверждение: программа печатает `hi`.
- [ ] **Шаг 3: Реализуйте изменения Sdk.props и Sdk.targets** Перечислен в блоке Интерфейсы.
- [ ] **Шаг 4: Беги Linux люкс.** Беги! `ZERO_HOSTS=linux-arm64 sdk/test/linux.sh`Ожидаемый: все проходит, с Windows- только тесты пропущены.
- [ ] **Шаг 5: Соблюдайте.** Windows RED/GREEN входит в задачу 5, как только CI сможет запустить его.

<a id="task-5-the-win-x64-bflat-package-and-the-windows-ci-job"></a>
### Задача 5: беспроигрышный пакет win-x64 и Windows CI работа

**Файлы:**
- Создать: `sdk/trim-windows-layout.sh <windows-layout> <linux-x64-trimmed> <out>`
- Изменить: `sdk/pack.sh` (Перенаправлено с `win-x64` хост: макет `windows-x64`, обрезанный новым сценарием, штамп контрольной суммы, как для Linux; `ZERO_HOSTS` По умолчанию: «linux-x64 linux-arm64 win-x64»
- Изменить: `sdk/test/run.sh` (`test_host_packages`Для win-x64, проверьте `tools/bflat/bflat.exe` и `tools/bflat/bin/lld.exe`)
- Изменить: `.github/workflows/sdk.yml`:
  - `bflat` Работа: тайники `layouts/windows-x64` тоже;
  - `trim` прибыль a `win-x64` Для этого требуется обрезанный артефакт linux-x64.
  - `pack`- добавляет win-x64;
  - a `test (windows-latest)` работа велась `shell: bash`, с установкой-дотнетом 10.0.x, кормом и `ZERO_NO_PACK=1 sdk/test/run.sh`.

**Интерфейсы:**
- Потребляемые: макет задачи 1, с `bin/lld.exe` 20.1.8; помощники 3-й задачи; SDK-задача 4-й.
- Производит: `sdk/feed/ZeroCSharp.Bflat.win-x64.<version>.nupkg`.

- [ ] **Шаг 1: Напишите карту в `trim-windows-layout.sh`.**
  - Начните с каждого файла в обрезанной копии linux-x64.
  - Высший уровень `lib*.so` становится `<name without lib>.dll`; например, `libclrjit_unix_x64_x64.so` → `clrjit_unix_x64_x64.dll`.
  - `bflat` становится `bflat.exe`и `bin/lld` становится `bin/lld.exe`.
  - Другие пути ()`lib/...`, уведомления) оставаться такими, какие они есть.
  - Копировать каждый картографический файл из Windows Сценарий не работает, если файл не найден.
  - Добавьте каждый верхний уровень `*.dll` это `bflat.exe` импорта`objdump -p`) и это существует в схеме.
- [ ] **Шаг 2: Запустите его локально `../bflat/layouts/windows-x64` С linux-x64 обрезанной копией.** Ожидаемый: около 80 файлов и `du` менее 150 Мб.
- [ ] **Шаг 3: Нажмите на ветку и откройте проект PR.** Новый Windows Задачи 2-5. Ожидаемые на первом пробеге: неудачи. Запишите их в бухгалтерскую книгу; они - это Windows Красный для задач 4 и 5 и вход для задачи 6.
- [ ] **Шаг 4: Исправьте проблемы SDK и скрипта до тех пор, пока не будет найдена Windows Тесты SDK проходят.** `cross_targets`, `windows_builds_linux`, `path_with_spaces`, `dotnet_run`, `publish`, `templates` и `targets_side_by_side` Оставьте любой сбой, вызванный собственным поведением программы, на Задание 6.
- [ ] **Шаг 5: Совершайте** Каждый из них починил то, что починил.

<a id="task-6-windows-programs-behave-on-real-windows"></a>
### Задача 6: Windows Программы ведут себя реально Windows

**Файлы:**
- Модифицировать (как показывает бегун): `lib/In.cs` (`ReadLine`), `win/runtime.c`, `zerocore/native/win-x64.S`Или вилкой.
- Изменить: `sdk/test/run.sh` (тест) `crlf_input`); `test.sh` / `tests/expected` Если образец Windows Проверяется выход.

**Интерфейсы:**
- Производит: `In.ReadLine(Span<char>)` возвращает длину линии без следов `\r`На каждую цель.

- [ ] **Шаг 1: Напишите `test_crlf_input`.** Он работает на каждом хосте, который строит. Он строит шаблонную программу для хоста и запускает `printf 'Ann\r\n' | <program>`Утверждение: результат является точно `What's your name? Hello, Ann!`С новой линией, разрешенной: `\r` допускается только непосредственно перед новой линией, и нет `\r` перед тем, как `!`.
- [ ] **Шаг 2: Запустите его Linux.** Ожидаемый: Неудача (`Hello, Ann\r!`Также видно, что в Windows Работа.
- [ ] **Шаг 3: Сделайте `In.ReadLine` брось одну `\r` Перед линией `\n`.** Это в `lib/In.cs` И это одинаково для каждой цели.
- [ ] **Шаг 4: Бег `crlf_input` и собственный репо `./test.sh` on Linux.** Ожидаемый: PASS. Затем толкайте, и Windows Пропускной лист `crlf_input`.
- [ ] **Шаг 5: Исправьте все остальные Windows- только отказ от Задания 5 выполняется таким же образом:** тест, воспроизводящий его, исправление, бег.
- [ ] **Шаг 6: Совершайте каждое исправление.**

<a id="task-7-docs-then-the-release"></a>
### Задача 7: Док, затем выпуск

**Файлы:**
- Изменить: `docs/get-started/install-with-dotnet.md` (WindowsТе же самые заповеди, PowerShell примеры `echo Ann | .\bin\Debug\zero02\Hello.exe`; список хозяев, `docs/concepts/limits.md`, `README.md`, `docs/get-started/index.md` (капля)Linux «Только для SDK»
- Изменить: `sdk/ZeroCSharp.Sdk/Sdk/Sdk.props` Комментарии (список хостов)

- [ ] **Шаг 1: Редактировать документы.** Беги! `python3 scripts/build-docs.py`Ожидаемый: он строит без ошибок со сломанными ссылками или выдержками.
- [ ] **Шаг 2: Ждите зеленого CI на PR, все рабочие места, включая: WindowsЗатем попросите пользователя объединить и пометить `sdk-v0.2.0`.**
- [ ] **Шаг 3: Добавить `.github/workflows/sdk-smoke.yml`Проверено с этой задачей.**
  - Это `workflow_dispatch` рабочий процесс с входом `version`.
  - Матрица: `ubuntu-24.04`, `ubuntu-24.04-arm`, `windows-latest`.
  - Каждая работа выполняется `dotnet new install ZeroCSharp.Templates::<version>` nuget.org, затем `dotnet new zero -o Hello`, `dotnet build`И проверяет это `echo Ann | <program>` отпечатки `Hello, Ann!`.
  - Также он строит `-p:ZeroTarget=` Для двух других целей.
- [ ] **Шаг 4: После того, как nuget.org перечислит все пять пакетов 0.2.0, отправка `sdk-smoke` с `0.2.0`.** Ожидаемый: зеленый на всех трех бегунах.
