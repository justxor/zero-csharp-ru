> Машинный перевод · [Оригинал](../../../../web/TodoMvc/FSharp/README.md)

<a id="todomvc-in-f"></a>
# TodoMVC in F#

Из этой папки бегу `dotnet run` и посетить [список](http://127.0.0.1:5080)- Используй. .NET SDK 11, Node.js 24 или новее, npm, SQLite 3.37 или новее и браузер с WebAssembly JSPI и обработка исключений. [настройка и контроль](../README.md)Родной хозяин создает `todos.db` Прекратите с Ctrl+C, прежде чем менять хостов.

```sh
../run.sh --fsharp --reference
../run.sh --fsharp --test
../prove.sh --fsharp
```

[Rules.fs](../../../../web/TodoMvc/FSharp/Rules.fs) определяет структуру союза разрешенных изменений.
возврат `ValueSome` с выжившими рядами или `ValueNone` Чтобы удалить один.
[Program.fs](../../../../web/TodoMvc/FSharp/Server/Program.fs) Применяет эти изменения к SQLite внутри записи
- Нативный сервер и транзакция. .NET 11 хост-справочник компилирует этот файл.

[Page.fs](../../../../web/TodoMvc/FSharp/Client/Page.fs) экспортирует точки входа WASM, используемые совместно
[Вид на пустую воду](../../../../web/TodoMvc/Client/app.js). [TodoViewModel.fs](../../../../web/TodoMvc/FSharp/Client/TodoViewModel.fs)
отправляет запросы и хранит подтвержденные данные в фиксированных массивах. [SnapshotReader.fs](../../../../web/TodoMvc/FSharp/Client/SnapshotReader.fs) использование `Catch.result` Обработка несовершенных JSON до закрытия области запроса.

DotNetProve Проверка семи функций. Общие правила охватывают действительные длины заголовка, выбор емкости и фильтра. Страница проверяет право на редактирование и заголовок компенсируется. Сервер проверяет идентификаторы маршрута и когда отсутствующее обновление возвращает ошибку. [Браузер и тесты API](../../../../web/TodoMvc/test.mjs) Используйте временные базы данных.

Откройте эту папку в VS Code для родного, .NET 11 и WASM профили запуска. Установите точку останова `handle` in `Server/Program.fs` для написания или в
`Change` in `Client/TodoViewModel.fs` для редактирования браузера.

Для автономного проекта с собственными активами и профилями VS Code, используйте
`dotnet new zerotodo -lang 'F#' -o Errands` с помощью [Соответствие SDK и шаблонов](../../../docs/how-to/web/todomvc.md).
