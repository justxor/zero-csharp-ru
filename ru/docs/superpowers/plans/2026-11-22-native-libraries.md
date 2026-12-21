> Машинный перевод · [Оригинал](../../../../docs/superpowers/plans/2026-11-22-native-libraries.md)

<a id="native-libraries-implementation-plan"></a>
# План внедрения местных библиотек

> **Для агентских работников:** РЕКУЛИРОВАННЫЙ СУБ-СКИЛЛ: Используйте суперспособности: управляемое с помощью подложных средств развитие (рекомендуется) или суперспособности: выполнение планов для выполнения этой задачи по заданию. Шаги используют флажок ()`- [ ]`) синтаксис для отслеживания.

**Цель:** `<NativeLib>Shared</NativeLib>` в нулевом проекте строится общая библиотека (нативная библиотека)`.so`/`.dylib`/`.dll`) что .NET P/Invoke и C могут вызывать. Статические конструкторы становятся безвредными.

**Архитектура:**
- 0core получает резьбоустойчивые статические конструкторы и `ZeroInitializeLibrary` экспорт.
- Полезная нагрузка получает один объект запуска библиотеки для ОС:
  - a Linux `.init_array` вход;
  - a macOS конструктор;
  - a Windows Точка входа DLL.
- SDK управляет bflat `--target Shared` (Linux, Windowsили ссылки на `ld64.lld -dylib` само по себеmacOS).
- Простая .NET Консольное приложение (приставка для звонящего) проверяет каждую библиотеку на своем хосте сборки и в CI на своей целевой ОС.

**Tech Stack:**
- MSBuild (Sdk.targets/Sdk.props) C# нолькор;
- C и GNU ассемблер для объектов полезной нагрузки;
- b) ОВБ-тесты (sdk/test/run.sh) и GitHub Действия (sdk.yml).

**Спектакль:** docs/superpowers/specs/2026-11-22-native-libraries-design.md

<a id="global-constraints"></a>
## Глобальные ограничения

- **Проектная поверхность:** `<OutputType>Library</OutputType>` + `<NativeLib>Shared</NativeLib>`- Другого. `NativeLib` ценностей, `NativeLib` с `OutputType=Exe`и `NativeLib` с `ZeroTarget` Dos или Wasm — это ошибки в построении.
- **Результат:** `$(OutDir)$(ZeroTargetFolder)native/$(AssemblyName)` + `.so` (Linux), `.dylib` (macOS) или `.dll` (WindowsНет. `lib` приставку.
- **Экспорт:** Только собственный проект `[UnmanagedCallersOnly(EntryPoint = "...")]` Методы. `Rhp*`Нет `ZeroInitializeLibrary`Нет `__start___modules`/`__stop___modules`.
- **Рамки:** `ZeroFramework` оставаться `zero03`. `ZeroSdkVersion` становится `0.4.0` (Задание 9).
- **NuGet:** a `NativeLib` Проект получает `IsPackable=false` Никогда не бегать `ZeroPackDll`.
- **ProjectReference:** Проект нулевой ProjectReference в `NativeLib` Проект – это ошибка.
- **Вне сферы действия:** DOS/wasm библиотеки, генерация заголовков C, `[ModuleInitializer]`, разгрузка и время сборки, связывающие нулевой exe с нулевой библиотекой.
- **Утверждения:** Слияние с мастером, маркировка и публикация происходят только с одобрения пользователя.
- **Никогда не совершать `docs/llama-plan.md`.** Файлы по имени.
- **Проверка локального Mac:**
  - Используйте известный рецепт в памяти dotnet-sdk-packages.md: упаковывайте с помощью `ZERO_LAYOUTS=/nonexistent ZERO_PAYLOAD_PREBUILT=1`или стертые с лица земли струи.
  - Докер может повеситься, перезапуск разрешен.
  - CI (`sdk.yml` Над проталкивающейся ветвью) — это власть для Windows, кросс-построенные и контейнерные результаты.

<a id="review-focus"></a>
## Обзор Focus

1. **Пути с пробелами:** библиотечный проект, который должен строиться на каждой цели. `-soname` и `-install_name` Все несут путь или имя. `native_library_path_with_spaces` (Задача 3, расширенная в Заданиях 4 и 5).
2. **Инкрементные сборки:** a no-change restruct must not rerun bflat, and editing an export must reconstruct the library. `native_library_incremental` (Задача 3).
3. **Библиотека, которая ссылается на нулевую библиотеку:** библиотека с использованием lib/ (BflatLib) и а) ProjectReferenceБиблиотека с нулевым уровнем должна связывать оба. `native_library_with_zero_reference` (Задача 3).
4. **Первый звонок из нити, отличной от той, что загружала библиотеку:** Статическая установка уже должна быть сделана. `threads` Задание 3 (Task).
5. **`AssemblyName` с точками** (`My.Native`): выходной `My.Native.so`и `DllImport("My.Native")` Найдено. Подстрижено `native_library_dotted_name` (Задача 3).

