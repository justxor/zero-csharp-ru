> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/walk-a-type-without-reflection.md)

---
title: Walk a type without reflection index: 39
---

<a id="walk-a-type-without-reflection"></a>
# Ходить по типу без отражения

Запись в журнале должна сказать вам, какие карты у Энн. Печать имени игрока проста. Печать руки означает открытие списка карт, затем чтение костюма и ранга каждой карты. Теперь предположим, что вы также хотите подсчитать, сколько карт принадлежит каждому костюму. Вам нужно написать этот обход дважды?

Отметьте типы с `[Shape]`Во время сборки генератор записывает код, который посещает каждого члена по очереди. Этот код называется **форма**Ты поставишь мне **посетитель**, код, который решает, что делать с каждым членом. Принтер записывает имя и карты в журнал. Разный посетитель может добавить один к счету для каждого костюма, который он видит.

Это хорошо работает, когда вы знаете поля во время сборки. Если пользователь выберет поля по имени во время работы программы, см.
[Используйте рефлексию](use-reflection.md).

```text
you write                       the generator writes (at build time)
---------                       ------------------------------------
[Shape(typeof(Hand))]           GameShapes.Hand   walks a Hand
static partial class            GameShapes.Card   and the types its
  GameShapes;                   GameShapes.Suit   members reach

Shape.Line(new GameShapes.Hand(hand))

  GameShapes.Hand --BeginObject("Hand")-------------> a visitor
                  --Member("Player", "Ann")---------> (Shape's printer,
                  --Member("Cards", [Card, Card])---> its hasher, or
                  --EndObject()---------------------> your own struct)
```

Ничто не работает, пока программа начинается, и ничто не просматривается по имени: форма - это обычный код, составленный для посетителей, с которыми он используется, а тип без формы ничего не стоит.

