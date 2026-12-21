> Машинный перевод · [Оригинал](../../../sdk/ZeroCSharp.Data.PostgreSql/README.md)

<a id="zerocsharpdatapostgresql"></a>
# ZeroCSharpДанные.PostgreSql

Использовать PostgreSQL Родной нуль03 C# и F# программы на Linux и macOSУстановите libpq-dev или Homebrew libpq и point ZeroLibraryPath в библиотеке, когда это необходимо. .NET Используйте Npgsql.

    using Npgsql;
    using System.Data;

    using var db = new NpgsqlConnection(connectionString);
    await db.OpenAsync();
    using var tx = db.BeginTransaction(IsolationLevel.RepeatableRead);
    using var cmd = db.CreateCommand();
    cmd.Transaction = tx;
    cmd.CommandText = "SELECT $1";
    cmd.Parameters.AddWithValue(42);
    int answer = (int)await cmd.ExecuteScalarAsync();
    await tx.CommitAsync();

Используйте позиционные параметры и простые полуколонные варианты. Поддерживаемые ключи - это хост, порт, база данных, имя пользователя, пароль, SSL-режим, корневой сертификат и имя приложения. Цитируемые значения и встроенные полуколоны не поддерживаются. libpq обрабатывает аутентификацию и TLS. Уровень изоляции по умолчанию ReadCommitted. PostgreSQL лечить ReadUncommitted as ReadCommittedСнимок использует RepeatableReadСериализируемый поддерживается, хаос отвергается.

Одно заявление на команду. Результаты буферизованы. Неблокирующие вызовы libpq дают выход другим волокнам во время ожидания. Предел ожидания составляет 30 секунд.
