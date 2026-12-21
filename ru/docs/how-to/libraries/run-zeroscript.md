> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/run-zeroscript.md)

---
title: Run rules with ZeroScript index: 8
---

<a id="run-rules-with-zeroscript"></a>
# Сделать правила с ZeroScript

Магазин хочет изменить скидку без восстановления и доставки ее приложения. C# Если это строка в файле настроек, это может быть только число, а не правило, такое как «золотые клиенты получают пятую часть».

ZeroScript Это небольшой язык программирования для таких правил. Правило - это текст: он может исходить из файла, базы данных или формы. Ваша программа компилирует его во время запуска и дает ему свои входные данные. Правило вычисляет целое число или строку и возвращает его. Он видит только значения и функции, которые ваша программа передает ему, и Он работает с бюджетом, поэтому правило, которое петляет навсегда, останавливается.

```text
 your program                         the rule (text)
 ------------                         ---------------
 Compile(rule)          ------->      if (text == "gold") {
 Start(input: 2500,                       return input - input / 5;
       text: "gold")                  }
 Run()                                return input;
 Value == 2000          <-------
```

Заказ стоит 2500 центов. Золотой клиент получает пятую скидку. Измените уровень ниже на `"silver"` и снова запустить правило. Результат меняется от
От 2000 до 2500. Ваш браузер работает ZeroScript компилятор и переводчик
локально в WebAssembly.

<div class="wasm-runner not-prose" data-wasm-runner="../../wasm/" data-exercise="ZeroScriptRunner" data-stdin="let tier = &quot;gold&quot;;&#10;let cents = 2500;&#10;if (tier == &quot;gold&quot;) { return cents - cents / 5; }&#10;return cents;">Используйте CLI ниже, если JavaScript Недоступен.</div>

Попробуй `while (true) {} return 0;` Чтобы переводчик остановился на
`FuelExhausted`Эта игровая площадка дает правило 100 000 топливных единиц,
не имеет хост-функций, а `input` нулевой и пустой `text`.

<a id="use-a-rule-in-a-net-application"></a>
## Используйте правило в a .NET приложение

Для командной строки см. [Беги. ZeroScript самостоятельно](../../zeroscript/index.md)Переводчик приходит в двух NuGet Оба компилируют один и тот же интерпретатор. Выберите один из двух пакетов сценариев для приложения:

