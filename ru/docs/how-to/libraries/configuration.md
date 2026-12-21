> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/configuration.md)

---
title: Layer application settings index: 9
---

<a id="layer-application-settings"></a>
# Настройки более простых приложений

Службе нужен порт по умолчанию, другой на машине, на которой она развернута, и способ переопределить оба для одного запуска. Написание этого вручную означает чтение файла, затем окружения, затем аргументов и решение каждый раз, какой из них выигрывает.

`ZeroCSharp.Configuration` Это делается с помощью API .NET's
`Microsoft.Extensions.Configuration`Каждый источник устанавливает только те ключи, которые он знает, и источник
Позже он выиграл у тех, кто был до него:

```text
 settings.json       local.json      environment variable         argument
 Server:Port=2000    (no file)       ..._Server__Port=3000        --Server:Port=4000
        │                │                    │                          │
        └────────────────┴──── later wins ────┴──────────────────────────┘
                                                              Server:Port is 4000
```

<details class="lesson">
<summary>Если вы удалите аргумент командной строки, какой порт выиграет?</summary>

Переменная окружения по-прежнему поставляет 3000. Удалите это тоже, и служба использует 2000 из файла. Значение для `Server:Port` Меняется только эта установка. `Server:Name` Он может быть получен из оригинального файла.

</details>

Использовать `ZeroCSharp.Configuration` С SDK 0.26.0 или более поздней версии.

<a id="read-a-port-from-four-places"></a>
## Посмотреть Порт из четырех мест

Поставьте файл под названием `settings.json` В папке программа запускается:

```json
{
  "Server": { "Port": 2000, "Name": "demo" }
}
```

Перечислите источники, наименее важные. `args` Это массив `Main` Получает.

<!-- sample: sdk/test/fixtures/configuration/Program.cs configuration -->
```csharp no-check reason="Built by the configuration SDK test with the NuGet package"
var settings = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("settings.json")
    .AddJsonFile("local.json", optional: true)
    .AddEnvironmentVariables("ZERO_CONFIG_TEST_")
    .AddCommandLine(args)
    .Build();
int port = settings.GetValue<int>("Server:Port", 8080);
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/configurationfs/Program.fs configuration -->
```fsharp no-check reason="Built by the configuration SDK test with the NuGet package"
let settings =
    ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("settings.json")
        .AddJsonFile("local.json", optional = true)
        .AddEnvironmentVariables("ZERO_CONFIG_TEST_")
        .AddCommandLine(args)
        .Build()
let port = settings.GetValue<int>("Server:Port", 8080)
```

Что? `port` И имя сервера выглядит так:

| Кроме файла выше | Порт | Имя сервера |
|---|---|---|
| ничего | 2000 | демонстрационный |
| переменная `ZERO_CONFIG_TEST_Server__Port=3000` | 3000 | демонстрационный |
| Эта переменная и аргумент `--Server:Port=4000` | 4000 | демонстрационный |

Имя это `demo` Каждый раз: ни один из последующих источников не упоминает об этом, поэтому значение файла остается.

<a id="add-the-package"></a>
## Добавить пакет

Добавить ссылку на a C# or F# Проект и импорт `Microsoft.Extensions.Configuration`.

```xml
<ItemGroup Condition="'$(ZeroTarget)' != 'dotnet'">
  <PackageReference Include="ZeroCSharp.Configuration" Version="$(ZeroSdkVersion)" />
