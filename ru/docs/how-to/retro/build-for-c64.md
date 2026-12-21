> Машинный перевод · [Оригинал](../../../../docs/how-to/retro/build-for-c64.md)

---
title: Build for the Commodore 64 index: 3
---

<a id="build-for-the-commodore-64"></a>
# Построено для Commodore 64

Ты хочешь C# программа для работы на Commodore 64: в VICE эмулятор Commodore, или на реальной машине. A C64 представляет собой 8-битный процессор 6502 на 1 МГц с 64 Кб памяти, из которых программа получает 50. C# строит для него, с классами, интерфейсами, дженериками, лямбдами, записями,
[арены](../../concepts/glossary.md#arena) Привет, мир - это 8 КБ. `.prg` файл, который
Базовые нагрузки и бега.

Какие изменения в том, сколько подходит: [Вместимость 50 КБ](fit-in-50-kb.md) С64 - это испытательный стенд этого проекта для жестких ограничений больше, чем платформа: то, что работает здесь, работает на каждой маленькой машине.

<a id="build-and-run"></a>
## Построить и запустить

Создайте проект с `dotnet new zero` ([Ваша первая программа](../../get-started/install-with-dotnet.md) Он имеет первые шаги и создает их с помощью `ZeroTarget=c64`:

```bash
dotnet new zero -o Hello
cd Hello
dotnet build -c Release -p:ZeroTarget=c64    # bin/Release/zero03/c64/Hello.prg
x64sc bin/Release/zero03/c64/Hello.prg        # runs it in VICE
```

The `.prg` Файл — это программа, файл загружается C64. `x64sc` Это VICE C64. Он загружает файл и запускает его. Программа `dotnet new zero` Делает запросы на ваше имя: введите его на клавиатуре C64 и нажмите RETURN, и он приветствует вас. `READY.` быстро, и `RUN` Проверь еще раз.

Чтобы каждый раз создавать для C64, поместите в файл проекта цель:

```xml
<Project Sdk="ZeroCSharp.Sdk/0.27.0">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <ZeroTarget>c64</ZeroTarget>
  </PropertyGroup>
</Project>
```

Перед первым строительством:

- **Первые инструменты загрузки сборки:** NativeAOT-ЛВМ и [llvm-mos](https://llvm-mos.org/)150 до
  250 Мб вместе ()[Цели, которые загружают инструменты](../platforms/build-for-another-target.md#targets-that-download-tools)).
- **На Mac нужен Docker.**
- **Linux Arm64 не может быть построен для C64** llvm-mos, компилятор для 6502, не имеет компилятора для
  Это. Linux x64, Windows x64 и Apple Silicon Mac могут быть использованы
- **Установите VICE самостоятельно:** `brew install vice` on macOS, `sudo apt install vice` Debian или
  Убунту. `dotnet run` не запускает эмулятор: откройте `.prg` В ВИСЕ.
- **Linux Дистрибутивы VICE без ПЗУ C64** (его основа, его керналя и его характер)
  У нас уже есть VICE из Homebrew, которые защищены авторским правом.
  [В репозитории нулевой формы](#in-this-repository) Он говорит, где его сценарии их получают.

An F# Проекты для C64 строятся таким же образом. [Написать программу в F#](../fsharp/write-fsharp.md#build-for-the-commodore-64) иметь `Paddles`, игра [ниже](#a-game)в F#.

<a id="run-on-a-real-machine"></a>
## Бег на реальной машине

A `.prg` файл - это то, что загружает C64. SD-карта для C64 принимает его таким, какой он есть. Для дисковода или другого эмулятора VICE `c1541` Инструмент помещает его на изображение диска:

```bash
c1541 -format "zero,01" d64 zero.d64 -write bin/Release/zero03/c64/Hello.prg hello
```

C64, тип `LOAD"*",8,1` и затем `RUN`Программа заканчивается на BASIC `READY.`и `RUN` Проверь еще раз.

Программа размером более 38 911 байт BASIC заканчивается пустой, как и после того, как вы ее загрузите. `NEW`, и вся память BASIC свободна: загрузите ее снова, чтобы запустить снова.

- **Скриншоты из C64 Ultimate**, включить REU в меню ([Память выше 64 Кб](#memory-beyond-64-kb-an-reu)),
  и загрузить в него файл из файлового браузера.
- **Проверено только в VICE.** На настоящий C64 пока ничего не работает. Маршрут изображения диска был проверен
  VICE с эмуляцией привода.

<a id="whats-different"></a>

<a id="what-works-and-whats-different"></a>
## Что работает, а что отличается

| Работает как везде | Заметки |
|---|---|
| Классы, интерфейсы, дженерики, лямбда, записи, союзы | Кроме указателей на общие методы по классам ([пределы](#limits)) |
| Арены, `ArenaList<T>`, `Dict`, струны | Каждый стоит места ()[Вместимость 50 КБ](fit-in-50-kb.md#what-each-feature-costs)) |
| `Console.WriteLine`, `In.ReadLine` | С помощью собственного редактора экрана C64 |
| `+ - * /`, `%`, `Sqrt`, `Floor`, `Ceiling`, `Truncate` и конверсии на `float` и `double` | В программном обеспечении, с теми же результатами, что и на других мишенях |
| `Math.Sin`, `Pow`, `Log` и тому подобное | От мусли, в а [Стоимость в размере](fit-in-50-kb.md#what-each-feature-costs) |
| [волокно](../../concepts/glossary.md#fiber) | На небольших стеках ([Вибрация на Commodore 64](../concurrency/use-fibers.md#fibers-on-a-commodore-64)) |
| `Clock`, `Stopwatch`, `Environment.TickCount64`, `Fiber.Sleep`Таймеры | В шестидесятых годах второй ([Часы](#the-kernals-interrupt-and-the-clock)) |

| Нет, нет. | Почему или что вместо этого |
|---|---|
| Аргументы программы, файлы, переменные среды | `Environment` переменных нет, библиотека `File` не связывает |
| нити | `Parallel.For` не связывает |
| Свидание | Часы начинаются, когда машина включена |
| Вызов функций C | Только те, которые определяет время выполнения C64, как `cs_<name>`и собственного проекта ([С и сборка](#c-and-assembly-of-your-own)) |

Ввод и вывод отличаются от ПК:

| | На C64 |
|---|---|
| Конец ввода | Клавиатура не имеет ни одной, а программы ждут одной. Линия, удерживающая только одну из них. `←` Ключ (вверху слева от клавиатуры) завершает вход, как это делает Ctrl-Z на DOS. |
| Читать строку | Линия за раз, отредактированная с помощью собственных ключей курсора C64 и переданная в RETURN. Линия - это максимум 80 символов. |
| Экран | 40 колонок. Текстовые отпечатки в наборе символов C64, с обоими корпусами. Персонажи за пределами ASCII выходят как что-то другое. |
| Неудача | Неудачный бросок или индекс вне диапазона, который не [`Catch.Run`](../../concepts/glossary.md#catch.run) Уловки заканчивают программу кодом выхода 134, который видит только эмулятор. Сообщение идет на экран. |

Программа, которая прекращается (а) `NullReferenceException`, индекс вне диапазона, `Environment.FailFast`) также указывает, где: в каких звонках он находился, в самом начале, см. стек процессора. На собственном экране C64 они являются адресами, `at $0A80 $19AF $089B ...`Первые два или три были помощниками, которые остановили программу. `Hello.prg.elf` рядом `Hello.prg`и `llvm-nm -n` В нем перечислены места, где начинается каждый метод: адрес принадлежит последнему методу, который начинается перед ним.

<a id="text-on-the-screen"></a>
## Текст на экране

`C64.Print` Поставляет текст в колонку и строку, в цвет, возвращает колонку после того, что напечатано,
Следующий звонок может идти оттуда. `C64.Clear` Наполняет экран цветом, `C64.Border` Цвета границы:

<!-- sample: samples/C64Demo.cs text -->
```csharp
static void Draw()
{
    C64.Clear(C64.Black);
    C64.Border(C64.Black);

    string title = "C# on the Commodore 64";
    for (int i = 0; i < title.Length; i++)
        C64.Print(9 + i, 2, title[i], C64.Red + i % 6);
    C64.Print(4, 4, "zero-mode .NET, no runtime, 6502", C64.LightGray);

    // Interface calls on objects from the heap.
    IShape[] shapes = { new Rect { W = 6, H = 7 }, new Circle { Radius = 10 } };
    for (int i = 0; i < shapes.Length; i++)
    {
        int column = C64.Print(4, 7 + i, shapes[i].Name, C64.Yellow);
        column = C64.Print(column, 7 + i, " area = ", C64.Yellow);
        C64.Print(column, 7 + i, shapes[i].Area());
    }

    // A generic list in an arena, filled with Fibonacci numbers.
    Arena arena = Arena.Create(1024);
    ArenaList<int> fib = ArenaList<int>.Create(arena, 16);
    int a = 0, b = 1;
    for (int i = 0; i < 16; i++)
    {
        fib.Add(a);
        int next = a + b;
        a = b;
        b = next;
    }
    int x = C64.Print(4, 11, "Fib: ", C64.LightGreen);
    for (int i = 0; i < fib.Count && x < 36; i++)
        x = C64.Print(x, 11, fib.Get(i)) + 1;

    // A lambda that captures a local.
    int offset = 1900;
    Func<int, int> year = n => n + offset;
    x = C64.Print(4, 13, "Lambda: 82 + 1900 = ", C64.LightBlue);
    C64.Print(x, 13, Apply(year, 82));

    x = C64.Print(4, 15, "32-bit int: 123456 * 789 = ", C64.LightRed);
    C64.Print(4, 16, 123456 * Opaque(789));

    C64.Print(4, 22, "Press a key to stop", C64.Gray);
}
```

`Console.WriteLine` и `In.ReadLine` Работайте как на любой цели, через собственный редактор экрана C64.
`C64.Print` занимает около 170 циклов процессора символ, из 20 000 в кадре, поэтому полная линия
Треть от общего числа.

<a id="sprites-and-the-picture"></a>
## Спрайты и картина

Форма спрайта составляет 63 байта, 21 ряд по 24 пикселя:

<!-- sample: samples/C64Demo.cs sprite -->
```csharp
// A ball, 24 pixels wide and 21 high: three bytes a row.
static ReadOnlySpan<byte> Ball => new byte[]
{
    0x00, 0x7E, 0x00,  0x03, 0xFF, 0xC0,  0x07, 0xFF, 0xE0,
    0x1F, 0xFF, 0xF8,  0x1F, 0xFF, 0xF8,  0x3F, 0xFF, 0xFC,
    0x7F, 0xFF, 0xFE,  0x7F, 0xFF, 0xFE,  0xFF, 0xFF, 0xFF,
    0xFF, 0xFF, 0xFF,  0xFF, 0xFF, 0xFF,  0xFF, 0xFF, 0xFF,
    0xFF, 0xFF, 0xFF,  0x7F, 0xFF, 0xFE,  0x7F, 0xFF, 0xFE,
    0x3F, 0xFF, 0xFC,  0x1F, 0xFF, 0xF8,  0x1F, 0xFF, 0xF8,
    0x07, 0xFF, 0xE0,  0x03, 0xFF, 0xC0,  0x00, 0x7E, 0x00,
};
```

`C64.Sprite(0, 0, Ball, C64.White)` показывает это, и `C64.MoveSprite` Пошевеливайся.

Два звонка ждут видео чипа:

- `C64.WaitLine` Подождет, пока он нарисует заданную линию картины.
  Меняет его с этой линии вниз, как делаются бары на границе.
- `C64.WaitFrame` Ждет нижней границы картины, момента, чтобы передвинуть вещи без мерцания.

<!-- sample: samples/C64Demo.cs loop -->
```csharp
// One frame: color bars down the border, then move the ball while the
// video chip is below the screen. Returns the ball's new position.
static void Frame(int frame, ref int x, ref int y, ref int dx, ref int dy)
{
    for (int line = 56; line < 248; line += 8)
    {
        C64.WaitLine(line);
        C64.Border(((line >> 3) + frame) & 15);
    }
    C64.WaitFrame();
    C64.Border(C64.Black);

    x += dx;
    y += dy;
    if (x <= 24 || x >= 320)
        dx = -dx;
    if (y <= 50 || y >= 229)
        dy = -dy;
    C64.MoveSprite(0, x, y);
}
```

<a id="the-screen-sprites-and-the-keyboard"></a>

<a id="keys-and-the-joystick"></a>
## Ключи и джойстик

| Звони. | дарить |
|---|---|
| `C64.ReadKey()` | Следующий ключ нажат, не дожидаясь, или 0, если никто не ждет |
| `C64.KeyHeld('w')` | Если ключ удерживается сейчас; несколько одновременно работают (движение и огонь) |
| `C64.Joystick` | джойстик в порту 2: `C64.Up`, `Down`, `Left`, `Right` и `Fire` добавлено |

`Paddles` Передвигает весло с W и S, или с джойстиком:

<!-- sample: samples/Paddles.cs joystick -->
```csharp
// W and S, or the joystick in port 2: -1 for up, 1 for down, 0 for neither.
static class Joystick
{
    public static int Direction()
    {
        int stick = C64.Joystick;
        if (C64.KeyHeld('w') || (stick & C64.Up) != 0)
            return -1;
        if (C64.KeyHeld('s') || (stick & C64.Down) != 0)
            return 1;
        return 0;
    }
}
```

<a id="any-address-peek-and-poke"></a>
## Любые адреса: Peek and Poke

`C64.Peek` и `C64.Poke` Позвоните по каждому адресу, и вы получите то, что стоит загрузка или магазин:
`C64.Poke(0xD020, 0)` компилировать в один `STA $D020`Звук делается таким образом: `Paddles` Играет он
эффекты и их мелодия путем записи регистров SID из `$D400`
([`samples/Paddles.cs`](https://github.com/OnurGumus/zero-csharp/blob/master/samples/Paddles.cs)).

Собственный код, который переключает память с процессорным портом в `$01` Нужно вернуть то, что там нашли.

<a id="the-kernals-interrupt-and-the-clock"></a>
## Прерывание КЕРНАЛ и часы

KERNAL - операционная система C64, в ПЗУ. Его прерывание сканирует клавиатуру, считает
`C64.Ticks` и мигает курсор 60 раз в секунду, примерно в десятую часть времени процессора.

Игра, которая читает ключи `KeyHeld` Можно выключить его, пока он играет:

```csharp no-sample
C64.KernalInterrupt = false;
```

- `ReadKey` не получает ничего, и `Ticks` Стоять на месте.
- Конец программы переключает прерывание обратно.

`Clock`, `Stopwatch`, `Environment.TickCount64`, `Fiber.Sleep` И таймеры считают одинаково
Шестидесятые. Они продолжают, пока прерывание отключено, десятую долю секунды за раз: затем они читают часы времени дня ЦРУ 2, которое подсчитывает циклы сети и не нуждается в прерывании.

- Выключение прерывания в первый раз запускает эти часы в 0.
- Таймеры ЦРУ 2 оставлены в покое, для RS-232 и для NMI.
- Код, который считывает часы времени суток, есть только в программах, которые выключают прерывание.

Часы начинаются, когда машина включена и считает шестьдесят секунды. Даты нет.

<a id="memory-beyond-64-kb-an-reu"></a>
## Память выше 64 Кб: REU

Блок расширения RAM добавляет память, которую 6502 не может адресовать: 1700 (128 КБ), 1764 (256 КБ), 1750 (512 КБ) или C64 Ultimate, до 16 МБ. `C64.Reu.Read` и `C64.Reu.Write` копировать между ним и собственной памятью C64, DMA, байтом цикла (КБ примерно за миллисекунду). Так программа может хранить гораздо больше данных, чем помещается в 50 КБ, и вносить то, что ей нужно по частям за раз:

<!-- sample: samples/C64Reu.cs reu -->
```csharp
Span<byte> bytes = stackalloc byte[300];
for (int i = 0; i < bytes.Length; i++)
    bytes[i] = (byte)(i * 7);
// Across the boundary between the first and the second 64 KB.
C64.Reu.Write(0xFF80, bytes);

Span<byte> back = stackalloc byte[300];
C64.Reu.Read(0xFF80, back);
```

- `C64.Reu.Size` - размер в байтах, 0 без REU. Измерение - это запись байта в девять
  Он подает и возвращает то, что было.
- Адрес, прошедший конец меньшего REU, обернут вокруг 0.
- В Вайсе, `-reu -reusize 512` Добавить один, и `-reuimage file` Сначала заполните его из файла:
  `x64sc -reu -reusize 512 bin/Release/zero03/c64/Hello.prg`.
- На C64 Ultimate включите REU в меню и загрузите файл в него из файлового браузера.

C64 также имеет 8 КБ оперативной памяти под КЕРНАЛЬНЫМ ПЗУМом: [Вместимость 50 КБ](fit-in-50-kb.md#kb-more-the-ram-under-the-kernal) Показывает, как его использовать.

<a id="a-game"></a>
## Игра

`Paddles` - игра в весло и мяч: вы против компьютера, сначала до 7 очков, с W и S или
джойстик в порту 2. Он воспроизводит мелодию на втором и третьем голосах SID (M выключает его) и его звуковые эффекты на первом.

<video controls preload="none" poster="../../img/c64-paddles.jpg" style="width:100%;max-width:720px;border-radius:8px" aria-label="Paddles running in VICE, with its music">
  <source src="../../img/c64-paddles.mp4" type="video/mp4" />
</video>

Экран заголовка, компьютер, играющий сам себя, и забитое очко, записанное в VICE с собственным звуком C64.

Его состояние — это рекорды, и профсоюзы говорят, кто двигает весло и к чему привел каждый кадр игры:

<!-- sample: samples/Paddles.cs unions -->
```csharp
// Who moves a paddle, and how fast.
readonly record struct Human(int Speed);
readonly record struct Computer(int Speed);
union Controller(Human, Computer);

// What a frame of play led to.
readonly record struct InPlay();
readonly record struct HitWall();
readonly record struct HitPaddle(Side Side);
readonly record struct Scored(Side By);
```

Игра в жанре Returns an `Outcome`И игра разбирает его с помощью `switch`:

<!-- sample: samples/Paddles.cs play -->
```csharp
// Plays the match until someone wins (returns true) or a key stops it:
// Q always, any key in a demo (returns false).
static bool Play(ref Match match, Controller left, Controller right, bool demo,
    int maxFrames = int.MaxValue)
{
    Screen.DrawCourt(match.Score);
    int pause = 50;    // a second before each serve
    for (; match.Frames < maxFrames; match.Frames++)
    {
        Screen.NextFrame();
        Screen.Place(match);
        int key = C64.ReadKey();
        if (key == 'm')
            Music.Toggle();
        else if (key == 'q' || (demo && key != 0))
            return false;
        if (pause > 0)
        {
            pause--;
            continue;
        }

        Outcome outcome = match.Step(left, right);
        if (!match.OnField)
            match.Strays++;
        switch (outcome)
        {
            case HitWall:
                Sound.Play(Effect.Wall);
                break;
            case HitPaddle:
                Sound.Play(Effect.Paddle);
                break;
            case Scored(var side):
                match.Score = match.Score.For(side);
                Screen.ShowScore(match.Score);
                Sound.Play(Effect.Point);
                if (match.Score.Winner is not null)
                    return true;
                match.Serve(towards: side.Opposite);
                pause = 50;
                break;
        }
    }
    return true;
}
```

`union Outcome(InPlay, HitWall, HitPaddle, Scored)` Он будет выделять 24 байта каждый кадр, который
[нулевой режим](../../concepts/glossary.md#zero-mode) Никогда не освобождается: 70 КБ в минуту, больше, чем машина
Так и есть. `Outcome` Он написан от руки, структура, которая держит свое дело в своих собственных полях.
`switch` и `return new HitWall();` выше работы над ним без изменений:

<!-- sample: samples/Paddles.cs struct-union -->
```csharp
// Outcome is a union too, written out by hand. `union Outcome(InPlay, ...)`
// would keep its case in a field of type object, so each of the 50 outcomes
// a second would be boxed, and zero mode never frees a box. This one keeps
// the case in its own fields. The compiler takes it for a union all the
// same: `return new HitWall();` goes through a constructor, and a switch
// through TryGetValue, so nothing is allocated.
[Union]
readonly struct Outcome : IUnion
{
    enum Case : byte { None, InPlay, HitWall, HitPaddle, Scored }

    readonly Case _case;
    readonly Side _side;    // HitPaddle's Side, Scored's By

    public Outcome(InPlay value) => _case = Case.InPlay;
    public Outcome(HitWall value) => _case = Case.HitWall;
    public Outcome(HitPaddle value) =>
        (_case, _side) = (Case.HitPaddle, value.Side);
    public Outcome(Scored value) => (_case, _side) = (Case.Scored, value.By);

    public bool HasValue => _case != Case.None;

    public bool TryGetValue(out InPlay value)
    {
        value = new();
        return _case == Case.InPlay;
    }

    public bool TryGetValue(out HitWall value)
    {
        value = new();
        return _case == Case.HitWall;
    }

    public bool TryGetValue(out HitPaddle value)
    {
        value = new(_side);
        return _case == Case.HitPaddle;
    }

    public bool TryGetValue(out Scored value)
    {
        value = new(_side);
        return _case == Case.Scored;
    }


    // What IUnion asks for. It boxes; nothing in the game calls it.
    public object? Value => _case switch
    {
        Case.InPlay => new InPlay(),
        Case.HitWall => new HitWall(),
        Case.HitPaddle => new HitPaddle(_side),
        Case.Scored => new Scored(_side),
        _ => null,
    };
}
```

`Controller` Остается обыкновенный союз: их два, сделанные один раз.

набирать `T` На экране заголовка игра один компьютер против компьютера и отчеты на нем. Матч один и тот же каждый раз, и программа проверяет, что он закончился победителем, что ничего не осталось на поле, и что игра ничего не выделила. Тесты проекта запускают его таким образом.

<a id="a-language-model"></a>
## Языковая модель

[`samples/C64Llm`](https://github.com/OnurGumus/zero-csharp/tree/master/samples/C64Llm) Прогоняет Карпаты
story260K, языковая модель с 260 000 параметров, на C64 с RAM Expansion Unit. F#только в целых числах, на `C64.Reu`, `C64.KernalRom` и `Kernels.DotI8`Вы вводите начало истории, и она продолжается с ней, примерно в минуту токен, рисуя каждый токен по его вероятности, так что каждая история новая:

<video controls preload="none" poster="../../img/c64-llm.jpg" style="width:100%;max-width:720px;border-radius:8px" aria-label="An F# language model telling a story on a Commodore 64, in VICE, sped up">
  <source src="../../img/c64-llm.mp4" type="video/mp4" />
</video>

23-токовая история, 28 минут C64 времени, записанная в VICE и ускоренная, с программой F# По пути. Та же программа отвечает на вопросы с другой моделью той же формы, обученной для нее, и говорит "Я не знаю". на что она не может знать, примерно 15 минут вопрос. В ее README говорится, как построить и запустить оба.

<a id="c-and-assembly-of-your-own"></a>
## C и сборка собственных

Некоторые петли слишком медленные или слишком большие, составленные из C# or F#Их арифметика 32-битная, которая
6502 делает байт за один раз. Проект может добавить C (`.c`) или сборка 6502 (`.s`собственной, которая
llvm-mos компилирует и оптимизирует с остальной частью программы. C# Для целей без него ([Написать C и сборку](../libraries/write-c-and-assembly.md)):

```xml
<ItemGroup>
  <ZeroNativeSource Include="kernels.c" ZeroTarget="c64"
                    Feature="MyGame.NativeKernels" />
</ItemGroup>
```

Функция `cs_<name>` Есть что `[DllImport("libc")]` `<name>` Позвоните, используйте Си. `long` для C#'s
`int` (C's `int` Здесь 16 битов, и указатели для указателей:

```c
long cs_sum_bytes(const unsigned char *p, long n)
{
    long sum = 0;
    for (unsigned char i = 0; i < (unsigned char)n; i++)
        sum += p[i];
    return sum;
}
```

<a id="watch-out-for"></a>

<a id="speed-and-limits"></a>
## Скорость и пределы

Сколько стоит время, при 1 МГц:

| Операция | Стоимость |
|---|---|
| `C64.Peek`, `C64.Poke` | Один груз или магазин |
| `C64.Print` | Около 170 циклов персонажа; полная линия составляет треть кадра (20 000 циклов). |
| Прерывание КЕРНАЛ | Примерно десятая часть времени процессора |
| `C64.Reu.Read`, `Write` | Байт цикла, КБ примерно за миллисекунду |
| Умножить два `int`s | Около 1100 циклов для двух 16-битных чисел[Быстрее умножение](fit-in-50-kb.md#faster-multiplication)) |

<a id="limits"></a>
### пределы

- **Программы, которые подходят, все еще могут исчерпать память.** `SmallFormats` Запас хода 4,1 КБ.
- **Длинный метод может быть слишком большим для llvm-mos.** В 6502 есть три регистра, и ошибка
  Затем сборка компилирует модуль этого метода отдельно и пытается снова.
  Если он все еще не работает, разделите метод.
- **Нет указаний на общие методы по классам.** `&Method<SomeClass>` - указатель "жирный", помеченный
  на верхнем бите 32, который 16-битный указатель не может удержать.
  Вместо этого позвоните по виртуальному методу общего класса.
  достигает таких вызовов через общий общий код: кортеж, содержащий класс, такой как `(string, int)`,
  как `Dictionary` or `HashSet` ключ или отсортирован. Используйте собственную структуру `IEquatable<T>`
  Вместо этого.
- **Сборка C64 всегда оптимизирована для размера.** `ZeroOptimizeFor` не применяется, и не
  `ZeroInstructionSet` и `ZeroDllImports`.
- **Версии компилятора представляют собой набор,** как для WebAssembly DOS и llvm-mos — это еще один.
- **Проверено только в VICE:** 3.10 на macOS, и 3.7.1 на Ubuntu 24.04 x64, где испытания проекта
  Пока что ничего не работает на реальном C64.

<a id="how-it-works"></a>
## Как это работает

C# Проходя через компилятор к LLVM бит-коду с NativeAOT-ЛЛВМ, как для WebAssembly и DOS
([Bitcode нацелен на](../../concepts/glossary.md#nativeaot-llvm-and-the-bitcode-targets)- Это
LLVM с генератором кода 6502 и библиотекой C для C64 компилирует и связывает его со временем выполнения C64 в C64. `.prg`.

```text
 C# / F#  --compiler-->  LLVM bitcode  --rewritten for the 6502-->  llvm-mos
                                                                       |
                         C64 runtime (C), your own C and assembly ---->+
                                                                       v
                                                                   Hello.prg
```

Компилированный код сохраняет ссылки на объект в [Теневой стек](../../concepts/glossary.md#shadow-stack) Код 2 КБ. llvm-mos сохраняет то, что не может поместить по фиксированным адресам на своем собственном мягком стеке, а собственный стек процессора, страница 1, содержит обратный адрес каждого вызова.
[Стеклянные](fit-in-50-kb.md#the-stacks) Они имеют свои размеры и как их изменить.

<a id="in-this-repository"></a>

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой, с клоном хранилища.

<a id="get-the-tools"></a>
### Получите инструменты

```bash
./setup.sh --c64
```

Это скачать NativeAOT-LLVM (совместно с `--wasm` и `--dos`) и
[llvm-mos](https://llvm-mos.org/) вводить `tools/`: 190 МБ скачать, 750 МБ распаковано. llvm-mos имеет
Строить для macOS и для x64 Linux. `setup.sh` Также проверьте, что он не может скачать:

- **The .NET SDK** (10 или более новых), для строительства `zero-bitcode` (`sdk/ZeroCSharp.Bitcode`), который переписывает
  выход компилятора для 6502.
- **Python 3**Для `c64/run.sh`, который вводит в эмулятор и считывает его выход.
- **Вайс**эмулятор Commodore (`x64sc`). `brew install vice` on macOS, `sudo apt install vice` on
  Debian или Ubuntu.

On Linux, `setup.sh` ROM C64 из собственного источника VICE
`tools/c64/vice-roms`и `run.sh` Виза на них указывает.

<a id="build"></a>
### строить

```bash
./build.sh --c64              # the samples that fit, into bin/c64/*.prg
./build.sh --c64 QuizStep2    # just one
./build.sh --c64 Strings      # any sample can be tried
./build.sh --c64 Paddles      # the game
```

Образец, который слишком большой, останавливает сборку с тем, насколько он слишком большой:

```text
zero-bitcode: Strings doesn't fit in a C64's memory:
  too big by 99789 bytes
```

Чтобы создать собственную программу, добавьте ее название к `C64_SAMPLES` in `build.sh`.

<a id="run-in-the-emulator"></a>
### Запуск в эмуляторе

```bash
./run.sh --c64 Refs                    # prints the output, exits with the program's code
./run.sh --c64 --window C64Demo        # shows the C64's screen, at its real speed
./run.sh --c64 --window Paddles        # play the game
./run.sh --c64 QuizStep2 < answers.txt # types the file into the C64's keyboard
./test.sh --c64                        # every C64 sample, compared with tests/expected
C64_VICE_OPTIONS="-reu -reusize 512" ./run.sh --c64 C64Reu   # with an REU
```

`./test.sh --c64` бегать `Paddles` с `T` Напечатано на экране заголовка. `./test.sh --c64` on
Все изменения. `run.sh` Типы, которые `←` строка после файла, чтобы закончить ввод. `c64/run.sh` VICE опционы с `C64_VICE_OPTIONS`.

C64 не имеет стандартного выходного и выходного кода, поэтому `run.sh --c64` Каждый персонаж, который печатает программа, проходит через одну функцию в `c64/runtime.c`, и монитор VICE регистрирует регистры процессора каждый раз, когда функция запускается: символ находится в регистре A. Среда выполнения записывает код выхода на адрес, который смотрит «картридж отладки» VICE, и VICE прекращает работу с ним. Машина работает так быстро, как позволяет хост, поэтому запуск занимает секунду или В ВИСЕ нет режима без окна; один открывается, минимизируется, для пробега. Linux Машина без экрана, например сервер или CI, дает ей виртуальный экран: `xvfb-run -a ./test.sh --c64` (`sudo apt install xvfb xauth`Пробег, который не закончился после
`C64_TIMEOUT` секунды времени C64 (по умолчанию 600) останавливаются и выходят с 124.

С `--window` Вы получаете саму машину: ее экран, звук и клавиатуру, на 1 МГц. Закройте окно до конца.

Программа, которая останавливается, показывает, где `run.sh --c64` как называются методы:

```text
NullReferenceException
  at Crash_Program__Read
  at Crash_Program__Outer
  at Crash_Program__Main
```

На экране самого C64 (англ.)`--window`или реальной машине) они остаются адресами;
`llvm-nm -n bin/c64/<Sample>.prg.elf` Список, с которого начинается каждый метод. Функции C C# Может позвонить
Это те, кто `c64/runtime.c` определяет.

См. также: [Вместимость 50 КБ](fit-in-50-kb.md), [Цели](../../concepts/targets.md#the-commodore-64) и [Построение для DOS](build-for-dos.md).