---

<a id="the-shared-test-pieces-made-in-task-3-used-by-tasks-47"></a>
## Общие тестовые части (сделанные в Задаче 3, используемые Заданиями 4-7)

**библиотечный прибор `sdk/test/fixtures/nativelib/`:** `nativelib.csproj` (Библиотека +) NativeLib= распределены и `Exports.cs` с этим экспортом.

| экспорт | С подпись | Что возвращается |
|---|---|---|
| `nl_add` | `int32_t (int32_t a, int32_t b)` | `a + b` |
| `nl_mul_long` | `int64_t (int64_t a, int64_t b)` | `a * b` |
| `nl_scale` | `double (double x, double f)` | `x * f` |
| `nl_sum` | `int64_t (const int32_t* v, int32_t n)` | сумма `v` |
| `nl_offset` | `Point (Point p, int32_t d)` с `Point {int32_t X, Y}` | `{X+d, Y+d}` |
| `nl_negate` | `void (Point* p)` | отрицает его на месте |
| `nl_remember` | `int32_t (int32_t v)` | приложение `v` в статический `int[]` Присвоение в момент выполнения; возвращает новую длину |
| `nl_cctor_value` | `int32_t (void)` | Статический конструктор, который называет libc `abs(-41)`плюс 1, так что `42` |
| `nl_slow_value` | `int32_t (void)` | `SlowInit.Value` (см. ниже) |
| `nl_slow_runs` | `int32_t (void)` | Сколько раз `SlowInit`Статический конструктор бежал |

`SlowInit`Статический конструктор:
- звонки `abs` (поэтому его нельзя вычислить во время сборки);
- густые лупы около 50 мс;
- Сравнение с привязкой к `Interlocked`;
- набор `Value = 7`.

**Аппарат для звонков `sdk/test/fixtures/nativelib-caller/`:** равнина `Microsoft.NET.Sdk` `net10.0` Консольное приложение.
- Библиотека находится через `NativeLibrary.SetDllImportResolver`используя `ZERO_NATIVE_LIB` переменной окружающей среды.
- `dotnet run` точно напечатаны ()`expected.txt` Рядом с ним:

```
add 5
mul 6000000000
scale 7.5
sum 10
offset 11,22
negate -3,-4
remember 3
cctor 42
threads 8 7 1
hidden ok
```

- **Звонки за каждой строкой:**
  - `add(2,3)`, `mul_long(60000,100000)`, `scale(2.5,3.0)`, `sum({1,2,3,4})`;
  - `offset({1,12},10)` и `negate` on `{3,4}`;
  - `remember(5)`, `remember(6)`, `remember(7)`;
  - `threads`8 потоков, высвобождаемых вместе барьером, каждый вызов `nl_slow_value` Первая вещь. Линия - "нити". <count> <the value each saw, which must be the same for all> <nl_slow_runs()>Если значения различаются, то печатается все, поэтому линия отличается.
  - `hidden ok`: `NativeLibrary.TryGetExport` Неудачи для `RhpNewFast`, `ZeroInitializeLibrary`, `__start___modules`, `___start___modules` и `RhpReversePInvoke`В противном случае он печатает `hidden <names found>`.
- **Режим `two <a> <b>`:** Загрузить две копии, звонки `nl_remember` 3 раза на a и один раз на b, и отпечатки `two 3 1`.

**`sdk/test/call-native-lib.sh <library> [two <copy-a> <copy-b>]`:**
- Проводит звонящего с `dotnet run --project`;
- Сравнение результатов с `expected.txt` (или) `two 3 1`после `tr -d '\r'`;
- выходит ненулевым и печатает дифф на несоответствии.
- run.sh Тесты и задания CI используют его.

