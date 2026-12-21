> Машинный перевод · [Оригинал](../../../../docs/how-to/speed/use-tensors.md)

---
title: Work with tensors and matrices index: 2
---

<a id="work-with-tensors-and-matrices"></a>
# Работа с тензорами и матрицами

Два магазина получают по 10 яблок, 20 груш и 30 слив. Вот их запасы до и после доставки.

```text
              apples   pears   plums                apples   pears   plums
Shop A           1       2       3       ->           11      22      33
Shop B           4       5       6       ->           14      25      36
```

A **тензор** - Здесь есть номера с формой. `[2, 3]` - означает два ряда из трех чисел. Каждый ряд - магазин. `[10, 20, 30]` Описывает доставку. Добавление этого ряда в оба магазина называется
**трансляция**Вы пишете одно дополнение, и библиотека выстраивает
колонки для каждой строки.

Примеры используют `System.Numerics.Tensors`. Zero режим включает в себя `Tensor<T>` для формированных данных и `TensorPrimitives` Для операций на пролетах. `float`Видишь? [Отличия от .NET](#what-differs-from.net).

Сначала постройте таблицу запасов. Индексы начинаются с нуля, так что `a[1, 2]` - В магазине начинается подсчет слив.

<!-- sample: samples/TensorTypes.cs create -->
```csharp
Tensor<float> a = Tensor.Create(new float[] { 1, 2, 3, 4, 5, 6 }, [2, 3]);
Console.WriteLine(a.ToString([2, 3]));
Console.WriteLine("a[1, 2] = " + a[1, 2].ToString());
```

Ответ - это `6`Последние две линии также вдвое сокращают исходные запасы, чтобы показать, что происходит с одним множителем.

<!-- sample: samples/TensorTypes.cs broadcast -->
```csharp
Tensor<float> row = Tensor.Create(new float[] { 10, 20, 30 }, [3]);
Tensor<float> sum = a + row; // [3] broadcasts over both rows of [2, 3]
Console.WriteLine(sum.ToString([2, 3]));
Tensor<float> scaled = Tensor.Multiply(a, 0.5f);
Console.WriteLine(scaled.ToString([2, 3]));
```

```text
System.Numerics.Tensors.Tensor<Single>[2, 3] {
  [1, 2, 3],
  [4, 5, 6]
}
a[1, 2] = 6
System.Numerics.Tensors.Tensor<Single>[2, 3] {
  [11, 22, 33],
  [14, 25, 36]
}
System.Numerics.Tensors.Tensor<Single>[2, 3] {
  [0.5, 1, 1.5],
  [2, 2.5, 3]
}
```

Примеры на этой странице работают на всех целевых объектах, кроме C64 и Uno R4: Linux, macOS, WindowsAndroid, iOS, WebAssemblyДОС, UEFI И Пико 2.

<a id="make-a-tensor"></a>
## Сделайте тензор

`Tensor.Create` Оберните массив в длину, которую вы даете, не копируя его.
Индекс движется быстрее (высший рост), а индексатор принимает один индекс за измерение: `a[1, 2]` - строка 1, колонка 2. Матрица - тензор ранга 2.

```text
 the array:  1 2 3 4 5 6
             \___/ \___/
 a, [2, 3]:  row 0 row 1      a[1, 2] = 6
```

`ToString` Для печати нужно больше всего элементов в каждом измерении.
`Tensor.CreateFromShape<float>([2, 3])` Вместо этого он создает тензор нулей.

<a id="broadcast"></a>
## Трансляция

Элементно-мудрые операции выстраивают две формы из последнего измерения. Размер длины 1, или отсутствующий, повторяется, чтобы соответствовать другому. Вот как строка 3 выше была добавлена к обоим строкам матрицы 2×3:

```text
 a      [2, 3]     1  2  3        row [3]  10 20 30
                   4  5  6                 10 20 30   (repeated)
 a + row           11 22 33
                   14 25 36
```

Операторы `+`, `-`, `*` и `/` (и) `+=` и другие) работать над `Tensor<float>` и
`TensorSpan<float>`, с тензором или `float` с обеих сторон.

