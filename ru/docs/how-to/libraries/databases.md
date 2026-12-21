> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/databases.md)

---
title: SQLite and PostgreSQL index: 7
---

<a id="sqlite-and-postgresql"></a>
# SQLite и PostgreSQL

Программа, которая хранит данные между запусками, должна где-то их поместить. Файл SQLite - это самое простое место: один файл, без сервера. Когда несколько процессов или машин обмениваются данными, они подключаются к одному файлу. PostgreSQL Вместо этого сервер.

Два пакета приводят эти базы данных в [нулевая программа](../../concepts/glossary.md#zero-mode), с классами .NET Программы уже используются: `SqliteConnection` из `Microsoft.Data.Sqlite` и
`NpgsqlConnection` из `Npgsql`Они охватывают подмножество ADO.NET (`DbConnection`,
`DbCommand`, `DbDataReader`, `DbTransaction`), в C# и F#на родном Linux и macOS.

<a id="install-one-provider"></a>
## Установить одного провайдера

С SDK 0.25.0 или более поздней версии установите поставщика, который вам нужен. NuGet В той же версии, что и SDK. Для SQLite добавьте ссылку на ваш проект.

```xml
<ItemGroup Condition="'$(ZeroTarget)' != 'dotnet'">
  <PackageReference Include="ZeroCSharp.Data.Sqlite" Version="$(ZeroSdkVersion)" />
</ItemGroup>
```

Для PostgreSQLиспользовать `ZeroCSharp.Data.PostgreSql` В одном и том же списке каждый провайдер
`ZeroCSharp.Data`которые обеспечивают общие виды в `System.Data` и `System.Data.Common`.
Оба провайдера независимы: программа может ссылаться на один или оба.

Пакет вызывает собственную клиентскую библиотеку C базы данных, так что библиотека должна быть установлена:

| 003 пакет | Linux пакет мер по развитию | Напиток | .NET Пакет и пространство имен |
|---|---|---|---|
| `ZeroCSharp.Data.Sqlite` | `libsqlite3-dev` (SQLite 3.37+) | `sqlite` | `Microsoft.Data.Sqlite` |
| `ZeroCSharp.Data.PostgreSql` | `libpq-dev` | `libpq` | `Npgsql` |

- SDK связывает нативную клиентскую библиотеку. Установите ее на машину, которая запускает программу
  И тоже.
- Если линкер не может найти библиотеку, установите `ZeroLibraryPath` в его кладовке, например,
  `/opt/homebrew/opt/sqlite/lib`.
- Условие на `ItemGroup` Это важно только в том случае, если проект
  [построенный как .NET программа](../platforms/build-for-dotnet.md)Для того, чтобы создать тот же источник
  .NET, ссылаться на оригинал провайдера (последняя колонка).

<a id="bind-a-value"></a>

<a id="run-a-query"></a>
## Задать вопрос

Перед добавлением таблиц проверьте, может ли число совершить переход от вашей программы к SQLite и обратно. Если это работает, вы протестировали соединение, передав значение команде и прочитав ее результат. Никаких данных настройки не требуется.

Запрос `SELECT @answer` SQLite возвращает вам ценность, которую вы предоставляете
`@answer`Это же а **параметр**, названное место для значения в запросе.
Мы поставляем 42. `:memory:` Используйте путь файла, когда вы хотите, чтобы таблицы выжили, закрывая соединение.

импорт `System.Data` и `Microsoft.Data.Sqlite`.Группы транзакций, которые вы хотите совершить вместе. В этом примере используется только одна.

<!-- sample: sdk/test/fixtures/database/Program.cs sqlite -->
```csharp no-check reason="Built by the database SDK test"
using var db = new Microsoft.Data.Sqlite.SqliteConnection(
    "Data Source=:memory:");
db.Open();
using var tx = db.BeginTransaction(IsolationLevel.Serializable);
using var cmd = db.CreateCommand();
cmd.Transaction = tx;
cmd.CommandText = "SELECT @answer";
cmd.Parameters.AddWithValue("@answer", 42);
long answer = (long)cmd.ExecuteScalar();
tx.Commit();
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/databasefs/Program.fs sqlite -->
```fsharp no-check reason="Built by the database SDK test"
use db = new SqliteConnection("Data Source=:memory:")
db.Open()
use tx = db.BeginTransaction(IsolationLevel.Serializable)
use cmd = db.CreateCommand()
cmd.Transaction <- tx
cmd.CommandText <- "SELECT @answer"
cmd.Parameters.AddWithValue("@answer", 42) |> ignore
if unbox<int64> (cmd.ExecuteScalar()) <> 42L then failwith "scalar"
tx.Commit()
```

`answer` 42 года. `ExecuteScalar` возвращает целое число SQLite как `long`.

Тот же запрос на PostgreSQL соединяется с строкой соединения, и ее параметры нумеруются (`$1`, `$2`, ...) вместо имени. Ценности связаны по порядку, без имени. Здесь результат - это `int`:

```csharp no-sample
using var db = new Npgsql.NpgsqlConnection(
    "Host=localhost;Database=example;Username=app");
db.Open();
using var cmd = db.CreateCommand();
cmd.CommandText = "SELECT $1";
cmd.Parameters.AddWithValue(42);
int answer = (int)cmd.ExecuteScalar();
```

Используйте простые нецитируемые опции в строке соединения. Поставщик принимает хост, порт, базу данных, имя пользователя, пароль, SSL-режим, корневой сертификат и имя приложения. libpq обрабатывает аутентификацию и TLS.

<a id="commands-and-parameters"></a>
## Командные и параметры

| To | Звони. |
|---|---|
| писать`INSERT`, `UPDATE`, `DELETE`, `CREATE`) | `ExecuteNonQuery()` |
| получить первое значение результата | `ExecuteScalar()` |
| читать строки | `ExecuteReader()`Тогда `Read()` Пока не вернется `false` |
| многократно повторять одно утверждение с новыми ценностями; | `Prepare()` один раз, затем изменить значения параметров |

- Используйте одно заявление в команде.
- Связывающие целые числа, двойные числа, булевы, текст, байтовые массивы и `DBNull.Value`.
- Порядковые столбцы начинаются с нуля.
- Проверить `IsDBNull(i)` Перед тем, как читать нулевую колонку.

<a id="read-many-rows-without-growing-the-heap"></a>
## Прочитайте много строк, не увеличивая кучу

В нулевой программе нет мусоросборщика, поэтому каждая строка, возвращаемая запросом, остается в памяти, пока что-то не освободит его. Закрытие считывателя высвобождает его родной результат. Строки и байтовые массивы, которые вы читаете из него, имеют отдельную жизнь: `GetString` и `GetValue` распределять копии текста и сгустки в текущем
[объектная область](../../concepts/glossary.md#object-scope)Область памяти, которая возражает
Если запрос уже имеет объектный охват, вы можете использовать его для всего запроса.

Для длительного сканирования повторно использовать буфер или открыть область на строку. Оба подхода работают с SQLite и SQLite. PostgreSQL. [Память](../../concepts/memory.md) Объясняет масштабы и
[арены](../../concepts/glossary.md#arena).

- PostgreSQL все еще буферизирует полный исходный результат. Ограничьте запрос или приведите партии
  И память эта тоже сковала.

<a id="reuse-a-buffer"></a>
### Повторное использование буфера

Эти два метода копируют столбец в `Span<byte>` Они не в состоянии помочь. .NET's
`DbDataReader`Они не выделяют управляемые объекты на успешных чтениях или коротких буферах.

| метод | SQLite | PostgreSQL |
|---|---|---|
| `TryCopyUtf8` | Текст | текст, варчар, чар и имя |
| `TryCopyBytes` | БЛОБ | байт с выходом Hex по умолчанию |

Этот пример подсчитывает имена, начинающиеся с строчки `o`Первая колонка содержит не более 256 байт UTF-8 на имя. C# Положи буфер на стек. F# Выделяет один массив перед петлей.

<!-- sample: sdk/test/fixtures/database/Program.cs copy-utf8 -->
```csharp no-check reason="Built by the database SDK test"
Span<byte> buffer = stackalloc byte[256];
int matches = 0;
while (reader.Read())
{
    if (reader.IsDBNull(0)) continue;
    if (!reader.TryCopyUtf8(0, buffer, out int size))
        throw new InvalidOperationException("Name exceeds 256 bytes.");
    if (size > 0 && buffer[0] == (byte)'o') matches++;
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/databasefs/Program.fs copy-utf8 -->
```fsharp no-check reason="Built by the database SDK test"
let countMatches (reader: DbDataReader) =
    let buffer = Array.zeroCreate<byte> 256
    let mutable matches = 0
    while reader.Read() do
        if not (reader.IsDBNull(0)) then
            let mutable size = 0
            if not (reader.TryCopyUtf8(0, Span<byte>(buffer), &size)) then
                failwith "Name exceeds 256 bytes."
            if size > 0 && buffer.[0] = byte 'o' then
                matches <- matches + 1
    matches
```

Последний аргумент дает счет байта, исключая любого терминатора. На успех читайте только первый `size` байты.

| Дело | Что происходит |
|---|---|
| ценность соответствует | возврат `true`байты остаются действительными после `Read()` or `Close()` Пока вы не перезапишете буфер |
| Буфер слишком мал | возврат `false`, оставляет буфер нетронутым и сообщает требуемый размер; повторите на том же ряду |
| Пустая ценность | Успешно с нулевыми байтами |
| SQL NULL или столбец другого типа | бросать `InvalidCastException` |

Номера и булеаны не нуждаются в буфере:

- `GetInt32`, `GetInt64`, `GetDouble` и `GetBoolean` читать поддерживаемые числовые и булевские
  Позволяет избегать бокса и напрямую. PostgreSQL анализирует эти значения непосредственно из результата
  байты.
- `GetValue` и `ExecuteScalar` возвращение `object` Может создавать ценности.
- Открытие соединения, выполнение команды и создание считывателя все равно выделяют.

<a id="reuse-one-arena-for-consecutive-scopes"></a>
### Повторное использование одной арены для последовательных областей

Читатель остается открытым через ряды. Каждое имя необходимо только до тех пор, пока его длина не будет добавлена к `characters`Временная проверка не может проверить `reader.GetString(0)`Для этого создайте одну арену и откройте объектный прицел для каждого ряда. Закройте его перед следующим `Read()` И уничтожьте арену после сканирования.

```text
 arena "rows"   [ row 1's string ]                 scope 1 open
                ^ rewound when scope 1 closes
                [ row 2's string ]                 scope 2 reuses the space
                ^ rewound when scope 2 closes
                ...
 after the loop: rows.Destroy() frees the whole arena
```

Открытие сферы является [небезопасный](../../concepts/glossary.md#unsafe-and-safety-comments) потому что компилятор не может сказать, ускользает ли ссылка на строку. Хранение ее во внешнем объекте или передача ее на незавершенную работу оставит ссылку на память, следующую строку можно повторно использовать. Здесь первая колонка ненулевая и выживает только количество символов.

<!-- sample: sdk/test/fixtures/database/Program.cs row-scopes -->
```csharp no-check reason="Built by the database SDK test"
Arena rows = Arena.Create(4096);
int characters = 0;
while (reader.Read())
{
    Arena.ObjectScope row;
    // SAFETY: only a count escapes.
    unsafe { row = rows.OpenObjectScope(); }
    using (row)
    {
        string name = reader.GetString(0);
        characters += name.Length;
    }
}
unsafe { rows.Destroy(); } // SAFETY: all row scopes have closed.
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/databasefs/Program.fs row-scopes -->
```fsharp no-check reason="Built by the database SDK test"
[<Safety "Only a count leaves each row scope.">]
let countCharacters (reader: DbDataReader) =
    let rows = Arena.Create(4096un)
    let mutable characters = 0
    while reader.Read() do
        use _ = rows.OpenObjectScope()
        let name = reader.GetString(0)
        characters <- characters + name.Length
    rows.Destroy()
    characters
```

Если обработка строки вызывает помощников, передайте арену и считыватель методу, отмеченному
`[NoEscape]` in C# or `[<NoEscape>]` in F#. [Проверить жизнь строк](../errors/prove-with-contracts.md#check-row-lifetimes-with-noescape)
Показать, как бегать [DotNetProve](../../concepts/glossary.md#dotnetprove) О том, как и как сохранить струну с `CopyOut`.

<a id="choose-the-isolation-level"></a>

<a id="transactions"></a>
## Транзакции

Пройти `IsolationLevel` to `BeginTransaction`как в [Задать вопрос](#run-a-query)Установите каждую команду `Transaction` Возвращенный объект.

- Заканчивайте чтение и распоряжайтесь читателем перед другой командой или обязательством.
- Обратный возврат, удаление незавершенной транзакции или закрытие сделки
  Связь отбрасывает изменения.
- Используйте API транзакций для управления транзакциями. Вложенные транзакции и точки сохранения
  Неподдерживаемый.

Две базы данных по-разному относятся к уровням:

| Просьба | SQLite с частным кэшем | PostgreSQL |
|---|---|---|
| Неисправность или неуточненная | Сериализируемый | ReadCommitted |
| ReadUncommitted | Сериализируемый | Доклады ReadUncommittedведет себя как ReadCommitted |
| ReadCommitted | Сериализируемый | ReadCommitted |
| RepeatableRead | Сериализируемый | RepeatableRead |
| Снимок | отвергнутый | Снимок Snapshot, использует RepeatableRead |
| Сериализируемый | Сериализируемый | Сериализируемый |
| Хаос или неизвестность | отвергнутый | отвергнутый |

SQLite начинается с `BEGIN IMMEDIATE`Который немедленно оставляет за собой автора.

<a id="async-methods"></a>
## Методы асинхронизации

Каждый звонок имеет свой `async` Близнецы: `OpenAsync`, `ExecuteNonQueryAsync`, `ExecuteScalarAsync`,
`ExecuteReaderAsync`, `ReadAsync`, `BeginTransactionAsync`, `CommitAsync` и
`RollbackAsync`.

```csharp no-sample
await db.OpenAsync();
using var cmd = db.CreateCommand();
cmd.CommandText = "SELECT count(*) FROM items";
long count = (long)await cmd.ExecuteScalarAsync();
```

- Держите каждое соединение на одном рабочем и ожидайте операции, прежде чем использовать его повторно.
- SQLite-звонки могут блокировать планировщик, часть библиотеки, которая позволяет другим ждать работы.
  Беги.
- PostgreSQL Использует неблокирующий libpq с 30-секундным лимитом ожидания и буферизирует результат.

<a id="when-a-failure-stops-the-work"></a>
### Когда неудача останавливает работу

В нулевом режиме a `catch` Блок никогда не работает.
[`Catch.Run`](../../concepts/glossary.md#catch.run) Запускает фрагмент кода и возвращает
Исключение, которое он бросил. Неудача в владении `Catch.Run` или метод асинхронизации выпускает свои открытые читатели и откатывает свои незавершенные транзакции. `using` or
`use`.

<a id="limits-and-differences"></a>
## Пределы и различия

| | SQLite | PostgreSQL |
|---|---|---|
| Параметры | Названо: `@answer`, `AddWithValue("@answer", 42)` | нумеровано: `$1`, `AddWithValue(42)` в порядке |
| Связанное целое число, прочитанное назад `ExecuteScalar` | `long` | `int` |
| Изоляция по умолчанию | Сериализируемый | ReadCommitted |
| Ждем звонков | Может блокировать планировщик | неблокирующий, 30-секундный лимит ожидания |

- **Платформы**Родной Linux и macOS.
- **PostgreSQL буферы полного нативного результата** каждого запроса.
- **Одно заявление по команде.**
- **Никаких вложенных транзакций или точек сбережений.**
- **Нет связи пул** в любом провайдере.
- **Варианты струн соединения**Только то, что PostgreSQL Варианты, перечисленные в
  [Задать вопрос](#run-a-query)Нецитируемый.

<a id="run-the-tests"></a>

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой, с клоном хранилища.

Беги. `sdk/test/run.sh database` с установленным SQLite. PostgreSQLустановленный `ZERO_TEST_POSTGRES` в **База данных одноразовых испытаний**Аппарат создает и опускает стол, названный `zero_ado_fixture`Он сравнивает видимость на двух соединениях до и после совершения и проверяет откат при отказе. C# Операции против .NET 11 с прим.
`dotnet run --project sdk/test/database-check` и добавить
`-p:TestPostgres=true` для PostgreSQL.

The [доказательства](../errors/prove-with-contracts.md#prove-the-optional-libraries-size-checks) Проверьте картирование изоляции, границы колонок и размер буфера UTF-8.
