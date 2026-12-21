> Машинный перевод · [Оригинал](../../../../docs/how-to/system/use-the-environment.md)

---
title: Read arguments, environment variables and exit index: 5
---

<a id="read-arguments-environment-variables-and-exit"></a>
# Читайте аргументы, переменные среды и выход

Инструмент командной строки учится тому, что делать из его аргументов и его окружения.`tool --verbose input.txt`, `HOME`, `PATH`), и сообщает оболочке, как она прошла с кодом выхода. .NET Это то, что
`Main(string[] args)`, `System.Environment` и `Environment.Exit`И все трое работают здесь.
Какую из них может использовать программа, зависит от системы, на которой она работает: в таблицах ниже указано, что дает каждая из них.

Примеры взяты из одной выборочной программы. `Env`.

<a id="read-the-command-line"></a>
## Читать командную строку

`Main(string[] args)` Получает аргументы, без названия программы, как в .NETПрограмма
Выступления на высшем уровне имеют `args` И еще:

<!-- sample: samples/Env.cs args -->
```csharp
// "Env --exit 7": ends with that code, after a line with no newline.
if (args.Length == 2 && args[0] == "--exit"
    && Str.TryParse(args[1].AsSpan(), out int code))
{
    Console.Write($"exiting with {code}");
    Environment.Exit(code);
}
```

Запускай его `dotnet run -- --exit 7`, и он печатает это и заканчивается кодом выхода 7:

```text
exiting with 7
```

`Str.TryParse` - это способ этой библиотеки читать число из пролета;
`int.TryParse(args[1], out int code)` Работает тоже.

- Каждый аргумент - это строка, сделанная один раз при запуске и декодированная из UTF-8. Windows тот
  Аргументы сначала читаются как UTF-16, поэтому любой персонаж проходит.
- `Environment.GetCommandLineArgs()` возвращает свежий массив, который начинается с названия программы,
  где система дает один.
- `Environment.CommandLine` Сводит команду обратно, цитируя пустые аргументы.
  или держат пробелы или цитаты. Оригинальная орфография оболочки может отличаться.

Откуда берутся аргументы:

| Система | Аргументы |
|---|---|
| Linux, macOS, WindowsAndroid | командная строка |
| WebAssembly | Что такое хостинг (проходит)`wasmtime run program.wasm a b`) |
| Микроконтроллер в QEMU | Хозяин, через [полухостинг](../../concepts/glossary.md#semihosting) |

<a id="read-an-environment-variable"></a>
## Читать переменную среды

`GetEnvironmentVariable` возвращает стоимость, или `null` Если переменная не установлена:

<!-- sample: samples/Env.cs variable -->
```csharp
string? value = Environment.GetEnvironmentVariable(args[0]);
if (value == null)
    Console.WriteLine($"{args[0]} isn't set");
else
    Console.WriteLine($"{args[0]}={value}");
```

`dotnet run -- ZERO_CSHARP_UNSET` отпечатки:

```text
ZERO_CSHARP_UNSET isn't set
```

и переменные величины, как `NAME=value`.

- Значение декодируется из UTF-8; недействительным байтом становится U+FFFD.
- Прочитайте настройки запуска один раз. Каждый успешный поиск может создать новый
  Сохранение первого результата не позволяет повторить
  Поиск и распределение в каждой итерации.

Что программа видит в каждой системе:

| Система | Переменные |
|---|---|
| Linux, macOSAndroid | Окружающая среда процесса |
| Windows | Окружающая среда процесса, читается как UTF-16, поэтому любой персонаж проходит через |
| WebAssembly | Только то, что проходит время выполнения: `wasmtime run --env NAME=value` Проходит один. `dotnet run` не проходит |
| ДОС | Окружающая среда DOS (`SET NAME=value`), на кодовой странице, поэтому только ASCII является надежным |
| UEFI | The UEFI Переменные Shell (`set name value`Ни один без раковины |
| C64, микроконтроллеры | Ни одного |

<a id="change-the-process-environment"></a>

<a id="change-the-environment"></a>
## Изменить окружающую среду

On Linux, macOS, Windows и Android:

| Звони. | Что он делает |
|---|---|
| `Environment.SetEnvironmentVariable(name, value)` | Изменяет среду процесса |
| `Environment.SetEnvironmentVariable(name, null)` | Удалить переменную |
| `Environment.SetEnvironmentVariable(name, "")` | сохраняет переменную с пустым значением |
| `Environment.CurrentDirectory` | читает и изменяет рабочий каталог всего процесса; |
| `Environment.MachineName` | имя хоста, без домена |

На системы без них бросают `PlatformNotSupportedException`.

Чтобы дать программе, вы начинаете среду своей собственной, используйте `ProcessStartInfo.Environment`
([Стартовые программы](start-programs.md#environment-and-working-directory)).

<a id="end-the-program-from-anywhere"></a>
## Завершить программу из любого места

`Environment.Exit(code)` завершает программу с любой глубины, как возвращающийся `code` из `Main`
будет:

<!-- sample: samples/Env.cs exit -->
```csharp
// No newline: Out holds the text, and Exit writes it before it ends.
Out.Write(s_failures == 0 ? "PASS" : "FAIL");
Environment.Exit(s_failures);
```

Образец заканчивается после проверки, когда все они проходят, его последняя строка `PASS`, и заканчивается кодом выхода 0.

- Текст, который еще не написан, написан первым: что это такое [`Out`](../../concepts/glossary.md#out-and-in)
  Последний (The Last) `Out.Write` без новой строки), и файл библиотеки буферов C.
- Программа, которая не работает (индекс вне диапазона, `Environment.FailFast`) пишет также этот текст,
  Перед сообщением о неудаче.
- Больше ничего не бегает: арены не освобождаются и не выпускаются. `using` Блоки не заканчиваются. Это нормально, когда
  Процесс в любом случае вот-вот закончится.
- Коды выхода от 0 до 255 везде, как на Linux.

<a id="the-rest"></a>

<a id="the-clock-the-processors-and-the-rest"></a>
## Часы, процессоры и все остальное

| член | Что дает |
|---|---|
| `Environment.TickCount64` | миллисекунды от монотонных часов, отсчитываемых от произвольного начала: используйте его только для разницы |
| `Environment.ProcessorCount` | Количество процессоров, не менее 1 |
| `Environment.ProcessPath` | Полный путь выполнения программы, как в .NETили `null` где система не может сказать |
| `Environment.NewLine` | `"\n"` В каждой системе |
| `Environment.Is64BitProcess` | - являются ли указатели восемью байтами на текущей цели; |

Чтобы измерить продолжительность, вычтите одно чтение `TickCount64` Для более мелких сроков, использовать `Stopwatch` or `Clock.Monotonic`в наносекундах
([Как измерить, сколько времени что-то занимает](work-with-dates-and-times.md#measure-how-long-something-takes)).

Подробности:

- **`TickCount64`**: в режиме безотказной работы часы начинаются с программы, поэтому они могут читать 0 в
  Во-первых, где .NET Счет с ботинка.
- **`ProcessorCount`** 1 на DOS, UEFI- С64 и микроконтроллеры.
  не `Parallel.ProcessorCount`, которое является числом нитей `Parallel.For` использования.
- **`ProcessPath`** is `null` на DOS, UEFIС64 и микроконтроллеры.
- **`NewLine`** Это линия, заканчивающаяся `Console.WriteLine` Пишет. В. .NET Это `"\r\n"` on
  WindowsЗдесь программа пишет одни и те же байты повсюду, и Windows Программы и консоли
  читать `"\n"` Хорошо.

<a id="not-here-and-what-to-use"></a>
## Не здесь, и чем пользоваться

| .NET | Используйте вместо |
|---|---|
| `Environment.GetEnvironmentVariables` | читать отдельные переменные с `GetEnvironmentVariable`Ребенок получает свое с `ProcessStartInfo.Environment` ([Стартовые программы](start-programs.md#environment-and-working-directory)) |
| `Environment.OSVersion`, `RuntimeInformation.OSDescription` | `OperatingSystem.IsLinux()`, `IsWindows()`, `IsMacOS()` А остальное, с .NETВсе ответы ложные (DOS) UEFIC64 и микроконтроллеры; нет версий |
| `Environment.UserName` | `GetEnvironmentVariable("USER")` or `("USERNAME")` on Windowsгде раковина устанавливает его |
| `Environment.GetFolderPath` | `GetEnvironmentVariable("HOME")` для домашней директории. [`Path.GetTempPath()`](work-with-paths-and-directories.md#join-and-tidy-paths) для временных файлов |
| `Environment.ExitCode` | Вернуть код из `Main`или звонить `Environment.Exit` |
| `Environment.StackTrace` | Не здесь |

См. также: [Читать ввод от пользователя](../text/read-input.md),
[Что использовать вместо](../../from-dotnet/what-to-use-instead.md).

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- `Environment` является частью нулевого (`zerocore/System/Environment.cs`).
- `samples/Env.cs` Проводите примеры на этой странице. `./run.sh Env --exit 7` отпечатки
  `exiting with 7` Заканчивается кодом 7.
- Под `./run.sh --wasm` Программа не получает переменных среды.