<a id="take-views"></a>
## Заниматься просмотром

Вид — это тензор, который использует память другого тензора, с другими длинами и шагами (как далеко шагнуть в памяти для каждого индекса).

`Slice` принимает `NRange` в разбивке по размеру`1..2`или `NRange.All`) и возвращает точку зрения.
`Transpose` и `PermuteDimensions` Это тоже взгляды, и это `Reshape` плотный тензор:

<!-- sample: samples/TensorTypes.cs views -->
```csharp
// A column is a view with stride 3: no copy, and writes go to a.
TensorSpan<float> column = a.AsTensorSpan().Slice([NRange.All, 1..2]);
Console.WriteLine("column sum = " + Tensor.Sum<float>(column).ToString());
column.Fill(0);
Console.WriteLine(a.ToString([2, 3]));
// Transpose is a view too, with the strides swapped: [3, 2].
Tensor<float> t = Tensor.Transpose(a);
Console.WriteLine(t.ToString([3, 2]));
Tensor<float> flat = Tensor.Reshape(a, [6]); // a view of the same 6 floats
Console.WriteLine(flat.ToString([6]));
```

```text
column sum = 7
System.Numerics.Tensors.Tensor<Single>[2, 3] {
  [1, 0, 3],
  [4, 0, 6]
}
System.Numerics.Tensors.Tensor<Single>[3, 2] {
  [1, 4],
  [0, 0],
  [3, 6]
}
System.Numerics.Tensors.Tensor<Single>[6] {
  [1, 0, 3, 4, 0, 6]
}
```

Заполнение колонки нулями изменено `a`Перенос и переформирование также показывают нули, поскольку все они одинаковы.

- Вид, элементы которого не являются одним блоком памяти, имеет `IsDense` Ложь, каждая операция.
  принимает такие тензоры: работает на каждом смежном прогоне (ряд, скажем) сразу и проходит через
  между ними и между ними.
- `Reshape` Отказывается от кусочка, ряды которого не находятся рядом друг с другом.

<a id="multiply-matrices"></a>
## Умножение матриц

.NETУ тензорного API нет матричного продукта. `Tensor.Dot` Один из столбцов и один ряд
Элементом его, а также строками и колонками являются виды:

<!-- sample: samples/TensorTypes.cs matmul -->
```csharp
// A matrix product from rows and columns:
// c[i, j] = Dot(row i of x, column j of y).
Tensor<float> x = Tensor.Create(new float[] { 1, 2, 3, 4, 5, 6 }, [2, 3]);
Tensor<float> y = Tensor.Create(new float[] { 1, 0, 0, 1, 2, 2 }, [3, 2]);
Tensor<float> c = MatMul(x, y);
Console.WriteLine(c.ToString([2, 2]));
```

```text
System.Numerics.Tensors.Tensor<Single>[2, 2] {
  [7, 8],
  [16, 17]
}
```

<!-- sample: samples/TensorTypes.cs matmul-function -->
```csharp
static Tensor<float> MatMul(Tensor<float> x, Tensor<float> y)
{
    nint n = x.Lengths[0], k = x.Lengths[1], m = y.Lengths[1];
    if (y.Lengths[0] != k)
        throw new ArgumentException("MatMul: inner lengths differ");
    Tensor<float> c = Tensor.CreateFromShape<float>([n, m]);
    ReadOnlyTensorSpan<float> xs = x, ys = y;
    for (nint i = 0; i < n; i++)
    {
        // Row i and column j as tensors of rank 1: views, not copies.
        var xi = xs.Slice([new NRange(i, i + 1), NRange.All]);
        ReadOnlyTensorSpan<float> row = Tensor.Reshape(xi, [k]);
        for (nint j = 0; j < m; j++)
        {
            var yj = ys.Slice([NRange.All, new NRange(j, j + 1)]);
            ReadOnlyTensorSpan<float> column = Tensor.Reshape(yj, [k]);
            c[i, j] = Tensor.Dot(row, column);
        }
    }
    return c;
}
```

