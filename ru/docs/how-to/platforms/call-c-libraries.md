> Машинный перевод · [Оригинал](../../../../docs/how-to/platforms/call-c-libraries.md)

---
title: Call C libraries index: 8
---

<a id="call-c-libraries"></a>
# Библиотеки C Call C

In .NET, `[DllImport]` и `[LibraryImport]` Найдите библиотеку, когда программа запускается, и маршалер поворачивает струны, `bool`s и массивы в то, что ожидает C. Программа, построенная с помощью этого SDK, не имеет ни того, ни другого. Это нативная программа, как написанная на C, и каждая функция C, которую она вызывает, связана, когда программа связана, во время сборки. Атрибуты такие же, как и в C. .NETТо, что пересекает вызов, это именно то, что видит Си.

<a id="call-a-function-of-the-c-library"></a>
## Вызов функции библиотеки C

Объявить функцию C `[DllImport]`Эта программа печатает с помощью C's `puts`, который принимает адрес байтов, заканчивающихся на нуле:

<!-- sample: samples/Minimal.cs puts -->
```csharp
[DllImport("libc")]
static unsafe extern int puts(byte* s);

public static int Main()
{
    byte* msg = stackalloc byte[] {
        (byte)'H', (byte)'e', (byte)'l', (byte)'l', (byte)'o',
        (byte)' ', (byte)'f', (byte)'r', (byte)'o', (byte)'m',
        (byte)' ', (byte)'z', (byte)'e', (byte)'r', (byte)'o',
        (byte)'-', (byte)'m', (byte)'o', (byte)'d', (byte)'e', (byte)'!', 0
    };
    unsafe { puts(msg); } // SAFETY: msg is NUL-terminated.
    return 0;
}
```

Он печатает:

```text
Hello from zero-mode!
```

Больше ничего не нужно: импорт `libc` и `libm.so.6` (С) Математические функции всегда связаны. [Позвоните по C напрямую](../libraries/call-c-directly.md) Проходит через эту программу шаг за шагом, с ее F# Близнец.

<a id="link-a-library"></a>

<a id="link-another-library"></a>
## Свяжите другую библиотеку

Функция любой другой библиотеки нуждается в библиотеке, названной в файле проекта. `ZeroLinkLibrary` элемент делает две вещи: он добавляет библиотеку к ссылке, и он связывает `[DllImport]`С этого названия. Собственный тест SDK называет `nl_add` Библиотека C, названная `zlink`:

```csharp no-sample
[DllImport("zlink", EntryPoint = "nl_add")]
static safe extern int Add(int a, int b);

public static int Main()
{
    Console.WriteLine($"add {Add(2, 3)}");   // prints: add 5
    return 0;
}
```

```xml
<ItemGroup>
  <ZeroLinkLibrary Include="zlink" />
</ItemGroup>
```

Имя `zlink` Расшифровывается файл, который использует целевая группа: `libzlink.so` on Linux, `libzlink.tbd` or
`libzlink.dylib` on macOS, `zlink.lib` on WindowsПакеты SDK также связываются таким образом: SQLite
названия пакетов `sqlite3`и пакет SDL `SDL3`.

- **Путь вместо имени:** `<ZeroLinkLibrary Include="native/libzlink.so" DllImport="zlink" />`
  Ссылки на этот файл и `DllImport` Указывает, какой импорт он связывает.
- **Проходит:** программ, использующих проект, посредством `ProjectReference` или пакет, изготовленный из
  `dotnet pack`Связь с библиотекой тоже.
- **Только одна цель:** `ZeroTarget="win-x64"` В этом случае он учитывает только эту цель.
  `RuntimeFile` имен файлов, необходимых программе при ее запуске, таких как DLL рядом с Windows
  `.lib`; сборка копирует его рядом с программой.
- **Связанные, но не связанные:** тот `ZeroDllImports` Имущество (имена, разделенные `;`) связывает
  библиотека, которая имеет систему, без `ZeroLinkLibrary` Ввоз библиотеки в страну
  Ни один из них не нарушает связь с `undefined symbol`.

