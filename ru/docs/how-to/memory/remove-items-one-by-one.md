> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/remove-items-one-by-one.md)

---
title: Remove items one by one index: 5
---

<a id="remove-items-one-by-one"></a>
# Удалить предметы один за другим

Арена освобождает свою память сразу. Это подходит для предметов, которые живут и умирают вместе, но не для работ, которые заканчиваются, врагов в игре или городов, снятых с карты: предметы, которые приходят и уходят по одному за раз. .NET Вы бы держали их в `List<T>` или `Dictionary<int, T>` И пусть мусорщик возьмет убранные; здесь `Pool<T>` Воспользуется своей памятью и `Handle<T>` Старые ссылки не доходят до неправильного пункта. Каждый член в [Ссылка на бассейн](../../reference/pool.html).

<a id="the-problem-with-removing"></a>
## Проблема с удалением

На арене каждый удаленный предмет будет сохранять свое пространство до тех пор, пока не пройдет вся арена, и программа, которая работает долго, заполняет арену мертвыми предметами:

```text
  arena:  [ build ][ test ][ ship ][ docs ][ lint ][ ...      ]
            done     done            done     done
          the dead jobs keep their space; only new space is used
```

Итак, вы хотите освободить один предмет и дать ему место для следующего. Но предметы указывают друг на друга, и пространство, которое используется повторно, не говорит об этих указателях. `ship` ждать `test`:

```text
                     memory at one address
                    +----------+
  ship waits for    |   test   |  <--  ship.WaitsFor
  test is removed   |  (free)  |  <--  ship.WaitsFor   still points here
  docs is added     |   docs   |  <--  ship.WaitsFor   now reads docs
                    +----------+
```

`ship` Теперь ждите `docs`И ничего не говорит так: ни аварии, ни ошибки, просто неправильный ответ, найденный
- Далеко и намного позже, чтобы очистить каждый указатель `test` Когда он выйдет, это исправит, но никто не знает, где все копии.

<a id="how-a-pool-and-handles-help"></a>
## Как бассейн и ручки помогают

A `Pool<T>` Хранит предметы в слотах. `Remove` Освободите слот и следующий `Add` Повторно использует его, так что память сохраняет размер предметов живыми сразу.

Во-вторых, бассейн дает вам `Handle<T>` Ручка называет слот * и * поколение, счет слот движется с каждым `Add` и `Remove`Старая ручка несет старый счет, поэтому она перестает соответствовать моменту, когда ее предмет идет, где бы ни находились ее копии:

```text
                     slot 1             ship.WaitsFor   finds
                    +-----------------+
  ship waits for    |  test     gen 1 |   slot 1/gen 1   test
  test is removed   | (free)    gen 2 |   slot 1/gen 1   nothing, 1 != 2
  docs is added     |  docs     gen 3 |   slot 1/gen 1   nothing, 1 != 3
                    +-----------------+
```

Ничто не должно найти и очистить копии: они застаиваются сами по себе. Ручка также несет идентификатор своего бассейна, поскольку каждый бассейн имеет щель 1 и ручка не должна находить предмет в другом бассейне:

```text
  Handle<Job>, 12 bytes
  +-----------+-----------+--------------+
  |  pool id  |   slot    |  generation  |
  +-----------+-----------+--------------+
    which pool   where to    which item in
                 look        that slot
```

Использование несвежей ручки громко выходит из строя на линии, которая ее использует, вместо того, чтобы добраться до неправильного предмета:

- `pool[handle]` Прекратить программу с помощью `Pool: the handle's item was removed or moved`.
- `Contains(handle)` и `TryGet(handle, out item)` Спрашивайте, не останавливаясь.

<a id="in-code"></a>
## В коде

Примеры работы магазина:

<!-- sample: samples/Links.cs task -->
```csharp
// A task that waits for another: items in a pool point at each other with
// handles, which are plain structs too.
public struct Job
{
    public int Id;
    public Handle<Job> WaitsFor;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs task -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A task that waits for another: items in a pool point at each other with
// handles, which are plain structs too.
[<Struct>]
type Job =
    val mutable Id: int
    val mutable WaitsFor: Handle<Job>
    new(id, waitsFor) = { Id = id; WaitsFor = waitsFor }
    new(id) = Job(id, Handle<Job>())
```

`Add` возвращает ручку, `pool[handle]` это `ref` к предмету, и `Remove` Высвободить свой слот:

<!-- sample: samples/Links.cs pool-basics -->
```csharp
var jobs = Pool<Job>.Create(arena);
Handle<Job> build = jobs.Add(new Job { Id = 1 });
jobs[build].Id = 10;          // a ref: changes the job in place
jobs.Remove(build);           // its slot is free again
Handle<Job> lint = jobs.Add(new Job { Id = 5 });  // reuses it
bool found = jobs.Contains(build);    // false: build is stale
// jobs[build] here would stop the program.
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs pool-basics -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let jobs = Pool<Job>.Create(arena)
let build = jobs.Add(Job(1))
jobs[build].Id <- 10          // a ref: changes the job in place
jobs.Remove(build) |> ignore  // its slot is free again
let lint = jobs.Add(Job(5))   // reuses it
let found = jobs.Contains(build)  // false: build is stale
// jobs[build] here would stop the program.
```

