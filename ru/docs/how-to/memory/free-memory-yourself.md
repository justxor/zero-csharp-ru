> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/free-memory-yourself.md)

---
title: Free memory yourself index: 8
---

<a id="free-memory-yourself"></a>
# Свободная память о себе

Библиотека Си по-прежнему читает блок данных, когда ваш запрос заканчивается. Арена запроса вот-вот будет повторно использована. Освобождение этого блока теперь оставит библиотеке память чтения, которую другой запрос может перезаписать.

Если несколько блоков должны выжить вместе, держите их в отдельности.
[арена](../../concepts/memory.md)Если у одного блока есть своя жизнь и
Вы точно знаете, когда библиотека будет закончена, распределите ее с помощью
`NativeMemory.Alloc` и высвободить его вместе с `NativeMemory.Free`Согласен с тем, кто
Освободите его, прежде чем передать адрес C. Освободить его дважды - тоже ошибка.

<a id="allocate-and-free-a-block"></a>
## Выделить и освободить блок

`Alloc(count, size)` возвращает указатель на `count` пункты `size` байты каждый и `Free` отдавать
Отойдите назад. `using System.Runtime.InteropServices;`, а чтение или письмо через указатель нуждается в `unsafe` блок[Правила безопасности памяти](../../concepts/safety-rules.md)):

<!-- sample: samples/Core.cs native-memory -->
```csharp
// The attributes are for .NET's analyzers; zero mode ignores them.
[SupportedOSPlatform("linux"), SupportedOSPlatform("windows")]
[UnsupportedOSPlatform("browser")]
static bool AllocatesAndFrees(int count)
{
    unsafe
    {
        // SAFETY: items is freed once, after its last use.
        int* items =
            (int*)NativeMemory.Alloc((nuint)count, sizeof(int));
        for (int i = 0; i < count; i++)
            items[i] = i * 3;
        bool kept = true;
        for (int i = 0; i < count; i++)
            kept &= items[i] == i * 3;
        NativeMemory.Free(items);
        return kept;
    }
}
```

Для подсчета 3, первый цикл пишет `0, 3, 6`Второй читает все три значения обратно. `Free`, метод может все еще возвращать булев результат, но любой дальнейший `items[0]` Использовать свободную память.

Каждый блок должен быть освобожден ровно один раз, после его последнего использования. Ничто не освобождает его для вас: блок, который вы забываете, остается выделенным до окончания программы.

Остальная часть .NET's `NativeMemory` Есть также: `AllocZeroed`, `Realloc`и `Clear`, `Copy` и
`Fill`. `AlignedAlloc(size, alignment)` возвращает блок, адрес которого является кратным `alignment`,
- сила двух, для кэш-линии или страницы; изменить ее размер `AlignedRealloc` и освободить его с
`AlignedFree`Нет. `Realloc` or `Free`Он построен на `calloc` И это работает на каждую цель.
C64 включает в себя и обнуляет память.

<a id="wrap-a-block-in-a-struct"></a>
## Заверните блок в структуру

Необработанный указатель не знает, сколько времени или когда уйти. Маленькая структура может держать оба, раздавать пролет и освобождать блок в `Dispose`:

<!-- sample: samples/Core.cs native-buffer -->
```csharp
// Owns one block from NativeMemory. Dispose frees it, so don't copy it:
// two copies would free the same block twice.
public struct NativeBuffer<T> : IDisposable where T : unmanaged
{
    T* _items;
    int _length;

    public NativeBuffer(int length)
    {
        _items = Allocate(length);
        _length = length;
    }

    public int Length => _length;

    /// <safety>The span is invalidated by Resize and Dispose.</safety>
    public unsafe Span<T> AsSpan()
    {
        unsafe { return new Span<T>(_items, _length); }
    }

    // Realloc keeps the items and may move them; what it adds
    // isn't zeroed, so Resize clears it.
    public void Resize(int length)
    {
        unsafe
        {
            // SAFETY: _items came from NativeMemory, and the new block
            // holds `length` items.
            _items = (T*)NativeMemory.Realloc(
                _items, (nuint)length * (nuint)sizeof(T));
            if (length > _length)
                new Span<T>(_items + _length, length - _length).Clear();
        }
        _length = length;
    }

    public void Dispose()
    {
        // SAFETY: _items is set to null, so a second Dispose frees nothing.
        unsafe { NativeMemory.Free(_items); }
        _items = null;
        _length = 0;
    }

    static T* Allocate(int length)
    {
        unsafe
        {
            return (T*)NativeMemory.AllocZeroed(
                (nuint)length, (nuint)sizeof(T));
        }
    }
}
```

