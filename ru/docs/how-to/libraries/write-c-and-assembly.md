> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/write-c-and-assembly.md)

---
title: Write C and assembly index: 3
---

<a id="write-c-and-assembly"></a>
# Написать C и сборку

Иногда C# процессор имеет команду, которую компилятор никогда не излучает
(счетчик цикла, регистр сопроцессора), цикл 6502 в три раза быстрее, написанный вручную, или
В C уже существует рутина, в проект можно добавить собственный C (`.c`) или сборка (`.s`, `.S`) для целей, которые в этом нуждаются, и сохранить C# Для всех остальных целей, в одной программе.

<a id="the-problem-one-program-many-targets"></a>
## Проблема: одна программа, много целей

Программа, которая требует рутины, написанной для 6502, все еще должна быть построена для одного процессора. Linux, Windows и WebAssemblyТам, где такой рутины не существует.
`if (OperatingSystem.IsLinux())` Не помогает: на Linux, macOS и Windows Этот чек работает, когда
Программа делает, поэтому вызов все еще в программе, и ссылка не работает на имя, которое она не может найти:

```text
  if (OnTheC64) NativeSum(...)      linked on every target
  else          C# loop                 |
                                        v
  Linux link:   undefined symbol: zn_sum_bytes
```

<a id="how-it-works-a-switch-decided-at-build-time"></a>
## Как это работает: переключатель решился на время сборки

Звонок находится за переключателем функций, свойством, которое компилятор заменяет константой. Строка устанавливает переключатель на истинный только для целей, которые компилируют нативный файл, а на других компилятор оставляет вызов и импорт с ним, даже в сборке Debug:

```text
                   HasNativeSum     the program has
  c64, cx16           true          NativeSum, from the .s file
  pico2, r4           true          NativeSum, from the .S file
  everything else     false         the C# loop, no import
```

The C# сторона объявляет переключатель, импорт и C# Это работает везде:

<!-- sample: samples/SmallNativeSource.cs switch -->
```csharp
static class Bytes
{
    // True only in the builds that compile a ZeroNativeSource
    // with Feature="Samples.Bytes.NativeSum".
    [FeatureSwitchDefinition("Samples.Bytes.NativeSum")]
    static bool HasNativeSum => false;

    [DllImport("libc", EntryPoint = "zn_sum_bytes")]
    static unsafe extern int NativeSum(byte* bytes, int count);

    public static int Sum(ReadOnlySpan<byte> bytes)
    {
        if (HasNativeSum)
        {
            unsafe
            {
                // SAFETY: the routine reads count bytes of the span.
                fixed (byte* p = bytes)
                    return NativeSum(p, bytes.Length);
            }
        }
        int sum = 0;
        foreach (byte b in bytes)
            sum += b;
        return sum;
    }
}
```

Проект называет файлы, цели, для которых каждый из них предназначен, и переключатель, который они включают:

```xml
<ItemGroup>
  <ZeroNativeSource Include="sum-6502.s" ZeroTarget="c64;cx16"
                    Feature="Samples.Bytes.NativeSum" />
  <ZeroNativeSource Include="sum-arm.S" ZeroTarget="pico2;r4"
                    Feature="Samples.Bytes.NativeSum" />
</ItemGroup>
```

`ZeroTarget` берет одну или несколько целей, разделенных полуколонами, в любом случае; имя, которое не является
Цель останавливает строительство ()`ZERO021`Без него. `ZeroTarget`, файл для каждой цели. Несколько файлов могут включать один и тот же переключатель, по одному на процессор.

A `Feature` Должно быть, это имя `[FeatureSwitchDefinition]` в программе, библиотеках, которые она использует, или собственных SDK (в том числе и в других приложениях).`Zero.DebugChecks`или остановки (постройки)`ZERO029`; переключатель, названный только в
`ILLink.Substitutions.xml` Если опечатать в любом имени, то выключатель ничего не включает:
вызов и рутина будет исключена, и программа будет работать в режиме C# Обычная программа никогда не вызывает ошибок: ссылка оставляет его, как и любой неиспользованный код.

In F#Положи `[<NoCompilerInlining>]` на выключателе, иначе F# Компилятор может заменить вызов резервным копированием до того, как нативный компилятор увидит переключатель (предупреждение ZERO031). [Писать F#](../fsharp/write-fsharp.md#call-a-native-source).

`#include` и `.include` находить файлы рядом с источником, по относительным путям в любом месте проекта, и
В папках с меткой `ZeroNativeIncludePath` Каждый файл, который был включен в исходный код, когда он был в последний раз скомпилирован, является входом сборки: изменение одного создает программу снова.

<a id="the-functions-name"></a>
## Название функции

`[DllImport("libc")]` с `EntryPoint = "zn_sum_bytes"` Звонки:

| Цель | Функция в вашем файле |
|---|---|
| Linux, WindowsAndroid, UEFI, `pico2`, `r4` | `zn_sum_bytes` |
| `osx-arm64`, `iossimulator-arm64` | `zn_sum_bytes` в C, `_zn_sum_bytes` в сборке (префикс Apple для имен C) |
| `c64`, `cx16` | `cs_zn_sum_bytes` (приставка 6502 для выполнения) C# импорта |

