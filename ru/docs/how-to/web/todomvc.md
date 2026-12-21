> Машинный перевод · [Оригинал](../../../../docs/how-to/web/todomvc.md)

---
title: Build a full-stack todo list index: 3
---

<a id="build-a-full-stack-todo-list"></a>
# Создайте полный список тодо

Веб-приложение обычно пишет свои правила дважды. JavaScript Если заголовок не пустой или слишком длинный, сервер снова проверяет одно и то же на своем языке, и со временем оба перестают соглашаться.

Этот образец пишет их один раз. Один файл правил, в C# or F#, скомпилирована на странице как WebAssembly и на сервер в виде нативной программы. Тот же файл, что и проверяемый. Страница нарисована [Лицо](https://lit.dev), небольшой JavaScript Библиотека, и список хранится в базе данных SQLite.

```text
 the browser                                   your computer

┌───────────────────────────────┐            ┌──────────────────────────────┐
│ app.js (Lit)                  │            │ Server (a native program)    │
│   draws the list, takes keys  │            │                              │
│      │ todo_change     ▲ JSON │   HTTP     │   Program.cs   the routes    │
│      ▼                 │      │ ─────────▶ │   Rules.cs     the same file │
│ TodoMvc.wasm (your C#)        │ ◀───────── │        │                     │
│   TodoViewModel.cs  the list  │   JSON     │        ▼                     │
│   Rules.cs          the rules │            │   todos.db     SQLite        │
└───────────────────────────────┘            └──────────────────────────────┘
```

