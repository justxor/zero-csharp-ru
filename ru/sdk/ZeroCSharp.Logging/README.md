> Машинный перевод · [Оригинал](../../../sdk/ZeroCSharp.Logging/README.md)

<a id="zerocsharplogging"></a>
# ZeroCSharp.Логгинг

Напишите один объект JSON на линию в поток, принадлежащий абоненту.
`Zero.Logging` и создать одного регистратора на одного автора.
C# и F# 0 003 и .NET 11 (ZeroDotnetTypes=Net).

C#

    var log = new Logger(Console.OpenStandardError());
    bool written = log.Info("OrderCreated").Int("orderId", 42).Write();

F#

    let log = Logger(Console.OpenStandardError())
    let written = log.Info("OrderCreated").Int("orderId", 42).Write()

выход

    {"level":"info","event":"OrderCreated","orderId":42}

Использовать `Int`, `Float`, `Bool` и `String` Держите ключи в порядке и уходите. `level` и `event` - для лесоруба. Минимальные по умолчанию для
`LogLevel.Info`Охраняйте дорогие аргументы `log.IsEnabled(level)`.

Регистратор повторно использует один буфер (512 байт по умолчанию, включая новую линию). Завершить одно событие перед началом следующего. Отфильтрованное, заменённое, недействительное, негабаритное или уже написанное событие возвращается ложным из `Write()` Не касаясь потока. Писания синхронны. Пропагандируются ошибки потока.
