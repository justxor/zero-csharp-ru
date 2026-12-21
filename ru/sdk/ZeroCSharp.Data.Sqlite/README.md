> Машинный перевод · [Оригинал](../../../sdk/ZeroCSharp.Data.Sqlite/README.md)

<a id="zerocsharpdatasqlite"></a>
# ZeroCSharp.Data.Sqlite

Использование SQLite с родного нуля03 C# и F# программы на Linux и macOSУстановите libsqlite3-dev или Homebrew sqlite и point ZeroLibraryPath в каталоге библиотеки, когда это необходимо. Требуется SQLite 3.37 или новее. .NET Вместо этого Microsoft.Data.Sqlite.

    using Microsoft.Data.Sqlite;
    using System.Data;

    using var db = new SqliteConnection("Data Source=items.db");
    db.Open();
    using var tx = db.BeginTransaction(IsolationLevel.Serializable);
    using var cmd = db.CreateCommand();
    cmd.Transaction = tx;
    cmd.CommandText = "SELECT @number";
    cmd.Parameters.AddWithValue("@number", 42);
    long answer = (long)cmd.ExecuteScalar();
    tx.Commit();

Используйте файл или :memory: и названные параметры. Поддерживается только источник данных. Транзакции используют BEGIN IMMEDIATE с частным кэшем. По умолчанию и все четыре стандартных уровня изоляции дают Serializable. Снимки и хаос не поддерживаются. Звонки SQLite синхронны даже при планировании по волокну.
