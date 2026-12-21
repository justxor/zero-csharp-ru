> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/run-dotnet-code-in-an-arena.md)

---
title: Run ordinary .NET code in an arena index: 1
---

<a id="run-ordinary-net-code-in-an-arena"></a>
# Беги обычным .NET Код на арене

Для синхронного расчета попробуйте [проверенный временный объем](temporary-scopes.md) Например, SDK может проверить локальный список и его количество. Слово счетчик ниже нуждается в `Split` и словарь, который временная чекера не может проверить. Здесь вы поставляете арену и проверяете, что после закрытия прицела ничего не прочитаете.

Представьте, что вы проверяете большой файл на повторяющиеся слова. `a b a c`Вы хотите сообщить `a x2`Чтобы найти этот результат, вы разделите строку на слова, составьте таблицу подсчетов и составьте список слов, которые произошли дважды или более. На следующей строке вы начинаете заново.

In [нулевой режим](../../concepts/glossary.md#zero-mode)Переназначение переменных оставляет все эти временные объекты на куче. Нет мусоросборщика, чтобы вернуть их. Файл с миллионом строк может оставить миллион таблиц.

An **арена** Позволяет вам вернуть целую группу объектов вместе. **объектная область** - сообщает обыкновенный код, куда поместить объекты, которые он создает на этой нити. - Откройте один на строку. - Тот же `Split`, `Dictionary` и `List` И это вызывает работу внутри.

```text
Read "a b a c"    [words] [counts a=2 b=1 c=1] [report a x2]
Print the report                              -> a x2
Close the scope   [space available for the next line       ]
```

Если вы можете напечатать ответ немедленно, вы закончили. Если другая часть программы нуждается в отчете позже, [Сохранить копию](#a-round-with-dictionary-list-and-strings) Прежде чем закрыть область, сначала мы измерим, действительно ли цикл повторно использует свою память.

<a id="wrap-the-code-in-an-object-scope"></a>
## Оберните код в объектную область

Для этого измерения небольшой массив и строка стоят для работы на линию. Петля повторяется 1000 раз. Следите за счетчиком кучи и значением `42` Мы хотим, чтобы до петли хранились нулевые дополнительные байты и оригинал. `42` Неповрежденный.

Образец `Echo` Помощник (помощник)`echo` in F#) возвращает свой вводный текст, чтобы компилятор не мог превратить конкатенацию в один буквальный. Каждый раунд добавляет 16 элементов массива и четыре символа `frameTotal`Ожидайте
20 тысяч после последнего раунда.

`Arena.Create(4096)` И делает арена. `OpenObjectScope()` открывается сфера действия, и закрывающая скобка
из `using` Блок заканчивается. F#, `arena scoped { ... }` открывает область, управляет своим телом и закрывает его:

<!-- sample: samples/Arena.cs object-scope-free -->
```csharp
// OpenObjectScope also frees what the block created when it closes,
// so objects live exactly as long as the using block. The arena can
// hold longer-lived data too: only what came after the scope opened
// is freed.
Arena scoped = Arena.Create(4096);
int* kept = scoped.Alloc<int>();       // lives past every scope
unsafe { *kept = 42; } // SAFETY: kept points at an int in scoped.
nuint usedOutside = scoped.Used;
long heapBeforeFrames = System.GC.GetTotalAllocatedBytes();
int frameTotal = 0;
for (int round = 0; round < 1000; round++)
{
    Arena.ObjectScope objects;
    // SAFETY: nothing created inside is used after the block.
    unsafe { objects = scoped.OpenObjectScope(); }
    using (objects)
    {
        int[] cells = new int[16];
        string text = Echo("ab") + Echo("cd");
        frameTotal += cells.Length + text.Length;
    }   // cells and text are freed here
}
long frameHeapGrowth = System.GC.GetTotalAllocatedBytes() - heapBeforeFrames;
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs object-scope-free -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// arena frame { } frees what its body created when it ends, so objects
// live exactly as long as the body; only a number, a struct of numbers or
// a string (copied out) comes back. The arena can hold longer-lived data
// too: only what came after the scope opened is freed.
let scoped = Arena.Create(4096un)
let longLived = scoped.Alloc<int>()
NativePtr.write longLived 42

[<Safety "the body returns an int and stores nothing outside">]
let frameRound () =
    arena scoped {
        let cells: int[] = Array.zeroCreate 16
        let text = echo "ab" + echo "cd"
        return cells.Length + text.Length
    }

let usedOutside = scoped.Used
let mutable frameTotal = 0
for _ in 1 .. 1000 do
    frameTotal <- frameTotal + frameRound ()
```

The C# Затем образец печатает:

```text
Objects freed with their scope, 1000 rounds: heap growth 0 bytes, arena blocks 1
Only the scopes' objects freed: True
```

Тысяча раундов ничего не оставила на куче, и арена никогда не нуждалась во втором блоке. `int` Сделано на арене до того, как прицелы все-таки удержат 42: прицел освобождает только то, что пришло после его открытия.

`OpenObjectScope()` is `unsafe`Как `Arena.Reset` Все, что внутри, умирает вместе с блоком,
и компилятор не может видеть ссылку, которая его переживет. `SAFETY` Комментарий - это ваше обещание, которое никто не делает.[Безопасные и безопасные комментарии](../../concepts/glossary.md#unsafe-and-safety-comments)).
[Что не должно превышать объем](#what-must-not-outlive-the-scope) Перечислите способы, которые обещают
Может сломаться.

Что ловит прицел, а что нет:

| Освобожденный с размахом | Не затронуты |
|---|---|
| струны, струны, `List<T>`, `Dictionary`, `HashSet<T>`, `Queue<T>`, `Stack<T>`, `StringBuilder` | Арена коллекций ()`ArenaList`, `Dict`, `StrBuilder`) |
| Закрытые ценности, закрытие и делегаты | `NativeMemory` |
| Объекты ваших собственных классов | память от `Arena.Scratch` |
| Что библиотека делает для вас: `string.Split`струны и струны, `ToString()` | |

Правильный столбец не приходит из `new`Так что он сохраняет свою жизнь.

Область применения относится только к нити, которая открывает его, поэтому каждая нить
[параллельный цикл](../concurrency/run-in-parallel.md) Он может отправлять свои объекты на собственную арену.

<a id="a-round-with-dictionary-list-and-strings"></a>
## Круг со словарем, списком и строками

А теперь попробуйте слово "счетчик". `a b a c`, `x y x x` и `b b c c` на 300 раундов. Только последний отчет должен выжить. На последней линии оба `b` и `c` Где должны жить эти две струны?

В коде используются две арены. `requests` Работа выполняется на одну линию. `keep` держит доклад до следующего раунда его замены. `repeated` через код. зов к [`requests.CopyOut`](#keep-a-result-with-copyout) копирует список и его строки, пока `keep` - принимает новые предметы, таблица с подсчетами остается позади.

<!-- sample: samples/NetCollections.cs object-scope-dotnet -->
```csharp
Arena.ObjectScope objects;
// SAFETY: nothing made in the block is used after it; the
// result is copied out into `keep` first.
unsafe { objects = requests.OpenObjectScope(); }
using (objects)
{
    // Code written for .NET, as it is.
    var counts = new Dictionary<string, int>();
    foreach (string word in line.Split(' '))
    {
        counts.TryGetValue(word, out int n);
        counts[word] = n + 1;
    }
    var repeated = new List<string>();
    foreach (KeyValuePair<string, int> pair in counts)
        if (pair.Value > 1)
            repeated.Add($"{pair.Key} x{pair.Value}");

    // Keep the list: copy it, and its strings, into `keep`.
    Arena.ObjectScope into;
    // SAFETY: keep isn't reset while `kept` is in use.
    unsafe { into = keep.AllocateObjectsHere(); }
    using (into)
        kept = requests.CopyOut(repeated);
}   // counts, repeated and the strings are freed here
```

Образец проверяет, что после каждого раунда `requests` Арена вернулась туда, где она началась, и это `kept` До сих пор держит результат последнего тура (`b x2`, `c x2`Даже после `requests` уничтожены.

**Проверяем раунд.** Отметить весь круг `[NoAlloc]` Предупреждение ZERO027 даже для
Пропуск части, которая должна работать без выделения и маркировки этого метода. В тесте поставьте `arena.AssertNoGrowth()` Вокруг разогретого круга. Откройте область внутри этой проверки, чтобы она закрылась первой.
[Арены, сфера применения и коллекции](check-a-method-never-allocates.md#arenas-scopes-and-collections)
Обе проверки показаны вместе.

<a id="or-reset-the-arena-yourself"></a>
## Или перезагрузить арену самостоятельно

`AllocateObjectsHere()` посылает объекты на арену, но ничего не освобождает, когда она заканчивается.
с `Reset` Когда целая арена держит предметы одного круга и ничего больше:

<!-- sample: samples/Arena.cs object-scope -->
```csharp
// Ordinary C# allocates with calloc and never frees. Inside
// AllocateObjectsHere the same code allocates in the arena, so
// resetting it frees everything the round created.
Arena rounds = Arena.Create(4096);
long heapBefore = System.GC.GetTotalAllocatedBytes();
int total = 0;
for (int round = 0; round < 1000; round++)
{
    Arena.ObjectScope objects;
    // SAFETY: nothing created in the round is kept past the Reset.
    unsafe { objects = rounds.AllocateObjectsHere(); }
    using (objects)
    {
        int[] cells = new int[16];            // an array
        int offset = round;
        System.Func<int, int> shift = x => x + offset; // closure, delegate
        string text = Echo("ab") + Echo("cd"); // a new string
        total += shift(cells.Length) + text.Length;
    }
    unsafe { rounds.Reset(); } // SAFETY: see above.
}
long heapGrowth = System.GC.GetTotalAllocatedBytes() - heapBefore;
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs object-scope -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Ordinary F# allocates with calloc and never frees. Inside an object
// scope the same code allocates in the arena, so resetting it frees
// everything the round created: the array, the closure, the string.
let rounds = Arena.Create(4096un)

[<Safety "nothing created in a round is kept past the Reset">]
let round (n: int) =
    let result =
        use _ = rounds.AllocateObjectsHere()
        let cells: int[] = Array.zeroCreate 16
        let shift = fun x -> x + n
        let text = echo "ab" + echo "cd"
        shift cells.Length + text.Length
    rounds.Reset()
    result

let heapBefore = GC.GetTotalAllocatedBytes()
let mutable rounded = 0
for i in 0 .. 999 do
    rounded <- rounded + round i
let heapGrowth = GC.GetTotalAllocatedBytes() - heapBefore
```

```text
Objects in an arena, 1000 rounds: heap growth 0 bytes, arena blocks 1
Every round ran: True
```

`GC.GetTotalAllocatedBytes()` - это способ проверить такую петлю. В нулевом режиме он считает каждый байт
выделено на кучу до сих пор, вне арен, так что петля, которая оставляет его неизменным, ничего не выделяется там. (поднимающийся счет не всегда является утечкой: он также подсчитывает несколько буферов, которые освобождает библиотека, например массив а) `List<T>` Когда он растет, он уходит. .NET (`ZeroTarget=dotnet`) это
.NETСобственный подсчет всего, что когда-либо было выделено, так что один и тот же чек будет видеть каждый раунд.

<a id="net-collections-grow-where-they-were-made"></a>
## .NET Коллекции растут там, где они были сделаны.

Коллекция, сделанная до открытия прицела, все еще может использоваться и расти внутри нее. .NETКоллекции (`List<T>`, `Dictionary`, `HashSet<T>`, `Queue<T>`, `Stack<T>`, `BitArray`) отмечает, куда направлялись объекты, когда они были сделаны, их *дом*. Он берет все массивы, которые ему нужны, позже оттуда, независимо от того, какой объем открыт, когда он растет:

```text
  made on the heap, grows inside a scope   ->  the new array comes from the heap,
                                               and the scope's end doesn't touch it
  made in an arena, grows later            ->  the new array comes from that arena
```

Так что `List<string>` Результаты, сохраненные на протяжении всего прогона, сделанные вне каждой области, могут собирать результаты внутри одной. Добавленные к ней строки - это другое дело: сделанные внутри области, они умирают вместе с ней, поэтому скопируйте их, как показывает следующий раздел.

Один случай все еще ломается: коллекция, сделанная на арене *до * прицела на той же арене, открыта. Его дом - та арена, поэтому его новый массив приземляется после начала прицела, и конец прицела освобождает его. [Восстановить опасность](../../concepts/memory.md#the-restore-hazard)Сборники арены (`ArenaList`, `Dict`, `StrBuilder`) всегда растут на своей арене, поэтому для них то же самое. С отладкой чеков, использование такой коллекции арены впоследствии останавливает программу
([Коллекция, которая выросла в пределах](catch-arena-mistakes.md#a-collection-that-grew-inside-a-scope)).

<a id="keep-a-result-with-copyout"></a>
## Сохранить результат с `CopyOut`

Круг обычно производит что-то, что нужно сохранить: список результатов, разобранное сообщение, модель. Его объекты находятся на арене, освобождая область. `Arena.CopyOut(value)` копирует значение, и каждый объект, который он достигает на этой арене, туда, куда объекты идут сейчас.
[Словарь пример](#a-round-with-dictionary-list-and-strings), `CopyOut` внутри
`keep.AllocateObjectsHere()`Так что копия `repeated` И его струны уходят в `keep`.

<a id="a-value-that-changes-for-the-whole-run"></a>
### Значение, которое меняется для всей серии

Арена освобождает все в ней сразу, что подходит для данных, которые умирают вместе. Значение, которое меняется до тех пор, пока программа работает, не соответствует этому. Неизменяемый (неизменный) F# Обновленный рекорд
`with`, список с добавленным элементом впереди, модель в цикле обновления в стиле Элмиша) делает новый
Ничто не освобождает старые версии, поэтому его арена растет с каждым изменением, и его нельзя сбросить, пока в нем живет новейшая версия.

`CopyOut` В любом случае, арена пустует. Две арены по очереди: изменения переходят в живую.
Когда он достаточно вырос, ценность переходит к другой, а живая сбрасывается, старые версии и все остальное.

```text
live arena (before)                spare arena (after CopyOut)
[v1][v2][list][v3][old] ... [v9]   [v9][list]
                                        |
static data, other arenas: shared  -> ["title"]  (not copied)

live.Reset(): v1..v9 freed at once; the two arenas swap roles
```

<!-- sample: samples/ArenaCopies.cs copy-out-move -->
```csharp
// The value copied out of `from` into `to`, then `from` emptied,
// old versions and all.
[return: System.Diagnostics.CodeAnalysis.NotNullIfNotNull(nameof(value))]
static T? Move<T>(ref Arena from, ref Arena to, T? value) where T : class
{
    Arena.ObjectScope objects;
    // SAFETY: what is made here is the copy, which is kept; `to`
    // isn't emptied while the caller keeps it.
    unsafe { objects = to.AllocateObjectsHere(); }
    T? copy;
    using (objects)
        copy = from.CopyOut(value);
    // SAFETY: nothing from `from` is used after the copy.
    unsafe { from.Reset(); }
    return copy;
}
```

<!-- sample: samples/ArenaCopies.cs copy-out-loop -->
```csharp
// Every change makes a new board in the live arena, s_first.
// Past the limit, the board moves to s_second, and the two
// swap: the copy's arena is the live one now.
using (Into(s_first))
    board = board.Add(i % 7);
if (s_first.Used > Limit)
{
    board = Move(ref s_first, ref s_second, board);
    (s_first, s_second) = (s_second, s_first);
    moves++;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs copy-out -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// An immutable value makes a new version on every change and leaves the
// old one behind, which nothing frees. Two arenas take turns: changes go
// into the live one; when it has grown enough, the value is copied into
// the other one, and the live one is emptied, old versions and all.
type Board = { Cards: int list; Moves: int }

let mutable live = Arena.Create(4096un, "live")
let mutable spare = Arena.Create(4096un, "spare")
let mutable board = { Cards = []; Moves = 0 }

[<Safety "only the copy is kept past the Reset">]
let compact () =
    board <-
        use _ = spare.AllocateObjectsHere()
        live.CopyOut board
    live.Reset()
    let emptied = live
    live <- spare
    spare <- emptied

[<Safety "compact copies the board out before each Reset">]
let play (card: int) =
    board <-
        use _ = live.AllocateObjectsHere()
        { Cards = card :: List.truncate 49 board.Cards
          Moves = board.Moves + 1 }
    if live.Used > 16384un then compact ()

for i in 1 .. 20000 do
    play (i % 7)
```

The C# Образец вносит 20 000 изменений в доску из 50 карт с десятью досками отмены. Живая арена движется на 64 КБ, а память остается в два раза меньше, где одна арена будет держать каждую доску, когда-либо сделанную:

```text
Model: 50 cards, sum 148, 10 boards of undo, undo sum 147
Memory stayed bounded: True
```

<a id="what-it-copies"></a>
### Что копирует

`CopyOut` Компилятор записывает код для каждого типа, где он
Ссылки есть (карта) .NETколлекционер использует, и `CopyOut` Следуйте за ним.

- **Объекты, массивы, струны, замыкания и боксированные значения** копируются.
- **Объект, достигший дважды, копируется один раз.** Для того, чтобы разделяемая структура оставалась общей (десять отмен досок)
  Они делятся большей частью своих карточек в виде одного набора карт, и циклы в порядке.
- **.NETКоллекции** (`List<T>`, `Dictionary`, `HashSet<T>`, `Queue<T>`, `Stack<T>`,
  `BitArray`) копируются также, и копии растут на арене, на которую они были скопированы.

Чего он не делает:

- **Объекты за пределами арены делятся, а не копируются.** Струнные буквы, статические данные, объекты в
  другие арены или на куче, пережившие арену в любом случае, но ту, которая указывает на арену
  все еще указывает на них после копии, так что делайте объекты значения на арене, включая корень.
  Корень, сделанный снаружи, который достигает объектов арены, останавливает программу.
- **При этом используются только ссылки.** указатель в памяти арены (поле указательного типа,
  или библиотека `ArenaList`, `Dict` И подобные, которые хранят там свои предметы, копируются как
  число, и несвежий, как только арена перезагружается; `Arena.DebugChecks` Поймает позже.
  .NETКоллекции ценностей, которые вы копируете.
- **Объекты должны быть в другом месте.** Позвонить пока `AllocateObjectsHere` посылает объекты в
  Эта же арена останавливает программу.

On .NET (`ZeroTarget=dotnet`) объектов нет на аренах, и коллекционер освобождает старые версии, так что
`CopyOut` Он возвращает значение, и там же запускается тот же код.

<a id="what-must-not-outlive-the-scope"></a>
## Что не должно превышать объем

Объекты, сделанные внутри области, умирают вместе с ней, так что ничто не может сохранить ссылку на нее. `SAFETY` Этот раздел посвящен тому, как нарушается обещание: простая ошибка, две из которых заключаются в том, что C# Компилятор делает для вас, а асинхронизация работы, которая еще ждет. [Заполненные кэши при первом использовании](#caches-filled-on-first-use) Это еще один.

Большинство чеков ниже [проверка отладки](../../concepts/glossary.md#debug-checks-and-page-protection)когда бегут когда `Arena.DebugChecks` Когда была создана арена, на ней была построена отладочная конструкция. Linux, macOS, WindowsiOS, Android и .NET ([Они уже включены?](catch-arena-mistakes.md#are-they-on-already)).

<a id="an-object-kept-past-the-scope"></a>
### Объект, который не выходит за рамки

Здесь `best` закрепляется внутри области и читается после нее. Его память освобождается на замыкающем скобке:

<!-- sample: samples/Guards.cs pages-object-after-scope -->
```csharp
Arena.Diagnostics = ArenaDiagnostics.Standard;
Arena frame = Arena.Create(4096, "frame");
Player best;
Arena.ObjectScope objects;
unsafe { objects = frame.OpenObjectScope(); }
using (objects)
{
    best = new Player { Name = "Ada", Score = Opaque(90) };
}   // best's memory is freed here
Console.WriteLine(ScoreOf(best));   // stops here
```

```text
Arena "frame":
Arena.PageProtection: memory was used after Arena.Restore, or the end of a scope, freed it
```

(`Opaque` Скрывает значение только от компилятора:
[Opaque() и Check()](../../concepts/glossary.md#opaque-and-check)) Только защита страниц
Образец включает его в первой строке; сборка Debug имеет его для Linux, macOS, Windows и симулятор iOS. Без него программа может печатать `90` И спрячь жука.
[Поймать ошибки арены](catch-arena-mistakes.md#use-after-free) Объясняет чек.

**Исправь:** копировать то, что должно пережить объем [`CopyOut`](#keep-a-result-with-copyout) перед
Сфера действия заканчивается, или [Держите веревку](keep-a-string.md) Для текста.

Чтобы найти такую ссылку без запуска программы, пометьте метод, который открывает область с помощью
`[NoEscape]` (F# `[<NoEscape>]`) и
[бегать DotNetProve](../errors/prove-with-contracts.md#check-row-lifetimes-with-noescape)Это
Последуют поддерживаемые звонки помощников и отчеты магазинов, которые могут оставить ссылку на освобожденную память. Сама сборка SDK не запускает эту проверку.

Что, если вы передадите объект другому методу до того, как область применения закончится? Объект все равно умрет вместе с областью применения. [Проверить право собственности и заимствования](check-ownership.md) Показывает, как проверить обе стороны передачи и когда скопировать данные.

<a id="a-lambda-that-captures-nothing-first-run-in-the-scope"></a>
### Ламбда, которая ничего не захватывает, сначала запускается в область

<div class="lang-text" data-lang="csharp">

The C# Компилятор создает лямбду, которая ничего не захватывает при первом запуске и удерживает в скрытом статическом поле. Если этот первый раз находится внутри области, статическое поле в конечном итоге указывает на арену:

<!-- sample: samples/Guards.cs lambda-in-scope -->
```csharp
Arena.DebugChecks = true;
Arena frame = Arena.Create(1024, "frame");
Arena.ObjectScope objects;
unsafe { objects = frame.AllocateObjectsHere(); }
using (objects)
{
    // The first run of a lambda that captures nothing creates it and
    // caches it in a static field: here, inside the arena.
    System.Func<int, int> twice = static x => x * 2;
    twice(21);
}
// The check runs here, before the lambda's memory is freed.
unsafe { frame.Reset(); }
```

`Reset`, `Restore` и `Destroy` Проверьте каждое статическое поле и остановите программу, если вы наберете одно очко.
В память, которую они собираются освободить:

```text
Arena "frame":
Arena.Reset: a static field points at an object it is about to free: a lambda that captures nothing first run in an object scope (run it once before), or a cache filled there (make it in ObjectAllocator.Lasting()).
```

**Исправь:** Запуск такого кода один раз перед открытием области. Код в статическом конструкторе также безопасен:
Все, что создается, выделяется за пределами каждой области, поскольку оно сохраняется для остальной части программы.

</div>

<div class="lang-text" data-lang="fsharp">

F# У fsc нет ловушки такого рода. fsc сохраняет лямбду, которая ничего не захватывает в статическом поле, которое она заполняет, когда модуль начинается, за пределами любого объема, и делает закрытие для того, который захватывает, где он называется, который внутри области объекта выходит на арену с остальными. `samples/Memory.fs` выше проверяет, что его тысячи патронов ничего не оставляют на куче.

</div>

<a id="a-lambda-that-captures-a-variable-from-outside"></a>
### лямбда, которая захватывает переменную извне

<div class="lang-text" data-lang="csharp">

Ламбда, которая захватывает переменную, объявленную вне области, кэшируется в объекте, который содержит эту переменную, которую проверка не может видеть.

**Исправь:** Объявить, что лямбда захватывает внутри области, или в методе, называемом из нее.
`CountAbove` Объявляет переменную своей лямбда-захваты, `limit`, как параметр, так и закрытие
Он находится в пределах области каждого вызова:

<!-- sample: samples/Queries.cs capture-method -->
```csharp
// The trap: the lambda captures `limit`, so every call of CountAbove
// allocates a closure to hold `limit`, and a delegate, never freed.
static int CountAbove(int[] numbers, int limit)
    => numbers.AsQuery().Where(x => x > limit).Count();
```

<!-- sample: samples/Queries.cs capture-in-scope -->
```csharp
// In an arena's object scope the closure and delegate go into the
// arena, and each Reset frees them. With DebugChecks on, each Reset
// also checks that no static field points into the arena: the
// lambdas the compiler caches in static fields all ran before, so
// none does.
Arena.DebugChecks = true;
Arena frame = Arena.Create(4096, "frame");
Arena.DebugChecks = false;
before = GC.GetTotalAllocatedBytes();
for (int i = 0; i < 1000; i++)
{
    Arena.ObjectScope objects;
    // SAFETY: nothing created inside is kept past the Reset.
    unsafe { objects = frame.AllocateObjectsHere(); }
    using (objects)
        checksum += CountAbove(numbers, threshold);
    unsafe { frame.Reset(); } // SAFETY: see above.
}
long scoped = GC.GetTotalAllocatedBytes() - before;
```

Образец проверяет, что `scoped` 0: тысяча звонков ничего не оставляют на куче.

</div>

<div class="lang-text" data-lang="fsharp">

F# Закрывает лямбду, которая фиксирует, где она называется, поэтому внутри области объекта она идет на арену с остальными, как сказано в разделе выше.

</div>

<a id="async-work-still-waiting"></a>
### Async продолжает ждать

Работа с асинком может пережить область без вашего кода, сохраняющего ссылку. `Task.Delay`, a `Task.Run`, a `Task.RunOnThread` вызов, файл асинхронизации читать, писать или смыть: каждый объект сделан в области. Библиотека держит его в очереди, пока он не заработает или не закончит, в то время как вызов на другой поток, или чтение в буфер арены, все еще может использовать эту память. Если область заканчивается первой, очередь указывает на освобожденную память, и Программа идет не так, далеко от причины:

```text
 scope opens ── Task.Delay(1000) made in the arena, put on the timer list
 scope ends  ── arena memory freed; the timer list still points at it
 1 s later   ── the timer fiber completes freed memory
```

С отладкой, `Reset`, `Restore` и `Destroy` Посмотрите также на очереди в потоке и остановите программу, называя то, что все еще ждет:

```text
Arena "frame":
Arena.Restore: a Task.Delay hasn't finished, and memory it uses is about to be freed. Await it first.
```

**Исправь:** Ждите, что начнется до того, как закончится сфера.

Такая же проверка охватывает и такие случаи:

- **A `Task.RunOnThread` Звонок, сделанный вне сферы действия** Также важно, когда метод, который он вызывает, включен.
  Объект на арене.
- **Наблюдатель с арены.** Предположим, вы создаете `TaskCompletionSource` вне сферы действия
  и ждать своей задачи внутри него. Завершение источника после окончания сферы охвата возобновит работу
  метод в свободной памяти. То же самое касается `WhenAll`, `WhenAny` и `WaitAsync`: Заканчивайте
  Подождите, прежде чем освободить арену. `WhenAny` Есть победитель, или токен отменяет `WaitAsync`,
  Ожидание удаляет других наблюдателей, и задачи, которые не используют память из области, могут быть выполнены.
  Закончим позже.
- **An [местный айсинг](../concurrency/use-async-and-await.md#keep-a-value-across-awaits)** может
  - Укажите на арену в ожидающем ребенка, даже после того, как вы очистите родительскую ценность.
  ребёнку перед освобождением арены. Проверка включает в себя как ключи, так и значения в беге и
  Приостановленные операции, и в его сообщении называется значение:

  ```text
  Arena "local":
  Arena.Reset: AsyncLocal.Value points at an object it is about to free. Restore the previous value and finish child work before the scope ends.
  ```

<a id="caches-filled-on-first-use"></a>
## Заполненные кэши при первом использовании

Статическое поле, которое заполняется в первый раз, когда это необходимо, например, стол или поиск, заполнено любым кодом, который ему нужен в первую очередь. Если этот код запускается внутри области объекта, таблица выходит на арену области. Арена освобождает его, а статическое поле остается указывающим на освобожденную память:

```text
 scope opens ── Unit(1) finds s_units empty, makes the table in the arena
 Reset       ── arena memory freed; s_units still points at it
 Unit(2)     ── reads freed memory, or what the arena put there since
```

Ошибка в самом маленьком виде:

<!-- sample: samples/Guards.cs cache-in-scope -->
```csharp
Arena.DebugChecks = true;
Arena frame = Arena.Create(1024, "frame");
Arena.ObjectScope objects;
unsafe { objects = frame.AllocateObjectsHere(); }
using (objects)
{
    // Filled on first use, inside the scope: the array is in the
    // arena (ObjectAllocator.Lasting() would put it outside).
    if (s_cache == null)
        s_cache = new string[] { "B", "KB" };
}
unsafe { frame.Reset(); }
```

С отладкой, проверками, `Reset` Прекратить программу:

```text
Arena "frame":
Arena.Reset: a static field points at an object it is about to free: a lambda that captures nothing first run in an object scope (run it once before), or a cache filled there (make it in ObjectAllocator.Lasting()).
```

**Исправь:** Закрепить кэш внутри `using (ObjectAllocator.Lasting())` (внутри) `System.Runtime`До тех пор, пока
Это кончается, `new` На этой нити выделяется `calloc`Как и в статических конструкторах, так и кэш длится всю программу, откуда бы ни исходил его первый приём. За пределами каждого предмета область его действия ничего не меняет.

<!-- sample: samples/Arena.cs lasting -->
```csharp
// A cache a static fills the first time it's needed. That first time
// may be inside an object scope, whose arena frees what it made;
// Lasting() makes the cache with calloc instead, for the whole program.
static string[]? s_units;

static string Unit(int power)
{
    if (s_units == null)
        using (System.Runtime.ObjectAllocator.Lasting())
            s_units = new string[] { "B", "KB", "MB", "GB" };
    return s_units[power];
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs lasting -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A cache a module fills the first time it's needed. That first time may
// be inside an object scope, whose arena frees what it made; Lasting()
// makes the cache with calloc instead, for the whole program.
let mutable units: string[] = null

let unitOf (power: int) =
    if isNull units then
        use _ = System.Runtime.ObjectAllocator.Lasting()
        units <- [| "B"; "KB"; "MB"; "GB" |]
    units[power]
```

The C# выборочные вызовы `Unit(1)` Сначала внутри области объекта, сбрасывает арену с отладкой проверок, а затем звонит `Unit(2)`:

```text
Cache made inside a scope outlives it: True
```

Статический конструктор не нуждается ни в чем из этого: то, что он делает, всегда хранится вне каждой области. Предпочитаю ту, когда кэш может быть сделан при запуске. Библиотека заполняет свои собственные кэши с помощью `Lasting()`: инвариантная культура, часовые пояса, форматы чисел.

<a id="the-build-warns-about-them"></a>
### Строение предупреждает о них

SDK находит такие тайники, когда строит. Метод, который заполняет статический внешний статический конструктор (в SDK). F#модуль `let mutable` за пределами собственного кода модуля) получает предупреждение ZERO025, если он не использует `Lasting()`Хранение `null`Буквальное значение строки или другое статическое значение является хорошим.

Когда какой метод хранения не может исходить из области, например, объекта, в который прошла программа, скажите, почему на поле и назовите методы, магазины которых охватывают:

```csharp no-sample
[ScopeSafe("the program's own writer, passed in", nameof(SetLog))]
static TextWriter s_log;

public static void SetLog(TextWriter log) => s_log = log;
```

- Магазин в лямбде, F# закрытие или `task { }` Засчитывается как функция, в которой она записана:
  Назови это имя.
- Магазин из любого другого метода все еще предупреждает, и так же делает метод, названный, который больше не хранит в магазинах.
  Поле.
- `-p:ZeroStaticsCheck=false` Выключает чек.
- О лямбдах, которые компилятор кэширует в статике, не предупреждают, так как вы не можете их перемещать:
  `Arena.DebugChecks` Найдите их, когда программа запущена.

[Статический заполненный при первом использовании (ZERO025)](../errors/check-at-build-time.md#a-static-filled-on-first-use-zero025)
Он показывает полное предупреждение и какие версии SDK имеют его.

<a id="see-also"></a>
## См. также

- [Память без ГК](../../concepts/memory.md)Арены и когда использовать какой способ освобождения.
- [Поймать ошибки арены](catch-arena-mistakes.md): проверяет, как работает сборка Debug, включая
  Для статики и работы в очереди выше.
- [Найти утечки памяти](find-memory-leaks.md) Показывает, какие сайты продолжают выделять.
- [Держите веревку](keep-a-string.md)Копирование текста с арены, которая вот-вот выйдет.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

Примеры на этой странице взяты из `samples/Arena.cs`, `samples/Memory.fs`,
`samples/NetCollections.cs`, `samples/ArenaCopies.cs`, `samples/Queries.cs` и
`samples/Guards.cs`; показанный выход находится в `tests/expected/`Неудачные дела, которые происходят с
`./run.sh Guards lambda-in-scope`, `cache-in-scope`, `async-local-in-scope` и
`pages-object-after-scope`Их сообщения находятся в `tests/expected/Guards.fail`.

Собственные кэши библиотеки (в `lib/` и нулевой ядра `Lasting()` И КИ проверяет их вместе с
`scripts/static-stores/check.sh`.