[Создайте игровое окно](make-a-game-window.md#bindings-for-another-c-library) Создает целую привязку
В этом случае, для SDL 3.

<a id="when-the-program-runs"></a>
### Когда программа запускается

Общая библиотека (`.so`, `.dylib`, `.dll`) загружается при запуске программы, как и для программы, написанной на C, поэтому система должна найти его тогда. Библиотека установленной системы находится в папках системы. Для одной из ваших собственных тестов SDK установлен `LD_LIBRARY_PATH` (Linux) или
`DYLD_LIBRARY_PATH` (macOS) в его папку и на Windows Поставьте DLL рядом с программой, которая
`RuntimeFile` Это для тебя.

<a id="where-the-build-looks-for-a-library"></a>
## Где здание ищет библиотеку

Строка ищет имя сначала в папках `ZeroLibraryPath` имущество (разделенное на
`;`Когда программа предназначена для машины, которая ее строит, за ней следуют обычные папки системы.
Библиотека, которая не найдена, останавливает сборку с ошибкой `ZERO010`, в котором перечислены папки, в которые он заглянул.

| Цель | Файл, который ищет | Племена, после `ZeroLibraryPath` |
|---|---|---|
| [статический Linux](build-for-another-target.md#build-a-static-linux-program) (`linux-musl-x64`, `linux-musl-arm64`) | `lib<name>.a` | только `ZeroLibraryPath` |
| Linux (`linux-x64`, `linux-arm64`), построенный на Linux | `lib<name>.so` | `/usr/local/lib`, `/usr/lib/<architecture>-linux-gnu`, `/usr/lib64`, `/usr/lib` |
| macOS (`osx-arm64`, построенный на Mac | `lib<name>.tbd`Тогда `lib<name>.dylib` | `/opt/homebrew/lib`, `/usr/local/lib` |
| iOS симулятор | `lib<name>.tbd`Тогда `lib<name>.dylib` | ни одного |
| Windows (`win-x64`, `win-arm64`), UEFI | `<name>.lib` | ни одного |
| Android и Linux построенный на другой системе | `lib<name>.so` | ни одного |

On WebAssemblyDOS, C64 и микроконтроллеры, которые не проходят `ZeroLinkLibrary` Для линкера: см. [На других мишенях](#on-the-other-targets).

<a id="dllimport-and-libraryimport"></a>

<a id="what-can-cross-the-call"></a>
## Что может пересечь зов

Оба `[DllImport]` и `[LibraryImport]` Работа. `[LibraryImport]` метод является `static partial`как в
.NET, и генератор источника SDK записывает его как `[DllImport]` той же функции:

<!-- sample: sdk/test/fixtures/libraryimport/Program.cs imports -->
```csharp
[LibraryImport("libc", EntryPoint = "abs")]
[UnmanagedCallConv(CallConvs = [typeof(CallConvCdecl)])]
public static partial int Abs(int value);

[LibraryImport("libc")]
internal static safe partial nuint strlen(byte* s);
```

Не существует сортировки: метод берет и возвращает то, что видит С. Это позволяет:

- числа, отличные от `bool` и `char`;
- указатели и указатели функций (`delegate* unmanaged` для обратного вызова;
- энумов и структур из них.

Передавайте текст как `byte*` вместо того, чтобы `string`, a C `bool` as `byte`И массив как указатель и длина. Строение отказывается от остального:

| Что? | ошибка |
|---|---|
| a `string`, `bool` or `ref` параметр, `SetLastError`, `[MarshalAs]` | `ZERO013` |
| Общий метод или один в типе, который не является `partial` | `ZERO012` |

A `[LibraryImport]` не отмеченный ни `safe` ни `unsafe` Безопасно звонить, как в .NETПод этим [Правила безопасности памяти](../../concepts/safety-rules.md), a `[DllImport]` Скажите, что это такое:
`safe extern` Когда звонят, это не может нарушить безопасность памяти, `unsafe extern` Когда это возможно, например,
Функция, которая записывает через указатель, который она дается.

<a id="macoss-c-library"></a>
## macOSБиблиотека C

A macOS Программа не нуждается в Mac для сборки: lld пакета связывает его со списком macOSФункции C, которые выполняет SDK (`libSystem.tbd`Список имеет то, что сама библиотека использует и функции, которые обычно импортируют программы (stdio, stdlib, строка, время, unistd, dlfcn, математика, pthreads). `undefined symbol: _name`Перечислите это в a `.tbd` С именем libSystem и добавить это к ссылке с `ZeroNativeInput` пункт:

```yaml
--- !tapi-tbd
tbd-version:     4
targets:         [ arm64-macos ]
install-name:    '/usr/lib/libSystem.B.dylib'
exports:
  - targets:     [ arm64-macos ]
    symbols:     [ _getline, _wcslen ]
...
```

```xml
<ItemGroup>
  <ZeroNativeInput Include="more-libc.tbd" />
</ItemGroup>
```

Другие библиотеки работают так же, как и их собственные. `.tbd` or `.dylib`.

<a id="on-the-other-targets"></a>
## На других мишенях

Если в библиотеке нет системы C, C# Может вызывать только функции C, которые определяет собственная среда выполнения цели: UEFI, DOS, C64 и микроконтроллеры (где также есть пиколибк). C вашего собственного входит в программу с помощью микроконтроллера. `ZeroNativeSource` пункт:
[Написать C и сборку](../libraries/write-c-and-assembly.md).

<a id="related-pages"></a>
## Связанные страницы

- [Позвоните по C напрямую](../libraries/call-c-directly.md): `puts` Программа выше, шаг за шагом.
- [Написать C и сборку](../libraries/write-c-and-assembly.md)Собственный C или сборка в
  Для целей, которые в этом нуждаются.
- [Построить родную библиотеку](../libraries/build-a-native-library.md)В другом направлении, C
  звонить C#через `[UnmanagedCallersOnly]` методы.
- [Свойства SDK](../../concepts/sdk-properties.md#c-libraries): `ZeroDllImports` и
  `ZeroLibraryPath`.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой, с клоном хранилища.

Функции C, определяемые временем выполнения каждой цели, находятся в `efi/` (UEFI), `dos/runtime.c` (DOS),
`c64/runtime.c` (С64, как и `cs_<name>`) и `arm/runtime.c` (микроконтроллеры) SDK's
Тесты этой страницы являются `libraryimport` и `linklib-app` приспособления в `sdk/test/fixtures/`.
