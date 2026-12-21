> Машинный перевод · [Оригинал](../../../../docs/how-to/web/make-web-components.md)

---
title: Make web components index: 1
---

<a id="make-web-components"></a>
# Создавайте веб-компоненты

Перетащите карту из "Что делать" в "Сделано". Страница должна перерисовать карту. Программа также должна помнить, в какой колонке она находится. Где должна происходить каждая работа?

В нижней части, а JavaScript Библиотека под названием Лит рисует карты. Она отправляет номер карты и ее новое положение на небольшую C# Программа, составленная для WebAssembly. C# Обновляет доску и отправляет результат. Этот раскол позволяет проверить правила перемещения карт, не перетаскивая ничего в браузере.

Для одного виджета, такого как счетчик, вы можете поместить как обработчик кликов, так и обновление на отображаемый номер в C# or F#Сравните два пути.

```text
Lit for the view, C# for the state               web/Kanban, about 63 KB

  <kanban-board> (Lit) ── kanban_move(id, column, position) ──▶ KanbanBoard
  draws what it gets   ◀── the whole board, as JSON ─────────── cards, rules

Custom elements in C# or F#             samples/ZeroCounter.cs or .fs

  <zero-counter>       ── zero_connected, zero_event ─────────▶ Main and
  (zero-dom.js)        ◀── create, setText, listen, dispatch ── handlers
```

Первый подходит для приложения: фреймворк, который уже использует страница, рисует экраны, а состояние и правила, которые его меняют, живут в нем. C#, где они могут быть протестированы как простая программа. Вторая подходит для небольшого элемента, который не нуждается в фреймворке вообще. Эта страница строит первую как проект с нуля, затем показывает вторую.

<a id="start-a-project"></a>
## Начать проект

Модуль страницы - это `ZeroCSharp.Sdk` Проект с двумя настройками и страницей в `wwwroot` папка рядом с проектом. Этот пример создает C# Совет. [F# контраргумент](#custom-elements-in-c-or-f) использует те же настройки и нуждается в SDK 0.25.0 или более поздней версии для экспорта своих обратных вызовов.

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroTarget>wasm</ZeroTarget>
    <ZeroWasmModule>page</ZeroWasmModule>
  </PropertyGroup>
</Project>
```

```text
Kanban/
  Kanban.csproj
  KanbanBoard.cs          the state and the rules
  Page.cs                 Main and the functions the page calls
  wwwroot/
    index.html            the page
    kanban.js             its Lit components
    kanban-board.css      their styles
    kanban-card.css
    board.js              the module's functions, for kanban.js
```

`dotnet build` Составляйте C# to `Kanban.wasm` И положим его, `zero-dom.js` (который его заряжает) и
во всем, что `wwwroot` вместе:

```text
bin/Debug/zero03/wasm/
  Kanban.wasm  zero-dom.js  index.html  kanban.js  kanban-board.css ...
```

Эта папка - сайт. Браузеры не загружают модуль с сайта. `file:` URL, поэтому обслуживайте его с любым веб-сервером:

```bash
dotnet build
python3 -m http.server -d bin/Debug/zero03/wasm    # open http://localhost:8000
```

`dotnet run` не запускает модуль страницы; он говорит, чтобы служить папке. `ZeroWasmModule`,
Проект является программой WASI, которая `dotnet run` Бежит с Wasmtime.

`ZeroTarget=wasm` и `ZeroWasmModule` SDK 0.22.0 Первые загрузки сборки
NativeAOT-LLVM и WASI SDK, а на Mac нужен Docker
([Цели, которые загружают инструменты](../platforms/build-for-another-target.md#targets-that-download-tools)).

Репозиторий имеет этот проект, готовый к строительству: `web/Kanban`с `KanbanBoard.cs`, `Page.cs` и
`wwwroot` Как выше, так и предвкушение [Последний шаг](#show-the-board-before-the-module-loads).
Копировать их рядом с `.csproj`.

<a id="lit-for-the-view-c-for-the-state"></a>
## Взгляд вправо, C# для государства

[Лицо](https://lit.dev) извлекает компоненты из данных, которые он дал, и снова рисует их, когда данные
Это все, что нужно совету со страницы: карты, их порядок и что с ними может случиться C#После каждого изменения страница получает всю доску обратно, и Лит рисует ее.

<a id="the-state-and-the-rules"></a>
### Государство и правила

`KanbanBoard` держит три столбца карт и отказывается от того, что не позволяет доска: пустой заголовок,
одна более 60 символов, четвертая карта в Doing, 65-я карта. Страница остается открытой в течение нескольких часов и не имеет коллектора, поэтому каждый стол сделан один раз, при его полном размере:

<!-- sample: web/Kanban/KanbanBoard.cs board -->
```csharp
// Every table is made once, at its full size: an action allocates nothing,
// so a page can stay open all day without its memory growing.
public sealed class KanbanBoard
{
    public const int MaxCards = 64;
    public const int MaxTitle = 60;
    const int Columns = 3;