Образец - это папка
[`web/TodoMvc`](https://github.com/OnurGumus/zero-csharp/tree/master/web/TodoMvc) из
Это файлы, которые просматривает эта страница:

```text
web/TodoMvc/
  Rules.cs                 what an edit means: add, rename, delete or reject
  Client/
    app.js                 the Lit component: input, focus, drawing
    Page.cs                the functions the page can call in the module
    TodoViewModel.cs       the list the page shows, and the HTTP requests
    SnapshotReader.cs      reads the server's reply and refuses a bad one
  Server/
    Program.cs             the routes and the SQLite transaction
  FSharp/                  the same program in F#, file for file
```

Если вы не положили C# На странице раньше, читать
[Создавайте веб-компоненты](make-web-components.md) Сначала он создает меньшую страницу без
Сервер и объясняет, как страница и модуль вызывают друг друга.

<a id="run-it"></a>
## Беги.

Тебе нужно:

- тот .NET SDK 11
- Node.js 24 или новее, с npm
- SQLite 3.37 или новее (или более новый)`brew install sqlite` на Mac, `libsqlite3-dev` on Linux)
- Docker Desktop на Mac с Apple Silicon: The WebAssembly в ней встроены
- Браузер с двумя новыми WebAssembly особенности, обработка исключений и JSPI, такие как:
  Текущий Chrome. [Шаг 3](#c-sends-the-request) Что такое JSPI?

Из корня репозитория запустите C# Версия или F# один:

```sh
dotnet run --project web/TodoMvc
dotnet run --project web/TodoMvc/FSharp
```

Первая сборка занимает некоторое время: она загружает инструменты компилятора и комплекты Lit. `http://127.0.0.1:5080`Откройте этот адрес.

Вещи, чтобы попробовать:

- Введите задание и нажмите Enter.
- Дважды щелкните его название, измените его и нажмите Enter.
- Снова дважды щелкните, измените и нажмите Escape.
- Двойной щелчок, удалите весь текст и нажмите Enter. Пустой монтаж удалит задачу.
- Остановите сервер с помощью Ctrl+C и запустите его снова. Список все еще там: он есть
  `todos.db`В папке проекта.

Есть один список, без аккаунтов, и сервер слушает только на вашем компьютере. Другая вкладка браузера видит ваши изменения при перезагрузке.

<a id="follow-one-edit"></a>
## Следуйте за редакцией

Остальная часть этой страницы следует за одним редактированием, переименованием задачи, от нажатия клавиши до базы данных и обратно. Она проходит через каждый файл в списке выше.

```text
 1. app.js              copies the new title into the module and calls it
 2. Rules.cs            decides: this is a rename
 3. TodoViewModel.cs    sends PUT /api/todos/7
 4. Server/Program.cs   checks again with the same rules, changes the row
 5. SnapshotReader.cs   reads the reply; a bad one changes nothing
 6. Page.cs, app.js     the new list goes to Lit, which draws it
```

<a id="1-the-page-hands-the-text-to-c"></a>
### 1. Страница передает текст на C#

A WebAssembly Функция может принимать числа и ничего больше, поэтому страница не может передавать строку. Она записывает символы в память, которой владеет модуль, и передает их количество.

Модуль имеет один буфер для этого, 200 символов в длину, и три функции, которые страница может назвать: где буфер, как долго он находится, и «заголовок там сейчас».
`[UnmanagedCallersOnly(EntryPoint = "...")]` Что делает A C# Способ, который можно вызвать со страницы
Под этим именем.

<!-- sample: web/TodoMvc/Client/Page.cs change-export -->
```csharp
// Zero mode has no moving GC. Only the input buffer is writable by
// the page. Pass -1 for a new task and the original row for an edit.
[UnmanagedCallersOnly(EntryPoint = "todo_title")]
static unsafe char* Title()
{
    fixed (char* p = s_title) return p;
}

[UnmanagedCallersOnly(EntryPoint = "todo_limit")]
static int Limit() => s_title.Length;

[UnmanagedCallersOnly(EntryPoint = "todo_change")]
static int Change(int length, int row)
{
    if ((uint)length > s_title.Length) return 0;
    return s_model.Change(s_title.AsSpan(0, length), row) ? 1 : 0;
}
```

<div class="fs-alt"></div>

<!-- sample: web/TodoMvc/FSharp/Client/Page.fs change-export -->
```fsharp no-check reason="the TodoMvc tests build and run the F# page"
[<UnmanagedCallersOnly(EntryPoint = "todo_title")>]
let title () =
    // SAFETY: the fixed-size input buffer lives for the whole module.
    use ptr = fixed input
    NativePtr.toNativeInt ptr

[<UnmanagedCallersOnly(EntryPoint = "todo_limit")>]
let limit () = input.Length

[<UnmanagedCallersOnly(EntryPoint = "todo_change")>]
let change (length: int) (row: int) =
    if length < 0 || length > input.Length then 0
    else status (model.Change(ReadOnlySpan<char>(input, 0, length), row))
```

`Change` не доверяет счету, который он дан. Длина, превышающая буфер, возвращается 0 при
Однажды, прежде чем что-либо прочитает за концом.

На шее JavaScript В то же время, компонент Lit выполняет копирование. `m` Это модуль, и `row` - позиция задачи в списке, или -1 для новой задачи:

```js
change(text, row) {
  return this.run(async m => {
    const start = await m.todo_title();
    const buffer = new Uint16Array(m.memory.buffer, start, this.limit);
    for (let i = 0; i < Math.min(text.length, this.limit); i++)
      buffer[i] = text.charCodeAt(i);
    return m.todo_change(text.length, row);
  }, row === -1);
}
```

<a id="2-the-rules-decide-what-the-edit-means"></a>
### 2. Правила решают, что означает редактирование

Один и тот же текст может означать четыре вещи. Введенный в ящик сверху, он добавляет задание. Введенный над существующим названием, он переименовывает задание, если оно не пустое, что удаляет его. Слишком длинное, или пустое в ящике вверху, от него отказываются.

Это решение является одним из методов в `Rules.cs` (`Rules.fs` в F# Версия), и именно эту часть страницы и сервера разделяют:

<!-- sample: web/TodoMvc/Rules.cs title-rule -->
```csharp
[Pure, NoAlloc]
public static Operation Title(int trimmedLength, bool editing)
{
    Contract.Ensures(Contract.Result<Operation>() ==
        (trimmedLength == 0 && editing ? Operation.Delete :
         trimmedLength < 1 || trimmedLength > MaxTitle ? Operation.Reject :
         editing ? Operation.Rename : Operation.Add));

    if (trimmedLength == 0 && editing) return Operation.Delete;
    if (trimmedLength <= 0 || trimmedLength > MaxTitle) return Operation.Reject;
    return editing ? Operation.Rename : Operation.Add;
}
```

<div class="fs-alt"></div>

<!-- sample: web/TodoMvc/FSharp/Rules.fs title-rule -->
```fsharp no-check reason="the TodoMvc tests build and run the F# page and server"
[<Pure>]
let validTitle length =
    Contract.Ensures(
        not (Contract.Result<bool>()) || (length > 0 && length <= MaxTitle))
    Contract.Ensures(
        length <= 0 || length > MaxTitle || Contract.Result<bool>())
    length > 0 && length <= MaxTitle

let titleAction editing length =
    if editing && length = 0 then DeleteTitle
    elif not (validTitle length) then RejectTitle
    elif editing then RenameTitle
    else AddTitle
```

<div class="lang-text" data-lang="csharp">

Три `if` Линии - это код. `Contract.Ensures` Call above them говорит, каким должен быть ответ на каждый возможный вход, а поверенный проверяет код против него.
([Проверь.](#check-it)В обычной сборке, которая не включается, это ничего не стоит.
`[NoAlloc]` Предупреждает сборку, если метод или что-то, что он называет,
[выделяет память](../memory/check-a-method-never-allocates.md).

На странице собственный класс списка вызывает правило и превращает ответ в HTTP-запрос:

</div>

<div class="lang-text" data-lang="fsharp">

`titleAction` Это решение. Ему нужна только длина обрезанного текста, так что сервер,
У которого есть строка, и у страницы, у которой есть пролет, оба называют его. `validTitle` Это проверка длины внутри. `Contract.Ensures` Звонки говорят, какой должен быть ответ на каждую возможную длину, и поверенный проверяет код против них.
([Проверь.](#check-it)В обычной сборке эти звонки не учитываются, поэтому они стоят дорого.
Ничего.

На странице собственный класс списка вызывает правило и превращает ответ в HTTP-запрос:

</div>

<!-- sample: web/TodoMvc/Client/TodoViewModel.cs change -->
```csharp
public bool Change(ReadOnlySpan<char> input, int row)
{
    if (!CanChange(row)) return false;
    bool editing = row != -1;
    if (editing && input.SequenceEqual(Title(row)))
    {
        Cancel();
        return false;
    }
    var title = input.Trim();
    switch (Rules.Title(title.Length, editing))
    {
        case Rules.Operation.Delete:
            return Delete(row);
        case Rules.Operation.Add:
            return Send(HttpMethod.Post, row, title);
        case Rules.Operation.Rename:
            return Send(HttpMethod.Put, row, title);
        default:
            return false;
    }
}
```

<div class="fs-alt"></div>

<!-- sample: web/TodoMvc/FSharp/Client/TodoViewModel.fs change -->
```fsharp no-check reason="the TodoMvc tests build and run the F# page"
member this.Change(input: ReadOnlySpan<char>, row) =
    if not (Editor.canChange count editing row) then false
    elif row <> -1 && input.SequenceEqual(title row) then
        this.Cancel()
        false
    else
        let text = input.Trim()
        match titleAction (row <> -1) text.Length with
        | DeleteTitle -> this.Delete row
        | RejectTitle -> false
        | RenameTitle -> send HttpMethod.Put row text
        | AddTitle -> send HttpMethod.Post row text
```

Отредактированный редактор, который оставляет заголовок, как он был, ничего не отправляет. Отказанный редактор также ничего не отправляет, поэтому сервера спрашивают только тогда, когда есть что делать.

<a id="3-c-sends-the-request"></a>
### 3. C# Отправляет запрос

Запрос является обычным `HttpClient` код. В браузере `ZeroCSharp.Http` Пакет передает его в собственный браузер `fetch`.

<!-- sample: web/TodoMvc/Client/TodoViewModel.cs send -->
```csharp
bool Send(HttpMethod method, int row = -1,
    ReadOnlySpan<char> body = default)
{
    Contract.Assert(row == -1 || Valid(row));
    // JSPI suspends this scope during Fetch. zero-dom serializes calls.
    // SAFETY: no request, response or decoded string escapes this scope.
    Arena.ObjectScope scope;
    unsafe { scope = _requests.OpenObjectScope(); }
    using (scope)
    {
        string url = row == -1 ? Api : Api + "/" + _ids[row].ToString();
        using var request = new HttpRequestMessage(method, url);
        request.Headers.Add("X-Todo", "1");
        if (!body.IsEmpty)
            request.Content = new StringContent(new string(body));
        if (!_client.TrySend(request, out var reply, out _)) return Reject(-1);
        using (reply)
        {
            if (!reply.IsSuccessStatusCode)
                return Reject((int)reply.StatusCode);
            // Refresh and rename finish the edit. Other writes can move
            // the edited task to a different row or remove it entirely.
            long editId = _editing >= 0 && method != HttpMethod.Get &&
                method != HttpMethod.Put ? _ids[_editing] : 0;
            if (!ReadList(reply.Content.ReadAsByteArray(), editId))
                return Reject(-2);
            return true;
        }
    }
}
```

<div class="fs-alt"></div>

<!-- sample: web/TodoMvc/FSharp/Client/TodoViewModel.fs send -->
```fsharp no-check reason="the TodoMvc tests build and run the F# page"
[<Safety "Only IDs, flags and copied title characters outlive this request.">]
let send (method: HttpMethod) row (body: ReadOnlySpan<char>) =
    // SAFETY: JSPI suspends this scope during Fetch. zero-dom queues
    // calls, and confirm copies the response before the scope closes.
    use _scope = requests.OpenObjectScope()
    let url = if row < 0 then api else api + "/" + ids[row].ToString()
    use request = new HttpRequestMessage(method, url)
    request.Headers.Add("X-Todo", "1")
    if not body.IsEmpty then request.Content <- new StringContent(String(body))
    match client.TrySend(request) with
    | false, _, _ -> reject -1
    | true, response, _ ->
        use reply = response
        if not reply.IsSuccessStatusCode then reject (int reply.StatusCode)
        else
            match SnapshotReader.tryRead (reply.Content.ReadAsByteArray()) with
            | ValueNone -> reject -2
            | ValueSome rows ->
                // Only refresh and rename explicitly end an edit. Other
                // writes may move or remove the task in the new list.
                let editId =
                    if editing < 0
                       || obj.ReferenceEquals(method, HttpMethod.Get)
                       || obj.ReferenceEquals(method, HttpMethod.Put) then 0L
                    else ids[editing]
                confirm editId rows
```

Три вещи в нем не то, что .NET Программа бы сделала.

**Это не так. `await`.** `TrySend` Возвращается, когда ответ пришел, как будто звонок заблокирован.
Браузер не может заблокировать: он замораживает страницу. Таким образом, браузер приостанавливает этот один вызов в модуле, сохраняет страницу запущенной и продолжает вызов, когда `fetch` Эта функция - JSPI (JSPI).JavaScript Обещайте интеграцию, и именно поэтому страница нуждается в недавнем браузере. C# Остается простой метод без `async` В нем.

**Не бросается.** В программе, построенной без .NET время выполнения `catch` Блок никогда не блокирует
Бежит: а `throw` Завершает программу
([Восстановление от ошибок](../errors/recover-from-errors.md) Объясняет, что есть вместо этого.
So `TrySend` возврат `false` когда сервер не может быть достигнут, и считывается ответ, такой как 404 или 409 `reply.StatusCode`В любом случае `Reject` Запись причины и список остается таким, каким он был.

**Он освобождает то, что он сделал.** Запрос и ответ остаются в силе только до этого момента.
Обработка сообщений и ответов браузера находится за пределами операций, которые может проверить временная проверка. Программа использует свои
`_requests` Арена и закрывает область объекта после обработки ответа.
Следующий запрос может повторно использовать эту память.
[Беги обычным .NET Код на арене](../memory/run-dotnet-code-in-an-arena.md) объяснять
Объектные рамки. `unsafe` блок и его `SAFETY` Комментарий отмечает обещание, которое компилятор не может проверить: после скобки ничего не используется.

Заголовок `X-Todo: 1` Форма на другом веб-сайте может заставить браузер отправить POST на этот сервер, но он не может добавить заголовок, поэтому сервер отказывается от любой записи без него.

<a id="4-the-server-changes-the-database"></a>
### 4. Сервер меняет базу данных

Сервер — это нативная программа, построенная тем же SDK для собственного компьютера. Его API имеет названия ASP..NET Ядро и исходит из `ZeroCSharp.HttpServer` пакет
([Обслуживание HTTP](../network/serve-http.md)). `ZeroCSharp.Data.Sqlite` Назовите имена,
`Microsoft.Data.Sqlite` ([SQLite и PostgreSQL](../libraries/databases.md)).

<!-- sample: web/TodoMvc/Server/Program.cs routes -->
```csharp
app.MapGet(List, (HttpContext ctx) =>
{
    ctx.Response.Headers["Cache-Control"] = "no-store";
    using var db = Open();
    using var cmd = db.CreateCommand();
    var rows = Read(cmd);
    return Snapshot(rows, rows.Count);
});
Write(app, "POST", List);
Write(app, "PUT", ItemRoute);
Write(app, "PATCH", ItemRoute);
Write(app, "PATCH", List);
Write(app, "DELETE", ItemRoute);
Write(app, "DELETE", List);
```

| Просьба | Что он делает |
|---|---|
| `GET /api/todos` | Вернуть список |
| `POST /api/todos` | Добавляет задачу; тело — это его название. |
| `PUT /api/todos/7` | Задача 7 переименовывается; пустое тело удаляет ее |
| `PATCH /api/todos/7` | Задание 7 выполнено ()`1`) или не выполнено (`0`) |
| `PATCH /api/todos` | одинаково для каждой задачи |
| `DELETE /api/todos/7` | Удалить задачу 7 |
| `DELETE /api/todos` | Удалить задачи, которые выполняются |

Каждый ответ в виде JSON, тот же ответ, что и весь список. `GET`Страница никогда не должна выяснять, что изменение сделало со списком: он показывает, что сказал сервер.

Сервер не доверяет странице. Она работает. `Rules.Title` На теле снова, от того же
`Rules.cs`, так как запрос может прийти откуда угодно. тогда он делает работу внутри одного
сделка:

<!-- sample: web/TodoMvc/Server/Program.cs transaction -->
```csharp
// Acquire the SQLite writer before reading the list. A concurrent
// add cannot take the last slot between the check and the insert.
using var db = Open();
using var tx = db.BeginTransaction();
using var cmd = db.CreateCommand();
cmd.Transaction = tx;
var rows = Read(cmd);
int count;
if (op == Operation.Add)
{
    count = Rules.AppendCount(rows.Count, title.Length);
    if (count == rows.Count)
        return Results.Text("List full. Delete a task first.",
            statusCode: 409);
    cmd.CommandText =
        "INSERT INTO todos(title) VALUES (@title) RETURNING id";
    cmd.Parameters.AddWithValue("@title", title);
    rows.Add(Rules.Create((long)cmd.ExecuteScalar(), title));
}
else
{
    count = Update(cmd, rows, op, id, title, done);
    if (count < 0) return Results.NotFound();
}
Contract.Assert(count >= 0 && count <= rows.Count && count <= Capacity);
tx.Commit();
return Snapshot(rows, count);
```

<div class="fs-alt"></div>

<!-- sample: web/TodoMvc/FSharp/Server/Program.fs transaction -->
```fsharp no-check reason="the TodoMvc tests build and run the F# server"
let private write target change =
    use db = openDb ()
    // Acquire the SQLite writer before checking the last free slot.
    use tx = db.BeginTransaction()
    use cmd = db.CreateCommand()
    cmd.Transaction <- tx
    let rows = read cmd
    let count =
        match change with
        | Add title ->
            let next = appendCount rows.Count
            if next = rows.Count then -2
            else
                cmd.CommandText <-
                    "INSERT INTO todos(title) VALUES (@title) RETURNING id"
                cmd.Parameters.AddWithValue("@title", box title) |> ignore
                let added = unbox<int64> (cmd.ExecuteScalar())
                rows.Add { Id = added; Title = title; Completed = false }
                next
        | _ -> update cmd rows target change
    match count with
    | -2 -> Results.Text("List full. Delete a task first.", statusCode = 409)
    | -1 -> Results.NotFound()
    | _ ->
        tx.Commit()
        snapshot rows count
```

Порядок строк имеет значение. Список содержит не более 1000 задач. Предположим, что он имеет 999, и два браузера добавляют один в один момент. Если каждый запрос сначала подсчитывает строки и вставляется после, оба подсчитывают 999 и оба вставляют. Здесь транзакция начинается до подсчета, и SQLite Взять хотя бы одного писателя за один раз:

```text
 browser A                 the server                    browser B

 POST "milk"  ──────▶  A's transaction begins
                       reads 999 rows: room    ◀──────  POST "eggs"
                       inserts, commits                 (waits for A)
              ◀──────  the list, 1,000 tasks
                       B's transaction begins
                       reads 1,000 rows: full  ──────▶  409 List full
```

Браузер B сохраняет то, что было напечатано, поэтому ничего не теряется.

<a id="5-the-page-checks-the-reply-before-believing-it"></a>
### 5. Страница проверяет ответ, прежде чем поверить в него.

Ответ - JSON, и JSON из сети может быть сокращен или просто ошибочен. Парсер сообщает, что, бросив, и бросок, который ничего не берет, закончит модуль и оставит мертвую страницу.

`Catch.Run` Что занимает место `try` и `catch`Он выполняет функцию и возвращает то, что
Эта функция выполняется, или `null`.

<!-- sample: web/TodoMvc/Client/SnapshotReader.cs try-read -->
```csharp
static readonly CatchAction<SnapshotReader> Read =
    static (ref SnapshotReader reader) => reader._valid = reader.Parse();

public static bool TryRead(byte[] bytes, Span<Rules.Item> rows, out int count)
{
    var reader = new SnapshotReader(bytes, rows);
    var error = Catch.Run(ref reader, Read);
    // String decoding is lazy and can fail after Parse succeeds.
    if (error != null &&
        error is not (JsonException or InvalidOperationException))
        throw error;
    count = reader._count;
    return error == null && reader._valid;
}
```

<div class="fs-alt"></div>

<!-- sample: web/TodoMvc/FSharp/Client/SnapshotReader.fs try-read -->
```fsharp no-check reason="the TodoMvc tests build and run the F# page"
let tryRead bytes =
    match Catch.result (fun () -> read bytes) with
    | Ok rows -> rows
    | Error (:? JsonException)
    | Error (:? InvalidOperationException) -> ValueNone
    | Error ex -> raise ex
```

Ответ, что парсинг до сих пор не принят ряд за рядом. `ReadList` Сначала проверьте каждую строку, и только когда все они хороши, он скопирует их по списку, который показывает страница:

<!-- sample: web/TodoMvc/Client/TodoViewModel.cs read-list -->
```csharp
// Validate the entire response before replacing any confirmed rows.
bool ReadList(byte[] bytes, long editId)
{
    var rows = new Rules.Item[Rules.Capacity];
    if (!SnapshotReader.TryRead(bytes, rows, out int count) ||
        !ValidCount(count)) return false;
    int capacity = ViewHeader;
    int editing = -1;
    for (int i = 0; i < count; i++)
    {
        var row = rows[i];
        if (!ValidTask(i == 0 ? 0 : rows[i - 1].Id, row.Id, row.Title.Length))
            return false;
        capacity = IncludeTitle(i, capacity, row.Title.Length);
    }
    Contract.Assert(count >= 0 && count <= rows.Length);
    for (int i = 0; i < count; i++)
    {
        if (rows[i].Id == editId) editing = i;
        _ids[i] = rows[i].Id;
        _done[i] = rows[i].Done;
        _lengths[i] = rows[i].Title.Length;
        rows[i].Title.AsSpan().CopyTo(_titles.AsSpan(TitleOffset(i)));
    }
    Confirm(count, capacity, editing);
    return true;
}
```

Первый цикл может вернуться `false` и оставьте все как было. Второй цикл не может выйти из строя. Так что на странице отображается либо старый список, либо новый, никогда половина каждого. После плохого ответа на странице говорится, что она не может обновить список и предлагает кнопку «Обновить».

<a id="6-lit-draws-the-new-list"></a>
### 6. Лит рисует новый список

Последний шаг идет в обратном направлении: C# Имеется список, и JavaScript Он нужен. C# Записывает строки выбранной вкладки в память как JSON и сообщает странице, где это и как долго.

<!-- sample: web/TodoMvc/Client/Page.cs view -->
```csharp
[UnmanagedCallersOnly(EntryPoint = "todo_view")]
static int View(int tab)
{
    if ((uint)tab > 2) return 0;
    // Allow one-time initialization on the first render.
    using var guard = s_viewAt == 0 ? default : Arena.GuardHeapAllocations();
    Arena.ObjectScope scope;
    unsafe
    {
        // SAFETY: the previous view has been consumed. The next
        // one stays valid through todo_view_at until the next reset.
        s_viewAt = 0;
        s_render.Reset();
        scope = s_render.AllocateObjectsHere();
    }
    using (scope)
    {
        var view = new ArrayBufferWriter<byte>(s_model.ViewCapacity);
        using var json = new Utf8JsonWriter(view);
        s_model.WriteView(json, tab);
        json.Flush();
        unsafe
        {
            fixed (byte* p = view.WrittenSpan) s_viewAt = (nint)p;
        }
        return view.WrittenCount;
    }
}

[UnmanagedCallersOnly(EntryPoint = "todo_view_at")]
static nint ViewAt() => s_viewAt;
```

<div class="fs-alt"></div>

<!-- sample: web/TodoMvc/FSharp/Client/Page.fs view -->
```fsharp no-check reason="the TodoMvc tests build and run the F# page"
[<Safety "Lit consumes the bytes before the next view resets the arena.">]
let private writeView tab =
    // SAFETY: Lit consumes the previous bytes before requesting a new
    // view. Keep this view in the render arena until the next reset.
    address <- 0n
    render.Reset()
    use _scope = render.AllocateObjectsHere()
    let output = ArrayBufferWriter<byte>(model.ViewCapacity)
    use json = new Utf8JsonWriter(output)
    model.WriteView(json, tab)
    json.Flush()
    use ptr = fixed output.WrittenSpan
    address <- NativePtr.toNativeInt ptr
    output.WrittenCount

[<UnmanagedCallersOnly(EntryPoint = "todo_view")>]
let view (tab: int) =
    if tab < 0 || tab > 2 then 0
    elif address = 0n then writeView tab
    else
        use _guard = Arena.GuardHeapAllocations()
        writeView tab

[<UnmanagedCallersOnly(EntryPoint = "todo_view_at")>]
let viewAt () = address
```

Джон живет на второй арене. `s_render`Каждый вызов сбрасывает ту арену, которая освобождает предыдущий вид, и пишет новый. Байты остаются там, где они есть, до следующего вызова, поэтому страница успевает их прочитать:

```js
async function readView(m) {
  const size = await m.todo_view(currentTab());
  const start = await m.todo_view_at();
  return JSON.parse(utf8.decode(new Uint8Array(m.memory.buffer, start, size)));
}
```

`Arena.GuardHeapAllocations()` Это проверка, а не часть работы. С другой стороны, это
Если что-то в блоке останавливает программу, то это выделяет память за пределами арены. Страница, которая остается открытой весь день, не должна немного расти с каждой перерисовкой, и эта строка — то, как образец гарантирует это.

Лит получает простой объект и рисует его. Переключение между Всеми, Активными и Завершенными спрашивает C# для другого вида списка, который у него уже есть, и не отправляет запрос.

<a id="where-the-memory-lives"></a>
## Где живет память

Вкладка браузера может оставаться открытой в течение нескольких дней. Программа без мусоросборщика должна сказать, когда каждый фрагмент памяти возвращается, и этот образец имеет три ответа:

```text
 as long as the page         until the request ends     until the next view

┌──────────────────────────┐ ┌────────────────────────┐ ┌──────────────────────┐
│ fixed arrays in the      │ │ the arena _requests:   │ │ the arena s_render:  │
│ model: 1,000 ids, 1,000  │ │ the HTTP request, the  │ │ the JSON that Lit    │
│ flags, 1,000 titles      │ │ reply, parsed strings  │ │ reads                │
└──────────────────────────┘ └────────────────────────┘ └──────────────────────┘
```

Сам список никогда не выделяется: его массивы создаются один раз, при размере полного списка. Запрос заимствует память и возвращает все. Вот почему шаг 5 копирует символы заголовков в фиксированные массивы: строки, сделанные парсером, исчезают, когда `Send` Возвращается.

[Память без ГК](../../concepts/memory.md) Объясняет арены с самого начала.

<a id="run-the-same-server-on-net"></a>
## Запуск одного и того же сервера .NET

`Server/Program.cs` Также компилируется как обычный ASP..NET Основная программа, с
`Microsoft.Data.Sqlite`Несколько линий, которые отличаются, находятся под `#if REFERENCE`Остановите туземца
Сначала сервер, потом:

```sh
web/TodoMvc/run.sh --reference
web/TodoMvc/run.sh --fsharp --reference
```

Оба сервера открываются одинаково. `todos.db`Так что ваши задачи все еще там. Это способ увидеть, что родной сервер ведет себя как .NET И они делают это, и тесты используют это для этого: они запускают каждый случай против обоих.

<a id="debug-it"></a>
## Отлаживать

Открыть `web/TodoMvc` В VS Code. Run and Debug есть три профиля. Выберите один и нажмите F5.

| профиль | Что вы можете сделать шаг через |
|---|---|
| TodoMVC Сервер (родной) | `Server/Program.cs`Как родная программа |
| TodoMVC Сервер.NET 11) | Тот же файл, на ASP.NET основной |
| TodoMVC Клиент (WASM + родной сервер) | тот C# в браузере, например, `TodoViewModel.Change` |

Образец
[ЧИТАЙТЕ](https://github.com/OnurGumus/zero-csharp/blob/master/web/TodoMvc/README.md) имеет
Пройдитесь по точкам останова для каждого и перечислите необходимые расширения.

<a id="check-it"></a>
## Проверь.

Есть два вида проверки, и они отвечают на разные вопросы.

**Доказательство** показывает, что метод делает то, что говорит его контракт для каждого входа, без запуска
Это. `Rules.Title` на шаге 2 - один пример. Запустите их из корня хранилища:

```sh
web/TodoMvc/prove.sh
web/TodoMvc/prove.sh --fsharp
```

Помимо контракта каждого метода, C# Проверка десяти свойств правил, таких как:
«Переименование задачи изменяет только название задачи» и «каждая задача находится в одном из активных заданий».
И завершено". [Оформление и подтверждение договоров](../errors/prove-with-contracts.md) Он объясняет, как их писать и читать.

**Испытания** Запустите реальное: оба сервера, оба языка и браузер, каждый с
Временная база данных.

```sh
./test.sh --wasm TodoMvc
```

Они охватывают то, что не может видеть доказательство: HTTP, SQL, перезагрузки, ответы, которые сокращены, и два одновременных добавления с шага 4. `CHROMIUM` Или вы можете выбрать путь, который вы выбрали, или позволить Playwright скачать его самостоятельно.

<a id="start-your-own-project"></a>
## Начните свой собственный проект

Установить C# и F# Шаблоны из NuGet Создайте проект на любом языке.

```sh
dotnet new install ZeroCSharp.Templates::0.27.0
dotnet new zerotodo -o Shopping
dotnet new zerotodo -lang 'F#' -o Errands
dotnet run --project Errands
```

Созданный проект стоит особняком. У него есть своя копия страницы Lit, профили VS Code, .NET сервер, браузерные тесты и настройки доказателя. `bash run.sh --test` Проводит тесты и `bash prove.sh` Доказательства.

<a id="use-a-local-build"></a>
### Используйте локальную сборку

Для этого необходимо проверить хранилище, которое может создавать пакеты SDK:
[CONTRIBUTING.md](https://github.com/OnurGumus/zero-csharp/blob/master/CONTRIBUTING.md) иметь
- настройка. Из корня создайте пакеты под собственную версию. Используйте новую версию для каждой сборки, или NuGet повторно использовать пакеты, которые он кэшировал.

```sh
ZERO_SDK_VERSION=0.27.0-test.local1 sdk/pack.sh
```

Затем установите шаблон из папки, в которую шли пакеты, и сделайте папку, проекты которой ищут пакеты там:

```sh
feed="$PWD/sdk/feed"
dotnet new install "$feed"/ZeroCSharp.Templates.*.nupkg
mkdir ../todo-projects
cd ../todo-projects
dotnet new nugetconfig
dotnet nuget add source "$feed" --name zero-local --configfile nuget.config
```

Беги. `dotnet new zerotodo` Выше из этой папки выводится команда.