| Пакет | Для | Версия |
|---|---|---|
| `ZeroScript` | Обычный .NET 8, 10 или 11 проект | `0.1.0-preview.9` |
| [`ZeroCSharp.Script`](#call-a-function-from-a-rule) | Проект, который также нацелен [ноль](../../concepts/glossary.md#zero03)или .NET 11 | такой же, как и `ZeroCSharp.Sdk` |

В обычном .NET Проект, установка отдельной библиотеки:

```sh
dotnet add package ZeroScript --version 0.1.0-preview.9
```

импорт `System` и `ZeroScript`Составьте один раз, затем поставьте сумму заказа и уровень в качестве данных о каждом запуске. Правило гласит, что сумма в качестве `input` и в качестве
`text`Пример предполагает неотрицательные цены в центах и округляет скидку до целого.
Цент.

<!-- sample: dotnet/Script.Consumer/Program.cs discount -->
```csharp no-check reason="Compiled and run against the NuGet package on .NET 8, 10 and 11"
var vm = new ScriptEngine();
const string rule = """
    if (text == "gold") { return input - input / 5; }
    return input;
    """;
if (vm.Compile(rule) != ScriptStatus.Ready ||
    vm.Start(input: 2500, text: "gold", fuel: 100) != ScriptStatus.Running ||
    vm.Run() != ScriptStatus.Completed)
    throw new InvalidOperationException(vm.Status.ToString());

Console.WriteLine(vm.Value); // 2000
```

Он печатает `2000`Каждый звонок возвращает `ScriptStatus`:

| Звони. | Возврат когда это работало | Что он делает |
|---|---|---|
| `Compile(rule)` | `Ready` | Собирает и проверяет правило. Оно заменяет предыдущую программу, даже когда она не срабатывает. |
| `Start(...)` | `Running` | Устанавливает входы и бюджет на один забег. |
| `Run()` | `Completed` | Запускает правило, которое не вызывает функцию асинхронизации до конца. `Value`. |

<a id="try-a-rule-in-the-sandbox"></a>
## Попробуйте правило в песочнице

Установить [автономный CLI](../../zeroscript/index.md) и выдать за правило. `42`.

```sh
echo 'let count = 3; return count * 14;' | zeroscript run - --sandbox
```

CLI поставляет те же SDK-построенные WebAssembly модуль как игровая площадка. Браузер запускает его локально. CLI запускает его в отдельном процессе Wasmtime с [Дополнительные ограничения](../../zeroscript/index.md#run-in-the-sandbox)Оба режима выставляют только `input` и `text` По правилам.

<a id="call-a-function-from-a-rule"></a>
## Вызов функции из правила

Правило ценообразования может потребовать цену из вашего каталога. Правило не должно получить сам каталог, только одна операция: "цена пункта n". Ваша программа регистрирует эту операцию под именем, и правило называет ее.

Для встроенного правила, установите [ZeroCSharp.Сценарий](https://www.nuget.org/packages/ZeroCSharp.Script) из NuGet в нулевой 003 или .NET 11 Проект. [нулевой режим](../../concepts/glossary.md#zero-mode)Используйте ту же версию, что и `ZeroCSharp.Sdk`Обе цели отправляются в одном пакете, начиная с 0,25.0.

```xml
<ItemGroup>
  <PackageReference Include="ZeroCSharp.Script" Version="0.27.0" />
</ItemGroup>
```

импорт `System`, `System.Threading`, `System.Threading.Tasks` и `ZeroScript`Здесь небольшая задержка для поиска по каталогу. Правило только видит
`price` и целое число `input`Перейдите 21 к примеру и ждите результата
чтобы получить 42. Пример резервирует -1 для отказа. В заявке сохраняйте возвращенный `ScriptStatus` Чтобы отличить отсутствующее разрешение от тайм-аута.

<!-- sample: samples/ScriptAsync.cs quote -->
```csharp no-check reason="Run by the ScriptAsync sample on native targets and .NET"
static async Task<int> Quote(int item)
{
    static async Task<int> Lookup(int id, CancellationToken token)
    {
        await Task.Delay(10, token);
        return id * 2;
    }

    const uint readPrices = 1;
    var host = new ScriptHost();
    if (!host.TryAddAsync("price", readPrices, 5, Lookup)) return -1;
    var vm = new ScriptEngine(host);
    if (vm.Compile("return await price(input);") != ScriptStatus.Ready)
        return -1;
    if (vm.Start(input: item, fuel: 7, permissions: readPrices)
        != ScriptStatus.Running) return -1;

    var status = await vm.RunAsync(timeoutMilliseconds: 1000,
                                   maxAsyncCalls: 1);
    return status == ScriptStatus.Completed ? vm.Value : -1;
}
```

<div class="fs-alt"></div>

<!-- sample: dotnet/ZeroCSharp.Script/Price.fsx quote -->
```fsharp no-check reason="Run with dotnet fsi against the .NET 11 library"
let quote (item: int) = task {
    let lookup = Func<int, CancellationToken, Task<int>>(fun id token -> task {
        do! Task.Delay(10, token)
        return id * 2
    })

    let readPrices = 1u
    let host = ScriptHost()
    if not (host.TryAddAsync("price", readPrices, 5, lookup)) then return -1
    else
        let vm = ScriptEngine(host)
        let rule = "return await price(input);"
        if vm.Compile(rule.AsSpan()) <> ScriptStatus.Ready then return -1
        elif vm.Start(input = item, fuel = 7, permissions = readPrices)
             <> ScriptStatus.Running then return -1
        else
            let! status = vm.RunAsync(timeoutMilliseconds = 1000,
                                      maxAsyncCalls = 1)
            return if status = ScriptStatus.Completed then vm.Value else -1
}
```

Что делают фигуры:

- **`ScriptHost`** выполняет функции, которые может вызывать правило. `TryAddAsync` регистры `price` с а
  Разрешение бита`readPrices`) и стоимость пяти топливных единиц.
- **`await`** в правиле идет перед каждым вызовом к функции, зарегистрированной в `TryAddAsync`.
- **`RunAsync`** Запускайте правило и начинайте поиски, которые он просит. `Run` остановится в
  смотреть с `AwaitingHost` (см. [Выберите пределы](#choose-the-limits)).

Разрешения:

- Прикрепление хоста к двигателю замораживает его функциональную таблицу.
- Каждый `Start` Нужен новый грант на разрешение. `PermissionDenied`
  Пока не забежала проверка.
- Проверитель включает вызовы в незанятых ветвях и неиспользованные функции в
  `RequiredPermissions`Проверьте эту маску против вашей собственной политики, прежде чем решить, какие биты вы должны использовать.
  грант.

<a id="query-data-and-call-a-named-method"></a>
## Запросить данные и назвать именованный метод

Схемы и связанные методы доступны в `ZeroCSharp.Script` 0.26.0 Отдельный `ZeroScript` Preview.9 предшествует им.
`ScriptInput<T>.TryAddArray` Чтобы разоблачить целочисленный массив. `StartWith` скопировать его в кучу сценария
один раз, заряжая один топливный блок за слово включая заголовок длины, плюс стоимость читателя. Сценарий может запросить копию за один проход.

```text
return order.ids.Where(id => id > 0).Sum(id => await api.price(id));
```

Использовать `host.Bind("api", client)` Для того, чтобы связать клиент, принадлежащий заявке, и
`TryAddAsync` на этом обязательном для регистрации `price`Правило может только вызывать
Зарегистрированные операции. [HttpClient пример](https://github.com/OnurGumus/zero-csharp/blob/master/libs/Script/README.md#bind-a-typed-host-object) и [шифрование запроса](../../zeroscript/language.md#query-integer-arrays).

<a id="what-the-language-has"></a>
## Что такое язык

Правило — это короткая программа: необязательные функции, затем высказывания, заканчивающиеся на `return` Это число, начинающееся с трех чисел, `input`и возвращается `15` когда
`input` 4: Это:

```text
var values = array(3);
var total = 0;
var i = 0;
while (i < 3) {
    values[i] = input + i;
    total = total + values[i];
    i = i + 1;
}
return total;
```

| Он имеет | Не имеет |
|---|---|
| 32-битные целые числа, булевы, строки до 256 единиц UTF-16 | плавающая точка, неявные конверсии |
| `let` (только для чтения) и `var` переплет, `if`/`else`, `while` | импорт, комментарии |
| массивы целых чисел, записи названных полей | записи, переданные функции, возвращенные или вложенные |
| Функции с четырьмя целыми аргументами | лямбда вне массивного запроса |
| `Where`, `Select`, `Sum`, `Count`, `Any`, `All` на целочисленных массивах, с `ZeroCSharp.Script` 0.26.0 или более поздней | - функции хоста или I/O, если ваша программа не регистрирует функции; |

Целое число арифметических обертываний на 32 бита, и деление на ноль останавливает правило с помощью
`ArithmeticError`- Вон там. [языковая ссылка](../../zeroscript/language.md) У него есть все правила.

<a id="choose-the-limits"></a>
## Выберите пределы

Чем раньше `price(input)` Пример тратит одну единицу загрузки `input`, пять на поиск и один возвращает результат. С шестью единицами поиск все еще может работать, но возврат не удается с `FuelExhausted`Неудавшееся правило не может отменить действие хозяина.

| предел | по умолчанию | Что охватывает |
|---|---|---|
| `fuel` | 100,000 | Инструкции, клиринговые массивы, копирование входов и затраты на вызов хоста |
| `heapWords` | 1,024 | Array и хранилище строк в 32-битных словах, включая заголовки |
| `stackSlots` | 64 | Промежуточные значения, разделяемые всеми активными вызовами |
| `callDepth` | 16 | Активный скрипт вызывает функцию. Установите его на ноль, чтобы отключить их. |
| `timeoutMilliseconds` | 5,000 | Вся эта `RunAsync` Призыв, в том числе ожидание |
| `maxAsyncCalls` | 16 | Звонки Async, отправленные `RunAsync`. Zero отключать их |

Составьте один раз и позвоните `Start` Для каждого нового входа. `Run` Для синхронных правил или `Step(n)` чтобы потратить максимум еще n единиц. Обе паузы на платном асинк-звонке с `AwaitingHost`Только `RunAsync` Отправляем.Читать `Value` после `Completed`или `TextValue` if `HasTextValue` Копировать результат текста перед началом очередного запуска.

<a id="decide-where-the-rule-runs"></a>
## Решите, где действует правило

Что может и не может сделать правило:

| Правило может | Правило не может |
|---|---|
| читать `input`, `text` и поля, которые регистрирует ваша программа | Читайте все остальное о вашей программе |
| Вызовите функции, которые регистрирует ваша программа, если `Start` Дали им разрешение биты | самостоятельно выполнять I/O или создавать потоки или задачи; |
| распределять массивы и струны, вплоть до `heapWords` | Пробег мимо своего топлива, стека, глубины вызова или предела кучи |

Двигатель не ограничивает то, что делает для правила ваш собственный код:

- **Пакет работает внутри вашего процесса.** Для ненадежных входных данных изолируйте как компиляцию, так и
  Бегун из Уосмтайма, выше, управляет только синхронными правилами.
  Каталог в примере.
- **Топливо оплачивает звонок, а не работу.** Функция, заряженная пятью единицами, может выполняться
  - Необходима произвольная работа.
- **Тайм-аут останавливает ожидание,** Но обратный звонок, который игнорирует его токен отмены, может продолжаться
  бегать.
- **Задачи хоста, таймеры и обратные вызовы** использовать ресурсы вне кучного бюджета правила.
  Режим держит своего распределителя в живых до окончания работы.

Двигатель ждет одной операции за раз. Чтобы параллельно выполнять правила, дайте каждому активному запуску свой двигатель и ограничьте количество рабочих.

<a id="where-to-read-more"></a>
## Где читать больше

- [Беги. ZeroScript самостоятельно](../../zeroscript/index.md)CLI, его JSON выход и его
  песочница.
- [Языковая ссылка](../../zeroscript/language.md)Каждый оператор, утверждение и ограничение.
- [Редактировать правило в VS Code](../../zeroscript/vscode.md).
- The [Язык и API-гид](https://github.com/OnurGumus/zero-csharp/blob/master/libs/Script/README.md)
  для записей, строк, вводимых полей, пределов компиляции и компактного режима.
