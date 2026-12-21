> Машинный перевод · [Оригинал](../../../../docs/how-to/speed/run-code-on-the-gpu.md)

---
title: Run code on the GPU index: 3
---

<a id="run-code-on-the-gpu"></a>
# Запуск кода на GPU

У вас есть два массива с миллионом чисел каждый. Для каждой позиции умножьте первое число на масштабный коэффициент и добавьте второе. Позицию 500 можно вычислить до позиции 1. Вот почему многие потоки GPU могут работать над этой проблемой сразу.

A **ядро** метод, который говорит одному потоку GPU, что делать. Пример называет эту операцию `Saxpy`Мы проверим каждый результат на CPU, а затем попытаемся решить более сложную задачу. Чтобы подвести итог массиву, потоки должны объединить свои частичные ответы. Это требует координации.

Строение компилирует C# метод как для программы, так и для графического процессора. На Apple Silicon Mac используется металл.

Ядра компилируются в AIR, формат читает компилятор Apple Metal, который Apple не документирует, поэтому новая версия Xcode может его взломать. Те же ядра могут работать и на графическом процессоре NVIDIA на Linuxчерез CUDA ([NVIDIA GPU](#nvidia-gpus-cuda)), который еще не работал на реальном графическом процессоре NVIDIA.

<a id="what-you-need"></a>
## Что тебе нужно

- **Apple Silicon Mac с Xcode**, из App Store, и его Metal Toolchain, который Xcode
  Загрузка отдельно (около 840 МБ):

  ```bash
  xcodebuild -downloadComponent MetalToolchain
  ```

- **Докер**, запущенный: Docker Desktop, или бесплатная альтернатива, такая как Colima или Podman.
  первый компилятор, NativeAOT-ЛЛВМ, не имеет macOS Строить, чтобы он работал в Linux контейнер, как это делается для
  [Коммодор 64](../retro/build-for-c64.md)Первая сборка загружает его.
- **The .NET Пакеты SDK** ([Ваша первая программа](../../get-started/install-with-dotnet.md)).

<a id="make-the-program"></a>
## Сделайте программу

```bash
dotnet new zerogpu -o Kernels
cd Kernels
dotnet run
```

Программа запускает два ядра на GPU и проверяет их результаты на CPU:

```text
GPU: Apple M2 Max
Saxpy: 1048576 elements, 43 us on the GPU, 0 wrong
Sum:   4718580 (the CPU says 4718580), 85 us on the GPU
```

Проект представляет собой программу с еще одним объектом недвижимости. `ZeroGpu`:

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroGpu>Metal</ZeroGpu>
  </PropertyGroup>
</Project>
```

<a id="write-a-kernel"></a>
## Написать ядро

Ядро представляет собой статический метод, отмеченный `[RuntimeExport("Name")]` (от `System.Runtime`Параметры указателей являются буферами; любой другой параметр является значением, которое приходит с запуском:

<!-- sample: sdk/ZeroCSharp.Templates/content/zerogpu/Program.cs saxpy -->
```csharp
// y = a * x + y for the first n elements; threads past n do nothing.
[RuntimeExport("Saxpy")]
static unsafe void Saxpy(float* x, float* y, float a, int n)
{
    uint i = Gpu.ThreadId();
    if (i < (uint)n)
        unsafe { y[i] = a * x[i] + y[i]; } // SAFETY: i < n
}
```

Каждая нить выполняет весь метод. `Gpu.ThreadId()` Число потоков - это число запуска, а не ядра, поэтому ядро, которое может быть запущено с большим количеством потоков, чем элементов, проверяется. `i` против `n`.

Пойнтеры читаются и пишутся в `unsafe` блоки, как и везде в нулевом режиме. GPU не проверяет границы, поэтому `SAFETY` В комментариях говорится, почему каждый доступ остается внутри буфера.

<a id="launch-it"></a>
## Запустите его.

<!-- sample: sdk/ZeroCSharp.Templates/content/zerogpu/Program.cs run -->
```csharp
var x = GpuBuffer<float>.Allocate(N);
var y = GpuBuffer<float>.Allocate(N);
for (int i = 0; i < N; i++) { x.Span[i] = i % 100; y.Span[i] = 1; }
double ms = Gpu.Run("Saxpy", N, x, y, 2f, N);
int wrong = 0;
for (int i = 0; i < N; i++)
    if (y.Span[i] != 2f * (i % 100) + 1) wrong++;
long us = (long)(ms * 1000);
Console.WriteLine($"Saxpy: {N} elements, {us} us on the GPU, {wrong} wrong");
```

- `GpuBuffer<T>.Allocate(n)` Изготовляет буфер из `n` Элементы, которыми делятся CPU и GPU: на Apple
  Кремний использует одну и ту же память, поэтому ничего не копируется. `.Span` читает и пишет на CPU,
  `.Pointer` является его адресом и `Free()` Верните его.
- `Gpu.Run("Saxpy", N, x, y, 2f, N)` начинать `N` Дождитесь, пока они закончат.
  Перейдите к параметрам ядра по порядку: а `GpuBuffer` Для обозначения и для `int`, `uint`, `long`
  or `float` Это возвращает время, которое GPU потратил на запуск ядра, в миллисекундах.
- `Gpu.Open()` Найдены GPU и `Gpu.DeviceName` Напишите его имя в пролет.

Неправильное имя ядра или запуск GPU отказывает, останавливает программу сообщением.

<a id="threadgroups-shared-memory-and-barriers"></a>
## Threadgroups, общая память и барьеры

GPU запускает потоки в **группы потоков**Нити одной группы потоков могут делиться блоком быстрого
**мишень групповой памяти**и ждать друг друга в **барьер**Второе ядро шаблона использует все
Три, чтобы добавить буфер: каждая группа потоков загружает свою часть в память группы потоков, а затем добавляет пары, вдвое сокращая потоки, которые работают на каждом шаге, пока не останется одно значение:

<!-- sample: sdk/ZeroCSharp.Templates/content/zerogpu/Program.cs sum -->
```csharp
// Each threadgroup adds up its part of x in threadgroup memory, halving
// the threads that work at each step, then adds its total to *total.
[RuntimeExport("Sum")]
static unsafe void Sum(int* x, int* total)
{
    int* tile;
    // SAFETY (all four blocks): the launch gives one thread per element
    // and one int of threadgroup memory per thread; total is one int.
    unsafe { tile = (int*)Gpu.Shared(); }
    uint local = Gpu.LocalId();
    unsafe { tile[local] = x[Gpu.ThreadId()]; }
    Gpu.Barrier();
    for (uint half = Gpu.GroupSize() / 2; half > 0; half /= 2)
    {
        if (local < half)
            unsafe { tile[local] += tile[local + half]; }
        Gpu.Barrier();
    }
    if (local == 0)
        unsafe { Gpu.AtomicAdd(total, tile[0]); }
}
```

- `Gpu.Shared()` память группы потоков, как `void*` - Забрасывать.
- `Gpu.LocalId()` является положением нити в ее нитевой группе, и `Gpu.GroupSize()` количество
  нити в нем.
- `Gpu.Barrier()` Ждет, пока каждая нить нитевой группы не попадет туда, и делает то, что они написали.
  - для нитевидной памяти, видимой друг для друга. Без барьеров потоки считывают значения, которые другие
  Я еще не писал.
- `Gpu.AtomicAdd` добавляет общее количество каждой группы потоков к одному значению в буфере. `+=` там бы было
  Потеряют итоговые значения, когда две нитевые группы читают старое значение одновременно.

Запуск устанавливает размер группы потоков и количество памяти группы потоков, которую получает каждый из них. `GpuLaunch`:

<!-- sample: sdk/ZeroCSharp.Templates/content/zerogpu/Program.cs launch -->
```csharp
// Threadgroups of 256 threads, each with 256 ints of shared memory.
const uint group = 256;
var values = GpuBuffer<int>.Allocate(N);
var total = GpuBuffer<int>.Allocate(1);
int want = 0;
for (int i = 0; i < N; i++) { values.Span[i] = i % 10; want += i % 10; }
total.Span[0] = 0;
var launch = new GpuLaunch(N, group, (int)group * sizeof(int));
ms = Gpu.Run("Sum", launch, values, total);
int got = total.Span[0];
```

Это ядро нуждается в мощности двух нитевых групп и столько же интов памяти, сколько нитей.
`new GpuLaunch(threads)` одиноко, как `Gpu.Run("Name", threads, ...)`, делает нитевые группы такими же большими, как
Ядро позволяет, без памяти группы потоков.

<a id="2d-grids-a-tiled-matrix-multiply"></a>
## 2D сетки: плиточная матрица умножается

Сетка может иметь два измерения: `Gpu.ThreadX()` и `Gpu.ThreadY()`, `Gpu.LocalX()` и `Gpu.LocalY()`В хранилище `samples/Gpu.cs` Каждая 16 x 16 нитевая группа загружает плитку каждой матрицы в память нитевой группы, ждет и умножает оттуда, поэтому каждый элемент считывается из буферов 16 раз реже:

<!-- sample: samples/Gpu.cs matmul -->
```csharp
// Tiled: a Tile x Tile threadgroup loads one tile of a and one of b into
// threadgroup memory together (one element per thread), waits, and works on
// them from there, so each element of a and b is read from device memory
// n / Tile times instead of n. Needs n a multiple of Tile, threadgroups of
// Tile x Tile, and 2 * Tile * Tile floats of shared memory.
[RuntimeExport("MatMul")]
public static unsafe void MatMul(float* a, float* b, float* c, int n)
{
    float* tileA, tileB;
    // SAFETY (every block): the launch gives 2 tiles of shared memory;
    // x, y < Tile; row, col, t + x, t + y < n.
    unsafe { tileA = (float*)Gpu.Shared(); tileB = tileA + Tile * Tile; }
    int x = (int)Gpu.LocalX(), y = (int)Gpu.LocalY();
    int col = (int)Gpu.ThreadX(), row = (int)Gpu.ThreadY();
    float sum = 0;
    for (int t = 0; t < n; t += Tile)
    {
        unsafe
        {
            tileA[y * Tile + x] = a[row * n + t + x];
            tileB[y * Tile + x] = b[(t + y) * n + col];
        }
        Gpu.Barrier();
        for (int k = 0; k < Tile; k++)
            unsafe { sum += tileA[y * Tile + k] * tileB[k * Tile + x]; }
        Gpu.Barrier();
    }
    unsafe { c[row * n + col] = sum; }
}
```

Запуск представляет собой сетку `n` x `n` нити в 16 x 16 нитевых группах, с помещением для двух плиток:

<!-- sample: samples/Gpu.cs matmul-launch -->
```csharp
// An n x n grid of threads in Tile x Tile threadgroups; the tiled
// kernel also gets two tiles of floats of threadgroup memory.
var naiveLaunch = GpuLaunch.Grid(n, n, tile, tile);
int tileBytes = (int)(tile * tile) * sizeof(float);
var tiledLaunch = GpuLaunch.Grid(n, n, tile, tile, 2 * tileBytes);
Gpu.Run(nameof(Kernels.MatMul), tiledLaunch, a, b, tiled, n);
```

На M2 Max при 1024 x 1024 черепичное ядро занимает около 1,2 мс времени GPU, и такое же многократное чтение прямо из буферов 5,5 до 6 мс.

<a id="matrices-as-tensors"></a>
## Матрица как тензор

`GpuBuffer<T>.AsTensorSpan(rows, columns)` Буфер как бы является [тензор](use-tensors.md): вид,
не копия, то есть [Методы тензора](use-tensors.md) заполнять и читать саму память, которую использует GPU. Здесь трансляция записывает две матрицы прямо в буферы, черепичное ядро умножает их, и `Tensor.Dot` строка и столбец проверяет каждый элемент результата:

<!-- sample: samples/Gpu.cs tensors -->
```csharp
// Matrices as tensors over GPU buffers: the CPU fills a and b with the
// Tensor methods, writing straight into the memory the GPU reads (no
// copies), the tiled kernel multiplies them, and Tensor.Dot checks c.
static int CheckTensors()
{
    const int n = 256;
    var a = GpuBuffer<float>.Allocate(n * n);
    var b = GpuBuffer<float>.Allocate(n * n);
    var c = GpuBuffer<float>.Allocate(n * n);
    TensorSpan<float> ta = a.AsTensorSpan(n, n), tb = b.AsTensorSpan(n, n);

    // A column [n, 1] and a row [1, n], broadcast into the n x n buffers:
    // a[i, j] = column[i] + row[j], b[i, j] = column[i] * row[j].
    Tensor<float> column = Tensor.CreateFromShape<float>([n, 1]);
    Tensor<float> row = Tensor.CreateFromShape<float>([1, n]);
    for (int i = 0; i < n; i++)
    {
        column[i, 0] = i % 5 - 2;
        row[0, i] = i % 3 - 1;
    }
    Tensor.Add(column, row, ta);
    Tensor.Multiply(column, row, tb);

    const uint tile = Kernels.Tile;
    int sharedBytes = 2 * (int)(tile * tile) * sizeof(float);
    var launch = GpuLaunch.Grid(n, n, tile, tile, sharedBytes);
    Gpu.Run(nameof(Kernels.MatMul), launch, a, b, c, n);

    // c[i, j] is row i of a times column j of b; a column is a view of b
    // with stride n.
    ReadOnlyTensorSpan<float> tc = c.AsReadOnlyTensorSpan(n, n);
    int failures = 0;
    for (nint i = 0; i < n; i++)
    {
        var rowSlice = ta.Slice([new NRange(i, i + 1), NRange.All]);
        ReadOnlyTensorSpan<float> ai = Tensor.Reshape(rowSlice, [n]);
        for (nint j = 0; j < n; j++)
        {
            var columnSlice = tb.Slice([NRange.All, new NRange(j, j + 1)]);
            ReadOnlyTensorSpan<float> bj = Tensor.Reshape(columnSlice, [n]);
            if (Tensor.Dot(ai, bj) != tc[i, j] && failures++ < 5)
                Console.WriteLine($"Tensors: c[{i}, {j}] differs");
        }
    }
    Console.WriteLine(
        $"Tensors: {n} x {n} on the GPU, checked with Tensor.Dot");
    a.Free(); b.Free(); c.Free();
    return failures;
}
```

Ядро по-прежнему принимает указатели: тензор для стороны процессора, длины и шаги ядра знать.

<a id="atomics"></a>
## Атомная энергия

Атом меняет одно значение в памяти без потери изменения другого потока между ними. Он работает на буферах и на памяти нитевой группы и возвращает значение из предыдущего. Гистограмма с
16 миллионов байт и 256 счетчиков имеют много потоков, добавляемых к одному и тому же счетчику одновременно;
Память в нитевой группе означает, что буфер видит 256 атомов на нитевую группу вместо одного на байт:

<!-- sample: samples/Gpu.cs histogram -->
```csharp
// Threadgroup atomics first: each threadgroup of 256 counts into its own
// 256 bins in threadgroup memory, then adds them to the device bins, so
// device memory sees 256 atomics per threadgroup instead of one per byte.
// Needs threadgroups of 256 and 256 uints of shared memory.
[RuntimeExport("HistogramShared")]
public static unsafe void HistogramShared(byte* data, uint* bins)
{
    uint* local;
    // SAFETY (every block): the launch gives 256 uints of shared memory,
    // l < 256, and one thread per byte.
    unsafe { local = (uint*)Gpu.Shared(); }
    uint l = Gpu.LocalId();
    unsafe { local[l] = 0; }
    Gpu.Barrier();
    unsafe { Gpu.AtomicAdd(local + data[Gpu.ThreadId()], 1u); }
    Gpu.Barrier();
    uint count;
    unsafe { count = local[l]; }
    if (count != 0)
        unsafe { Gpu.AtomicAdd(bins + l, count); }
}
```

`Gpu.CompareExchange(location, value, comparand)` пишет `value` Только если память сохранится
`comparand`Как `Interlocked.CompareExchange` С его помощью ядро может сделать атомную операцию.
Металла нет, например, максимум поплавков:

<!-- sample: samples/Gpu.cs float-max -->
```csharp
// Compare-exchange: the largest element. Metal has no atomic max on
// floats, so each thread retries until its value isn't larger, or it
// wrote it with no other thread changing the maximum in between.
[RuntimeExport("FloatMax")]
public static unsafe void FloatMax(float* x, float* max)
{
    float value;
    int old;
    // SAFETY (both blocks): one thread per element; max is one float.
    unsafe { value = x[Gpu.ThreadId()]; old = *(int*)max; }
    int bits = BitConverter.SingleToInt32Bits(value);
    while (BitConverter.Int32BitsToSingle(old) < value)
    {
        int seen;
        unsafe { seen = Gpu.CompareExchange((int*)max, bits, old); }
        if (seen == old) break;
        old = seen;
    }
}
```

| Звони. | On |
|---|---|
| `AtomicAdd`, `AtomicSub`, `AtomicMin`, `AtomicMax` | `int*`, `uint*` (`AtomicAdd` также `float*`) |
| `AtomicAnd`, `AtomicOr`, `AtomicXor` | `int*`, `uint*` |
| `Exchange` | `int*`, `uint*`, `float*` |
| `CompareExchange` | `int*`, `uint*` |

<a id="what-a-kernel-can-use"></a>
## Что ядро может использовать

| Звони. | Что это такое |
|---|---|
| `ThreadId()`, `ThreadX()`, `ThreadY()` | Положение нити в сетке (`ThreadId` is `ThreadX`) |
| `LocalId()`, `LocalX()`, `LocalY()` | Его положение в своей нитевой группе |
| `GroupId()`, `GroupX()`, `GroupY()` | Положение группы потоков в сетке |
| `GroupSize()`, `GroupWidth()`, `GroupHeight()` | Размер группы потоков |
| `GridWidth()`, `GridHeight()` | Размер сетки |
| `Shared()` | Память группы потоков |
| `Barrier()` | Подождите, пока не появится группа потоков, и посмотрите, что она написала в память группы потоков. |

Кроме того, ядро может выполнять арифметику на целых числах и `float`, петли и ветви, а также загружает и хранит через свои буферы и память группы потоков. строение отвергает что-либо еще и называет его:

```text
ll2air: Kernels_App_Program__Scale: calls @Kernels_App_Program__Twice, which can't run on the GPU
```

Название метода в компилируемом коде: название проекта, затем класс и метод.

- **No `double`.** Металл не имеет 64-битных поплавков.
- **Никаких выделений, струн или объектов.** Ядро не имеет времени выполнения под ним.
- **Нет призывов к другим методам**, кроме тех, которые компилятор встраивает в ядро.
  Это ошибка, которая его называет.
- **No `stackalloc`**, или другие локальные компоненты, которые компилятор сохраняет в памяти, а не в регистрах: "использует
  "Стек (аллока)".
- **Параметры — это указатели или цифры.**Не структурами.

<a id="check-a-kernel-on-the-cpu"></a>
## Проверьте ядро на CPU

Ядро — это обыкновенное C# метод, так что программа может вызвать его на процессоре тоже. `Gpu.*` Звонки имеют стенды: `Gpu.SetThreadId(i)` Что устанавливает `ThreadId()` Возвращается для следующего вызова, и каждый поток является собственной нитевой группой. `samples/Gpu.cs` Проверяйте свои простые ядра таким образом:

```csharp no-sample
for (uint i = 0; i < N; i++)
{
    Gpu.SetThreadId(i);
    unsafe { Kernels.Add(a.Pointer, b.Pointer, cpu.Pointer); }
}
```

Ядро, которому нужны реальные нитевые группы (барьеры, нитевидная память, которая разделяет нитевые) не работает один поток за раз: проверьте его на простой C# Вместо этого, как и шаблон.

<a id="nvidia-gpus-cuda"></a>
## GPU NVIDIA (CUDA)

`<ZeroGpu>Cuda</ZeroGpu>` Создает ту же программу для Linuxс ядрами для графических процессоров NVIDIA.
экспериментально: ядра проверяются как PTX, код компилируется драйвером NVIDIA, но ни одно ядро еще не работает на графическом процессоре NVIDIA.Доклады от кого-то, у кого он есть, приветствуются.

```xml
<PropertyGroup>
  <ZeroGpu>Cuda</ZeroGpu>
  <ZeroTarget>linux-x64</ZeroTarget>   <!-- or linux-arm64 -->
</PropertyGroup>
```

Это нужно:

- **18 или более поздней версии с бэкэндом NVPTX**, который компилирует ядра в PTX. Linux
  Дистрибутивы имеют его (Ubuntu 24.04): `apt install clang`), а также собственные строит и
  Домашний пивоваренный `llvm`; Apple не клонирует. сборка ищет `clang`, `clang-22` вниз `clang-18`
  И Хоумбер, или заберет тот, что в `<ZeroCudaClang>`.
- **NativeAOT- LLVM**, как и для Metal: загружен на первую сборку, и запускается в Docker на Mac.
- Ничего из NVIDIA не построить. Программа открывает CUDA водитель`libcuda.so.1`когда начинается, то
  Он работает на любой Linux машина с водителем NVIDIA; на одной без водителя; `Gpu.Open()` возвращает ложные и
  Сказал почему. `ptxas`Из этого CUDA инструментарий, находится на `PATH`, сборка проверяет PTX с ним.

Ядра являются PTX для `sm_70` (Вольта, 2017) и позднее; `<ZeroCudaArch>` Выберите другой. CUDA Запускает сетку целыми блоками, поэтому каждое ядро начинается с окончания нитей, которые выходят за его пределы, так как Металл никогда не запускает их. CUDA управляемая память, которой делятся CPU и GPU, как и с Metal.

<a id="in-this-repository"></a>
## В этом репозитории

Репозиторий строит программы GPU без пакетов SDK:

```bash
./build.sh --gpu Gpu       # bin/gpu/Gpu
./run.sh --gpu Gpu
./test.sh --gpu
./test.sh --gpu-air        # any machine: the kernels up to AIR, no Metal
./build.sh --cuda-ptx Gpu  # the kernels as PTX, checked by ptxas
./build.sh --cuda Gpu      # bin/cuda/Gpu, for Linux with an NVIDIA GPU
```

CI работает `--gpu-air`, так как у его бегунов нет Металла: он ловит изменения, которые рерайтер AIR не понимает, но ничего после него. `--cuda`, который проверяет PTX с помощью `ptxas`Но ни у одного бегуна нет графического процессора NVIDIA, чтобы запустить его. `./test.sh --gpu` на Mac перед слиянием изменений в нулькор, `lib/` или компилятора.

`samples/Gpu.cs` имеет одиннадцать ядер: добавление, последовательность Collatz, SAXPY, редукция, равнина и
Умножение плиточной матрицы, гистограммы и атомы поплавка. Каждый проверяется против ЦП и синхронизируется с простым C# петля. [Цели](../../concepts/targets.md#the-gpu-metal) Объясняет, как работает сборка.

<a id="what-to-watch-out-for"></a>
## На что обратить внимание

- **Маленькая работа не стоит запуска.** Запуск стоит около 0,3 мс на M2 Max, начиная работу и заканчивая запуском.
  Добавление двух массивов из миллиона поплавков занимает GPU около 35 микросекунд, но
  целое `Gpu.Run` 250-700, в то время как один ядро процессора простого цикла занимает около 600: нет четкого выигрыша.
  Победа, когда каждый элемент имеет реальную работу, как умножение матрицы или последовательность Коллатца.
- **Имена ядер являются символами.** Программа экспортирует каждое ядро под своим именем, поэтому название, которое является одним из основных,
  Функция имеет`write`, `exp`) Стычки с ним. Выберите свои собственные имена.
- **Буферы до 2 ГБ.** Ядра компилируются для 32-битной цели, поэтому их смещения в
  Буфер 32-битный.
- **Threadgroup память небольшая**32 КБ на нитевидную группу на графических процессорах Apple.
- **Новый Xcode может сломать сборку**, поскольку AIR не задокументирован. Ошибка возникает `metal`.