Формы экспериментальны: API находится в `lib/Shapes.cs`Генераторы в
`sdk/ZeroCSharp.Shapes` (C#) и `sdk/ZeroCSharp.FSharpShapes` (F#), и они
Может все еще измениться.

<a id="ask-for-a-shape"></a>
## Попросите форму

Возьмем некоторые виды:

<!-- sample: sdk/test/fixtures/csshapes/Program.cs types -->
```csharp
public enum Suit { Hearts, Spades }

public record Card(Suit Suit, int Rank);

public class Hand
{
    public string Player { get; set; }
    public float Score { get; set; }
    public List<Card> Cards { get; set; }
}
```

Поставь `[Shape]` Для каждого типа, с которого вы начинаете `static partial` Класс. Его формы исходят из `TypeShapes` Имя-пространство:

<!-- sample: sdk/test/fixtures/csshapes/Program.cs ask -->
```csharp
[Shape(typeof(Hand))]
public static partial class GameShapes;
```

Генератор заполняет класс структурой для `Hand`и для каждого типа
`Hand` достигается через своих членов: `GameShapes.Card`, `GameShapes.Suit`и
`GameShapes.ListOfCard` Каждый берет свое название и держит его.
значение: `new GameShapes.Hand(hand)` - это форма одной руки.
`ZeroCSharp.Sdk` Запуск генератора сам по себе, ничего не происходит в проекте.
Файл.

<a id="print-and-hash"></a>
## Печать и хеш

`Shape.Line` пишет значение и заканчивает строку, и `Shape.Write` оставляет
Открытая линия:

<!-- sample: sdk/test/fixtures/csshapes/Program.cs print -->
```csharp
var hand = new Hand
{
    Player = "Ann",
    Score = 2.5f,
    Cards = new List<Card> { new(Suit.Hearts, 12), new(Suit.Spades, 1) },
};
Shape.Line(new GameShapes.Hand(hand));
```

```text
Hand { Player = "Ann", Score = 2.5, Cards = [Card { Suit = Hearts, Rank = 12 }, Card { Suit = Spades, Rank = 1 }] }
```

Похоже, что а C# записывать отпечатки, но это свой формат, выполненный для чтения: строки в кавычках, списки в скобках, `null` ни за что, и числовое значение по его имени (по его номеру, когда ни один член не имеет его). .NET метод пишет его, так что не сравнивайте его с .NETВыход.

`Shape.Hash` смешивает все, что ценность удерживает в `int`Таким образом, два значения с
Один и тот же хеш содержимого, даже если это разные объекты:

<!-- sample: sdk/test/fixtures/csshapes/Program.cs hash -->
```csharp
var again = new Hand
{
    Player = "Ann",
    Score = 2.5f,
    Cards = new List<Card> { new(Suit.Hearts, 12), new(Suit.Spades, 1) },
};
int a = Shape.Hash(new GameShapes.Hand(hand));
int b = Shape.Hash(new GameShapes.Hand(again));
Out.Line(a == b ? "same contents" : "different");
```

```text
same contents
```

`0.0` и `-0.0` и все они одинаковые, и все NaNsпотому что они равны или
Это одно и то же «не число».

<a id="write-your-own-visitor"></a>
## Напишите своему посетителю

Печать и хеширование - это два посетителя; все, что имеет значение, - это треть. Посетитель - это структура, которая реализует `IShapeVisitor`И форма называет его в этом порядке:

```text
a number, bool, char,      Integer / Unsigned / Double / Boolean / Char /
string, enum, or null      String / Enum / Null           (one call)

an object                  BeginObject("Hand")
                             Member("Player", shape of the value)
                             Member("Cards",  shape of the value)
                           EndObject()

an array or List<T>        BeginSequence(2)
                             Item(shape of the item)
                             Item(shape of the item)
                           EndSequence()
```

`Member` и `Item` Отдать форму стоимости, а не стоимость: идти
В него, назовите эту форму `Accept` Если вы не называете это пропущенным значением, посетитель пишет значение как контур, по одной строке на значение:

<!-- sample: sdk/test/fixtures/csshapes/Program.cs outline -->
```csharp
// One line per value, indented by how deep in the value it is.
public struct Outline : IShapeVisitor
{
    int _depth;
    string _name;   // the member whose value comes next, if any

    void Start()
    {
        for (int i = 0; i < _depth; i++)
            Out.Write("  ");
        if (_name != null)
        {
            Out.Write(_name);
            Out.Write(": ");
            _name = null;
        }
    }

    void Leaf(string text)
    {
        Start();
        Out.Line(text);
    }

    public void Null() => Leaf("-");
    public void Boolean(bool value) => Leaf(value ? "yes" : "no");
    public void Integer(long value) => Leaf(value.ToString());
    public void Unsigned(ulong value) => Leaf(value.ToString());
    public void Double(double value) => Leaf(value.ToString());
    public void Char(char value) => Leaf(value.ToString());
    public void String(string value) => Leaf(value ?? "-");
    public void Enum(string name, long value) => Leaf(name);

    public void BeginObject(string typeName)
    {
        Start();
        Out.Line(typeName);
        _depth++;
    }

    public void Member<S>(string name, S shape) where S : IShape
    {
        _name = name;
        shape.Accept(ref this);
    }

    public void EndObject() => _depth--;

    public void BeginSequence(int count)
    {
        Start();
        Out.Line(count.ToString() + " items");
        _depth++;
    }

    public void Item<S>(S shape) where S : IShape => shape.Accept(ref this);

    public void EndSequence() => _depth--;
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsshapes/Program.fs outline-fs -->
```fsharp no-check reason="uses lib/'s TypeShapes: the SDK test fsharp_shapes builds and runs it"
// One line per value, indented by how deep in the value it is.
[<Struct>]
type Outline =
    val mutable Depth: int
    val mutable Name: string // the member whose value comes next, if any

    member this.Start() =
        for _ in 1 .. this.Depth do
            Out.Write "  "
        if not (isNull this.Name) then
            Out.Write this.Name
            Out.Write ": "
            this.Name <- null

    member this.Leaf(text: string) =
        this.Start()
        Out.Line text

    interface IShapeVisitor with
        member this.Null() = this.Leaf "-"
        member this.Boolean value = this.Leaf(if value then "yes" else "no")
        member this.Integer value = this.Leaf(string value)
        member this.Unsigned value = this.Leaf(string value)
        member this.Double value = this.Leaf(string value)
        member this.Char value = this.Leaf(string value)
        member this.String s = this.Leaf(if isNull s then "-" else s)
        member this.Enum(name, _) = this.Leaf name

        member this.BeginObject typeName =
            this.Start()
            Out.Line typeName
            this.Depth <- this.Depth + 1

        member this.Member<'S when 'S :> IShape>(name, shape: 'S) =
            this.Name <- name
            shape.Accept(&this)

        member this.EndObject() = this.Depth <- this.Depth - 1

        member this.BeginSequence count =
            this.Start()
            Out.Line(string count + " items")
            this.Depth <- this.Depth + 1

        member this.Item<'S when 'S :> IShape>(shape: 'S) = shape.Accept(&this)

        member this.EndSequence() = this.Depth <- this.Depth - 1

// Generic over the shape, so the call isn't through the interface: zero mode
// has no generic virtual methods.
let outline<'S when 'S :> IShape> (shape: 'S) =
    let mutable visitor = Outline()
    shape.Accept(&visitor)
```

Чтобы пройтись по ценности, сделать посетителя и передать его в форме ценности:

<!-- sample: sdk/test/fixtures/csshapes/Program.cs walk -->
```csharp
var outline = new Outline();
new GameShapes.Hand(hand).Accept(ref outline);
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsshapes/Program.fs walk-fs -->
```fsharp no-check reason="uses lib/'s TypeShapes: the SDK test fsharp_shapes builds and runs it"
outline (DrawingShape d)
```

```text
Hand
  Player: Ann
  Score: 2.5
  Cards: 2 items
    Card
      Suit: Hearts
      Rank: 12
    Card
      Suit: Spades
      Rank: 1
```

Посетитель проходит мимо `ref`Что же это такое (здесь) `_depth`) переносится с призыва на вызов и после `Accept` Он возвращает все, что собрал.

<a id="keep-shapes-and-visitors-structs"></a>
### Держите фигуры и структуры посетителей

Каждый общий метод в форме является общим для двух структур, формы и посетителя, поэтому компилятор делает копию кода для каждой пары и вызывает каждый метод напрямую.

- **Класс как посетитель.** Для классов компилятор делится одной копией
  кода среди всех, и эта общая копия может достичь только посетителя
  Общие методы с помощью виртуального вызова, которого нет в нулевом режиме.
- **Форма, отлитая для `IShape`.** Звонок `Accept` Через интерфейс проходит
  Виртуальный звонок тоже. Сохранить форму по типу: передать ее методу
  общий `S : IShape`Как `Shape.Line` и делает, и F# `outline` выше.

<a id="in-f"></a>
## In F#

An F# Тип просит свою форму с `[<Shape>]` Поместите типы в файл, который они сами себе оставили:

<!-- sample: sdk/test/fixtures/fsshapesgen/Types.fs types-gen -->
```fsharp no-check reason="uses lib/'s TypeShapes: the SDK test fsharp_generated_shapes builds and runs it"
type Point = { X: int; Y: int }

type Figure =
    | Circle of radius: int
    | Rect of width: int * height: int
    | Label of string * Point
    | Group of Figure list // reaches itself
    | Empty

[<Shape>]
type Sketch = { Name: string; Origin: Point; Figures: Figure list }
```

Перед запуском fsc SDK читает проект с помощью F# компилятор и пишет
`SketchShape`и формы для каждого типа `Sketch` достигает`PointShape`,
`FigureShape`, `ListOfFigureShape`), в файл, который добавляется в сборку.
Форма берет свое название и `Shape`и имеет значение:

<!-- sample: sdk/test/fixtures/fsshapesgen/Program.fs print-gen -->
```fsharp no-check reason="uses lib/'s TypeShapes: the SDK test fsharp_generated_shapes builds and runs it"
let sketch =
    { Name = "logo"
      Origin = { X = 1; Y = 2 }
      Figures = [ Circle 3; Group [ Rect(4, 5); Empty ] ] }
Shape.Line(SketchShape sketch)
```

```text
Sketch { Name = "logo", Origin = Point { X = 1, Y = 2 }, Figures = [Circle { radius = 3 }, Group { Item = [Rect { width = 4, height = 5 }, Empty {}] }] }
```

Союзное дело — это объект, названный в честь дела, а поле без имени занимает одно. F# Дайте ему (ей)`Item`или `Item1`, `Item2` и так далее.

F# Видит только то, что задекларируют предыдущие файлы, поэтому сгенерированный файл идет сразу после последнего файла, который объявляет тип, который он проходит, и форма может использоваться только в файлах после этого:

```text
Types.fs          Point, Figure, [<Shape>] Sketch
Shapes.g.fs       SketchShape, PointShape, ...      (written by the build)
Program.fs        Shape.Line(SketchShape sketch)
```

Использование формы в файле, которая заявляет, что ее тип останавливает сборку с помощью
`ZERO027`Назвав файл, чтобы удалить код. Инструмент ведет записи,
профсоюзы, энумы, опционы и ценностные опционы, туплы, F# Списки, массивы и
`ResizeArray`; общий тип, класс или функция останавливает сборку с помощью
`ZERO027` Напишите форму такого типа от руки.

<a id="write-a-shape-by-hand"></a>
### Напишите форму от руки

Форма — это структура, которая реализует `IShape`, призывает посетителя за каждую часть стоимости и передает формы своих членов (`Shapes.Int32Shape`,
`Shapes.StringShape` и другие для встроенных типов. Для этих типов:

<!-- sample: sdk/test/fixtures/fsshapes/Program.fs types-fs -->
```fsharp
type Point = { X: int; Y: int }

type Figure =
    | Circle of radius: int
    | Rect of width: int * height: int
    | Empty

type Drawing = { Name: string; Origin: Point; Figures: Figure list }
```

Формами являются:

<!-- sample: sdk/test/fixtures/fsshapes/Program.fs shapes-fs -->
```fsharp no-check reason="uses lib/'s TypeShapes: the SDK test fsharp_shapes builds and runs it"
[<Struct>]
type PointShape(value: Point) =
    interface IShape with
        member _.Accept<'V when 'V :> IShapeVisitor>(visitor: byref<'V>) =
            visitor.BeginObject "Point"
            visitor.Member("X", Shapes.Int32Shape value.X)
            visitor.Member("Y", Shapes.Int32Shape value.Y)
            visitor.EndObject()

[<Struct>]
type FigureShape(value: Figure) =
    interface IShape with
        member _.Accept<'V when 'V :> IShapeVisitor>(visitor: byref<'V>) =
            match value with
            | Circle r ->
                visitor.BeginObject "Circle"
                visitor.Member("radius", Shapes.Int32Shape r)
            | Rect (w, h) ->
                visitor.BeginObject "Rect"
                visitor.Member("width", Shapes.Int32Shape w)
                visitor.Member("height", Shapes.Int32Shape h)
            | Empty -> visitor.BeginObject "Empty"
            visitor.EndObject()

[<Struct>]
type FigureListShape(value: Figure list) =
    interface IShape with
        member _.Accept<'V when 'V :> IShapeVisitor>(visitor: byref<'V>) =
            visitor.BeginSequence(List.length value)
            let mutable rest = value
            while not rest.IsEmpty do
                visitor.Item(FigureShape rest.Head)
                rest <- rest.Tail
            visitor.EndSequence()

[<Struct>]
type DrawingShape(value: Drawing) =
    interface IShape with
        member _.Accept<'V when 'V :> IShapeVisitor>(visitor: byref<'V>) =
            visitor.BeginObject "Drawing"
            visitor.Member("Name", Shapes.StringShape value.Name)
            visitor.Member("Origin", PointShape value.Origin)
            visitor.Member("Figures", FigureListShape value.Figures)
            visitor.EndObject()
```

Дело о профсоюзе - это объект, названный в честь дела. `Shape.Line`,
`Shape.Hash` Ваши посетители работают так же, как и вы. C#:

<!-- sample: sdk/test/fixtures/fsshapes/Program.fs print-fs -->
```fsharp no-check reason="uses lib/'s TypeShapes: the SDK test fsharp_shapes builds and runs it"
let d =
    { Name = "logo"
      Origin = { X = 1; Y = 2 }
      Figures = [ Circle 3; Rect(4, 5); Empty ] }
Shape.Line(DrawingShape d)
```

```text
Drawing { Name = "logo", Origin = Point { X = 1, Y = 2 }, Figures = [Circle { radius = 3 }, Rect { width = 4, height = 5 }, Empty {}] }
```

<a id="what-has-a-shape"></a>
## Что имеет форму

Генератор ходит:

- **Публичные поля и общественные объекты с публичным геттером**Не статический
  не индексаторы, первый класс базового класса, каждый в том порядке, в котором он
  Заявлено, что член спрятан с `new` Его заменяет тот, кто его скрывает.
- **Числа** Всех размеров (см.).`float` Приходит как `double`, `ulong` через
  `Unsigned`), `bool`, `char` и `string`.
- **Енум**, по имени первого члена с указанием стоимости.
- **Классы, структуры и записи** своих собственных и неприменимых ценностей.
- **стрелки** с одним измерением и `List<T>`.

A `null` объект, строка, массив или список `Null`.

Все остальное останавливает строительство `ZERO027`Наименование члена: другие типы .NETСобственные ()`DateTime`, `decimal`, `Dictionary`, `object`), собственные общие типы, `ref struct`s, и типы классов форм не могут видеть. Формы принимают доступность их типов, поэтому `internal` Тип получает `internal` форма.

Когда класс с `[Shape]` вложен в общий тип, название типа в полном объеме (`typeof(global::App.Hand)`внутри класса, `Hand` Это означает форму.

<a id="what-it-costs"></a>
## Сколько это стоит

Форма - это столько же кода, сколько и запись вызовов посетителя от руки, и посетитель составляется один раз для каждой формы, которую он ходит. `samples/SmallTypeShapes.cs` - отпечатки и хэши семи типов с числовыми, списками, нулевыми значениями и наследованием в программе Commodore 64 40 КБ. То, что называет посетитель, стоит столько же, сколько и где-либо еще: `Shape`Принтер пишет `ulong`s s digit by digit, чтобы сохранить форматирование числа, и контур выше приводит его к `ToString()`.