    // Card id -> its column (-1: a free id), its title's length, and its
    // title in MaxTitle chars of one table.
    readonly int[] _column = new int[MaxCards];
    readonly int[] _titleLength = new int[MaxCards];
    readonly char[] _titles = new char[MaxCards * MaxTitle];
    // Each column's card ids in order, in MaxCards ints of one table.
    readonly int[] _order = new int[Columns * MaxCards];
    readonly int[] _count = new int[Columns];

    public int DoingLimit { get; set; } = 3;
```

Каждое действие сначала проверяет и меняет таблицы только тогда, когда это разрешено, затем говорит, что произошло:

<!-- sample: web/Kanban/KanbanBoard.cs move -->
```csharp
// The card to position (0: the top; past the end: the bottom) of column.
// Doing takes at most DoingLimit cards; moving within it is always fine.
public Result Move(int id, Column to, int position)
{
    if (!Exists(id))
        return Result.NoSuchCard;
    if ((uint)to >= Columns)
        return Result.NoSuchColumn;
    Column from = ColumnOf(id);
    bool entersDoing = to == Column.Doing && from != Column.Doing;
    if (entersDoing && Count(Column.Doing) >= DoingLimit)
        return Result.DoingFull;
    Take(id);
    Insert(id, to, Math.Clamp(position, 0, Count(to)));
    return Result.Ok;
}
```

Ничего. `KanbanBoard.cs` Знает о странице. `samples/KanbanRules.cs` Проверяет его как простую программу, нативно и на [.NET](../platforms/build-for-dotnet.md)В том числе и то, что перемещение, переименование и написание доски ничего не выделяют.

<a id="across-the-boundary"></a>
### Через границу

Страница называет экспорт модуля, и WebAssembly Функция принимает и возвращает только числа. ID-карты, столбцы и позиции уже являются числами. Текст проходит через память модуля, которую страница может читать и писать как массив:

```text
                    the module's memory
 board.js           ┌──────────────────────────────────────┐
 a title  ── writes ▶ s_input   256 chars (UTF-16)         │  kanban_add(length)
                    │                                      │
 the board ◀── reads  s_output  {"message":"","board":…}   │  kanban_snapshot()
                    └──────────────────────────────────────┘
```

Оба буфера изготавливаются при запуске модуля, с доской:

<!-- sample: web/Kanban/Page.cs state -->
```csharp
// Made once, when the module starts. The page writes titles into s_input
// and reads the board's JSON from s_output, both in the module's memory.
static readonly KanbanBoard s_board = new KanbanBoard();
static readonly char[] s_input = new char[256];
static readonly ArrayBufferWriter<byte> s_output = new(16 * 1024);
static readonly Utf8JsonWriter s_json = new(s_output);
static Result s_last;
```

Каждый `[UnmanagedCallersOnly(EntryPoint = "...")]` Способ - это экспорт модуля под этим именем. Страница записывает заголовок во вход и проходит его длину:

<!-- sample: web/Kanban/Page.cs exports -->
```csharp
// Where the page writes a title (UTF-16), and how many chars fit.
[UnmanagedCallersOnly(EntryPoint = "kanban_input")]
static unsafe char* Input()
{
    fixed (char* p = s_input)
        return p;
}

[UnmanagedCallersOnly(EntryPoint = "kanban_input_size")]
static int InputSize() => s_input.Length;

// The page wrote length chars into the input first. Each action returns
// its Result; the next snapshot describes it.
[UnmanagedCallersOnly(EntryPoint = "kanban_add")]
static int Add(int length) => Done(Fits(length)
    ? s_board.Add(s_input.AsSpan(0, length), out _)
    : Result.TitleTooLong);

[UnmanagedCallersOnly(EntryPoint = "kanban_rename")]
static int Rename(int id, int length) => Done(Fits(length)
    ? s_board.Rename(id, s_input.AsSpan(0, length))
    : Result.TitleTooLong);

[UnmanagedCallersOnly(EntryPoint = "kanban_move")]
static int Move(int id, int column, int position) =>
    Done(s_board.Move(id, (Column)column, position));

[UnmanagedCallersOnly(EntryPoint = "kanban_remove")]
static int Remove(int id) => Done(s_board.Remove(id));
```

После каждого действия страница запрашивает доску. `Utf8JsonWriter` Каждый раз записывает его в один и тот же буфер, по причине отказа в последнем действии, если это было:

<!-- sample: web/Kanban/Page.cs snapshot -->
```csharp
// The board as UTF-8 JSON, with the last action's message: returns its
// length; kanban_snapshot_at says where it is.
[UnmanagedCallersOnly(EntryPoint = "kanban_snapshot")]
static int Snapshot()
{
    s_output.ResetWrittenCount();
    s_json.Reset(s_output);
    s_json.WriteStartObject();
    s_json.WriteString("message", KanbanBoard.Describe(s_last));
    s_json.WritePropertyName("board");
    s_board.Write(s_json);
    s_json.WriteEndObject();
    s_json.Flush();
    return s_output.WrittenCount;
}

[UnmanagedCallersOnly(EntryPoint = "kanban_snapshot_at")]
static unsafe byte* SnapshotAt()
{
    fixed (byte* p = s_output.WrittenSpan)
        return p;
}
```

`board.js` превращает экспорт в функции, которые берут нити и возвращают доску. `load` приходить
из `zero-dom.js`: он захватывает модуль, дает ему немного WASI, который он использует и запускает. `Main`:

```js
import { load } from './zero-dom.js';

export async function openBoard(url = 'Kanban.wasm') {
  const m = await load(url);
  // A title into the module's input; returns its length.
  const write = title => {
    const input = new Uint16Array(
      m.memory.buffer, m.kanban_input(), m.kanban_input_size());
    const n = Math.min(title.length, input.length);
    for (let i = 0; i < n; i++) input[i] = title.charCodeAt(i);
    return title.length;
  };
  // The board, out of the module's output.
  const snapshot = () => {
    const length = m.kanban_snapshot();
    const bytes = new Uint8Array(
      m.memory.buffer, m.kanban_snapshot_at(), length);
    return JSON.parse(new TextDecoder().decode(bytes));
  };
  return {
    snapshot,
    add: title => (m.kanban_add(write(title)), snapshot()),
    move: (id, column, position) =>
      (m.kanban_move(id, column, position), snapshot()),
    // rename and remove: the same
  };
}
```

`tests/web-kanban.mjs` Проверка модуля с помощью `board.js` Под Node, без браузера.

<a id="the-view"></a>
### Вид на это

`<kanban-board>` сохраняет последнюю доску модуля, возвращенного в качестве реактивного свойства.
С помощью одного метода, страница никогда не меняет саму доску:

```js
change(f) {
  const next = f(this.board);   // C# changes the board and returns it
  this.state = next;            // Lit draws it
  return next;
}
```

```js
render() {
  const { message, board } = this.state;
  return html`
    <p class="message" role="status">${message}</p>
    ${board.columns.map((column, c) => html`
      <section @drop=${e => this.drop(e, c)}>
        ${column.cards.map(card => html`
          <kanban-card .card=${card} .column=${c}
            @move=${e => this.change(b => b.move(
              card.id, e.detail.column, e.detail.position))}
            @remove=${() => this.change(b => b.remove(card.id))}>
          </kanban-card>`)}
      </section>`)}`;
}
```

`<kanban-card>` сообщает только о том, что пользователь сделал со своей картой, как о событиях: стрелки, удаление
Кнопка, переименование. Отказ от изменения возвращается в виде той же доски с сообщением, которое показывает страница.

Карты перемещаются с [Переходный взгляд](https://developer.mozilla.org/docs/Web/API/View_Transition_API)каждый `<kanban-card>` получает `view-transition-name` с карточки, и `change` Обновление запускается внутри одного. `<kanban-board>`"Теневой корень", который не видит переход всего документа, поэтому переход начинается на элементе столбцов (`element.startViewTransition`Chrome и Edge 147; другие браузеры показывают изменения сразу.

Этот образец загружается в объеме 3,3.3 лита из CDN (`lit-core.min.js`Проект с пачкой может импортировать его с npm. C# Побоки меняются в любом случае.

<a id="show-the-board-before-the-module-loads"></a>
### Показать доску перед загрузкой модуля

Пока страница пуста: доска появляется, как только Lit вышел из своего CDN, а модуль был извлечен, скомпилирован и запущен. На медленном соединении, которое представляет собой пустое пространство, где доска будет, и с JavaScript От него остается пусто.

Доска, с которой начинается страница, известна при ее создании: `KanbanBoard` На каждой доске начинаются одинаковые карты. C# Маленькая нативная программа делает это, когда страница построена, с собственным модулем. `KanbanBoard.cs`:

```text
dotnet build
  Kanban.csproj   ──▶ Kanban.wasm, zero-dom.js, wwwroot/ ──▶ bin/.../wasm/
  prerender/      ──▶ a native program, run once:
                      KanbanBoard + KanbanHtml ──▶ bin/.../wasm/index.html,
                                                   the board already in it
```

`KanbanHtml.cs` Пишет что-то `kanban.js` с каждым корнем тени, записанным как
`<template shadowrootmode="open">` ([Декларативная тень
ДОМ](https://developer.mozilla.org/docs/Web/HTML/Element/template#shadowrootmode)) и стилей компонентов в нем, поэтому они находятся в `.css` Файлы, которые Lit загружает:

<!-- sample: web/Kanban/KanbanHtml.cs html -->
```csharp
// What goes inside <kanban-board>: its shadow root, with a shadow root
// for each card.
public static void Write(StringBuilder html, KanbanBoard board,
    string boardStyles, string cardStyles)
{
    html.Append("<template shadowrootmode=\"open\"><style>")
        .Append(boardStyles).Append("</style>")
        .Append("<form><input name=\"title\" placeholder=\"A new card\"")
        .Append(" aria-label=\"New card's title\" autocomplete=\"off\">")
        .Append("<button>Add</button></form>")
        .Append("<p class=\"message\" role=\"status\"></p>")
        .Append("<div class=\"columns\">");
    for (int c = 0; c < 3; c++)
    {
        var column = (Column)c;
        html.Append("<section class=\"").Append(Name(column)).Append("\">")
            .Append("<h2>").Append(Heading(column))
            .Append(" <span class=\"count\">").Append(board.Count(column));
        if (column == Column.Doing)
            html.Append(" of ").Append(board.DoingLimit);
        html.Append("</span></h2>");
        for (int i = 0; i < board.Count(column); i++)
            WriteCard(html, board, board.CardAt(column, i), c, cardStyles);
        html.Append("</section>");
    }
    html.Append("</div></template>");
}
```

Программа читает `wwwroot/index.html`Поместите доску внутрь ее `<kanban-board>` и записывает страницу в папку вывода:

<!-- sample: web/Kanban/prerender/Prerender.cs prerender -->
```csharp
public static int Main(string[] args)
{
    if (args.Length != 2)
    {
        Console.Error.WriteLine("usage: Prerender WWWROOT OUT");
        return 2;
    }
    string page = File.ReadAllText(Path.Combine(args[0], "index.html"));
    int at = page.IndexOf(Board, StringComparison.Ordinal);
    if (at < 0)
    {
        Console.Error.WriteLine($"no {Board} in {args[0]}/index.html");
        return 1;
    }
    at += Board.Length;

    var board = new KanbanBoard();
    board.AddStartingCards();
    var html = new StringBuilder();
    html.Append(page, 0, at);
    KanbanHtml.Write(html, board,
        File.ReadAllText(Path.Combine(args[0], "kanban-board.css")),
        File.ReadAllText(Path.Combine(args[0], "kanban-card.css")));
    html.Append(page, at, page.Length - at);
    File.WriteAllText(Path.Combine(args[1], "index.html"), html.ToString());
    return 0;
}
```

Это собственный проект, `prerender/Prerender.csproj`, построенный для машины, на которой вы строите:

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <Compile Include="../KanbanBoard.cs;../KanbanHtml.cs" />
  </ItemGroup>
</Project>
```

`Kanban.csproj` оставляет свой C# Выйдите и запустите его, как только страница будет в папке вывода:

```xml
<ItemGroup>
  <Compile Remove="prerender/**" />
</ItemGroup>
<Target Name="Prerender" AfterTargets="ZeroWasmPage">
  <PropertyGroup>
    <PageFrom>$(MSBuildProjectDirectory)/wwwroot</PageFrom>
    <PageTo>$(TargetDir)wasm</PageTo>
  </PropertyGroup>
  <Exec Command="dotnet run --project prerender -- &quot;$(PageFrom)&quot; &quot;$(PageTo)&quot;" />
</Target>
```

В браузере, `kanban.js` Прикрепление нового элемента опустошит его, так что Лит берет корень таким, какой он есть, и ничего не рисует, пока модуль не даст ему доску; первый реальный рендер затем заменяет предотвращенное, при том же размере:

```js
createRenderRoot() {
  // Keep the initial nodes separate from any style nodes Lit installs.
  const initial = this.shadowRoot ? [...this.shadowRoot.childNodes] : [];
  this.shadowRoot?.replaceChildren();
  const root = super.createRenderRoot();
  if (initial.length) {
    this.prerendered = initial;
    root.prepend(...initial);
  }
  return root;
}
```

Это не рендеринг собственного сервера Lit, который записывает маркеры в HTML, чтобы клиент мог взять его на место (гидратация) и нуждается в рендеринге Node. Здесь Lit рисует на предварительно отданной плате, а разметка находится в двух местах, `KanbanHtml.cs` и `kanban.js`Которые должны меняться вместе. Взамен доска C# Все внизу: все то же самое `KanbanBoard` пишет страницу, запускается в браузере и запускается в `KanbanRules`То, что набрано или нажато в момент, предшествующий захвату модуля, теряется.

<a id="custom-elements-in-c-or-f"></a>
## Пользовательские элементы в C# or F#

`<zero-counter>` не нуждается в фреймворке: модуль реализует сам элемент и меняет его DOM;
через импортные товары, которые `zero-dom.js` Страница использует его, как и любой элемент HTML:

```html
<script type="module">
  import { load } from './zero-dom.js';
  await load('ZeroCounter.wasm');
</script>

<zero-counter start="10"></zero-counter>
```

The F# В версии используется тот же HTML и JavaScriptSDK 0.25.0 и более поздняя компиляция F# сборка напрямую, чтобы страница могла называть функции помеченными
`[<UnmanagedCallersOnly(EntryPoint = "...")>]`.

создавать `ZeroCounter.fsproj` с помощью [Настройка модуля страницы](#start-a-project) и
`ItemGroup` Ниже. Положите.
[`samples/ZeroCounter.fs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/ZeroCounter.fs)
рядом с проектом и [`web/counter.html`](https://github.com/OnurGumus/zero-csharp/blob/master/web/counter.html) in `wwwroot/`Проект включает в себя F# Файл явно.

```xml
<ItemGroup>
  <Compile Include="ZeroCounter.fs" />
</ItemGroup>
```

Беги. `dotnet build`Служить `bin/Debug/zero03/wasm/` и открыт `/counter.html`Название проекта имеет значение здесь, потому что страница загружается `ZeroCounter.wasm`.

Использовать `open Web` in F# or `using Web;` in C# Позвонить в [Методы DOM](../../reference/dom.html) in `lib/Dom.cs`Они передают строки UTF-16 непосредственно из памяти модуля.
`zero-dom.js` Читать каждую строку с одним `TextDecoder` Звони, дом.
Узлы пересекаются как маленькие целые числа, ручки в таблицу в `zero-dom.js`. `[WasmImportLinkage]` делает
`DllImport` импорт модуля, с названием библиотеки в качестве модуля и `EntryPoint` как
Название: Без него, а `DllImport` Функция C, связанная во время сборки:

<!-- sample: lib/Dom.cs import -->
```csharp
// A function of the page's JavaScript: WasmImportLinkage makes it an
// import of the module ("zero-dom" "create") instead of a C function.
[DllImport("zero-dom", EntryPoint = "create"), WasmImportLinkage]
private static unsafe extern int CreateImport(int parent, char* tag, int size);
```

Каждый импорт имеет метод, который требует `string` или пролет:

<!-- sample: lib/Dom.cs import-wrapper -->
```csharp
public static int Create(int parent, string tag)
{
    unsafe
    {
        // SAFETY: tag is pinned and read only during the call.
        fixed (char* t = tag)
            return CreateImport(parent, t, tag.Length);
    }
}
```

`Main` сообщает странице, какие элементы реализует модуль. `zero-counter` делать
`zero-dom.js` зарегистрировать для него пользовательский класс элементов, обратный жизненный цикл которого называется модулем:

<!-- sample: samples/ZeroCounter.cs main -->
```csharp
public static void Main()
{
    Dom.Define("zero-counter", KindCounter);
    Console.WriteLine("zero-counter defined");
}
```

<div class="fs-alt"></div>

<!-- sample: samples/ZeroCounter.fs main -->
```fsharp no-check reason="the SDK tests build the F# module and run it with zero-dom.js"
[<EntryPoint>]
let main _ =
    Dom.Define("zero-counter", 1)
    Console.WriteLine("zero-counter defined")
    0
```

Когда на странице появляется элемент, `zero_connected` Получает элемент и его теневой корень, и строит содержимое. Счетчики живут в таблице строчек, сделанных один раз, поэтому щелчок ничего не выделяет:

<!-- sample: samples/ZeroCounter.cs connected -->
```csharp
// An element of ours was put in the page. root: its shadow root.
[UnmanagedCallersOnly(EntryPoint = "zero_connected")]
static int Connected(int kind, int host, int root)
{
    int slot = 0;
    while (slot < MaxCounters && s_counters[slot].Live)
        slot++;
    if (slot == MaxCounters)
        return -1;

    ref Counter c = ref s_counters[slot];
    c.Live = true;
    c.Host = host;
    c.Value = Start(host);

    Dom.SetText(Dom.Create(root, "style"), Style);
    c.Minus = Dom.Create(root, "button");
    Dom.SetText(c.Minus, "−");
    Dom.SetAttribute(c.Minus, "aria-label", "decrement");
    c.Label = Dom.Create(root, "span");
    c.Plus = Dom.Create(root, "button");
    Dom.SetText(c.Plus, "+");
    Dom.SetAttribute(c.Plus, "aria-label", "increment");

    // Callback ids: the slot, and which button (sign in the low bit).
    Dom.Listen(c.Minus, "click", slot * 2);
    Dom.Listen(c.Plus, "click", slot * 2 + 1);
    Show(ref c);
    return slot;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/ZeroCounter.fs connected -->
```fsharp no-check reason="the SDK tests build the F# module and run it with zero-dom.js"
[<UnmanagedCallersOnly(EntryPoint = "zero_connected")>]
let connected (_kind: int) (host: int) (root: int) =
    let mutable slot = 0
    while slot < counters.Length && counters[slot].Live do
        slot <- slot + 1
    if slot = counters.Length then -1
    else
        Dom.SetText(Dom.Create(root, "style"), style.AsSpan())
        button root "−" "decrement" (slot * 2)
        let label = Dom.Create(root, "span")
        button root "+" "increment" (slot * 2 + 1)
        counters[slot] <-
            { Host = host; Label = label; Value = start host; Live = true }
        show counters[slot]
        slot
```

Звонки в клик `zero_event` с указанием числа, которое `listen`Обработчик обновляет этикетку и отправляет реальное DOM-событие из элемента, которое страница может прослушать, как и для любого элемента:

<!-- sample: samples/ZeroCounter.cs event -->
```csharp
[UnmanagedCallersOnly(EntryPoint = "zero_event")]
static void Event(int callback)
{
    ref Counter c = ref s_counters[callback >> 1];
    c.Value += (callback & 1) != 0 ? 1 : -1;
    Show(ref c);
    // A real DOM event the page can listen to, like any element's.
    Dom.Dispatch(c.Host, "change", c.Value);
}
```

<div class="fs-alt"></div>

<!-- sample: samples/ZeroCounter.fs event -->
```fsharp no-check reason="the SDK tests build the F# module and run it with zero-dom.js"
[<UnmanagedCallersOnly(EntryPoint = "zero_event")>]
let onClick (callback: int) =
    let slot = callback >>> 1
    let delta = if callback &&& 1 = 0 then -1 else 1
    let counter = counters[slot]
    let next = { counter with Value = counter.Value + delta }
    counters[slot] <- next
    show next
    Dom.Dispatch(next.Host, "change", next.Value)
```

```js
document.addEventListener('change', e => console.log(e.target, e.detail));
```

Когда элемент удаляется, `zero_disconnected` освобождает свой слот и `zero-dom.js` Он опорожняет свой теневой корень и возвращает свои ручки.

<a id="how-a-page-module-differs"></a>
## Чем отличается модуль страницы

Программа WASI работает `Main` и выходит, и память уходит вместе с ней. Модуль страницы должен оставаться:
`Main` Настраивается, и после этого страница вызывает модуль до тех пор, пока он открыт.
`ZeroWasmModule=page` И строят его таким образом:

```text
WASI program                             page module (ZeroWasmModule=page)

  _start: Main, then exit                  _initialize: the C library
                                           zero_start:  Main
                                           your exports: the page calls these,
                                             any number of times
```

Стартап и `Console` Используйте немного WASI. `zero-dom.js` Этого достаточно, и
`Console.WriteLine` Выйдет в `log` функция `load` Дано (консоль браузера по умолчанию).

<a id="in-this-repository"></a>
## В этом репозитории

Чтобы построить и испытать F# счетчик с SDK в этом кассе, запустите следующие команды и откройте `http://localhost:8000/counter.html`Тест также выполняет F# Примеры с использованием Wasmtime.

```bash
sdk/test/run.sh fsharp_wasm
python3 -m http.server -d sdk/test/work/fswasmpage/bin/Debug/zero03/wasm
```

Репозиторий строит C# с образцами `./build.sh` и
[WebAssembly инструментальная цепочка](build-for-webassembly.md)Без SDK:

```bash
./build.sh --wasm Kanban       # bin/wasm/Kanban/: module, zero-dom.js, page
python3 -m http.server -d bin/wasm/Kanban

./build.sh --wasm ZeroCounter  # bin/wasm/ZeroCounter.wasm
cp bin/wasm/ZeroCounter.wasm web/
python3 -m http.server -d web  # open http://localhost:8000/counter.html
```

Папка под `web/` Это модуль страницы: `build.sh` Составляет свои C# и копирует его `wwwroot` рядом с модулем, как это делает SDK, затем строит и запускает его `prerender` папка, если она есть. `./test.sh` бегать `KanbanRules`и `./test.sh --wasm` Тестирование обоих модулей под Node: `tests/web-kanban.mjs` через `board.js`и `tests/web-counter.mjs` с небольшим поддельным DOM (атрибуты, клики, события, оставляющие теневой корень, элементы удаляются и добавляются снова, а элементы добавляются, пока модуль занят).

<a id="what-to-watch-out-for"></a>
## На что обратить внимание

- **Модуль не возвращается.** У него есть один теневой стек. Пока модуль работает,
  `zero-dom.js` очереди пользовательских элементов жизненного цикла обратного вызова и обработчиков, зарегистрированных
  `Dom.Listen`Элемент, удаленный до того, как его выстраиваемое в очередь соединение запускается, никогда не подключается.
  `Dom.Dispatch` - Слушатель событий на странице работает синхронно. `load`
  возвращает экспорт сырья, поэтому, если слушателю нужно позвонить одному, отложите звонок с помощью
  `queueMicrotask`При дополнительном импорте HTTP загрузчик также ставит очереди на прямые звонки.
- **Память - это ваше управление.** На странице тоже нет коллекционера. Государство, которое живет так долго
  как страница принадлежит таблицам, сделанным один раз, как в обоих образцах, или на арене, которая сбрасывается.
  Перестроенный на каждой перемене может перемещаться между двумя аренами с помощью
  [`Arena.CopyOut`](../memory/run-dotnet-code-in-an-arena.md#a-value-that-changes-for-the-whole-run).
- **Просмотры в память модуля становятся несвежими.** A `Uint8Array` над `memory.buffer` перестает работать, когда
  память модуля растет. Сделайте новый для каждого вызова, как `board.js` Правда.
- **Никаких волокон, таймеров или задач.** WebAssembly не запускает волокна ([что это
  различный](build-for-webassembly.md#whats-different)), так что обработчик бежит до конца и возвращается.
- **Собственных проектов пока нет.** Модуль страницы не может иметь `ZeroNativeSource` предметы.
