> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/structured-logging.md)

---
title: Write structured logs index: 9
---

<a id="write-structured-logs"></a>
# Написать структурированные журналы

Алиса спрашивает, что случилось с заказом 42. Поиск по "42" также находит заказ 142 и сообщения о количестве 42. Поиск по "Алисе" находит каждый заказ, который она когда-либо размещала.

Теперь вы можете попросить события, которые будут называться "поле" каждого факта.
`orderId` 42. Вы можете изменить формулировку сообщения позже.
Не нарушая этого поиска. `ZeroCSharp.Logging` Помещает одно событие на каждую линию вывода в качестве объекта JSON.

Использовать `ZeroCSharp.Logging` из NuGet - с SDK 0.26.0 или более поздней версией. - Упаковка нацелена на 003 и, при упаковке с SDK 11, .NET 11. Для нулевого проекта, который работает .NETиспользовать
`-p:ZeroTarget=dotnet -p:ZeroDotnetTypes=Net`.

```xml
<ItemGroup>
  <PackageReference Include="ZeroCSharp.Logging" Version="$(ZeroSdkVersion)" />
</ItemGroup>
```

<a id="write-an-event"></a>
## Написать событие

импорт `Zero.Logging`Передай письменный поток как `output`- Используй.
`Console.OpenStandardError()` для диагностики, или потока файлов или памяти.
Звонящий владеет потоком и решает, когда его смыть и утилизировать.

<!-- sample: sdk/test/fixtures/logging/Program.cs order -->
```csharp no-check reason="Built by the logging SDK test from the package"
var log = new Logger(output, LogLevel.Info);
bool written = log.Info("OrderCreated")
    .Int("orderId", 42)
    .String("customer", "Alice")
    .Float("amount", 125.50)
    .Write();
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/loggingfs/Program.fs order -->
```fsharp no-check reason="Built by the logging SDK test from the package"
let log = Logger(output, LogLevel.Info)
let written =
    log.Info("OrderCreated")
        .Int("orderId", 42)
        .String("customer", "Alice")
        .Float("amount", 125.50)
        .Write()
```

Обе программы пишут одну и ту же строку.

```json
{"level":"info","event":"OrderCreated","orderId":42,"customer":"Alice","amount":125.5}
```

`Int` принимает подписанное 32- или 64-битное целое число, `Float` Двойной, `Bool` a
Булева и `String` Ниточка, ниточка, NaN Бесконечность становится ДЖОНОМ
`null`Цитаты, обратные удары, контрольные персонажи и не-ASCII персонажи
Используйте JSON Unicode. Непревзойденная суррогатная мать становится U+FFFD. Выберите различные названия полей. Запасы лесозаготовителей `level` и `event` Не проверяет дубликаты среди других полей.

<a id="filter-events-and-bound-memory"></a>
## Фильтр событий и связанная память

Уровни являются `Trace`, `Debug`, `Info`, `Warning`, `Error` и `Critical`, в порядке возрастания. Минимальный уровень по умолчанию `Info`Установить `log.Minimum` to `LogLevel.None` Чтобы заставить замолчать лесоруба. Отфильтрованное событие пропускает форматирование. Аргументы все еще работают, так что проверьте `log.IsEnabled(LogLevel.Debug)` Перед тем как вычислить дорогостоящую диагностическую ценность.

Каждый лесоруб повторно использует один буфер. `capacity`, по умолчанию 512 байтов включая выходы, замыкающую скобу и новую линию. Форматы регистратора в этот буфер без построения строки сообщения. Поток и выражения, которые вычисляют значения поля, могут выделять.

`Write()` посылает полную строку в одном синхронном потоке записи.
возвращает ложный, не вызывая поток, когда событие фильтруется, слишком велико, имеет нулевое имя или ключ, использует зарезервированный ключ или уже было написано или заменено.

Используйте один регистратор на независимого автора. Завершите событие, прежде чем начинать другое включенное событие на том же регистраторе. Новое событие заменяет старое. Сохраните событие локальным и закончите его, прежде чем уступить другому волокну или нитке, которая использует регистратор. Если авторы разделяют поток, координируйте свои записи.

[DotNetProve Проверяет пространство, зарезервированное для конца каждой линии и
Кодер эвакуации Unicode](../errors/prove-with-contracts.md#prove-the-optional-libraries-size-checks).