Для больших матриц, умножьте на GPU. `GpuBuffer<T>.AsTensorSpan` делает буфер GPU тензором, поэтому тот же код заполняет и проверяет матрицы, которые умножает GPU
([Запуск кода на GPU](run-code-on-the-gpu.md#matrices-as-tensors)).

<a id="combine-and-reduce"></a>
## Сочетать и уменьшать

<!-- sample: samples/TensorTypes.cs stack -->
```csharp
Tensor<float> stacked = Tensor.Stack<float>([row, row]);
Console.WriteLine(stacked.ToString([2, 3]));
Tensor<float> joined = Tensor.Concatenate<float>([a, stacked]);
Console.WriteLine(joined.ToString([4, 3]));
float max = Tensor.Max<float>(joined);
nint at = Tensor.IndexOfMax<float>(joined);
float mean = Tensor.Average<float>(joined);
Console.WriteLine("max " + max.ToString() + " at " + at.ToString()
    + ", mean " + mean.ToString());
```

```text
System.Numerics.Tensors.Tensor<Single>[2, 3] {
  [10, 20, 30],
  [10, 20, 30]
}
System.Numerics.Tensors.Tensor<Single>[4, 3] {
  [1, 0, 3],
  [4, 0, 6],
  [10, 20, 30],
  [10, 20, 30]
}
max 30 at 8, mean 11.166667
```

Сокращение (см.`Sum`, `Average`, `Max`, `IndexOfMax`, `Norm`, `StdDev`, `Dot`, ...) взять весь тензор. Свести вдоль одного измерения, петли над `GetDimensionSpan`Как и SoftMax Пример ниже делает.

<a id="where-a-tensors-memory-lives"></a>
## Где живет память тензора

A `Tensor<T>` Это объект, который держит массив. Zero Режим не имеет мусоросборщика: объект, сделанный с помощью `new` Оставаться до окончания программы
([Память без ГК](../../concepts/memory.md)Это хорошо для тензоров, сделанных один раз, таких как
Для тензоров, которые производятся снова и снова, например, промежуточные результаты каждого шага, есть два способа сохранить память от роста:

| Путь | распределяет |
|---|---|
| Напишите в пункт назначения, который у вас уже есть | ничего |
| Создайте тензоры внутри [объектная область](../../concepts/glossary.md#object-scope) | на арене, освобождаемой в конце каждого блока |

<a id="work-in-place"></a>

<a id="write-into-a-destination"></a>
### Написать в пункт назначения

Каждая операция имеет форму, которая возвращает новый тензор и записывает в пункт назначения.
`TensorSpan<T>`Место назначения может быть входом, и эта форма ничего не выделяет.
Каждая строка оценок становится вероятностями, написанными над строкой:

<!-- sample: samples/TensorTypes.cs softmax -->
```csharp
// SoftMax of each row, written over the row (a destination: no allocation).
Tensor<float> logits = Tensor.Create(new float[] { 1, 2, 3, 0, 0, 0 }, [2, 3]);
TensorDimensionSpan<float> rows = logits.AsTensorSpan().GetDimensionSpan(0);
for (int i = 0; i < rows.Length; i++)
{
    TensorSpan<float> r = rows[i];
    Tensor.SoftMax(r, r);
}
```

Напечатанные четырьмя цифрами, строки:

```text
row 0: 0.0900 0.2447 0.6652
row 1: 0.3333 0.3333 0.3333
```

`FilteredUpdate` где бы ни была маска (A) `Tensor<bool>` из `LessThan`,
`GreaterThan` И это верно (и это верно).

<!-- sample: samples/TensorTypes.cs relu -->
```csharp
// ReLU in place: everything below 0 becomes 0.
float[] values = { -2, -0.5f, 0, 0.5f, 2, -1 };
Tensor<float> h = Tensor.Create(values, [2, 3]);
Tensor.FilteredUpdate<float>(h, Tensor.LessThan<float>(h, 0f), 0f);
Console.WriteLine(h.ToString([2, 3]));
```

```text
System.Numerics.Tensors.Tensor<Single>[2, 3] {
  [0, 0, 0],
  [0.5, 2, 0]
}
```

A `TensorSpan<T>` Также можно покрыть память, которая у вас уже есть, например, отрезок от `stackalloc` Или с арены: `new TensorSpan<float>(span, [rows, columns])`.

<a id="free-the-temporaries"></a>

<a id="make-them-in-an-object-scope"></a>
### Сделайте их в объектном диапазоне

Вводный тензор `a` и трансляция `row` Каждый шаг нуждается в двух новых тензорах только до тех пор, пока не добавит их сумму к `total`Временная проверка не может проверить эти операторы тензора. Явный объектный диапазон дает оба результата срок службы одного шага. Держите входы и запущенную общую вне его.

<!-- sample: samples/TensorTypes.cs arena -->
```csharp
// Tensors made over and over go in an arena's object scope, which frees
// them when the block ends; nothing is left on the ordinary heap.
Arena frame = Arena.Create(64 * 1024);
long before = GC.GetTotalAllocatedBytes();
float total = 0;
for (int step = 0; step < 1000; step++)
{
    Arena.ObjectScope objects;
    // SAFETY: nothing created inside is used after the block.
    unsafe { objects = frame.OpenObjectScope(); }
    using (objects)
    {
        Tensor<float> next = Tensor.Multiply(a + row, 0.5f);
        total += Tensor.Sum<float>(next);
    }
}
long leaked = GC.GetTotalAllocatedBytes() - before;
Console.WriteLine("1000 steps: total " + total.ToString()
    + ", heap bytes " + leaked.ToString());
```

```text
1000 steps: total 67000, heap bytes 0
```

`GC.GetTotalAllocatedBytes()` подсчитывает, что было выделено на обычную кучу, поэтому 0 означает
После блока не должен использоваться тензор, выполненный в области: [Беги. .NET Код на арене](../memory/run-dotnet-code-in-an-arena.md) Он говорит, как сохранить результат.

<a id="math-on-plain-spans-tensorprimitives"></a>
## Математика на простых пролетах: TensorPrimitives

Когда данные уже находятся в массиве или пролете и не имеют формы, `TensorPrimitives` делает ту же математику без тензора. Он работает на целых промежутках `float`, и пункт назначения может быть входным:

<!-- sample: samples/Tensors.cs inplace -->
```csharp
// The destination may be an input: this scales x in place.
float[] v = { 1, 2, 3, 4, 5 };
TensorPrimitives.Multiply(v, 10, v);
Check("in place", v[0] == 10 && v[4] == 50);
```

`Check` является помощником теста образца; после `v` is `{ 10, 20, 30, 40, 50 }`- Вон там.
Место назначения не может частично перекрывать вход. `TensorPrimitives` Ничего не выделяет.

Он имеет элементно-мудрую арифметику, математические функции, сокращения, `SoftMax`,
`CosineSimilarity` и конверсии в и из `Half`Арифметика с точки зрения элементов, суммы,
`Exp`, `Sigmoid`, `Tanh` и `SoftMax` использовать SIMD (несколько значений одновременно), где цель
Есть. [TensorPrimitives](../../concepts/limits.md#tensorprimitives) Назовите цели, скорость против .NETКак включить AVX на x64

Чтобы проверить внутреннюю петлю во время сборки, создайте тензоры в вызывающем и проходы пролетов `float` метод, обозначенный в петле.
[`[NoAlloc]`](../memory/check-a-method-never-allocates.md#other-library-calls)
Может позвонить `TensorPrimitives.Multiply`, `Sum`, `Dot` и `SoftMax` Создание временного тензора по-прежнему считается выделением внутри области объекта.

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

| | Здесь | .NETпакет |
|---|---|---|
| Типы элементов для `Tensor<T>`, `TensorSpan<T>` и операции по форме | любой `T` | любой `T` |
| Типы элементов для математики | `float` только | `float`, `double`целые числа и более |
| `Tensor.Sum(t)` без `<float>` | компиляции | Нужен тип аргумента |
| Целые операции (`BitwiseAnd`, `ShiftLeft`, `PopCount`, ...) | Нет, нет. | там |
| Конверсии ()`ConvertChecked` и другие) | Нет, нет. | там |
| `FillGaussianNormalDistribution`, `FillUniformDistribution` | Нет, нет. | там |
| `Round` с цифрами или а `MidpointRounding` | Нет, нет. | там |
| Конструкторы из многомерных массивов | Нет, нет. | там |
| `GetPinnedHandle` | Нет, ничего не движется, поэтому каждый тензор эффективно прикреплен. | там |
| `Sin`, `Log`, `CosPi` и другие функции | что `MathF` и `float.SinPi` давать | векторизованный код, до нескольких ulps |
| `ExpM1`, `Exp2M1`, `Exp10M1` | вычисляется в `double` | `Exp(x) - 1`, который теряет цифры около 0 |
| `ToString`Типовое название элемента | Только для примитивных типов (...)`Tensor<Single>`); другие виды шоу `T` | Каждый тип |
| Ошибка | .NETИсключение и сообщение, которое завершает программу | .NETИсключение и сообщение |

Подробности:

- **Операции по форме принимают любую форму. `T`**: `Slice`, `Reshape`, `Transpose`,
  `PermuteDimensions`, `Broadcast`, `Concatenate`, `Stack`, `Split`, `Squeeze`, `Unsqueeze`,
  `Reverse`, `Resize`, `SetSlice`, `FilteredUpdate`, `SequenceEqual`.
- **Математика написана для `float`**Как и библиотека `TensorPrimitives` Это: `Add`, `Exp`,
  `Sum`, сравнения, операторы. Каждый имеет общую форму с .NETПодпись, так что
  `Tensor.Sum<float>(t)` Компиляции. `T` Отказ в реализации программы (ошибка)
  CS0315: без конверсии из `double` to `IFloatTensorElement`Интерфейс только `float`
  , как и операторы в `Tensor<double>`.
- **`Tensor.Sum(t)` Без работы без `<float>`** Потому что методы библиотеки используют
  Конверсия из `Tensor<T>` to `ReadOnlyTensorSpan<T>` непосредственно. .NET, C# не может сделать вывод
  `T` через эту конверсию.
- **Случайных заполнений пока нет.** Заполните тензорную матрицу самостоятельно, с `Random`'s
  `NextSingle`.
- **`Exp`, `Sigmoid`, `Tanh` и `SoftMax` векторизованный**как в
  [TensorPrimitives](../../concepts/limits.md#tensorprimitives)Остальные функции дают
  `float`Собственные результаты.
- **`ToString` Названия только примитивных типов** Потому что библиотека `Type` У него нет имен.
- **Ошибка бросает .NETИсключение, с его сообщением.** Это завершает программу, если
  [`Catch.Run`](../../concepts/glossary.md#catch.run) И улавливает, как и у каждого `throw` in
  нулевой режим[Восстановление от ошибок](../errors/recover-from-errors.md)).

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой, с клоном хранилища.

Примеры приходят из `samples/TensorTypes.cs`и тот `TensorPrimitives` из одного
`samples/Tensors.cs`Типы находятся в нулькоре. `scripts/tensor-type-fuzz` Прогоняет нулевой яд
тензоры и .NETпакет бок о бок на случайных тензорах (плотных, нарезанных, изменённых, транслируемых) и сравнивает каждый результат и каждую ошибку.