<a id="items-that-point-at-each-other"></a>
### Пункты, которые указывают друг на друга

Ручка — это простая неуправляемая структура, поэтому предметы могут держать ручки друг к другу, как и другие. `Job`'s
`WaitsFor` Вот история из верхней части этого раздела в коде:

<!-- sample: samples/Links.cs pool -->
```csharp
var jobs = Pool<Job>.Create(arena);
Handle<Job> build = jobs.Add(new Job { Id = 1 });
Handle<Job> test = jobs.Add(new Job { Id = 2, WaitsFor = build });
Handle<Job> ship = jobs.Add(new Job { Id = 3, WaitsFor = test });
jobs.Remove(test);
Handle<Job> docs = jobs.Add(new Job { Id = 4 });  // test's old slot
// ship.WaitsFor is test's handle: it finds nothing, not docs.
bool waiting = jobs.Contains(jobs[ship].WaitsFor);   // false
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs pool -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let jobs = Pool<Job>.Create(arena)
let build = jobs.Add(Job(1))
let test = jobs.Add(Job(2, build))
let ship = jobs.Add(Job(3, test))
jobs.Remove(test) |> ignore
let docs = jobs.Add(Job(4))   // test's old slot
// ship's WaitsFor is test's handle: it finds nothing, not docs.
let waiting = jobs.Contains(jobs[ship].WaitsFor)   // false
```

`test` В слоте 1 и `docs` Он взял его на себя, но `ship`Рука до сих пор имеет `test`'s
поколение, так что оно не находит ничего, где указатель нашел бы `docs`.

<a id="rules"></a>
### Правила

- **Ручка принадлежит его бассейну.** Ручка, используемая с другим бассейном, отклоняется с
  `Pool: the handle is from another pool`.
- **Предметы не двигаются.** Бассейн растет на куски и никогда не копирует предметы, поэтому `ref` из
  `pool[handle]` Остается хорошим, пока растет. `Remove`Но, тем не менее, следующий `Add` может повторно использовать
  Слот: Take the `ref` Вместо того, чтобы держать один на другой `Remove`.
- **Освобожденный с арены,** Как и любая коллекция: бассейн и все его предметы выходят на арену.
  восстановлены, восстановлены или уничтожены.

Удаление во время ходьбы – это хорошо. `foreach` Для этого он может и должен `Remove` любой предмет, включая текущий; предмет, добавленный во время прогулки, может быть посещен или не посещен:

<!-- sample: samples/Links.cs remove-while-walking -->
```csharp
foreach (Handle<int> number in numbers)
    if (numbers[number] % 2 == 1)
        numbers.Remove(number);      // allowed while walking
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs remove-while-walking -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
for number in numbers do
    if numbers[number] % 2 = 1 then
        numbers.Remove(number) |> ignore  // allowed while walking
```

<a id="handing-an-item-over"></a>
### Передача предмета

`Move` дает предмету новую ручку и делает каждую копию старого устаревшим, в то время как предмет остается
Когда одна часть программы передает какой-либо предмет другой и не должна касаться его после: любая копия, которую он сохранил, отклоняется.

<!-- sample: samples/Links.cs move -->
```csharp
Handle<Job> mine = jobs.Add(new Job { Id = 7 });
Handle<Job> copy = mine;
Handle<Job> theirs = jobs.Move(ref mine);
// mine is now null, and every copy of it is refused: only the new
// owner reaches the job.
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs move -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let mutable mine = jobs.Add(Job(7))
let copy = mine
let theirs = jobs.Move(&mine)
// mine is now null, and every copy of it is refused: only the new owner
// reaches the job.
```

`MoveTo(other, ref handle)` То же самое можно сделать и в другом бассейне.

<a id="keep-a-result-from-scratch-memory"></a>
### Сохранить результат из памяти scratch

A `ScratchPool<T>` из `scratch.Pool<T>()` ([царапина памяти](use-scratch-memory.md)) содержит предметы, найденные ручками, в качестве `Pool<T>` Он возвращается и уходит, когда возвращается обратно. `MoveTo` перемещает предмет в ваш пул, и именно так сохраняется полученный результат:

<!-- sample: samples/Links.cs scratch-pool -->
```csharp
// Work in a scratch pool, then move the one result to keep into a
// pool of yours; the rest goes with the scratch memory.
var results = Pool<Job>.Create(arena);
Handle<Job> best = Arena.Scratch(ref results,
    static (scoped ScratchScope scratch, scoped ref Pool<Job> keep) =>
    {
        ScratchPool<Job> tries = scratch.Pool<Job>();
        Handle<Job> top = default;
        for (int id = 1; id <= 20; id++)
        {
            Handle<Job> next = tries.Add(new Job { Id = id * 7 % 20 });
            if (top.IsNull || tries[next].Id > tries[top].Id)
                top = next;
        }
        return tries.MoveTo(keep, ref top);
    });
```

<div class="fs-alt"></div>

<!-- sample: samples/Memory.fs scratch-pool -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A job that waits for another: items in a pool point at each other with
// handles, which are plain structs too.
[<Struct>]
type Job =
    val mutable Id: int
    val mutable WaitsFor: Handle<Job>
    new(id) = { Id = id; WaitsFor = Unchecked.defaultof<Handle<Job>> }

// Work in a scratch pool, then move the one result to keep into a pool of
// yours; the rest goes with the scratch memory.
let bestJob =
    ScratchFuncIn<Pool<Job>, Handle<Job>>(fun scratch keep ->
        let tries = scratch.Pool<Job>()
        let mutable top = Unchecked.defaultof<Handle<Job>>
        for id in 1 .. 20 do
            let next = tries.Add(Job(id * 7 % 20))
            if top.IsNull || tries[next].Id > tries[top].Id then
                top <- next
        tries.MoveTo(keep, &top))

let jobs = Pool<Job>.Create(yours)
let best = Arena.Scratch(jobs, bestJob)
```

<a id="a-linked-list-you-can-remove-from"></a>
## Связанный список, который вы можете удалить

`ArenaLinkedList<T>` Под ним находится бассейн, с .NETИмена. Каждое `Add` возвращает ручку узла, так что
`AddAfter`, `AddBefore` и `Remove` Для этого необходимо взять O(1), и ручка удаленного узла будет отклонена, а не
Все, что отняло у него место. `list[node]` Это узел: его `Value`, `Previous` и `Next`.

<!-- sample: samples/Links.cs linked-list -->
```csharp
var list = ArenaLinkedList<int>.Create(arena);
var two = list.AddLast(2);
list.AddFirst(1);
var four = list.AddAfter(two, 4);
list.AddBefore(four, 3);
list.AddLast(5);
list.Remove(two);
foreach (ref int item in list)
    item *= 10;                         // 10, 30, 40, 50
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs linked-list -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let list = ArenaLinkedList<int>.Create(arena)
let two = list.AddLast(2)
list.AddFirst(1) |> ignore
let four = list.AddAfter(two, 4)
list.AddBefore(four, 3) |> ignore
list.AddLast(5) |> ignore
list.Remove(two) |> ignore
let mutable node = list.First
while not node.IsNull do
    list[node].Value <- list[node].Value * 10   // 10, 30, 40, 50
    node <- list[node].Next
```

`foreach` Это простой путь, но вы можете следить за ссылками самостоятельно. `list.First` Это
первый узел, и каждый узел `Next` Это ручка того, кто после него, который вы снова смотрите в списке. `Previous` Идёт другим путём:

```text
   list.First                                        list.Last
       |                                                 |
       v                                                 v
  +----------+     +----------+     +----------+     +----------+
  | Value 10 |     | Value 30 |     | Value 40 |     | Value 50 |
  | Next ----+---> | Next ----+---> | Next ----+---> | Next     |--> null
  | Previous | <---+ Previous | <---+ Previous | <---+ Previous |
  +----------+     +----------+     +----------+     +----------+
       |
       +--> null
```

Прогулка останавливается на нулевой рукоятке после последнего узла:

<!-- sample: samples/Links.cs linked-list-walk -->
```csharp
// Each node's Next is the handle of the one after it; the last
// node's Next is the null handle, which ends the walk.
int total = 0;
for (var node = list.First; !node.IsNull; node = list[node].Next)
    total += list[node].Value;          // 10 + 30 + 40 + 50
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs linked-list-walk -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Each node's Next is the handle of the one after it; the last node's
// Next is the null handle, which ends the walk.
let mutable total = 0
let mutable node = list.First
while not node.IsNull do
    total <- total + list[node].Value          // 10 + 30 + 40 + 50
    node <- list[node].Next
```

Ручка, с которой вы ходите, проверяется, как и любая другая: если узел удаляется, пока вы держите его ручку,
`list[node]` останавливает программу вместо того, чтобы следовать за тем, что заняло ее место.

<a id="a-larger-example-a-road-map"></a>
## Пример побольше: дорожная карта

[Найдите маршрут на изменяющейся карте](road-map.md) Использует два бассейна для хранения городов и дорог.
Посмотрите, как убрать город и найти новый маршрут, пока дороги все еще указывают на старый.

См. также: [Выберите коллекцию](choose-a-collection.md)и тот [`Pool`](../../reference/pool.html) Ссылка.
