> Машинный перевод · [Оригинал](../../../docs/from-dotnet/check-compatibility.md)

---
title: Check compatibility index: 1
---

<a id="check-compatibility"></a>
# Проверьте совместимость

Прежде чем вы перенесете проект на [нулевой режим](../concepts/zero-mode.md)Вы хотите знать, сколько будет ломаться и где. `dotnet zero check` - говорит, не меняя проект. - Дай ему регулярное C# or F# Он спрашивает MSBuild, какие файлы компилирует проект, копирует список в временный проект с нулевым значением и компилирует его там. Затем он читает источники для трех вещей, которые режим нулевого делает по-другому: отражение, `catch` Блоки и петли, которые распределяются. Оригинальный проект остается таким, как есть.

Результатом является отчет: что не компилируется, а что компилируется, но нуждается в более внимательном рассмотрении.
[Порт .NET программа](port-a-dotnet-program.md) Показывает, что с ним делать, шаг за шагом.

<a id="install-the-checker"></a>
## Установить шашки

Чекер является .NET инструмент на NuGet, `ZeroCSharp.Check`Ему нужно .NET SDK 10.0.400 или новее, как и нулевой SDK.

```bash
dotnet tool install --global ZeroCSharp.Check
```

Чтобы использовать навыки, связанные с Codex или Claude Code, см.
[Следите за обновлениями инструментов](../how-to/write-with-claude-code.md#follow-tool-updates).

Версия инструмента является версией `ZeroCSharp.Sdk` Первый чек загружает этот пакет SDK и, для C#, пакет компилятора, который он использует. NuGet Захватывайте их.

<a id="run-it"></a>
## Беги.

В каталоге вашего приложения дайте путь к одному проекту:

```bash
dotnet zero check MyApp.csproj
```

<div class="fs-alt" data-format="bash"></div>

```bash
dotnet zero check MyApp.fsproj
```

Проект, который нацелен на несколько фреймворков, имеет разные списки файлов и ссылки для каждого. Затем шашка останавливается и просит вас выбрать один из них. `--framework`:

```bash
dotnet zero check Engine/Engine.csproj --framework net11.0
```

<div class="fs-alt" data-format="bash"></div>

```bash
dotnet zero check Engine/Engine.fsproj --framework net11.0
```

Проверка выполняется MSBuild по проекту, поэтому запустите ее по проектам, которым вы доверяете, как и любой команде MSBuild.

<a id="an-example-run"></a>
## Примерный забег

Вот он. C# программа, которую используют собственные тесты шашки. `Program.cs` Консольный проект с `<TargetFramework>net10.0</TargetFramework>`:

<!-- sample: sdk/test/fixtures/portcheck/cs/Review.txt file -->
```csharp
for (int i = 0; i < 10; i++)
{
    try { Console.WriteLine(new int[i].Length); }
    catch (Exception) { Console.WriteLine("failed"); }
}
Console.WriteLine(typeof(int).GetProperties());
Console.WriteLine(Environment.WorkingSet);
```

В нем есть что-то для большинства разделов доклада: `catch` (строка 4), массив, выполненный в петле
(линия 3), вызов отражения (линия 6) и режим нулевого свойства не имеет (линия 7).
SDK 0.27.0 сообщает об этом и выходит с кодом 1:

```text
Zero compatibility report for App.csproj (net10.0)
1 source file checked with ZeroCSharp.Sdk/0.27.0

Missing names or APIs (2)
  Program.cs(6,31): error CS1061: 'Type' does not contain a definition for
  'GetProperties' and no accessible extension method 'GetProperties'
  accepting a first argument of type 'Type' could be found (are you missing
  a using directive or an assembly reference?)
  Program.cs(7,31): error CS0117: 'Environment' does not contain a
  definition for 'WorkingSet'

Other Zero compile errors (0)

Dependencies to verify separately (0)

Possible reflection (1)
  Program.cs(6,19) Check GetProperties for runtime reflection. Consider
  generated code or explicit cases.

Exception handling differences (1)
  Program.cs(4,5) catch is skipped. Return an error or use Catch.Run.

Possible allocations in loops (1)
  Program.cs(3,29) Possible allocation in a loop. Check the native allocation
  report.

Source check only. Build and run on the native target to check behavior and
memory.
```

Каждый вывод - это одна строка, сначала файл, строка и столбец. Длинные строки обернуты здесь. Две ошибки компиляции появляются, когда компилятор их печатает, а каталог проекта снят с пути: режим нулевой `Type` не имеет `GetProperties`и его `Environment` no
`WorkingSet`Раздел "Предупреждения компилятора" появляется после "Другого" Zero "ошибки компиляции", когда
Есть предостережения.

In F#У тех же самых видов результатов есть свои собственные сообщения:

```text
Exception handling differences (1)
  Review.fs(3,5) Synchronous try/with is skipped. Use Result or Catch.Run.
```

Команда выходит с одним из трех кодов:

| Код выхода | значение |
|---|---|
| `0` | Нечего докладывать. |
| `1` | Есть выводы для обзора, включая предупреждения или зависимости для проверки. |
| `2` | Проверка не могла работать: например, SDK не был доступен, проекта не существует, или нужно выбрать фреймворк. |

<a id="what-to-do-with-each-finding"></a>
## Что делать с каждым открытием

Начните с зависимостей. Недостающий тип может исходить из другого проекта или пакета, который временная сборка оставила. Проверьте этот проект самостоятельно, прежде чем переписывать код, который его называет.

| Раздел | Что это значит | Сделай это. |
|---|---|---|
| Пропущенные имена или API | Компилятор не может определить тип, имя или член: CS0117, CS0234, CS0246, CS1061 или F# FS0039. | Проверить зависимости, `using` Сначала строки и орфография. Потом посмотрите на API. [Что использовать вместо](what-to-use-instead.md). |
| другой Zero компилировать ошибки | Все остальные ошибки от C# or F# Компилятор и нулевой SDK, с его расположением, когда компилятор выдает один. | Смотрите код в [Построить ошибки](port-a-dotnet-program.md#build-errors). |
| Предупреждения компилятора | Предупреждения о том же здании, только когда есть некоторые. | Читайте их так, как вы бы их прочли в любом здании. |
| Зависимости для проверки отдельно | В докладе говорится, что в случае наличия каких-либо элементов в тексте могут быть указаны имена, которые отсутствуют в тексте выше. | Ищите A `zero03` Для вашего проекта, проверьте его отдельно или переместите этот компонент тоже. |
| Возможное отражение | Звонок по имени `GetProperties`, `GetProperty`, `GetFields`, `GetField`, `GetMethod`, `GetMethods`, `GetCustomAttribute`, `GetCustomAttributes`, `GetConstructor`, `GetConstructors`, `GetTypes`, `MakeGenericType`, `MakeGenericMethod`, `GetUnionCases`, `GetRecordFields` or `Activator.CreateInstance`. | Сначала проверьте получателя, и он сам сопоставит имена, так что даже [`Zero.Reflection`](../how-to/libraries/use-reflection.md) Звонки могут появиться. .NET API, использовать явный код, сгенерированный код или поддерживаемый `Reflect` запрос. |
| Разница в обращении с исключениями | A C# `catch` or `finally`или какой-либо F# `try`/`with` or `try`/`finally` Это не находится внутри `task`, `backgroundTask` or `async` В нулевом режиме броск пропускает их. | Возврат ошибки (а) `Try…` метод, а `Result`) для неудач, которые вы ожидаете или используете [`Catch.Run`](../how-to/errors/recover-from-errors.md)Уборка снаружи. `Catch.Run`. |
| Возможные выделения в петлях | `new`, массив или выражение коллекции (в F#, также список или запись внутри `for`, `foreach`, `while` or `do` петля. | Пока ничего. Построй программу, потом померь с туземцем. [Отчет о распределении](../how-to/memory/find-memory-leaks.md#objects-that-pile-up-on-the-heap)Попробуй. `Temporary.Open()` внутри петли, которая растет ([Шаг 4 в порту](port-a-dotnet-program.md#step-4-stop-the-leaks-where-they-matter)). |

The F# строители `task`, `backgroundTask` и `async` Обработайте сами исключения, поэтому обработчик в теле одного не сообщается. Обработчик в локальной функции или состоянии внутри строителя все еще сообщается: строитель не переводит их.

<a id="what-still-needs-a-test"></a>
## Что еще нужно проверить

Проверка - это компиляция и считывание источника. Она ничего не связывает и не запускает. Чистый отчет означает, что код компилируется в нулевом режиме, а не то, что он ведет себя так же.

Что использует временная сборка:

- Оценка проекта `Compile` элементов, их констант и `ZERO` символ. F#также
  `CompileBefore` и `CompileAfter` Файлы, в порядке `CompileOrder` отдает.
- Проект C# `using` импорта, например, `System.IO`Но не консоль шаблона
  Имплицитный HTTP импорт.
- Генераторы источника SDK нулевого уровня.

Пользовательские шаги сборки, файлы, добавленные целевыми объектами сборки, и сторонние генераторы могут изменить результат полной сборки.

Последние три раздела приходят от чтения синтаксиса. Они могут пропускать косвенные вызовы, распределения в функциях помощника, захваченных переменных и другой работы компилятора. Одно выражение также может отображаться в двух разделах, поэтому добавление подсчетов завышает, сколько код должен измениться.

Чтобы проверить поведение, [портировать один компонент](port-a-dotnet-program.md) и запускать одни и те же входы, случаи отказа и длинные петли в обеих сборках. [слово "контрольный"](first-port.md) Показывает, что сравнивать.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

Чтобы использовать шашку, построенную из вашего клона, упакуйте ее в местный корм и установите оттуда, с помощью .NET SDK 10.0.400 или новее:

```bash
dotnet pack sdk/ZeroCSharp.Check -o sdk/feed
dotnet tool install --global --source ./sdk/feed ZeroCSharp.Check
```

Пример, приведенный выше, является `port check` испытание `sdk/test/run.sh`С его проектами в
`sdk/test/fixtures/portcheck/`.
