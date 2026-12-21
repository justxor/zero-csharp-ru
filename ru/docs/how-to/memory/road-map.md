> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/road-map.md)

---
title: Find a route on a changing map index: 10
---

<a id="find-a-route-on-a-changing-map"></a>
# Найдите маршрут на изменяющейся карте

Дороги из других городов все еще указывают на это как планировщик маршрутов может игнорировать эти дороги, даже если другой город занимает место старого в памяти?

В этом примере используется [бассейны и ручки](remove-items-one-by-one.md#how-a-pool-and-handles-help)Ручка определяет конкретное использование слота. Планировщик проверяет ручку каждого пункта назначения перед его посещением. Следуйте полным примерам в
[Links.cs](https://github.com/OnurGumus/zero-csharp/blob/master/samples/Links.cs)
or [Collections.fs](https://github.com/OnurGumus/zero-csharp/blob/master/samples/Collections.fs).

<a id="pick-a-route"></a>
## Выберите маршрут

Карта, с расстояниями в км:

```text
             230          150          150
  harbor --------- mill -------- ford -------- lake
     |                \                        /
  260|                 +---------- 330 -------+
     |
   hill
```

**Предсказать объезд.** Как далеко от порта до озера? Удалить брод.
Какая дорога заменяет две дороги через брод, и насколько дальше она находится?

<details class="lesson">
<summary>Проверьте расстояния</summary>

Проезд через брод занимает 230 + 150 + 150 = 530 км. Прямая дорога от мельницы до озера делает его 230 + 330 = 560 км. Объезд добавляет 30 км.

</details>

Построить его и попросить кратчайший путь, до и после `ford` удаляется:

<!-- sample: samples/Links.cs map-use -->
```csharp
Map map = Map.Create(arena);
Handle<Town> harbor = map.AddTown(1), mill = map.AddTown(2);
Handle<Town> ford = map.AddTown(3), hill = map.AddTown(4);
Handle<Town> lake = map.AddTown(5);
map.Join(harbor, mill, 230);
map.Join(mill, ford, 150);
map.Join(ford, lake, 150);
map.Join(mill, lake, 330);
map.Join(harbor, hill, 260);
int before = Distance(map, harbor, lake);   // 530, through ford
map.RemoveTown(ford);
int after = Distance(map, harbor, lake);    // 560, mill to lake
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs map-use -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
let map = RoadMap(arena)
let harbor, mill = map.AddTown(1), map.AddTown(2)
let ford, hill = map.AddTown(3), map.AddTown(4)
let lake = map.AddTown(5)
map.Join(harbor, mill, 230)
map.Join(mill, ford, 150)
map.Join(ford, lake, 150)
map.Join(mill, lake, 330)
map.Join(harbor, hill, 260)
let before = distance map harbor lake   // 530, through ford
map.RemoveTown(ford)
let after = distance map harbor lake    // 560, mill to lake
```

<a id="towns-and-roads"></a>
## Города и дороги

Города и дороги живут в двух бассейнах. В городе есть любое количество дорог, поэтому он держит ручку на своей первой дороге, и каждая дорога держит ручку на следующей. `mill`Дороги; каждая стрела - ручка:

```text
  Towns pool         Roads pool
  +-------------+    +------------+    +------------+    +------------+
  | mill        |    | To: lake   |    | To: ford   |    | To: harbor |
  | FirstRoad --+--> | 330 km     |    | 150 km     |    | 230 km     |
  +-------------+    | Next ------+--> | Next ------+--> | Next: null |
                     +------------+    +------------+    +------------+
```

<!-- sample: samples/Links.cs map -->
```csharp
// A map: towns joined by roads, in two pools. A town holds a handle to the
// first of its roads and each road one to the next, so a town has as many
// roads as it needs, and every link is a plain struct.
public struct Town
{
    public int Id;
    public Handle<Road> FirstRoad;
}

public struct Road
{
    public Handle<Town> To;
    public int Km;
    public Handle<Road> Next;
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs map -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A map: towns joined by roads, in two pools. A town holds a handle to the
// first of its roads and each road one to the next, so a town has as many
// roads as it needs, and every link is a plain struct.
[<Struct>]
type Town =
    val mutable Id: int
    val mutable FirstRoad: Handle<Road>
    new(id) = { Id = id; FirstRoad = Handle<Road>() }

and [<Struct>] Road =
    val mutable To: Handle<Town>
    val mutable Km: int
    val mutable Next: Handle<Road>
    new(``to``, km, next) = { To = ``to``; Km = km; Next = next }
```

`Map` Добавление дороги ставит его перед списком города:

<!-- sample: samples/Links.cs map-join -->
```csharp
public Pool<Town> Towns;
public Pool<Road> Roads;

public static Map Create(Arena arena) => new Map
{
    Towns = Pool<Town>.Create(arena),
    Roads = Pool<Road>.Create(arena),
};

public Handle<Town> AddTown(int id) => Towns.Add(new Town { Id = id });

// A road both ways.
public void Join(Handle<Town> a, Handle<Town> b, int km)
{
    OneWay(a, b, km);
    OneWay(b, a, km);
}

// The new road goes in front of the town's chain of roads.
void OneWay(Handle<Town> from, Handle<Town> to, int km)
{
    ref Town town = ref Towns[from];
    town.FirstRoad = Roads.Add(
        new Road { To = to, Km = km, Next = town.FirstRoad });
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs map-join -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
[<Struct>]
type RoadMap =
    val Towns: Pool<Town>
    val Roads: Pool<Road>
    new(arena: Arena) =
        { Towns = Pool<Town>.Create(arena); Roads = Pool<Road>.Create(arena) }

    member this.AddTown(id) = this.Towns.Add(Town(id))

    // The new road goes in front of the town's chain of roads.
    member this.OneWay(from: Handle<Town>, ``to``: Handle<Town>, km) =
        let town = &this.Towns[from]
        town.FirstRoad <- this.Roads.Add(Road(``to``, km, town.FirstRoad))

    // A road both ways.
    member this.Join(a, b, km) =
        this.OneWay(a, b, km)
        this.OneWay(b, a, km)
```

<a id="removing-a-town"></a>
## Удаление города

`RemoveTown` Прогулка по городским дорогам, удаление каждого, затем удаление города:

<!-- sample: samples/Links.cs map-remove -->
```csharp
// The town and its own roads go. Roads to it from other towns stay,
// but their handle no longer finds it.
public void RemoveTown(Handle<Town> town)
{
    Handle<Road> road = Towns[town].FirstRoad;
    while (!road.IsNull)
    {
        Handle<Road> next = Roads[road].Next;
        Roads.Remove(road);
        road = next;
    }
    Towns.Remove(town);
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs map-remove -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The town and its own roads go. Roads to it from other towns stay,
// but their handle no longer finds it.
member this.RemoveTown(town: Handle<Town>) =
    let mutable road = this.Towns[town].FirstRoad
    while not road.IsNull do
        let next = this.Roads[road].Next
        this.Roads.Remove(road) |> ignore
        road <- next
    this.Towns.Remove(town) |> ignore
```

Он не касается дорог до города из других городов. `RemoveTown(ford)`, `mill` У него есть свой путь к `ford`:

```text
  +-------------+    +------------+    +------------+    +------------+
  | mill        |    | To: lake   |    | To: ford   |    | To: harbor |
  | FirstRoad --+--> | 330 km     |    | 150 km     |    | 230 km     |
  +-------------+    | Next ------+--> | Next ------+--> | Next: null |
                     +------------+    +------------+    +------------+
                                             |
                                     a stale handle: ford was removed
```

Эта дорога безвредна. `To` Несвежий, так что `Towns.Contains(road.To)` Это ложь, даже после того, как новый город `ford`Код, который следует за дорогами, проверяет это и пропускает дорогу.

<a id="finding-the-shortest-way"></a>
## Найти самый короткий путь

`Distance` Остальное - обычный поиск по кратчайшему пути (Дижкстра, сканированием)
вместо очереди приоритетов, таблицы которых [царапина памяти](use-scratch-memory.md) Заключил ручку и ушел, когда она вернулась. `Trip` Это структура, несущая карту и оба города в блок царапин:

<!-- sample: samples/Links.cs distance -->
```csharp
// The shortest way by road, in km, or -1 if there is none. The search's
// own tables are scratch memory, gone when it returns.
static int Distance(Map map, Handle<Town> from, Handle<Town> to)
{
    var trip = new Trip { Map = map, From = from, To = to };
    return Arena.Scratch(ref trip,
        static (scoped ScratchScope scratch, scoped ref Trip trip) =>
        {
            var best = scratch.Dict<Handle<Town>, int>();
            var done = scratch.HashSet<Handle<Town>>();
            best.Set(trip.From, 0);
            while (true)
            {
                // The nearest town not done yet (a scan, to keep it short).
                Handle<Town> here = default;
                int km = int.MaxValue;
                foreach (var entry in best)
                    if (!done.Contains(entry.Key) && entry.Value < km)
                    {
                        here = entry.Key;
                        km = entry.Value;
                    }
                if (here.IsNull)
                    return -1;
                if (here == trip.To)
                    return km;
                done.Add(here);

                Handle<Road> road = trip.Map.Towns[here].FirstRoad;
                for (; !road.IsNull; road = trip.Map.Roads[road].Next)
                {
                    Road r = trip.Map.Roads[road];
                    if (!trip.Map.Towns.Contains(r.To))
                        continue;           // a road to a removed town
                    int via = km + r.Km;
                    if (!best.TryGet(r.To, out int known) || via < known)
                        best.Set(r.To, via);
                }
            }
        });
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Collections.fs distance -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// The shortest way by road, in km, or -1 if there is none. The search's own
// tables are scratch memory, gone when it returns.
let shortest =
    ScratchFuncIn<Trip, int>(fun scratch trip ->
        let best = scratch.Dict<Handle<Town>, int>()
        let done' = scratch.HashSet<Handle<Town>>()
        best.Set(trip.From, 0) |> ignore
        let mutable result = -2
        while result = -2 do
            // The nearest town not done yet (a scan, to keep it short).
            let mutable here = Handle<Town>()
            let mutable km = Int32.MaxValue
            for entry in best do
                if not (done'.Contains entry.Key) && entry.Value < km then
                    here <- entry.Key
                    km <- entry.Value
            if here.IsNull then result <- -1
            elif here = trip.To then result <- km
            else
                done'.Add(here) |> ignore
                let mutable road = trip.Map.Towns[here].FirstRoad
                while not road.IsNull do
                    let r = trip.Map.Roads[road]
                    // A road to a removed town leads nowhere.
                    if trip.Map.Towns.Contains(r.To) then
                        let mutable known = 0
                        let found = best.TryGet(r.To, &known)
                        if not found || km + r.Km < known then
                            best.Set(r.To, km + r.Km) |> ignore
                    road <- r.Next
        result)

let distance (map: RoadMap) from ``to`` =
    Arena.Scratch(Trip(map, from, ``to``), shortest)
```

<a id="sweeping-out-dead-roads"></a>
## Прокладывание мертвых дорог

Дороги, оставленные позади, все еще занимают места в `Roads` Бассейн. Где города часто приходят и уходят, прочесывайте их время от времени. Мертвая дорога все еще в списке города, поэтому подметка отключает ее, прежде чем она удалит ее; `link` это `ref` К ручке, ведущей к дороге, город `FirstRoad` или предыдущей дороги `Next`:

```text
  link refers to the Next that leads to the dead road:

  FirstRoad --> [ To: lake | Next ] --> [ To: ford | Next ] --> [ To: harbor ]
                             ^ link       (dead)

  link = Roads[road].Next makes the chain skip it, then Roads.Remove(road):

  FirstRoad --> [ To: lake | Next ] ------------------------> [ To: harbor ]
```

<div class="lang-text" data-lang="csharp">

<!-- sample: samples/Links.cs map-prune -->
```csharp
// Takes out the roads to removed towns, and returns how many. Each is
// unlinked from its town's chain first, so no chain leads to a road
// that is gone.
public int Prune()
{
    int pruned = 0;
    foreach (Handle<Town> town in Towns)
    {
        ref Handle<Road> link = ref Towns[town].FirstRoad;
        while (!link.IsNull)
        {
            Handle<Road> road = link;
            if (Towns.Contains(Roads[road].To))
            {
                link = ref Roads[road].Next;
                continue;
            }
            link = Roads[road].Next;    // the chain skips it now
            Roads.Remove(road);
            pruned++;
        }
    }
    return pruned;
}
```

</div>

<div class="lang-text" data-lang="fsharp">

У этого нет никакого F# Версия: Перемещает a `ref` вдоль цепи (`link = ref Roads[road].Next`), и ан F# yref не может быть указан в другом месте, когда-то сделанный. F#, вместо этого пройдите цепь с ручкой предыдущей дороги и установите ее `Next` (или городские власти) `FirstRoad`) пропустить дорогу.

</div>

Удаление дороги без ее отсоединения оставит список, ведущий к удаленной дороге, и следующая прогулка по ней остановит программу на пути к ее завершению. `Roads[road]`Поскольку дороги здесь идут в обе стороны, `RemoveTown` Вместо этого он мог следовать по каждой из своих дорог на другой конец и убирать дорогу обратно, и никакой разметки не потребовалось бы.

<a id="check-the-result"></a>
## Проверьте результат

В этом [хранилище](../platforms/build-from-the-repository.md)Беги. `./build.sh Links` и
`./run.sh Links`Ищите `PASS a map`Образец проверяет оба расстояния.
Попробуйте проследить тот же поиск после удаления мельницы вместо брода. Гавань все еще может достичь холма, но ни одна из дорог к озеру не избегает мельницы.
