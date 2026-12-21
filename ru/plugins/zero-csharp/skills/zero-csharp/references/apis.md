> Машинный перевод · [Оригинал](../../../../../../plugins/zero-csharp/skills/zero-csharp/references/apis.md)

<a id="finding-a-zero-api"></a>
# Найти a Zero API

Пути ниже начинаются с нуля в корневой репозитории. Для онлайн-путеводителей заменяйте `docs/` с `https://onurgumus.github.io/zero-csharp/` и
`.md` с `.html`В кассе следуйте за каждым `<!-- sample: ... -->`
Для конкретной диагностики, проверьте его номер в `docs/` и `sdk/ZeroCSharp.Sdk/Sdk/`.

<a id="porting-and-libraries"></a>
## Портирование и библиотеки

- Начнем с `docs/from-dotnet/check-compatibility.md` и
  `docs/from-dotnet/what-to-use-instead.md`Отчет о чистых проверках
  - Покрывает совместимость с исходным кодом. Запуск нативного приложения на том же
  Входные данные для сравнения вывода, обработки ошибок и памяти.
- Обычный `List<T>` и `Dictionary<TKey,TValue>` Работа. Реализация
  `IEquatable<T>` Для ключей строения. Zero запросы `.AsQuery()`.
  Проверить `docs/how-to/memory/query-data.md` и `docs/concepts/limits.md`
  Прежде чем принимать .NET LINQ, дисперсия или боксерское поведение.
- Для дополнительных пакетов см. `docs/how-to/libraries/optional-libraries.md`.
  Сохраняйте совместимость версий SDK для приложений и библиотек.
  родная ABI и передавать данные. `docs/how-to/platforms/call-c-libraries.md`.
  Объясните каждый C# небезопасный блок с `// SAFETY:` и F# небезопасные звонки
  с `[<Safety>]`.
- Для встроенных правил, использование `ZeroCSharp.Script` и
  `docs/how-to/libraries/run-zeroscript.md`Для отдельного `.zs` файлы,
  `ZeroScript.Cli` поставки `zeroscript check` и `zeroscript run`.
  Видишь? `docs/zeroscript/index.md`.

<a id="reflection-and-serialization"></a>
## Отражение и сериализация

Для экспериментального отражения SDK 0.27.0, установлен
`<ZeroReflection>Automatic</ZeroReflection>` в исполняемом и импортном
`Zero.Reflection`SDK поставляет сборку. Запрос закрыт
непосредственно, например. `Reflect.GetProperties<Order>()`Для динамических запросов регистрируйте каждый точный тип времени выполнения с помощью прямого запроса или `ReflectAttribute`Пропавшие кандидаты могут вызвать ZERO034 во время сборки или
`NotSupportedException` В режиме выполнения. Родное отражение также отключает петлю
Специализация.См. `docs/how-to/libraries/use-reflection.md`.

Для известной формы, рассмотреть `docs/how-to/libraries/walk-a-type-without-reflection.md`Для JSON и XML используйте генераторы, описанные в
`docs/how-to/text/serialize-json.md` и `docs/how-to/text/serialize-xml.md`.

<a id="f-and-concurrency"></a>
## F# и параллелизм

Читать `docs/how-to/fsharp/write-fsharp.md` для поддерживаемого подмножества FSharp.Core. В многократной работе предпочтите `Console.Write` для прямого выхода или
`Arena.Sprintf` Текст на арену. `printf` Звонки могут выделять каждый
Итерация. Обвяжите раздельно выделенный стек, внешние петли и обработчики исключений. Никогда не возвращайте его из функции распределения.

Видишь? `docs/how-to/fsharp/fsharp-async-and-agents.md`,
`docs/how-to/concurrency/use-async-and-await.md` и
`docs/how-to/concurrency/use-fibers.md` - Подождите, каналы.
`docs/how-to/errors/recover-from-errors.md` для очистки через бросок.
Использовать `docs/how-to/errors/check-at-build-time.md` Для диагностики и
`docs/how-to/errors/prove-with-contracts.md` для проверки.
