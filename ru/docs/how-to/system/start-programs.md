> Машинный перевод · [Оригинал](../../../../docs/how-to/system/start-programs.md)

---
title: Start programs index: 4
---

<a id="start-programs"></a>
# Стартовые программы

Инструмент командной строки часто должен запускать другую программу: `git` Чтобы узнать, что изменилось, компилятор, формататор, бегун-испытатель. Начало - это легкая часть. Части, которые идут не так, читают то, что пишут, без остановки обеих программ, сдаются, когда это занимает слишком много времени, и сохраняют остальную часть вашей программы, пока она работает.

Библиотека имеет .NET API 11 для этого: `Process` и `ProcessStartInfo` из
`System.Diagnostics`и новые однозвоночные формы `Process.Run` и
`Process.RunAndCaptureText`Кодекс, написанный против .NET 11 компиляций. Работает над Linux,
macOSAndroid и Windows ([пределы](#limits) Остальное есть.

<a id="run-a-program-and-get-its-output"></a>
## Запустите программу и получите ее выход

Как вы передаете имя, содержащее пространство? Пример запускает вторую копию себя и просит напечатать полоску между аргументами. `a b` Приходите как один аргумент, вы увидите `a b|c`Если он разделится на две части, вы увидите `a|b|c`.

`Process.RunAndCaptureText` Дождитесь детской программы и верните три
Ищите печатный ответ, любые сообщения об ошибках и код выхода, который сообщает вам, удалось ли ребенку.

<!-- sample: samples/Processes.cs capture -->
```csharp
// s_self is this program (Environment.ProcessPath): run with
// "echo", it prints its other arguments between bars.
ProcessTextOutput result =
    Process.RunAndCaptureText(s_self, new[] { "echo", "a b", "c" });
Check("output", result.StandardOutput == "a b|c\n");
Check("no errors", result.StandardError == "");
Check("exit code 0", result.ExitStatus.ExitCode == 0);
```

Примеры на этой странице взяты из одной пробной программы, которая запускается сама. Учитывая первый аргумент, это ребенок: `echo` печатает другие аргументы между барами, `cat` копирует его вклад в капиталы, `sleep` Так что примеры не требуют установки и дают одинаковый результат на каждой системе. `Check` строка указывает результат проверки образца.
`a b|c` и новая линия, ничего не вышло на стандартную ошибку, а код выхода 0.

В реальной программе он читает то же самое:
`Process.RunAndCaptureText("git", new[] { "status", "--short" })`.

- Он читает оба потока одновременно, поэтому программа, которая много пишет, никогда не задерживается на полном объеме.
  (Проба проверяет это с 300 КБ на каждом.)
- Тайм-аут как третий аргумент убивает программу, когда она заканчивается, и бросает
  `TimeoutException`.

Когда результат программы должен идти туда, куда идет ваш, `Process.Run` Он только ждет, он возвращает
`ProcessExitStatus`В нем говорится, чем закончилась программа. `silent: true` Отправляет программу
Вместо этого выведите на нулевое устройство.

<a id="arguments"></a>
## Аргументы

`ProcessStartInfo` Приведем аргументы одним из двух способов:

| Форма | Пример | Что получает программа |
|---|---|---|
| Список (или `ArgumentList.Add`) | `new ProcessStartInfo("git", new[] { "commit", "-m", message })` | каждый пункт точно так, как он есть, пробелы и цитаты включены |
| одна нить | `new ProcessStartInfo("git", "commit -m \"a message\"")` | строка, разделенная как командная строка: пространства, отдельные, двойные котировки группы, обратная реакция, прежде чем цитата из нее выйдет |

Предпочитаю список для всего, что исходит от ввода или имени файла: нечего цитировать. WindowsСписок цитируется в командной строке, которую программа разделяет на те же аргументы.

Программа, названная без пути, рассматривается как .NET Ищите его:

- на Unix, рядом с вашей программой, затем в текущем каталоге, затем в каждом каталоге
  `PATH`;
- on Windows, мимо `CreateProcess`.

<a id="talk-to-a-program"></a>
## Поговорите с программой

Чтобы написать на вход программы и прочитать ее выход самостоятельно, установите `RedirectStandardInput`,
`RedirectStandardOutput` or `RedirectStandardError`И начать с `Process.Start`- Вон там.
`Process` Возвращается, имеет `StandardInput`, a `StreamWriter`и `StandardOutput` и
`StandardError`которые являются `StreamReader`s:

<!-- sample: samples/Processes.cs streams -->
```csharp
var start = new ProcessStartInfo(s_self, new[] { "cat" })
{
    RedirectStandardInput = true,
    RedirectStandardOutput = true,
};
using Process cat = Process.Start(start)!;
cat.StandardInput.WriteLine("hello");
cat.StandardInput.Write("world\n");
cat.StandardInput.Close();          // the end of its input
string first = cat.StandardOutput.ReadLine()!;
string rest = cat.StandardOutput.ReadToEnd();
cat.WaitForExit();
```

Ребенок копирует свои данные в столицах, поэтому `first` is `"HELLO"` и `rest` is
`"WORLD\n"`.

- `StandardInput` Каждый текст, как в .NET.
- Закрыть `StandardInput` Когда вы отправили все: многие программы читают до тех пор, пока их ввод не закончится.
- `StreamReader` и `StreamWriter` Работа над любым `Stream`Файл или сетевое соединение.
  Они читают и пишут UTF-8.

<a id="read-output-and-error-together"></a>
### Читать выход и ошибку вместе

Когда вы перенаправляете и вывод, и ошибку, не читайте одну, а затем другую. Программа, которая заполняет трубу, которую вы не читаете, останавливается, пока вы ее не прочитаете. Если вы ждете на другой трубе, обе программы ждут вечно:

```text
 your program                    the child
 ReadToEnd(StandardOutput)  ...  writes to stderr until its pipe is full
   waits for more output          waits for room in stderr
                  neither one goes on
```

Прочитайте оба сразу с одним из них:

| метод | дарить |
|---|---|
| `ReadAllText` | Текст каждого потока |
| `ReadAllBytes` | байты каждого потока |
| `ReadAllLines` | Линии, как они приходят, каждое изречение, из какого потока они пришли |

<a id="timeouts-killing-and-signals"></a>
## Тайм-ауты, убийства и сигналы

Тайм-аут на `Run` Убивает программу, когда она заканчивается, и говорит так в `Canceled`:

<!-- sample: samples/Processes.cs timeout -->
```csharp
ProcessExitStatus slow = Process.Run(s_self, new[] { "sleep", "10000" },
    timeout: TimeSpan.FromMilliseconds(200));
Check("killed after the timeout", slow.Canceled);
```

Unix — программа, которая завершает сигнал `Signal` Сет и ан `ExitCode` 128 плюс номер сигнала, как сообщает снаряд: 137 для `SIGKILL`Образец проверяет, что `slow` Так всё и закончилось.

Другие способы подождать и закончить программу:

| Звони. | Что он делает |
|---|---|
| `process.Kill()` | Убивает его |
| `WaitForExit`, `WaitForExitStatus` | Ждать, когда это закончится |
| `TryWaitForExitStatus(timeout)` | Ждать в лучшем случае `timeout` |
| `SafeProcessHandle.Signal(PosixSignal.SIGTERM)` | И он должен закончиться на Unix. Windows имеет только `SIGKILL`. |
| `SafeProcessHandle.WaitForExitOrKillOnTimeout` | Ждать и убивать программу, когда время истекает. |

<a id="pipe-one-program-into-another"></a>
## Перетаскивать одну программу в другую

`SafeFileHandle.CreateAnonymousPipe` Дайте ему конец написания одной программы, как ее
стандартный выход, и его считывание заканчивается другим как его стандартный вход, как раковина `|` Правда.
`Self(...)` Вот примерный помощник для `new ProcessStartInfo(s_self, ...)`:

<!-- sample: samples/Processes.cs pipe -->
```csharp
// The first child's output is the second one's input.
SafeFileHandle.CreateAnonymousPipe(out SafeFileHandle read,
    out SafeFileHandle write);
var producer = Self("echo", "piped", "text");
producer.StandardOutputHandle = write;
var consumer = Self("cat");
consumer.StandardInputHandle = read;
consumer.RedirectStandardOutput = true;
consumer.RedirectStandardError = true;
using SafeProcessHandle first = SafeProcessHandle.Start(producer);
write.Dispose(); // the children have their own copies now
ProcessTextOutput piped = Process.RunAndCaptureText(consumer);
read.Dispose();
first.WaitForExit();
```

`piped.StandardOutput` is `"PIPED|TEXT\n"`.

- `SafeProcessHandle.Start` Запуск программы без `Process`Его стандартные потоки
  Ваши или ручки, которые вы даете.
- Удалите свои копии концов трубы, как только обе программы начнутся, или вторая никогда не будет работать.
  Видит конец своего входа.
- `File.OpenNullHandle()` Дает нулевое устройство, для потока, который должен идти в никуда.

<a id="keep-the-rest-of-the-program-going"></a>
## Сохраняйте оставшуюся часть программы

В ожидании программы или ее выхода, остальная часть программы запускается. Библиотека запускает ваш код на [волокна](../../concepts/glossary.md#fiber)Функции с небольшими собственными стопками, которые по очереди на одной нити. Волокно, которое ждет, пока программа отойдет в сторону, а другие запускаются, как они делают, пока один ждет розетку. [Прогоняй зеленые нити](../concurrency/use-fibers.md) объясняет волокна.

<a id="async-and-other-fibers"></a>

<a id="async-methods"></a>
### Методы асинхронизации

`RunAsync`, `RunAndCaptureTextAsync`, `WaitForExitAsync`, `WaitForExitStatusAsync` и
`ReadAllTextAsync` Каждый из них работает на своем собственном клетке. Здесь задача продолжает считать, пока ребенок
Спит 300 мс:

<!-- sample: samples/Processes.cs async -->
```csharp
// A fiber that keeps counting while the child sleeps: waiting for a
// program doesn't stop the others.
int ticks = 0;
bool done = false;
Task counter = Task.Run(() =>
{
    while (!done)
    {
        ticks++;
        Fiber.Sleep(10);
    }
});
ProcessExitStatus status =
    await Process.RunAsync(s_self, new[] { "sleep", "300" });
done = true;
await counter;
```

Образец проверяет, что `ticks` По крайней мере, 5, пока он ждал.

Отмененный токен делает разные вещи:

| метод | Отмененный токен |
|---|---|
| `RunAsync` | Убивает программу; `Canceled` Это правда. |
| `WaitForExitAsync` | Остановить ожидание, и ожидание бросает `OperationCanceledException`; программа продолжается |

<a id="environment-and-working-directory"></a>
## Окружающая среда и рабочий каталог

`ProcessStartInfo.Environment` Начинается как окружение вашей программы. Измените его, и программа
получает измененное имя: установите значение, `Remove` или установить его на нулевой.
`WorkingDirectory` Именно с этого начинается программа.

<a id="when-a-program-cant-start"></a>
## Когда программа не может начаться

Программа, которой нет, заставляет старт бросить `Win32Exception`В нулевой программе бросок завершает программу, если только [`Catch.Run`](../../concepts/glossary.md#catch.run) Ждет этого.
`Catch.Run` Это замена библиотеки для `try`/`catch`Он возвращает исключение или нуль:

<!-- sample: samples/Processes.cs missing -->
```csharp
Exception? missing = Catch.Run(() => Process.Run("no-such-program-anywhere"));
Check("a missing program: Win32Exception", missing is Win32Exception);
```

The `TimeoutException` of `RunAndCaptureText` Пойманы таким же образом.
[Восстановление от ошибок](../errors/recover-from-errors.md) объяснять `Catch.Run`.

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

- Текст UTF-8: нет никакого `StandardOutputEncoding`.
- `Environment` это `ProcessEnvironment` с использованием кода членов словаря (индексатор,
  `Add`, `Remove`, `ContainsKey`, `TryGetValue`, `Count`), а не
  `IDictionary<string, string?>`.
- No `UseShellExecute` (открытие документа с его приложением), никаких имен пользователей или паролей;
  no `Exited` событиями или `OutputDataReceived` обратный звонок, нет `GetProcesses`Программа видит только
  собственных детей.
- `Kill(entireProcessTree: true)` Убивает только программа, а не ее дети.
- На Unix программа, которая закончилась, остается зомби, пока что-то не подождет ее.
  (`WaitForExit`, `HasExited`, `ExitCode`, `Run` Формы) или конец вашей программы. .NET пожинать
  своих детей самостоятельно.
- Бросок завершает программу, если только `Catch.Run` Ждать его (см.)
  [Когда программа не может начаться](#when-a-program-cant-start)).

<a id="limits"></a>
## пределы

| Система | Начало программ |
|---|---|
| Linux, macOSAndroid, Windows | да |
| .NET (`ZeroTarget=dotnet`) | да |
| WebAssemblyДОС, UEFIМикроконтроллеры, C64 | Нет: запуск программы бросает `PlatformNotSupportedException` |

Как волокно ждет программу отличается:

- On Linux, волокна, ожидающие программы, ждут на pidfd в `Fiber.Run`Опрос, как он ждет
  на розетке.
- On macOSУ него нет пидфд, он выглядит каждые несколько миллисекунд, спя между ними.

<a id="how-it-works"></a>
## Как это работает

```text
   your program                          the child
  ┌────────────────────┐   stdin pipe   ┌──────────┐
  │  fiber: Run...  ───┼───────────────►│          │
  │                 ◄──┼── stdout pipe ─┤  git,    │
  │                 ◄──┼── stderr pipe ─┤  make... │
  │  other fibers keep │                └──────────┘
  │  running meanwhile │
  └────────────────────┘
```

Как начинается ребенок под:

| Система | Как |
|---|---|
| Linux, macOSAndroid | `fork`Затем переадресация, `chdir` и `execve` в ребенке, который не наследует ничего другого от вас |
| Windows | `CreateProcessW` с настоящими анонимными трубами, наследующими только три стандартных потока |
| .NET (`ZeroTarget=dotnet`) | `posix_spawn`Потому что `fork` не безопасен рядом с другими потоками времени выполнения |

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Типы живут в `lib/Process.cs`с `lib/ProcessNative.cs` под ним; `StreamReader`
  и `StreamWriter` в `lib/TextStreams.cs`.
- `samples/Processes.cs` Запустите каждый пример на этой странице; запустите его с помощью `./run.sh Processes`.
