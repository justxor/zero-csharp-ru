> Машинный перевод · [Оригинал](../../../docs/concepts/memory.md)

---
title: Memory without a GC index: 2
---

<a id="memory-without-a-gc"></a>
# Память без ГК

Предположим, что кафе принимает 500 заказов за каждый обед. Повару нужен каждый список блюд до тех пор, пока заказ не будет подан. К моменту закрытия кафе нуждается только в одном номере для своих записей, общее количество проданных блюд.

В обычном .NET Программа, сборщик мусора в конечном итоге восстанавливает списки, которые программа больше не может достичь. [нулевой режим](glossary.md#zero-mode), отбрасывая последнюю ссылку на список на куче оставляет выделенную память. Повторяем, что за неделю и 3500 списков занимают место.

**Когда вам в последний раз нужны данные?** Этот вопрос подсказывает вам, куда его поставить.

| Данные | Последнее использование | Где можно жить |
|---|---|---|
| Меню загружается один раз | Когда закроется касса | Обычные предметы на куче |
| Заказы на этот обед | Когда подают последнее блюдо | Прием, который остается открытым до тех пор, пока не будет подан последний блюдо |
| Копия для сортировки отчета | Когда расчет возвращается | Запечатлить память |
| Общая | Когда вы закрываете книги | Целое число, независимое от списков |

Сравните две работы в одном и том же офисе, пока в отчете о продажах не будут прочитаны заказы и добавлены блюда, а кухне нужны настоящие названия блюд.

```text
Completed orders        Read the list       Keep after counting
Soup, bread             2 dishes            total = 2
Tea                     1 dish             total = 3

Orders still waiting    After the till sends both tickets
Front of queue          Soup, bread         cook still needs both names
Back of queue           Tea                 cook still needs this name too
```

Для доклада начните с [один временный объем заказа](../how-to/memory/temporary-scopes.md)Звони. `Temporary.Open()` перед созданием каждого списка, SDK проверяет время жизни на момент сборки, когда область закрывается, Zero Вы можете повторно использовать память списка, а абонент может добавить счет к общей сумме.

Для кухни такой же объем закончится слишком рано. [Беги, пока не заработаешь.](../how-to/memory/check-ownership.md#run-the-till) Чтобы понять почему. Держите оба билета в наличии до тех пор, пока повар их не прочитает. Если вы контролируете, когда можно выпустить целую партию, см.
[Обычные объекты на арене](#ordinary-objects-in-an-arena).

Если подсчет одного заказа предполагает ожидание, то
[временный обработчик айны](../how-to/memory/temporary-async.md)
Заказ оживляет арену ордена через ожидание. Каждый зарегистрированный ребенок использует отдельную арену. Заказ заканчивается только после того, как все его дети закончат.

<a id="plain-code-works-and-leaks"></a>
## Простой код работает, и утечки

Напишите код так, как вы хотите .NETКлассы, виртуальные методы, интерфейсы, `List<T>`,
`Dictionary`, `string` с `+` и `$"..."`лямбдас: все это компилируется и работает с .NET's
Каждый ассигнований остается на оставшуюся часть работы:

<!-- sample: samples/VirtualTest.cs new-leaks -->
```csharp
Console.WriteLine("--- 3. Virtual methods on classes (each `new` leaks) ---");
Animal dog = new Dog();
Animal cat = new Cat();
Console.WriteLine(dog.Sound());
Console.WriteLine(cat.Sound());
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs new-leaks -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
[<AbstractClass>]
type Animal() =
    abstract Sound: unit -> string

type Dog() =
    inherit Animal()
    override _.Sound() = "Woof"

type Cat() =
    inherit Animal()
    override _.Sound() = "Meow"

// Each object is on the heap for good: fine for the few that live as long
// as the program.
let dog: Animal = Dog()
let cat: Animal = Cat()
printfn "%s %s" (dog.Sound()) (cat.Sound())
```

Он печатает `Woof` и `Meow`Как и прежде .NET.

Два объекта, выделенные один раз, не являются проблемой: они живут так долго, как программа в любом случае. Те же два, выделенные на запрос, на кадр или на линию ввода, являются проблемой: программа растет до тех пор, пока не закончится память. `List<T>` Сделано в петле, для бокса, и для `a + b` на струнах.

Так что программа, которая работает и заканчивается (инструмент, тест, большая часть учебника) не нуждается больше ни в чем. Программа, которая работает долго, нуждается в памяти с пожизненным сроком службы, в местах, где она продолжает выделяться. Вам не нужно угадывать эти места: [Отчет об утечке и отчет о распределении](../how-to/memory/find-memory-leaks.md#read-the-exit-report) Перечислите их.

<a id="ordinary-objects-in-an-arena"></a>
## Обычные объекты на арене

Если вам нужно поставить свою собственную арену, поместите тело петли в
**объектная область** с `OpenObjectScope()`Здесь вы сами проверяете жизнь, пока область открыта, обычные объекты на
Эта нить исходит из [арена](glossary.md#arena)Закрытие области освобождает память, взятую с этой арены с момента открытия области.

```text
 before a round:     | kept |                  free                    |
                            ^ the scope opens here

 inside the scope:   | kept | cells | text |          free             |
                            new int[16] and the new string go here

 after the scope:    | kept |                  free                    |
                            the round's objects are gone; kept stays
```

The [Арена пример](../how-to/memory/run-dotnet-code-in-an-arena.md#wrap-the-code-in-an-object-scope) Хранить номер `42` на арене до начала цикла. Каждый раунд добавляет массив и строку, затем закрывает область. После 1000 раундов исходное число все еще там и на арене все еще есть один блок.

Если вам нужна только длина струны каждого раунда, вы можете пропустить ручную арену. [Проверьте ширину этикетки](strings.md#use-a-string-for-one-iteration) с `Temporary.Open()`SDK проверяет, что строка остается внутри области.

Если вам нужны предметы на вашей арене, чтобы жить дольше, [`AllocateObjectsHere()`](../how-to/memory/run-dotnet-code-in-an-arena.md#or-reset-the-arena-yourself) Также перенаправляет ассигнования, но закрытие этого поля только восстанавливает предыдущий распределитель. Вы решаете, когда сбросить арену.

Что нужно знать об объектных пределах:

- **Что они ловят.** Струны, струны, `List<T>`, `Dictionary` и другой .NET коллекции,
  `StringBuilder`, упакованные ценности, лямбда, объекты ваших собственных классов и то, что делает библиотека
  Для вас (для вас)`string.Split`массив, `ToString()`).
- **Почему `unsafe`.** `OpenObjectScope()` освобождает объекты в конце блока. Компилятор не может видеть
  Ссылка, которая его пережила. `unsafe` блок и его `SAFETY` Комментарий - это ваше обещание, что ни один
  делает[Безопасные и безопасные комментарии](glossary.md#unsafe-and-safety-comments)).
- **Сохраняю результат.** Копировать до того, как область закончится `Arena.CopyOut`.
- **Собственность.** Отправка списка на кухню оставляет список в том же виде.
  Арена. [Почему повар получил пустой билет?](../how-to/memory/check-ownership.md)
  показывает, как поймать до очистки списка слишком рано, и как сохранить
  Считать после закрытия сфер.
- **Одна нить.** Область применения относится только к нити, которая ее открывает.
- **Ошибки были допущены в сборке Debug.** Статическое поле или очерченная работа асинка, указывая на
  использование объекта после того, как его область охвата была поймана, где защита страницы
  Включено (смеется).[Поймать ошибки арены](../how-to/memory/catch-arena-mistakes.md)).

[Беги обычным .NET Код на арене](../how-to/memory/run-dotnet-code-in-an-arena.md) имеет
Более длинный пример с `Dictionary`, `List<string>` и `CopyOut`и перечисляет то, что не должно переживать масштаб.

<a id="three-ways-to-free"></a>

<a id="arenas-free-by-lifetime"></a>
## Арены свободны от жизни

Объектный объем использует для вас арену. Вы также можете выделить из арены непосредственно и использовать коллекции арен библиотеки (`ArenaList`, `Dict`, `StrBuilder`Это подходит для данных, которые живут некоторое время: уровень, разобранный файл, результаты запроса.

Арена раздает память, двигая указателем вперед, и освобождает все, что она раздает сразу. Освобождение всего сразу - это то, что заставляет ее работать без ГК: вы не отслеживаете каждый объект, вы отслеживаете, как долго живет группа объектов.

Таким образом, правило **Одна арена на всю жизнь**Программа обычно имеет одну арену, которая живет столько же, сколько программа, которая сбрасывается после каждого кадра или запроса, и одну для временной работы. Вы создаете каждую и передаете ее на все выделенные. Арены независимы друг от друга:

<!-- sample: samples/Arena.cs second-arena -->
```csharp
// Arenas are independent: one per lifetime. Here a second arena holds a
// list for a while and is dropped without touching the first.
Arena frame = Arena.Create(256);
ArenaList<int> numbers = ArenaList<int>.Create(frame);
for (int i = 0; i < 100; i++)
    numbers.Add(i);
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs second-arena -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Arenas are independent: one per lifetime. Here a second arena holds a
// list for a while and is dropped without touching the first.
let frame = Arena.Create(256un)
let numbers = ArenaList<int>.Create(frame)
for i in 0 .. 99 do
    numbers.Add(i) |> ignore
```

Затем образец разрушает `frame` И проверьте, что его первая арена не изменилась:

```text
Second arena: list of 100 ints, 928 bytes used
First arena untouched: True
```

<a id="reset-and-destroy"></a>
### Перезагрузить и уничтожить

Арена освобождается одним из двух способов:

| Звони. | Что освобождает | Память после |
|---|---|---|
| `Reset()` | Каждое выделение | сохранен для повторного использования, объединен в один блок, так что цикл, который сбрасывает каждый раунд перестает вызывать `malloc` После первого |
| `Destroy()` | Каждое выделение | Вернуться назад на Система |

Оба отмечены `unsafe`Потому что их вызов - это то, что превращает другие указатели в арену в болтающиеся. [Правила безопасности памяти](safety-rules.md) Объясняет, что означает эта маркировка.

The [учебник по викторине](../tutorial/another-round.md) Один ответ, список ошибок и оценки должны длиться в течение разных периодов времени:

```text
                     first player                  second player
input buffer       [ 0 ] [ 5 ]                   [ 46 ] [ 5 ]
mistakes           [ 1 used slot ] -> print      [ 0 used slots ]
scores             [             1             ,      2       ]
```

Каждый прочитанный перезаписывает предыдущий ответ. Викторина повторно использует один и тот же набор ошибок и начинает каждый раунд с нулевыми слотами. Оба балла выживают в отчетах. Окончательный временный диапазон содержит таблицу, используемую для подсчета идеальных баллов.
[Попробуйте оба раунда сами.](../tutorial/another-round.md).

<a id="what-an-arena-is-like"></a>
### Какая арена похожа

- **An `Arena` это [ручка](glossary.md#handle)**Пропуск или хранение - это стоит
  Ничего, и копии относятся к одной и той же арене. `default(Arena)` «Не создается»: все выделения
  Он возвращается с нуля, и все, что на нем построено, тоже возвращается.
- **Выделение возвращает нуль при неудаче**И покидает арену, как она была. `ArenaList.Add` и
  Как возврат ложный. [Бегство из памяти](#running-out-of-memory) У него есть другой выбор.
- **Растет по мере необходимости**Блок за блоком ()[Подробности](#details)).
- **Это не безопасно.** Используйте одну арену на нить. `Arena.DebugChecks` На арене, которая
  Два потока, которые используются в один и тот же момент, останавливают программу сообщением.
  ([Поймать ошибки арены](../how-to/memory/catch-arena-mistakes.md)).
- **Копии являются явными.** `var b = a` на `ArenaList`, `Dict` or `StrBuilder` долях
  Содержимое. `list.Clone(arena)` и `dict.Clone(arena)` Копируйте их.

<a id="scratch-memory"></a>
## Запечатлить память

Некоторая память нужна только внутри одного вызова: копия для сортировки, буфер, список, построенный и выброшенный. .NET Код будет сдавать в аренду `ArrayPool` или сделать непродолжительным `List<T>`Вот,
`Arena.Scratch` Проходит лямбда с временной ареной, `scratch`И освобождает его, когда лямбда
Возвращается:

<!-- sample: samples/Scratch.cs scratch -->
```csharp
int[] scores = { 5, 3, 8, 1 };
var job = new Job { Input = scores };
int median = Arena.Scratch(ref job,
    static (scoped ScratchScope scratch, scoped ref Job state) =>
    {
        // A copy to sort, so the caller's array keeps its order.
        Span<int> copy = scratch.AllocSpan<int>(state.Input.Length);
        state.Input.CopyTo(copy);
        copy.Sort();
        return copy[copy.Length / 2];
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs scratch -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The data going in, by value: a span of the caller's array. The callback
// is made once, a module-level value, as C#'s static lambda is.
let medianOf =
    ScratchFuncIn<ReadOnlySpan<int>, int>(fun scratch input ->
        // A copy to sort, so the caller's array keeps its order.
        let copy = scratch.AllocSpan<int>(input.Length)
        input.CopyTo(copy)
        copy.Sort()
        copy[copy.Length / 2])

let scores = [| 5; 3; 8; 1 |]
let median = Arena.Scratch(ReadOnlySpan<int>(scores), medianOf)
```

Scratch-память отделена от вашей собственной арены и не нуждается в ней. `unsafe`: компилятор отказывается от кода, который будет держать от него отрезок после возвращения лямбды.
[Используйте CRIPS ОЗУ](../how-to/memory/use-scratch-memory.md) показывает, как передавать данные в и из,
и списки, словари и строки, которые он может построить.

<a id="which-to-use"></a>
## Который использовать

Выберите один фрагмент кода, а не одну программу: одна программа часто использует несколько из них.

| | Используйте его для | Кто следит за тем, чтобы после освобождения ничего не использовалось |
|---|---|---|
| равнина `new`, `List<T>`, `string` + | Что бы ни жило, пока программа, и программы, которые работают и заканчиваются | Ничего не освобождается, поэтому проверять нечего. |
| [Проверенный временный объем](../how-to/memory/temporary-scopes.md) | Один синхронный расчет, порядок или кадр | Нативный SDK проверяет поддерживаемые операции и отказывается от неизвестных эффектов. |
| An [Явный объектный диапазон](../how-to/memory/run-dotnet-code-in-an-arena.md)с `Arena.CopyOut` Что оставить на | Партия с точкой выпуска, которую вы контролируете, или операции, которые временная проверка не может проверить. | Вы: ничто, сделанное внутри, не может пережить масштаб. Debug строит статику улова и выполняет очерченную работу асинхронизации, а защита страницы улавливает остальное, когда она работает |
| [`Arena.Scratch`](../how-to/memory/use-scratch-memory.md) | Временная работа внутри одного звонка: буферы, списки, словари, построение строки | Компилятор плюс проверка, когда программа работает для одного гнездования |
| Ваша арена с [Арена коллекции](../how-to/memory/choose-a-collection.md) (`ArenaList`, `Dict`, `StrBuilder`, `Pool`) | Данные, которые живут некоторое время, с памятью, которую вы размер и связан; небольшие машины | Когда ты звонишь `Reset` or `Restore`которые являются `unsafe`; `Arena.DebugChecks` Улавливает ошибки во время тестирования |
| [`NativeMemory`](../how-to/memory/free-memory-yourself.md) | Один блок с собственной жизнью или код, совместно используемый с .NET который уже использует | Вы, полностью: ничего не проверяется |

Интерфейсы сами по себе не нуждаются в классах. Общий метод, ограниченный интерфейсом
(`where T : IShape`) напрямую вызывает методы строения, без бокса.
Значения действительно различаются по типу, например, список, содержащий круги и квадраты, и для кода вы не писали.

<a id="coming-from-net"></a>
## Приходит из .NET

Начните с определения последнего использования объектов, которые создает ваша петля. C# и F# Типы коллекций работают в Zero Что меняется, когда Zero Они могут восстановить свое хранилище.

| В одном .NET программа | В родной Zero SDK сборка |
|---|---|
| Пусть ГК соберет список каждого заказа | [Откройте временный размах](../how-to/memory/temporary-scopes.md) В конце петли и заканчивайте с помощью списка. |
| Верните строку звонящему | [Копировать результат](../how-to/memory/temporary-scopes.md#keep-a-receipt) с `Temporary.Run` in C# or `temporary { ... }` in F#. |
| Держите объект на другом конце `await` | Сначала проверьте, могут ли все виды использования прийти после ожидания. [временный обработчик айны](../how-to/memory/temporary-async.md). |
| проверять `GC.GetTotalAllocatedBytes()` | Он учитывает обычные кучные распределения. [Измерить цикл](../from-dotnet/first-port.md#step-2-free-each-round) На родной мишени. |

<a id="advanced"></a>
## продвинутый

Остальная часть страницы предназначена для кода, который освобождает часть арены, должен справиться с истощением памяти или приносит свою собственную память.

<a id="free-part-of-an-arena-save-restore-and-openscope"></a>
### Свободная часть арены: Сохранить, восстановить и OpenScope

`Save()` возвращает знак, и `Restore(mark)` освобождает только то, что было выделено со времени знака.
для временной работы на арене, которая также содержит данные для хранения:

<!-- sample: samples/Strings.cs restore -->
```csharp
// Temporary strings: free them with Restore and keep the rest.
nuint usedBefore = s_arena.Used;
Arena.Mark mark = s_arena.Save();
bool temporaryOk;
{   // temporary can't be named after this block, so not after the Restore
    var temporary = Str.Format(s_arena, $"{name} has {name.Length} letters");
    temporaryOk = temporary?.EndsWith("3 letters") == true;
}
unsafe { s_arena.Restore(mark); } // SAFETY: nothing from the block was kept.
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs restore -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Temporary strings: free them with Restore and keep the rest.
[<Safety "nothing made after the mark is kept: only a bool leaves">]
let endsRight (arena: Arena) =
    let mark = arena.Save()
    let temporary = arena.Sprintf "%s has %d letters" name name.Length
    let ok = temporary.EndsWith("3 letters")
    arena.Restore(mark)
    ok
```

Сначала нужно восстановить новые марки. **`OpenScope()`** Это предпочтительная форма, потому что она сохраняет этот порядок для вас. `Save()` и `Restore()` как `using` Блок: выход из блока любым путем, включая раннее возвращение, освобождает то, что было выделено внутри него.

```csharp no-sample
Arena.Scope temp;
// SAFETY: nothing allocated inside the block is used after it.
unsafe { temp = arena.OpenScope(); }
using (temp)
{
    // temporary allocations
}
```

`Restore` и `OpenScope` есть `unsafe`Как `Reset` и `Destroy` Правда.

Арена останавливает программу сообщением, когда `Restore` Ошибается:

- Отметка с другой арены,
- знака, который был до `Reset()`,
- Отметка, что восстановление старого уже закончилось. Этот может проскользнуть, как только достаточно будет
  с тех пор, чтобы покрыть позицию знака, что является причиной, по которой предпочтение отдается `OpenScope`.

<a id="the-restore-hazard"></a>
### Восстановить опасность

Одна ошибка, которую не предотвращает ни одна из вышеперечисленных. `ArenaList`, `Dict` or `StrBuilder` Созданная до того, как знак может вырасти после него. Его новая память затем выделяется после знака, так что `Restore` Позже ассигнования перезаписывают его, и ничто не сообщает, что:

```csharp no-sample
ArenaList<int> numbers = ArenaList<int>.Create(arena, 4); // before the mark
Arena.Mark mark = arena.Save();
for (int i = 0; i < 100; i++)
    numbers.Add(i);  // grows: the new buffer comes after the mark
unsafe { arena.Restore(mark); } // frees that buffer; numbers still uses it
```

```text
 after Save()         | numbers: 4 slots |  free ...
                                         ^ mark

 after 100 Adds       | numbers ...  its buffer now reaches past the mark |
                                         ^ mark

 after Restore(mark)  |                  |  free: the next allocation
                                         ^  lands here, over numbers
```

То же самое касается и .NET `List<T>` or `Dictionary` Один из них сделан на этой арене до отметки, другой на куче, или на другой арене, безопасен: .NETКоллекции всегда растут там, где они были сделаны. Объектный прицел на той же арене имеет ту же опасность, так как это тоже знак.

Правило: между `Save()` и `Restore()`, только добавить к коллекциям, созданным после отметки. Когда временная работа должна добавить к долгоживущим коллекциям, сделайте это в
[`Arena.Scratch`](../how-to/memory/use-scratch-memory.md)Память о котором отделена от вашей
Арены, или в отдельной арены, а затем скопируйте результат до того, как память освободится:

| Что? | Как скопировать его в `target` |
|---|---|
| a `StrBuilder` | `sb.ToArenaString(target)` |
| нить | `Str.ToArenaString(target, s)` |
| an `ArenaList` or `Dict` | `list.Clone(target)`, `dict.Clone(target)` |

[Держите веревку](../how-to/memory/keep-a-string.md) - С отладкой, с проверкой,
использовать такую коллекцию после `Restore` Прекратить программу
([Поймать ошибки арены](../how-to/memory/catch-arena-mistakes.md)).

<a id="running-out-of-memory"></a>
### Бегство из памяти

По умолчанию, из памяти является значение, которое вы проверяете: нуль от распределения, ложный от `Add`Где код не мог бы продолжать в любом случае, создать арену с `throwOnOutOfMemory: true`Затем он бросает `OutOfMemoryException` Вместо этого, ничто, построенное на этой арене, не должно проверяться.
[`Catch.Run`](glossary.md#catch.run) Можно ли вернуть исключение
([Из памяти](../how-to/errors/recover-from-errors.md#out-of-memory)И не ждать,
Программа заканчивается сообщением, что имеет наибольшее значение для DOS и WebAssemblyТам, где память действительно заканчивается.

On Linux и macOS Маллок обещает память, которой нет в системе, а беглый цикл съедает оперативную память, пока система не уничтожит программу. `maxCapacity`И вместо этого он не работает при таком размере, так же, как он не работает, когда память заканчивается:

<!-- sample: samples/Arena.cs max-capacity -->
```csharp
// A budget: past 64 KB of blocks, allocations fail as if memory had
// run out, even on systems where malloc never says no.
Arena request = Arena.Create(4096, "request", maxCapacity: 64 * 1024);
int* small = request.AllocArray<int>(1000);      // fine
int* huge = request.AllocArray<int>(100_000);    // null: over budget
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs max-capacity -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A budget: past 64 KB of blocks, allocations fail as if memory had run
// out, even on systems where malloc never says no.
let request = Arena.Create(4096un, "request", maxCapacity = 65536un)
let small = request.AllocArray<int>(1000)       // fine
let huge = request.AllocArray<int>(100_000)     // null: over budget
```

```text
maxCapacity 65536: 4000 bytes allocated, 400000 bytes refused, capacity 4096
```

Используйте бюджет для арены, которая содержит то, что вход, который вы не контролируете, превращается в (парсированный запрос, декодированный файл), и чтобы дать каждой части маленькой машины свою долю.

- Он подсчитывает байты всех блоков вместе.
- Когда следующий блок пересекает его, блок сжимается до того, что осталось, поэтому распределение не удается.
  Только когда она не может поместиться вообще.

<a id="an-arena-in-a-buffer-of-your-own"></a>
### Арена в буфере собственной

`Arena.FromBuffer` Если арена ненадолго, буфер может быть использован для кратковременной арены,
На стеке:

<!-- sample: samples/Arena.cs from-buffer -->
```csharp
// An arena in memory you provide: here 1 KB of stack. It never calls
// malloc and never grows; when the buffer is full, allocations fail.
Span<byte> memory = stackalloc byte[1024];
Arena local;
// SAFETY: local isn't used after this method returns.
unsafe { local = Arena.FromBuffer(memory, "local"); }
Point* p = local.Alloc<Point>();
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs from-buffer -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// An arena in memory you provide: here an array made once. It never calls
// malloc and never grows; when the buffer is full, allocations fail.
let memory: byte[] = Array.zeroCreate 1024

[<Safety "the arena is used only inside this function">]
let fitsInBuffer () =
    let local = Arena.FromBuffer(Span<byte>(memory), "local")
    let point = local.Alloc<Particle>()
    let tooBig = local.AllocArray<byte>(2048)
    not (NativePtr.isNullPtr point) && NativePtr.isNullPtr tooBig
```

Вот такая арена:

- Никогда не звоните в Маллок или бесплатно.
- хранит свою бухгалтерию в начале буфера, около 150 байт на 64-битных мишенях и меньше на
  32-битные;
- не может расти, поэтому полный буфер выходит из строя, как иссякновение памяти;
- заканчивается только `Destroy()`Это оставляет память в покое, потому что она ваша.

`FromBuffer` Это небезопасно, потому что арена не может проверить, что память переживет его: арена на арене, где вы можете увидеть, что вы не можете.
Стек не должен использоваться после метода, который заставил его вернуться.

Для арены, которая живет столько, сколько программа, или слишком большой для стека, используйте статический буфер: структура с большим количеством элементов. `fixed` массив, хранящийся в статическом поле. Он является частью данных программы, как глобальный массив в C, поэтому он не стоит ни кучи, ни стека, в каждой сборке.

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/SmallArena.cs static-buffer -->
```csharp
// 512 bytes in the program's data, like a global array in C: not on
// the heap, not on the stack.
struct Pool
{
    public fixed byte Bytes[512];
}

static Pool s_pool;
```

</div>

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/SmallArena.cs from-static-buffer -->
```csharp
Arena arena;
unsafe
{
    // SAFETY: s_pool is static, so it outlives the arena, and
    // nothing else uses it.
    fixed (byte* memory = s_pool.Bytes)
        arena = Arena.FromBuffer(memory, 512, "pool");
}
```

</div>

<div class="lang-text" data-lang="csharp">

Подробности статических буферов:

- Массив структуры может начать заполняться: статический конструктор, который записывает его в петлю, является
  Вычисляется при составлении, как стол.
- A `static readonly byte[]` сделанный из `new byte[512]` Обычно они также попадают в данные программы.
  но только в оптимизированной сборке. В отладке он поступает из кучи, когда программа запускается (см.
  [Постройте таблицы во время компиляции](../how-to/libraries/build-tables-at-compile-time.md)).

</div>

<div class="lang-text" data-lang="fsharp">

F# У строек нет буферов фиксированного размера, поэтому нет F# Версия этого: массив, сделанный один раз, как указано выше, или память из `NativeMemory.Alloc` выполняет ту же работу из кучи.F# Статические значения всегда приходят из кучи, даже в Выпуске: см. [Постройте таблицы во время компиляции](../how-to/libraries/build-tables-at-compile-time.md).)

</div>

<a id="checking-and-measuring"></a>
## Проверка и измерение

После `Reset()`Старый указатель на арену по-прежнему считывает память, которая выглядит действительной, а объект, прошедший через область его объекта, по-прежнему выглядит как объект. Отладочные сборки сделаны с включением SDK стандартных проверок арены Linux, macOS, Windows И симулятор iOS, который улавливает большинство таких ошибок там, где они происходят. [Поймать ошибки арены](../how-to/memory/catch-arena-mistakes.md) Покрывает эти чеки. [Найти утечки памяти](../how-to/memory/find-memory-leaks.md) и
[Тестирование памяти](../how-to/memory/test-memory-usage.md).

Рамка может закончиться нулевым ростом кучи, даже если она выделила сотни объектов в область. Чтобы проверить, что кадр также возвращает свое пространство арены, заверните разогретую раму в область. [`arena.AssertNoGrowth()`](../how-to/memory/test-memory-usage.md#check-a-repeated-operation)Откройте область внутри этой проверки, чтобы она закрылась первой.

Для цикла, который должен работать полностью на существующей памяти, пройдите его и отметьте метод. `[NoAlloc]` in C# or `[<NoAlloc>]` in F#SDK предупреждает о возможных ассигнованиях, в том числе с арены. [Арены, сфера применения и коллекции](../how-to/memory/check-a-method-never-allocates.md#arenas-scopes-and-collections) показывает обе проверки на одном и том же кадре.

<a id="details"></a>
## Подробности

- **Размеры блоков.** Нормальные блоки растут в последовательности Фибоначчи от размера первого блока (для англ.).
  `Create(128)`128, 128, 256, 384, 640 и так далее. Слишком большое распределение для следующего блока получает
  собственный блок.
- **Выравнивание.** Каждое распределение выбирает свое выравнивание.

<a id="where-to-go-next"></a>
## Куда пойти дальше

- [Восстановление временных объектов в петле](../how-to/memory/temporary-scopes.md)
  с проверяемым SDK-размахом.
- [Беги обычным .NET Код на арене](../how-to/memory/run-dotnet-code-in-an-arena.md)объект
  сфера применения, `Arena.CopyOut`и кэши, заполненные при первом использовании.
- [Используйте CRIPS ОЗУ](../how-to/memory/use-scratch-memory.md): `Arena.Scratch`, временный
  память, которую проверяет компилятор.
- [Выберите коллекцию](../how-to/memory/choose-a-collection.md): .NETКоллекции или арена
  Один.
- [Держите веревку](../how-to/memory/keep-a-string.md)Копирование текста на арену, которая живет долго
  Достаточно.
- [Строки без GC](strings.md) и [Правила безопасности памяти](safety-rules.md).
- The [глоссарий](glossary.md) Объясняет слова, которые используют эти страницы.
- The [Арена ссылка](../reference/arena.html) Список всех членов.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

`Arena` в `lib/Arena.cs`Примеры на этой странице взяты из `samples/Arena.cs`,
`samples/Memory.fs`, `samples/VirtualTest.cs`, `samples/Scratch.cs`, `samples/Strings.cs` и
`samples/SmallArena.cs`; показанный выход находится в `tests/expected/`.
