> Машинный перевод · [Оригинал](../../../../docs/how-to/platforms/use-pico2-hardware.md)

---
title: Use a Pico 2's pins and buses index: 6
---

<a id="use-a-pico-2s-pins-and-buses"></a>
# Используйте булавки и автобусы Pico 2

Программа на микроконтроллере - это то, что к нему подключено: светодиод к свету, кнопка для чтения, датчик для запроса, дисплей для рисования. Чип Pico 2, RP2350, имеет аппаратное обеспечение для каждого из них: штифты, которые он может водить и читать, контроллеры для датчиков и дисплеев автобусов, таймеры, PWM, ADC, AC. Второе ядро и PIO, небольшие машины с состоянием, которые запускают протоколы, не имеющие контроллера. Эта страница принимает их по одному за раз. Для каждой части она говорит, для какой части, какие контакты она использует, C#Что вы видите, когда он работает.

[Строится для микроконтроллеров](build-for-microcontrollers.md) Оригинальное название: It Makes a Pico 2
проект, запускает его в эмуляторе и устанавливает на реальную плату.

<a id="run-an-example"></a>
## Проведите пример

Каждый пример на этой странице нуждается в реальном Pico 2. Эмулятор QEMU не имеет RP2350, поэтому он не может запускать булавки, автобусы или второе ядро (см.[Что тестировалось где](#what-has-been-tested-where)).

1. Создайте проект из `zeropico` Шаблон, как в
   [Запуск программы в эмуляторе](build-for-microcontrollers.md#run-a-program-in-the-emulator).
2. В его `Program.cs`Выберите, что такое шаблон `Program` классы удержания`s_ticks`, `OnTick`
   и телом, `Main`) и привести в качестве примера:

   - Пример, который является только утверждениями, идет внутрь. `Main`Перед тем как а `return 0;`.
   - Пример с собственными методами и областями (...)`Button`, `Ring`, `Core1`) ходит в класс
     beside `Main`, and `Main` calls that method: `Button(); return 0;`.

   Добавьте эти строки в верхней части:

   ```csharp no-sample
   using System.Device.Gpio;
   using System.Threading;
   using Hardware;
   using Rp2350;
   ```

3. Проведите часть так, как показывает раздел.
4. Установите его и посмотрите на его консоль, как в
   [Скачать игру Real Pico 2](build-for-microcontrollers.md#run-it-on-a-real-pico-2):

   ```bash
   dotnet run -p:ZeroRun=board
   ```

Имена есть .NETГде .NET Есть такая штука: `PinMode`, `PinValue` и `PinEventTypes` из
`System.Device.Gpio`, `I2cDevice`и `SpiDevice`методы, `PwmChannel`свойств,
`Parity` и `StopBits` из `System.IO.Ports`Собственные типы Pico 2 живут в... `Rp2350`
пространства имен и `RingBuffer` и `CriticalSection` in `Hardware`;
[ссылка](../../reference/index.html) У каждого члена есть.

<a id="the-pins"></a>
## Пинс

Два ряда контактов Pico 2 пронумерованы от 1 до 40 вокруг доски; большинство из них - это контакты GPIO, от GP0 до GP28, которые программа может вести на высоком (3.3 В) или низком (0 В) или читать. Эта страница называет номера GPIO; номера контактов доски находятся в скобках.

```text
             USB
      +--------------+
 GP0  | 1         40 |  VBUS
 GP1  | 2         39 |  VSYS
 GND  | 3         38 |  GND
 GP2  | 4         37 |  3V3_EN
 GP3  | 5         36 |  3V3 (out)
 GP4  | 6         35 |  ADC_VREF
 GP5  | 7         34 |  GP28
 GND  | 8         33 |  GND
 ...                 ...
 GP14 | 19        22 |  GP17
 GP15 | 20        21 |  GP16
      +--------------+
```

- **GP0 и GP1** - это UART консоли (зонд отладки). Оставьте их свободными.
- **GP25** Это собственный светодиод.

<a id="turn-a-pin-on-and-off"></a>
## Включи и выключи булавку.

Выходной штифт переключает все, что подключено к нему, включено и выключено. Этот пример мигает на собственный светодиод платы, поэтому ему не нужна проводка. `Pin.Open` прикладывает к программе штифт, как выход или вход:

<!-- sample: samples/PicoHardware.cs blink -->
```csharp
Pin led = Pin.Open(25, PinMode.Output);  // the Pico 2's own LED
for (int i = 0; i < 10; i++)
{
    led.Toggle();
    Fiber.Sleep(250);                    // milliseconds
}
```

**Что ты видишь:** Светодиод поворачивается десять раз, каждую четверть секунды: пять миганий в два и один миг в секунду.
Полсекунды. `Fiber.Sleep(250)` выжидает 250 миллисекунд; внутри
[волокно](../../concepts/glossary.md#fiber) Это позволяет другим волокнам работать тем временем.

`High`, `Low` и `Toggle` каждый из них является одним магазином для блока SIO чипа: с постоянным числом контактов,
`mov` и `str`Сначала нечего читать, между ними не может быть перерыва.

<a id="read-a-button"></a>
## Прочти кнопку

Входной штифт сообщает программе, подключает ли что-то к 3.3 В или к земле. Кнопка соединяет штифт с землей при нажатии. Ненажатый штифт подключен к ничему и считывает все, что он поднимает, поэтому `PinMode.InputPullUp` включает резистор внутри чипа, который тянет его до 3,3 В: он читает `High` Пока кнопка не нажмет на него `Low`.

```text
 GP15 [20] ----+
               |
             [   ]  button
               |
 GND  [18] ----+
```

Вместо того, чтобы читать его снова и снова, `OnChange` Каждый раз, когда пин-код изменяется, он вызывает метод:

<!-- sample: samples/PicoHardware.cs button -->
```csharp
static int s_presses;

// Runs in an interrupt, each time GP15 falls: the button went down.
static void OnPressed(Pin pin, PinEventTypes events)
{
    Interlocked.Increment(ref s_presses);
}

static void Button()
{
    Pin button = Pin.Open(15, PinMode.InputPullUp);
    Console.WriteLine(button.Read() == PinValue.Low
        ? "pressed" : "not pressed");
    // SAFETY: OnPressed is a static method; it lives as long as the program.
    unsafe { button.OnChange(PinEventTypes.Falling, &OnPressed); }
    while (Volatile.Read(ref s_presses) < 5)
        Board.WaitForInterrupt();            // sleep until it changes
    Console.WriteLine("pressed 5 times");
}
```

**Что ты видишь:** `not pressed` (или) `pressed`Если вы держите кнопку, как она начинается, то после
Пять прессов, `pressed 5 times`.

`OnPressed` выполняется в перерыве: между любыми двумя инструкциями остальной части программы, как только
Сохраните его коротким (счет, установить флаг), не выделяйте или распечатайте в нем, и обменивайтесь данными с основной программой через статические поля, читаемые и написанные с помощью `Volatile` or `Interlocked`В сборке проверяется часть этого: предупреждение ZERO027 сообщает об обработчике, который выделяет или может ждать блокировки, в своем собственном коде или в том, что он называет, и `[NoAlloc]` or `[NoLock]` Помощник вашего клиента получает тот же чек
([Запуск кода на таймере](build-for-microcontrollers.md#run-code-on-a-timer-interrupts)).
`Board.StartTicks` Руководители, как в [Кольцевой буфер пример](#share-data-with-an-interrupt-handler),
Проверяются одинаково.

- **Отскок:** Настоящая кнопка отскакивает, закрываясь и открываясь несколько раз за миллисекунду; программа
  При этом, что нужно считать прессы, точно игнорируются изменения, которые наступают слишком рано после последнего.

<a id="talk-to-a-sensor-over-i2c"></a>
## Поговорите с датчиком I2C

I2C позволяет одной паре проводов нести множество устройств: датчики температуры и давления, большинство небольших дисплеев. Два провода - SDA (данные) и SCL (часы), и каждое устройство отвечает по своему адресу. Автобусу нужны подтягивающие резисторы, которые практически всегда имеют выключательные платы.

```text
 Pico 2              sensor
 3V3  [36] -------- VCC
 GND  [38] -------- GND
 GP4  [6]  -------- SDA
 GP5  [7]  -------- SCL
```

<!-- sample: samples/PicoHardware.cs sensor -->
```csharp
I2cController i2c = I2cController.Open(0, sdaPin: 4, sclPin: 5);
I2cTarget sensor = i2c.Target(0x76);     // a BME280's address
Span<byte> id = stackalloc byte[1];
I2cError error = sensor.TryWriteRead([0xd0], id); // register 0xd0
if (error == I2cError.None)
    Console.WriteLine($"chip id 0x{id[0]:x2}");  // 0x60: a BME280
else if (error == I2cError.AddressNotAcknowledged)
    Console.WriteLine("nothing answers at 0x76: check the wiring");
else
    Console.WriteLine("the bus failed (no pull-ups?)");
```

**Что ты видишь:** с подключенным датчиком BME280, `chip id 0x60`По этому адресу ничего нет,
Линия, которая говорит проверить проводку.

`WriteRead` записывает номер регистра и читает его значение, не отпуская автобус, как большинство
Датчики хотят.

- **Ошибки:** тот `Try` Методы возвращают то, что пошло не так, как `I2cError` (не отвечает по адресу, а)
  отказали байтом, другой контроллер взял автобус, тайм-аут; `Read`, `Write` и `WriteRead` бросать
  `IOException` Вместо этого, как .NETПравда.
- **.NET IoT Водители:** Водитель, написанный для .NET IoT (dotnet/iot) - берет
  `System.Device.I2c.I2cDevice`: `sensor.AsSystemDevice()` Дай ему один.

<a id="send-and-receive-over-a-serial-line"></a>
## Отправляйте и получайте по серийной линии

UART посылает байты по одному биту за раз на одном проводе и принимает на другом. Модули GPS, другие платы и USB-серийные адаптеры говорят таким образом. Пересекайте провода: TX одной стороны идет на RX другой.

```text
 Pico 2              the other side
 GP4  [6]  (TX) ---> RX
 GP5  [7]  (RX) <--- TX
 GND  [8]  -------- GND
```

<!-- sample: samples/PicoHardware.cs serial -->
```csharp
Uart uart = Uart.Open(1, txPin: 4, rxPin: 5, baudRate: 9600);
uart.Write("hello\r\n");
while (true)
{
    int b = uart.ReadByte();             // waits for one
    uart.WriteByte((byte)b);             // and sends it back
}
```

**Что ты видишь:** С другой стороны, в 9600 бод, `hello`И каждый байт, который он посылает, возвращается.
Программа работает до тех пор, пока вы не остановите ее.

- **Консоль UART:** UART0 на GP0 и GP1 - это консоль программы; используйте UART1 или UART0 на
  другие булавки.
- **Ожидание байтов:** чип сохраняет 32 принятых байта; `DataAvailable` Он говорит, что кто-то ждет.

<a id="talk-to-a-display-or-memory-over-spi"></a>
## Поговорите с дисплеем или памятью через SPI

SPI соединяет дисплеи, SD-карты и флэш-чипы. Он быстрее I2C и имеет провод в направлении плюс часы, а чип выбирает для каждого устройства.

```text
 Pico 2              device
 GP18 [24] -------- SCK (clock)
 GP19 [25] -------- MOSI / SDI / DIN
 GP16 [21] -------- MISO / SDO
 GP17 [22] -------- CS
 3V3  [36] -------- VCC
 GND  [23] -------- GND
```

<!-- sample: samples/PicoHardware.cs spi -->
```csharp
SpiController spi = SpiController.Open(0, sckPin: 18, txPin: 19,
    rxPin: 16, chipSelectPin: 17, clockFrequency: 1_000_000);
Span<byte> answer = stackalloc byte[4];
spi.TransferFullDuplex([0x9f, 0, 0, 0], answer); // "who are you?"
Console.WriteLine($"{answer[1]:x2} {answer[2]:x2} {answer[3]:x2}");
```

**Что ты видишь:** с подключенным флэш-чипом, тремя байтами в шестнадцатеричном: его производитель и его часть.

Каждый байт приносит байт обратно. `0x9f` просит флэш-чип для своего производителя и его части; выбор чипа идет низко вокруг каждой передачи, как хочет большинство устройств. .NET IoT водитель,
`spi.AsSystemDevice(settings)` дает `System.Device.Spi.SpiDevice`.

<a id="dim-an-led"></a>
## Дим светодиод

Светодиод включен или выключен; затемнение означает его переключение быстрее, чем глаз может следовать, и изменение количества каждого цикла, в котором он включен. PWM-аппаратное обеспечение выполняет переключение, поэтому программа только устанавливает долю.

```text
 GP15 [20] ---[ 330 Ω ]---|>|--- GND [18]
                          LED (long leg towards the resistor)
```

<!-- sample: samples/PicoHardware.cs fade -->
```csharp
PwmChannel led = PwmChannel.Open(15, frequency: 1000, dutyCycle: 0);
led.Start();
for (int step = 0; step <= 100; step++)
{
    led.DutyCycle = step / 100.0;        // 0: off .. 1: fully on
    Fiber.Sleep(20);
}
led.Stop();
```

**Что ты видишь:** Светодиод полностью включается в течение примерно двух секунд (101 шаг по 20 мс).

- **Другие виды использования:** Сервоприводы, контроллеры скорости двигателя и гудки также используют PWM: сервопривод требует 50 Гц и более.
  пульс от 5 до 10% от каждого периода.
- **Пары:** Два штифта пары (GP14 и GP15, скажем) имеют общую частоту.

<a id="measure-a-voltage-and-the-chips-temperature"></a>
## Измерьте напряжение и температуру чипа

ADC превращает напряжение на GP26, GP27 или GP28 в число от 0 (0 В) до 4095 (3.3 В): потенциометр, датчик света, аккумулятор через делитель. Чип также имеет датчик температуры, который не нуждается в проводке.

<!-- sample: samples/PicoHardware.cs temperature -->
```csharp
double celsius = Adc.ReadTemperature();
int raw = Adc.Read(0);                   // GP26: 0 .. 4095
Console.WriteLine($"{celsius:F1} C, GP26 at {raw * 3.3 / 4096:F2} V");
```

**Что ты видишь:** одна линия с температурой чипа в градусах Цельсия и напряжением на GP26.

Первое чтение запускает 48 МГц часы, которые нужны ADC; программа, которая никогда не читает, не платит за это.

<a id="share-data-with-an-interrupt-handler"></a>
## Обмен данными с обработчиком прерываний

Обработчик прерываний может находиться между любыми двумя инструкциями основной программы. Обработчик, который пишет несколько полей, в то время как программа читает их, может оставить программу, видя половину обновления.
`RingBuffer` Это очередь ровно для одного писателя и одного читателя, который никогда не запирается: обработчик пишет:
Программа читает, и ни один не ждет другого.

Здесь таймер вызывает обработчика 100 раз в секунду, через `Board.StartTicks`
([Запуск кода на таймере](build-for-microcontrollers.md#run-code-on-a-timer-interrupts)):

<!-- sample: samples/PicoHardware.cs ring -->
```csharp
static readonly RingBuffer<int> s_samples = new(64);
static int s_count;

// 100 times a second, in an interrupt: write, never wait.
[UnmanagedCallersOnly]
static void OnTick()
{
    s_count++;
    s_samples.TryWrite(s_count);             // false (dropped) if full
}

static void Ring()
{
    // SAFETY: a static [UnmanagedCallersOnly] method.
    unsafe { Board.StartTicks(100, &OnTick); }
    int got = 0;
    while (got < 300)
    {
        while (s_samples.TryRead(out int sample))
        {
            got++;
            if (sample % 100 == 0)
                Console.WriteLine(sample);
        }
        Board.WaitForInterrupt();
    }
    Board.StopTicks();
}
```

**Что ты видишь:** `100`, `200` и `300`, секунду отдельно: программа печатает каждый сотый образец
Руководитель написал.

Когда обе стороны должны изменить несколько полей вместе, `CriticalSection` Удерживает прерывания на этом ядре (и удерживает другое ядро) в течение нескольких строк: `using (s_lock.EnterScope()) { ... }`Держите его коротким; каждый перерыв ждет его.

- **Статические конструкторы:** Если программа имеет обработчик, статические конструкторы работают с прерываниями.
  не останавливаться, чтобы ни один обработчик не нашел половину сделанной.
  Для чего-то, что делает обработчик: выжидает в `Main`.
- **`Lazy<T>`:** Если хозяину нужен `Lazy<T>` значение, инициализировать его перед включением прерывания.
  Обработчик может прочитать готовое значение, но он не может ждать фабрику, которая уже работает.

<a id="use-the-second-core"></a>
## Используйте второе ядро

RP2350 имеет два ядра, поэтому два блока могут работать одновременно. `Multicore.LaunchCore1` Начинается C# второй способ, который выполняется одновременно с `Main`:

<!-- sample: samples/PicoHardware.cs core1 -->
```csharp
static readonly RingBuffer<int> s_results = new(16);

// Core 1: work, no printing, no new objects; results through a ring.
[UnmanagedCallersOnly]
static void Core1Main()
{
    for (int n = 2; n < 1000; n++)
    {
        bool prime = true;
        for (int d = 2; d * d <= n && prime; d++)
            prime = n % d != 0;
        if (prime)
            while (!s_results.TryWrite(n)) { }
    }
    while (!s_results.TryWrite(0)) { }       // done
}

static void Core1()
{
    // SAFETY: a static [UnmanagedCallersOnly] method.
    unsafe { Multicore.LaunchCore1(&Core1Main); }
    int count = 0;
    while (true)
    {
        if (!s_results.TryRead(out int prime))
            continue;
        if (prime == 0)
            break;
        count++;
    }
    Console.WriteLine($"core 1 found {count} primes below 1000");
}
```

**Что ты видишь:** `core 1 found 168 primes below 1000`.

Core 1 соблюдает правила обработчика прерываний: нет печати и нет `new` (консоль и куча были написаны для одного ядра; оба останавливают программу сообщением, если ядро 1 использует их.) Он передает свои результаты ядру 0 через `RingBuffer`, `Volatile` и `Interlocked`или а `CriticalSection`.

<a id="run-your-own-protocol-on-pio"></a>
## Запустите свой собственный протокол на PIO

Некоторые устройства, такие как светодиоды WS2812, хотят сигналы с точным временем, которое не производит ни один контроллер на чипе. PIO делает их: три блока из четырех крошечных машин состояния, каждая из которых работает по своей собственной программе, одна инструкция по тактовому циклу, на штифтах. Он также может добавлять последовательные порты за пределы собственного чипа. Программы написаны на пьясме, языке пико-сдка. `.pio` Файлы, которые
`PioProgram.Assemble` читает:

<!-- sample: samples/PicoHardware.cs pio -->
```csharp
PioProgram square = PioProgram.Assemble("""
    .program square
    .wrap_target
        set pins, 1 [31]
        set pins, 0 [31]
    .wrap
    """);
PioStateMachine sm = PioStateMachine.Start(square, new PioConfig
{
    SetPinBase = 15, SetPinCount = 1,     // drives GP15
    Frequency = 6400,                    // 64 cycles: 100 Hz
});
```

**Что ты видишь:** GP15 включается и выключается 100 раз в секунду, приводимая в действие государственной машиной.
Полный пример, затем подождет пять секунд (...)`Fiber.Sleep(5000)`) и останавливает машину
`sm.Stop()`.

`Put` и `Get` Пройти через FIFO каждой машины; `DmaChannel` передвигает весь буфер в или из одного
без процессора (...)`dma.Write<uint>(pixels, sm.TxFifoAddress, sm.TxRequest)`).

<a id="the-console-over-usb"></a>
## Консоль через USB

С `UsbSerial.Start`Собственный USB-порт платы становится последовательным портом на компьютере, и консоль тоже туда идет: нет Debug Probe, нет проводки.

<!-- sample: samples/PicoHardware.cs usb -->
```csharp
UsbSerial.Start();
while (!UsbSerial.IsConnected)           // until a terminal opens it
    Board.WaitForInterrupt();
Console.WriteLine("hello over USB");
string? line = Console.ReadLine();
Console.WriteLine($"you typed {line}");
```

**Что ты видишь:** на Mac, `screen /dev/cu.usbmodem* 115200` Открывается порт (Ctrl-A K, чтобы выйти).
Терминал показывает `hello over USB`Напишите строку, и она ответит `you typed` и линия.

Выход ждет, пока терминал открывает порт и сбрасывается, пока никто не делает, поэтому незаблокированный кабель никогда не останавливает программу.

<a id="what-has-been-tested-where"></a>
## Что тестировалось где

QEMU, который запускает все остальные образцы, не имеет RP2350: он проверяет то же самое на своих платах.
(процессор, контроллер прерывания, контроллер SPI, ассемблер PIO, кольцевой буфер и
Критический раздел. Пины, I2C, UART, PWM, ADC, PIO, DMA, второе ядро, USB и часы 150 МГц работают только на чипе, а программы тестирования репозитория `Pins`, `Buses`, `Cores`, `Pio` и
`UsbConsole` Если на доске не работает, то это ошибка, о которой нужно сообщить.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой, с клоном хранилища.

Каждый пример на этой странице является частью `samples/PicoHardware.cs`Постройте его, затем запустите одну часть на доске с его проводкой на месте; без части, он мигает светодиод и печатает температуру:

```bash
./build.sh --pico2 PicoHardware
./run.sh --pico2 --board PicoHardware button    # or sensor, serial, spi, fade,
                                                # ring, core1, pio, usb
```

Чеки, названные в [Что тестировалось где](#what-has-been-tested-where) есть
`samples/Pins.cs`, `Buses.cs`, `Cores.cs`, `Pio.cs` и `UsbConsole.cs`.