На C64 и X16, объявляют аргументы указателя и результаты с типом указателя, таким как:
`byte*` in C# or F#SDK отказывается `nint`, `nuint`, `IntPtr`, `UIntPtr`и F#'s
`nativeint` и `unativeint` пройденная по стоимости в импорте (ZERO032).
Они до 32-битных целых чисел, которые используют разные регистры от 16-битных указателей.Проверка охватывает импортные декларации в вашем проекте и нулевые библиотеки, даже неиспользуемые.

Префикс вашего собственного, например, `zn_`, держит имя подальше от библиотеки Си. На 6502, С `int` is
16 бит: C#'s `int` Это С'с `long`.llvm-mos передает указатель в `__rc2` и `__rc3`, a `long` в A, X,
`__rc4` и `__rc5` (сначала низкий байт) и возвращает `long` в A, X, `__rc2` и `__rc3`Кортекс-М
Рутина следует конвенции призыва оружия (аргументы в `r0`-`r3`В результате `r0`) и является кодом большого пальца:

```asm
// int zn_answer(void) for a Cortex-M
    .syntax unified
    .thumb
    .text
    .globl zn_answer
    .type zn_answer, %function
    .thumb_func
zn_answer:
    movs r0, #90
    bx lr
```

```asm
; int zn_answer(void) for the C64 and the X16
    .text
    .globl cs_zn_answer
cs_zn_answer:
    lda #90
    ldx #0
    stx __rc2
    stx __rc3
    rts
```

Сырой машинный код поступает в те же файлы, что и `.byte` линии.

Образец `Bytes.Sum` Имеет оба:
[суммарный 6502.s](https://github.com/OnurGumus/zero-csharp/blob/master/samples/native/SmallNativeSource/sum-6502.s)
и [стрельба.](https://github.com/OnurGumus/zero-csharp/blob/master/samples/native/SmallNativeSource/sum-arm.S)Тесты репозитория выполняются на C64, Pico 2 и Uno R4 (и на X16, где установлен его эмулятор; у CI его нет), а также на платформе. C# В других странах и ожидать одинакового результата от обоих.

<a id="where-it-works"></a>
## Где это работает

C64, Commander X16, Pico 2 и Uno R4 компилируют файлы проекта с помощью компилятора, который они уже используют (llvm-mos, Arm Toolchain for Embedded), с остальной частью программы. Linux, Windows, macOS, симулятор iOS, Android и UEFI компилировать их с помощью уже нажатия на машину, и связать объекты с программой. Функции ничего не вызывают, как для C#.

Этот кланг был найден первым: `clang` or `clang-22` ... `clang-15` на `PATH`Xcode's, Homebrew's `llvm`и так далее Windows LLVM's Installer вставляет в `Program Files`.Ему нужен бэкэнд цели (x86-64 или AArch64; сборки Apple и LLVM имеют оба). `ZeroClang` Без них сборка, имеющая файлы для своей цели, останавливается и говорит, как установить один:

```text
  Linux     apt install clang
  macOS     xcode-select --install
  Windows   winget install LLVM.LLVM
```

Сборка, и С, включающая только собственные заголовки и кланг (`stdint.h`, `stddef.h`), построены из любой машины для любой цели. С, которая включает заголовки библиотеки С (`stdio.h`) нуждается в них для цели, которая имеет кланг для системы, на которой она работает: построить это для машины, на которой вы находитесь, или дать элементу
`ZeroTarget`.

<a id="watch-out-for"></a>
## Берегись,

- **Имя переключателя должно совпадать.** A `Feature` что нет `[FeatureSwitchDefinition]` Объявляют остановки
  Строить ()`ZERO029`); переключатель, который является истинным без файла, не дает ссылки на отсутствующее имя.
- **The C# Это ссылка.** Каждая цель без файла запускает его, поэтому он должен оставаться правильным.
  И это при сравнении обоих видов мишеней.
- **Файл компилируется для каждой цели в его `ZeroTarget`.** Один файл для C64 и X16 должен быть
  Подходит для обеих машин. `.S` Файл для нескольких систем может быть выбран с помощью препроцессора: `__x86_64__`,
  `__aarch64__`, `__APPLE__` (Перенаправлено с `_` перед именами, `_WIN32`.
- **x64 имеет два стандарта вызова.** Windows и UEFI Приведите первые аргументы в `rcx`, `rdx`, `r8`
  и `r9`; Linux, macOS Android в `rdi`, `rsi`, `rdx`, `rcx`, `r8` и `r9`Результатом является
  `rax` Арм64 везде одинакова: `x0`-`x7`В результате `x0`.

См. также: [Построено для Commodore 64](../retro/build-for-c64.md#c-and-assembly-of-your-own) и
[Строится для микроконтроллеров](../platforms/build-for-microcontrollers.md).