---

<a id="task-1-thread-safe-static-constructors-zerocore"></a>
### Задача 1: Безопасные для нитей статические конструкторы (зерокор)

**Файлы:**
- Изменить: `zerocore/Runtime/Startup.cs` (`ClassConstructorRunner`Линии ~276-310
- Изменить: `zerocore/Runtime/ObjectAllocator.cs` (запись на одну нить и личность)
- Изменить: `zerocore/README.md` (Судьба «Статические конструкторы не являются»)
- Создать: `sdk/test/fixtures/cctor-threads/` (`cctor-threads.csproj` Эксе, `Program.cs`)
- Тест: `sdk/test/run.sh`, `test_static_constructor_threads`Добавлено в `ALL_TESTS`

**Интерфейсы:**
- Производит: `internal static void* ObjectAllocator.CurrentThreadRecord()`Это Calloc'd и хранится в ключе pthread при первом использовании, и не считается с `s_threadsWithSetting`Его адрес - это личность нити. `Set` Использует тот же рекорд.
- Производит: `ClassConstructorRunner.CheckStaticClassConstruction(ref StaticClassConstructionContext)` с поведением ниже. Его подпись неизменна (компилятор называет его).

- [ ] **Шаг 1: Напишите осветительный прибор и тест на отказ.**
  - **`cctor-threads/Program.cs`:**
    - `Parallel.For(0, 8, ...)` (lib/Threads.cs), each iteration reading `SlowInit.Value` into a results array;
    - `SlowInit` as in the shared pieces: `abs`, about 50 ms busy loop, `Interlocked.Increment(ref Runs)`, `Value = 7`;
    - a second type `Self` whose static constructor reads its own static field (re-entry);
    - a pair `A`/`B` whose static constructors read each other's statics.
    - It prints `values 7 7 7 7 7 7 7 7`, `runs 1`, `self ok`, `cycle ok`, one per line.
  - **`test_static_constructor_threads`:**
    - `can_build`;
    - `dotnet build`, then run the program 20 times;
    - every run's output equals those four lines, or `fail "$name" "run $i: <output>"`.

- [ ] **Шаг 2: Запустите его и посмотрите, как он проваливается.**
  - Беги! `sdk/test/run.sh static_constructor_threads` (Linuxили Mac с рецептом упаковки.
  - Ожидаемый: провал. Некоторые пробежки показывают `values` Если 20 запускается без сбоев, поднимите петлю или количество потоков, пока старый код не выйдет из строя хотя бы раз в 20. Тест, который не может выйти из строя, ничего не доказывает.

- [ ] **Шаг 3: Реализация.**
  - **Быстрый путь:** `context.cctorMethodAddress == 0` Это значит, что все сделано, и это остается одной нагрузкой и сравнением.
  - **Медленный путь,** под нулевым спиновым замком (`Interlocked.CompareExchange` на статическом входе:
    1. Re-check for 0.
    2. Look up the context in an in-progress list (calloc'd nodes `{context*, owner record*, next}`).
    3. If there's no node: add one owned by me, unlock, run the constructor, then lock, `Volatile.Write(ref context.cctorMethodAddress, 0)`, remove the node and unlock.
    4. If the owner is me: return (re-entry, as today).
    5. If the owner is another thread: record "waiting for <context>" in my thread record. If the owner's wait chain leads back to me, clear it and return without waiting (a cycle: proceed as .NET does). Otherwise unlock, spin and retry.
  - Ожидание - это простой спин, как `ObjectAllocator.CreateKey`0.0core не имеет доходности.
  - Обновите предложение README: статические конструкторы теперь безопасны для доступа из нескольких потоков.

- [ ] **Шаг 4: Запустите его и посмотрите, как он проходит.**
  - Беги! `sdk/test/run.sh static_constructor_threads threads tutorial_steps`
  - Ожидаемый: все `ok`.

- [ ] **Шаг 5: Запустите собственную сборку образцов.**
  - Беги! `./test.sh` (Linux пробы).
  - Ожидалось: он проходит как на master. DOS и wasm используют тот же код без второго потока.

- [ ] **Шаг 6: Соблюдайте.**
  - Файлы: zerocore/Runtime/Startup.cs, zerocore/Runtime/ObjectAllocator.cs, zerocore/README.md, арматура и run.sh.
  - Сообщение: `[zerocore] Thread-safe static constructors`

<a id="task-2-zeroinitializelibrary-and-the-startup-objects-payload"></a>
### Задача 2: ZeroInitializeLibrary и объекты запуска (платежная нагрузка)

**Файлы:**
- Изменить: `zerocore/Runtime/Startup.cs`: `[RuntimeExport("ZeroInitializeLibrary")] private static void InitializeLibrary()`который вызывает `InitializeCommandLineArgs(0, null)`Под `#if !WASM`.
- Создать: `zerocore/native/library-x64.S` и `zerocore/native/library-arm64.S`.
  - У каждого есть один `.init_array` Вход`.quad`/`.xword zero_library_init`).
  - `zero_library_init` хвостовые звонки `ZeroInitializeLibrary`.
  - Каждый из них заканчивается на `.note.GNU-stack` Раздел.
- **macOS:** раскол `mac/runtime.c` в:
  - `mac/start.c`: `main`как сегодня;
  - `mac/runtime.c`: `get_nprocs`, `clock_gettime`;
  - `mac/library.c`: `__attribute__((constructor))` скопировать список модулей, затем позвонить `ZeroInitializeLibrary`;
  - `mac/modules.h`: `static inline void zero_copy_modules(void)`, копия и переполнение аборта, используемые start.c и library.c.
- **Windows:** раскол `win/runtime.c`:
  - `zero_start` перемещаться `win/start.c`;
  - новый `win/library.c` с `int zero_dll_start(void *instance, u32 reason, void *reserved)`Вперед. `reason == 1` (DLL_PROCESS_ATTACH) - это `_set_abort_behavior(0, _WRITE_ABORT_MSG | _CALL_REPORTFAULT)`Тогда `ZeroInitializeLibrary`Он возвращается 1, и никогда не звонит. `SetConsoleOutputCP`.
  - Шампы остаются в Runtime.c.
- **Изменить: `build.sh`:**
  - `build_sdk_payload` собирать `native/linux-{x64,arm64}/library.o`.
  - Полезная нагрузка win-x64 `start.obj` и `library.obj`; osx-arm64 усиления `start.o` и `library.o`.
  - `build_win` и `build_mac_link` Link Start + Runtime для выборки.
- Изменить: `sdk/ZeroCSharp.Sdk/Sdk/Sdk.targets`: Исполняемые ссылки `start.obj`/`start.o` И тоже, наряду с хостингом.
- Тест: `sdk/test/run.sh` `test_payload_complete`, в котором перечислены новые файлы.

**Интерфейсы:**
- Производитель: The Payload Files `native/linux-x64/library.o`, `native/linux-arm64/library.o`, `native/win-x64/{start,runtime,library}.obj` и `native/osx-arm64/{start,runtime,library}.o`плюс символы `ZeroInitializeLibrary` и `zero_dll_start`.

- [ ] **Шаг 1:** расширять `test_payload_complete` Чтобы затребовать новые файлы. `sdk/test/run.sh payload_complete`Ожидаемый: Неудача, наименование `library.o`.
- [ ] **Шаг 2:** Реализуйте файлы и build.sh Sdk.targets меняется выше.
- [ ] **Шаг 3:** Беги. `sdk/test/run.sh payload_complete native_hello_runs mac_target cross_targets windows_builds_linux`Ожидаемый: `ok` Для каждого из них или `skip` на хостов, к которым они не относятся. Исполняемые файлы неизменны в поведении.
- [ ] **Шаг 4:** Совершайте сообщение `[payload] Library startup objects; zerocore's ZeroInitializeLibrary`.

<a id="task-3-the-sdk-builds-linux-libraries-the-caller-fixture"></a>
### Задача 3: SDK строит Linux Библиотеки; абонентская арматура

**Файлы:**
- **Изменить: `sdk/ZeroCSharp.Sdk/Sdk/Sdk.props` и `Sdk.targets`:**
  - Ввести `ZeroBuildsNative` (Правда, когда `OutputType != Library` or `NativeLib == Shared`и использовать его везде `'$(OutputType)' != 'Library'` Врата родной ступени, PackageDownloadЧистить и публиковать.
  - Держите `ZeroPackDll` и `RunCommand` "Библиотека без" NativeLib".
  - `IsPackable=false` для NativeLib.
  - Ошибки глобальных ограничений.
  - A `ZeroNativeLibKind` Цель, которая возвращается `$(NativeLib)`Ссылки на нулевые проекты называют это `<MSBuild Projects="@(ProjectReference)" Targets="ZeroNativeLibKind" SkipNonexistentTargets="true">` Ошибка, если один возвращается `Shared`.
  - On Linux Цели, добавляет библиотека `--target Shared`, `--ldflags "<payload>/library.o"`, `--ldflags "-z start-stop-visibility=hidden"`, `--ldflags "-soname <AssemblyName>.so"`и `-o` вводить `native/`.
  - Публикуйте копии библиотеки в корневой версии.
- Разработчик: The Fixtures `nativelib/` и `nativelib-caller/` (с) `expected.txt`) и `sdk/test/call-native-lib.sh`Как и в случае с «общими тестами».
- **Испытания в `sdk/test/run.sh`Все в `ALL_TESTS`:**
  - `native_library_dotnet`;
  - `native_library_exports` (Linux: `nm -D --defined-only` В списке точно 10 `nl_*` имена;
  - `native_library_two`;
  - `native_library_errors` (Exe+)NativeLib, `NativeLib=Static`, `ZeroTarget=wasm`, a ProjectReference от `native` крепление `nativelib`, `dotnet run`Каждый из них не имеет правильного названия.
  - `native_library_not_packable` (`dotnet pack` не производит .nupkg;
  - `native_library_publish`;
  - `native_library_incremental` (неизменная сборка не работает без изменений, за `ran_bflat`; прикосновение Exports.cs делает;
  - `native_library_clean` (чистая сеть удаляет библиотеку);
  - `native_library_path_with_spaces`;
  - `native_library_with_zero_reference` (Основной элемент плюс а) ProjectReference to `app-with-lib`нулевая библиотека; дополнительный экспорт возвращает стоимость, вычисленную этой библиотекой, и тест вызывает ее через абонента;
  - `native_library_dotted_name` (`AssemblyName=My.Native`выход `native/My.Native.so`Звонивший заряжает его.

**Интерфейсы:**
- Потребляемые: полезная нагрузка Task 2 `library.o` и проект 1 нитей-безопасных конструкторов (звонящий) `threads` линия).
- Производитель: The `ZeroBuildsNative` собственность, `ZeroNativeLibKind` Цель, правило пути выхода и `call-native-lib.sh`Задачи 4-7 использовать их.

- [ ] **Шаг 1:** Напиши светильники, call-native-lib.sh и тесты. `sdk/test/run.sh native_library_dotnet native_library_errors` on LinuxОжидаемый: Неудача (не создается библиотека; ошибки не поднимаются).
- [ ] **Шаг 2:** Внедрение изменений реквизита/целей для Linux цели.
- [ ] **Шаг 3:** Беги каждый `native_library_*` Тест на linux-arm64 (Docker на Mac, или CI). `ok`. Windows- и macOS- печатать целевые случаи `skip`которые выполняются 4 и 5.
- [ ] **Шаг 4:** Пробежать весь `sdk/test/run.sh`Ожидаемый: никаких новых неудач.
- [ ] **Шаг 5:** Совершайте сообщение `[sdk] NativeLib=Shared: native libraries for Linux targets`.

<a id="task-4-windows-libraries"></a>
### Задача 4: Windows библиотеки

**Файлы:**
- Изменить: `Sdk.targets`Для библиотеки Win-x64: `--target Shared`, `--ldflags /entry:zero_dll_start`, `runtime.obj` + `library.obj` (не start.obj) и выходной `native/<Name>.dll`Блат пишет The `.def` Из файла экспорта. Удалите `.pdb`Как делают исполнители; сохраняйте `.lib`.
- Изменить: `run.sh`Так `native_library_dotnet`, `_two`, `_path_with_spaces` и `_dotted_name` Включите в игру Win-x64 Windows. `native_library_exports` on Windows Проверка только через телефон `hidden ok` линия.

- [ ] **Шаг 1:** Нажмите ветку и позвольте Windows Задание 3 теста, ожидаемое: провал. Случай библиотеки Win-x64 отсутствует или не работает.
- [ ] **Шаг 2:** Реализуем.
- [ ] **Шаг 3:** Проверить и проверить, что CI `windows` Работа показывает каждый `native_library_*` испытание `ok`Сообщите об этом.
- [ ] **Шаг 4:** Совершайте сообщение `[sdk] Native libraries for Windows`.

<a id="task-5-macos-libraries"></a>
### Задача 5: macOS библиотеки

**Файлы:**
- **Сначала проверьте:** делать `bflat build --target Shared --os macos -c -o x.o` уходить `x.txt`с одним `_name` Линия на экспорт?
  - Если это так: никаких изменений.
  - Если нет: измените вилку `src/bflat/BuildCommand.cs` Так что с `-c` и `--target Shared` записывает и сохраняет файл в этом формате для `--os macos`Затем следуйте по пути выпуска 0.3 для новой компоновки (fork PR → рабочие процессы макета) `BFLAT_REF`).
  - Леджер, в каком деле.
- **Изменить: `Sdk.targets`.** Ссылка на библиотеку osx-arm64:
  - `-dylib -install_name @rpath/<Name>.dylib -exported_symbols_list "<obj>/zero-native.osx-arm64.txt"`;
  - `runtime.o` + `library.o` (не начинайте.о) + `zerocore.o` + `libSystem.tbd`;
  - выход `native/<Name>.dylib`.
  - Путь экспортных файлов получает передовые сокращения, как и другие аргументы ссылки.
- Изменить: `run.sh`Так что чехлы osx-arm64 работают на Mac. `native_library_exports` На Mac проверяется, что `nm -gU` В списке точно 10 `_nl_*` имена.

- [ ] **Шаг 1:** Беги. `sdk/test/run.sh native_library_dotnet native_library_exports` Ожидаемый: Провал.
- [ ] **Шаг 2:** Внедрение, включая изменение вилки, если этого требует проверка.
- [ ] **Шаг 3:** Беги каждый `native_library_*` Тест на Mac. Ожидалось: `ok`Также проверьте это `codesign -v native/nativelib.dylib` Удачи (Ld Signs ad hoc)
- [ ] **Шаг 4:** Совершайте сообщение `[sdk] Native libraries for macOS`.

<a id="task-6-c-callers-and-a-zero-executable-caller"></a>
### Задача 6: C вызывающие и нулевой исполняемый вызывающий

**Файлы:**
- Создать: `sdk/test/fixtures/nativelib-c/main.c`.
  - Он загружает библиотеку `dlopen`/`dlsym` (`LoadLibraryA`/`GetProcAddress` под `_WIN32`или, с `-DLINKED`Объявляет экспорт `extern`.
  - В ней напечатаны первые 8 строк `expected.txt` (`add` … `cctor`).
- Создать: `sdk/test/fixtures/nativelib-zero-caller/`0,0, что импортирует `dlopen` и `dlsym` с `[DllImport("*")]`Звонки `nl_add(2,3)` и `nl_remember` 3 раза, и отпечатки `add 5`, `remember 3`.
- **Испытания:**
  - `native_library_c`: `${CC:-cc}`или `clang` on WindowsЕсли ни того, ни другого нет, `skip` Сравните с первыми 8 ожидаемыми строками.
  - `native_library_c_linked`: Linux и macOS Только. Свяжитесь с `cc main.c -DLINKED <lib path> -Wl,-rpath,<dir>`Беги, сравни. Это доказывает. `-soname`/`-install_name`.
  - `native_library_with_zero_exe`: Linux и macOS только для целей-хозяев; Windows Пропуск с «нулевым исполняемым файлом импорта в момент ссылки».

- [ ] **Шаг 1:** Напиши тесты. `sdk/test/run.sh native_library_c native_library_c_linked native_library_with_zero_exe` На Mac и дальше LinuxОжидалось: они проходят сразу, если задачи 3-5 верны. Провал здесь - это находка против этих задач. Запишите и исправьте это там.
- [ ] **Шаг 2:** Убедитесь, что CI ubuntu x64, макос и окна имеют компилятор C в PATH: `gcc` ubuntu, Xcode `cc` on macOSLLVM `clang` Добавить шаг установки только там, где он отсутствует. `native_library_c` шоу `ok`Нет. `skip`В этих трех работах.
- [ ] **Шаг 3:** Совершайте сообщение `[sdk/test] C and zero-executable callers of a native library`.

<a id="task-7-built-elsewhere-run-on-the-target-ci"></a>
### Задача 7: Построен в другом месте, запущен на цель (CI)

**Файлы:**
- Изменить: `sdk/test/run.sh`Добавить `native_library_cross`Каждый хозяин строит `nativelib` Для всех четырех целей и проверяет формат каждого файла.
  - Linux Цели: ELF с `e_type` 3, общий объект.
  - osx-arm64: Mach-O с файловым типом 6, `MH_DYLIB`.
  - win-x64: PE с флагом DLL `0x2000` по своим характеристикам.
  - Он копирует результаты в существующие папки артефактов: `work/mac-built/$HOST_RID/nativelib.dylib`, `work/windows-built/<rid>/nativelib.so` и `work/macos-built/<rid>/nativelib.{so,dll}`.
- **Изменить: `.github/workflows/sdk.yml`.** `mac-programs`, `windows-built-linux` и `macos-built` Каждый получает `actions/checkout`, `actions/setup-dotnet` (10.0.x) и шаг, который выполняется `sdk/test/call-native-lib.sh built/<...>/nativelib.<ext>`.

- [ ] **Шаг 1:** Добавить `native_library_cross`Запускай его на Mac. Ожидаемый: Неудачный до формата помощники (`is_elf_shared`, `is_macho_dylib`, `is_pe_dll`- существуют. Затем добавьте их. Ожидаются: `ok`.
- [ ] **Шаг 2:** Добавьте шаги CI. Нажмите. Ожидаемое: каждая работа в другом месте печатает 10 ожидаемых строк и проходит. Запишите идентификатор запуска в реестре.
- [ ] **Шаг 3:** Совершайте сообщение `[ci] Native libraries built on one host, called on their target`.

<a id="task-8-docs-and-sample"></a>
### Задача 8: Документы и образец

**Файлы:**
- Создать: a `samples/NativeLib/` Библиотека с нулевым `#region` Выдержки из статьи, плюс C Caller и A .NET Сайт docs проверяет выдержки из областей выборки; см. Memory docs-site.md.
- **создавать `docs/content/how-to/build-a-native-library.md`.** Он охватывает:
  - файл проекта;
  - `EntryPoint`, и что метод без одного или одного в библиотеке с нулевой ссылкой не экспортируется;
  - Таблица типа С: `int`→`int32_t`, `long`→`int64_t`, `double`→`double`, `byte`→`uint8_t`, `nint`→`intptr_t`, `T*`→`T*`, blittable struct→struct с тем же полем порядка, `bool`← , использовать `int`;
  - тот .NET P/Ссылка на пример ()`DllImport` + `native/` папка;
  - Пример C (dlopen, и связывание с rpath);
  - Пять пределов спецификации, сформулированных так, как есть.
- Изменить: `docs/content/concepts/limits.md` (библиотеки; статические конструкторы теперь безвредны), `docs/content/how-to/install-with-dotnet.md` (вывод строк таблицы для библиотек), `README.md` (список функций) и docs nav, если в нем явно указаны страницы.

- [ ] **Шаг 1:** Создайте сайт docs, как описывает память docs-site.md. Ожидаемый: отрывок чеков и пропуск проверки ссылок, с новой страницей, связанной с индексом How-to.
- [ ] **Шаг 2:** Совершайте сообщение `[docs] Build a native library`.

<a id="task-9-version-040-and-the-pr"></a>
### Задача 9: Версия 0.4.0 и PR

**Файлы:**
- Изменить: `sdk/version.props` (`ZeroSdkVersion` 0.4.0; `ZeroFramework` Остается 003.
- Модифицировать: шаблоны и документы, которые называются `ZeroCSharp.Sdk/0.3.0` (Благословенна для этого).

- [ ] **Шаг 1:** `grep -rn "0\.3\.0" --include=*.md --include=*.csproj --include=*.props --include=*.json . | grep -v docs/superpowers`Обновить ссылки на версию. `sdk/test/run.sh` Ожидалось: никаких новых неудач.
- [ ] **Шаг 2:** Совершайте сообщение `[sdk] 0.4.0`.Нажмите ветку и откройте PR (нулевой кшап; форк PR тоже, если задача 5 изменилась на bflat). Ждите, пока каждая работа sdk.yml будет зеленой.
- [ ] **Шаг 3:** Сообщите о том, что PR и CI работают на пользователя. `sdk-v0.4.0` Публикация нуждается в их одобрении.