</ItemGroup>
```

Это условие имеет значение только в том случае, если проект
[построенный как .NET программа](../platforms/build-for-dotnet.md)Там же, собственные пакеты Microsoft
Сделайте эту работу: `Microsoft.Extensions.Configuration.Json`, `.EnvironmentVariables`,
`.CommandLine` и `.Binder`.

<a id="the-sources"></a>
## Источники

Ключ — это путь с толстыми кишками, такими как `Server:Port`Ключи игнорируют дело.

| Источник | Добавлено с | Как там пишется ключ |
|---|---|---|
| Файл JSON | `AddJsonFile("settings.json")` | Вложенные объекты: `{ "Server": { "Port": 2000 } }` |
| Файл, который может отсутствовать | `AddJsonFile("local.json", optional: true)` | то же самое |
| переменные среды | `AddEnvironmentVariables("PREFIX_")` | `PREFIX_Server__Port`Префикс удаляется и `__` становится `:` |
| аргументы | `AddCommandLine(args)` | `--Server:Port=4000` |
| Пары в программе | `AddInMemoryCollection(pairs)` | Сам ключ |
| Джон из потока | `AddJsonStream(stream)` | UTF-8 JSON, как в файле |

Последние два - для программы без файловой системы. Держите поток открытым до тех пор, пока не появится новая программа. `Build()` Строитель закрывает его, когда чтение не удается.

<a id="read-the-result"></a>
## Прочитайте результат

Держите строителя выше и замените строку, которая читает `port` С файлом и перезаписями из примера, оба имени являются `"demo"` Порт является `4000`Чтобы увидеть `8080`Удалите порт из любого источника, включая JSON.

```csharp no-sample
string name = settings["Server:Name"];               // "demo"
string same = settings.GetSection("server")["name"]; // keys ignore case
int port = settings.GetValue<int>("Server:Port", 8080);  // 8080 if absent
```

- **`GetValue<T>`** преобразует текст в строки, булевы, целые числа, плавающие точки
  Цифры, десятичные числа, ПУИ и промежутки времени. Ключ, который отсутствует или не имеет значения, дает обратный результат.
  Значение, которое есть, но неправильно, например, `eight` Для портвейна, бросок
  `InvalidOperationException`.
- **`GetSection`** на несуществующий раздел возвращает один с нулевым значением и без
  Дети. `GetRequiredSection` Вместо этого отказывается.
- **`GetChildren()`** - У детей из массива JSON есть число
  ключи и приходят в цифровом порядке, поэтому пункт 2 идет перед пунктом 10.

<a id="where-the-settings-live"></a>
## Где живут настройки

Постройте настройки один раз, при запуске. Они являются обычными объектами, поэтому, где они сделаны, решает, как долго они живут: постройте их в одном месте.
[объектная область](../../concepts/glossary.md#object-scope) который остается открытым до последнего
читать или за пределами любого объема, если они необходимы для всего прогона. Результат больше не нуждается в строителе один раз `Build()` Он вернулся.

Две детали для программы, которая смешивает распределители:

- Пара в памяти и аргументы, которые приходят от другого распределителя, копируются, когда они находятся в памяти.
  В противном случае застройщик прочитает их в `Build()`.
- Написание настройки через индексатор (`settings["key"] = value`) в то время как другой распределитель
  текущие копии строки в распределитель, в который были встроены настройки.

<a id="limits-and-differences"></a>
## Пределы и различия

- **Никакого просмотра файлов, никакой автоматической перезагрузки, никакой привязки к объектам.** Чтение ценностей с помощью
  `GetValue`.
- **Неисправный JSON провалился `Build()`**, также в файле, отмеченном как опция.
  Файл, которого там нет.
- **На DOS и UEFI** Отсутствующий файл не может быть указан из любой другой неспособности открыть его, поэтому
  Каждый неудавшийся открытый дополнительный файл оставляет предыдущие настройки на месте.
- **Переменные окружающей среды** читать дальше Linux, macOSAndroid и WindowsВ другом месте, где
  Источник не добавляет ключей.
- **Написание ключа в `GetChildren()`** Это один из самых важных источников
  Вот оно. Добавить `SERVER:PORT` после `server:port` Путь как бы указывает путь `SERVER:PORT`.
- **Один заказ отличается от .NET 11.** С обоими `-2147483648` и `2147483647` Как ключи в
  Один из них, отрицательный, стоит на первом месте, и .NET 11 может быть возвращено обратное положение.
  Индексы массивов никогда не бывают отрицательными, поэтому обычный JSON не влияет.
- **On .NET**проходя .NETСобственные потоки к `AddJsonStream` Проект, построенный с
  [`ZeroDotnetTypes=Net`](../../concepts/glossary.md#zerodotnettypes).

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей с клоном хранилища.

Чтобы протестировать локальную версию, создайте ее с помощью `sdk/pack.sh` Используйте папку, которую он пишет,
`sdk/feed`Как и NuGet Источник.

`sdk/test/run.sh configuration` строит и управляет C# и F# Примеры выше. .NET
SDK 11, установленный на нем, также работает C# Проверка поставщиков Microsoft.