С `using`, блок освобождается, когда метод возвращается, любым путем:

<!-- sample: samples/Core.cs native-buffer-use -->
```csharp
static bool GrowsAndFrees(int count)
{
    // Dispose runs when the method returns, by any path.
    using var squares = new NativeBuffer<int>(count);
    unsafe
    {
        // SAFETY: each span is used before the next Resize.
        Span<int> items = squares.AsSpan();
        for (int i = 0; i < items.Length; i++)
            items[i] = i * i;

        squares.Resize(count * 2);
        items = squares.AsSpan();
        return items[count - 1] == (count - 1) * (count - 1)
            && items[count] == 0;
    }
}
```

Две вещи, которые нужно иметь в виду:

- **`AsSpan` is `unsafe`**Как будто `ArenaList<T>.AsSpan` in `lib/`. `Realloc` может перемещать блок и свободно
  Старый, так что пролет, взятый до `Resize` Может указывать на свободную память.
  каждый `Resize`.
- **Не копируйте структуру.** Присвоение или передача его по стоимости дает две структуры с одинаковыми значениями.
  Установка одного оставляет другой болтающимся, и утилизация обоих освобождает блок дважды.
  с `ref` вместо этого[Порядок прохождения по ссылке](pass-structs-by-ref.md)).

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

- **Память возвращается с нулевым значением.** `calloc` Нулевой, что возвращается, так `Alloc` Дает тот же самый нуль
  память как `AllocZeroed`. .NET's `Alloc` не делает, поэтому код совместно с .NET Не стоит на это полагаться.
- **Бег бросок только в ожидание `Catch.Run`.** Если система не может передать память,
  `Alloc` и `Realloc` бросать `OutOfMemoryException` если
  [`Catch.Run`](../errors/recover-from-errors.md#out-of-memory) Ждать, как .NET делает и
  В противном случае программа завершается `NativeMemory: out of memory`.
- **Размеры переполнения бросков `OutOfMemoryException`.** Это включает в себя пространство, необходимое для выравнивания.
  Выравнивание должно быть ненулевой силой двух. `ArgumentException`.
  Неудачная перераспределение оставляет вас ответственным за освобождение исходного блока.
- **`Alloc(0)` возвращает действительный указатель** это `Free` берет и `Free(null)` Ничего не делает, как в .NET.
- **`Realloc` не затушевывает то, что добавляет**как в .NETХотя `Alloc` Вот что: `realloc` не
  Скажи, насколько большой был блок. `Resize` выше.
- **Некоторые цели мало что могут дать.** На C64 один блок не может быть больше 65 520 байт, и
  Arduino Uno R4 имеет 32 Кб оперативной памяти для всего (...)[Строить для
  микроконтроллеры](../platforms/build-for-microcontrollers.md)).

<a id="what-nothing-checks"></a>
## Что не проверяется

[Диагностика арены](catch-arena-mistakes.md) Здесь нет аналогов.
Ошибки, которые есть в С, и о них ничего не сообщается:

- Использование блока после `Free`,
- Дважды освободить блок или освободить указатель, который не исходил от `Alloc`,
- Чтение или письмо в конце блока.

Забывание освободить блок является единственным исключением: сборка Debug
[отчет об утечке](find-memory-leaks.md#read-the-exit-report) блоки, выделенные более одного раза в
Там же, где и никогда не освобождался, где и доклад.

Вот почему лучше использовать арену везде, где блоки могут разделить жизнь: их освобождение вместе устраняет большинство этих ошибок, а проверки арены улавливают многие из остальных.

<a id="share-the-code-with-net"></a>
## Делитесь кодом с .NET

Один и тот же код компилируется для .NETгде `NativeMemory` Это настоящий. `[SupportedOSPlatform]`,
`[UnsupportedOSPlatform]` и `[ConstantExpected]` атрибуты компилируются в нулевом режиме, поэтому код, который
Для них это - .NETАнализаторам не нужно `#if`. Zero Режим их игнорирует.

См. также: [Память без ГК](../../concepts/memory.md)и [Построить родную библиотеку](../libraries/build-a-native-library.md)Библиотека, которая передает блок своему абоненту, также должна экспортировать функцию, которая освобождает его, поэтому блок возвращается к распределителю, из которого он пришел.
