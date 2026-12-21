> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/keep-a-string.md)

---
title: Keep a string index: 4
---

<a id="keep-a-string"></a>
# Держите веревку

Викторина просит ответа, читает `17`Затем читает `42` в конце он должен показать первый ответ в списке ошибок почему он может показать `42` Вместо этого?

Викторина повторно использует a **буфер**, кусочек памяти, достаточно большой, чтобы удерживать следующую строку текста. **пролет** Сохранение вида первых двух персонажей оставляет вас смотреть на те же два места, когда приходит следующий ответ.

```text
                         input buffer       separate copy
First answer             [1][7]             [1][7]
Next answer              [4][2]             [1][7]
```

Если вам нужно только проверить ответ сейчас, прочитайте его прямо из буфера. Если вам нужен оригинальный текст позже, скопируйте его, пока он еще есть. Викторина со 100 ответами и тремя ошибками должна содержать всего три строки.

The [учебник по викторине](../../tutorial/keep-the-mistakes.md) Сохраняет номера и форматирует их позже. Если вам нужна одна законченная строка из временного расчета, начните с [Сохранить квитанцию](temporary-scopes.md#keep-a-receipt)В этом руководстве используется альтернативная реализация викторины репозитория, которая хранит отформатированные строки и элементы управления, где эти строки живут.

<a id="decide-where-the-string-will-live"></a>
## Решите, где будет жить струна

Создайте арену на всю жизнь, которую вы держите. Викторина сохраняет свои ошибки до конца пробега, поэтому она создает для них одну арену, и список, который их держит, живет там тоже:

<!-- sample: samples/Quiz.cs keep -->
```csharp
// Lives until the end: the mistakes are kept here, the list and its strings.
Arena keep = Arena.Create(4096);
RefList<string> mistakes = RefList<string>.Create(keep);
if (!mistakes.IsCreated)
{
    Console.WriteLine("Arena.Create failed");
    return 1;
}
```

`RefList<string>.Create` возвращает несозданный список, если арена не может быть создана или заполнена, что
`IsCreated` - Говорил.

<a id="copy-a-span-strtoarenastring"></a>
## Копировать пролет: `Str.ToArenaString`

Строка из `In.ReadLine` Это часть вашего буфера и перезаписывается следующим чтением.
`Str.ToArenaString(arena, span)` скопировать его в новую строку на арене:

```csharp no-sample
var kept = Str.ToArenaString(keep, buffer.Slice(0, length));
```

Здесь `length` Число символов, прочитанных в `buffer`Если арена вылетает из космоса, `kept` Проверь, прежде чем сохранять ответ. Как только копия удалась, прочти `42` В буфере оставлены спасенные `17` Неповрежденный.

Любой `ReadOnlySpan<char>` работает, и a `string` Преобразуется в один неявно, поэтому тот же вызов копирует строку из арены, которая вот-вот будет сброшена.

<a id="format-straight-into-the-long-lived-arena-strformat"></a>
## Формат прямо на долгоживущую арену: `Str.Format`

Когда строка, которую вы держите, отформатирована в любом случае, отформатируйте ее на арене, в которой она будет жить.

<!-- sample: samples/Quiz.cs record -->
```csharp
else
{
    Console.WriteLine($"no, it's {a + b}");
    // Kept until the end, so the string is built in `keep`, not in
    // the buffer the next answer overwrites.
    mistakes.Add(Str.Format(keep, $"  {a} + {b} = {a + b}, not {value}")!);
}
```

`Str.Format(arena, $"...")` Построил струну на этой арене и вернул её.
непосредственно в памяти арены (см. [Текст формата](../text/format-text.md)).

<a id="build-in-scratch-keep-only-the-result-toarenastring"></a>
## Постройте на царапинах, сохраните только результат: `ToArenaString`

Текст, который растет по мере его создания, оставляет свои старые буферы позади, пока его память не будет освобождена.
`Arena.Scratch`, который освобождает все, когда обратный звонок возвращается, и копирует только готовый текст
В арены, которая его держит:

<!-- sample: samples/Strings.cs scratch -->
```csharp
// Or build in scratch memory and copy only the result out: the
// draft goes when the callback returns, the copy stays in s_arena.
string? kept = Arena.Scratch(ref s_arena,
    static (scoped ScratchScope scratch, scoped ref Arena keep) =>
    {
        ScratchText draft = scratch.Text();
        for (int i = 0; i < 50; i++)
            draft.Append($"{i} ");
        return draft.ToArenaString(keep);
    });
```

Компилятор гарантирует, что черновик не используется после обратного вызова, поэтому нечего сбрасывать и нет.
`unsafe`. A `StrBuilder` У тебя то же самое `ToArenaString(keep)`Текст, построенный на арене
Сбросьте себя; без аргумента он копирует на собственную арену строителя. Каждый возвращается нулевым, если целевая арена не помнится.

<a id="copy-out-of-an-object-scope-strtoarenastring-or-arenacopyout"></a>
## Копирование из области объекта: `Str.ToArenaString` or `Arena.CopyOut`

Код, который работает в [объектная область](run-dotnet-code-in-an-arena.md) Он делает свои струны на арене прицела, и они умирают вместе с ним. Копируйте тот, который вы держите до окончания прицела: `Str.ToArenaString(keep, s)` Для струны, которая является частью чего-то большего, `List<string>` или предмета вашего, `Arena.CopyOut` копирует всю ценность и те строки, которые она достигает;
[Сохранить результат](run-dotnet-code-in-an-arena.md#keep-a-result-with-copyout) Покажи это.

<a id="collect-the-strings"></a>
## Собрать струны

`ArenaList<T>` принимает только неуправляемые типы, поэтому струны идут в `RefList<string>` (или) .NET's
`List<string>`Видишь? [Выберите коллекцию](choose-a-collection.md)), и `foreach` Вернуть их обратно:

<!-- sample: samples/Quiz.cs report -->
```csharp
Console.WriteLine($"{right} of {asked} right");
if (mistakes.Count > 0)
{
    Console.WriteLine("Mistakes:");
    foreach (string mistake in mistakes)
        Console.WriteLine(mistake);
}
```

A `RefList` Список может жить на одной арене, а струны — на другой, но каждая струна должна пережить использование списка. Струна, построенная на царапине, свисает, как только эта арена сбрасывается, даже если список живет в другом месте. `RefDict<TKey, string>` Это правило действует и в отношении его ценностей.

<a id="keys-are-copied-values-arent"></a>
### Ключи копируются, ценности не копируются.

`StrDict<TValue>` просматривает ключи по их тексту и принимает их как `ReadOnlySpan<char>`Новый ключ - это
скопированы на собственную арену карты, поэтому ключ, прочитанный в буфер, который затем перезаписан, безопасен.
`samples/Collections.cs`, `counts` это `StrDict<int>` Каждое слово копируется в одно и то же
8-значный персонаж `wordBuffer` Прежде чем считать:

<!-- sample: samples/Collections.cs word-counts -->
```csharp
const string sentence = "the cat and the hat and the bat";
foreach (Range r in sentence.AsSpan().Split(' ')) // no allocation
{
    ReadOnlySpan<char> w = sentence.AsSpan()[r];
    for (int i = 0; i < w.Length; i++)
        wordBuffer[i] = w[i];
    ReadOnlySpan<char> key = wordBuffer.Slice(0, w.Length);
    counts.TryGet(key, out int n);
    counts.Set(key, n + 1);
}
```

То же самое относится и к клавишам, встроенным в память с нуля: образец форматирует 500 клавиш, один за другим, в один и тот же `ScratchText` внутри `Arena.Scratch`Назначает каждый из них на карте, а затем удаляет и находит их по тексту с ключами, сделанными таким же образом.

Значения хранятся такими, какие они есть. `StrDict<string>` содержит ссылки на его струны значений, точно так же, как
`RefList`Таким образом, строка значений должна жить до тех пор, пока карта использует ее:

<!-- sample: samples/Collections.cs labels -->
```csharp
var labels = StrDict<string>.Create(arena); // values can be references too
labels.Set("ok", "fine");
labels.Set("ok", Str.Format(arena, $"fine x{2}")!);
```

Здесь отформатированное значение живет на той же арене, что и карта, поэтому они идут вместе. `"fine"` Его нет ни на одной арене, и образец хранит его напрямую.

`Clone(target)` на `StrDict` копирует ключи и на целевую арену; ценности, опять же, копируются как
Они такие.

<a id="watch-out-for"></a>
## Берегись,

- **Проверьте, когда память может иссякнуть.** `Str.ToArenaString`, `Str.Format` и `Str.Concat` возвращение
  Нуль, если арена не создана или заполнена. `throwOnOutOfMemory: true` бросать
  `OutOfMemoryException` Вместо этого, ничего не нужно проверять (см.
  [Поймать ошибки арены](catch-arena-mistakes.md)).
- **`a + b` Никогда не освобождается.** `+` на струнах выделяется каллок, и ничто никогда не освобождается (если только
  Он проходит внутри одного [объектная область](run-dotnet-code-in-an-arena.md)).
  Это хорошо один раз; в цикле, использовать `Str.Concat(arena, a, b)`.
- **Освобождение арены освобождает струны.** `Restore`, `Reset` и `Destroy` Свободные струны в
  Арена вместе со всем остальным. `Arena.DebugChecks` Память застывшей строки читает `0xDD`
  байты, но только коллекции проверяют себя; `PageProtection.UseAfterFree` Прекратить программу в первый
  использование несвежих струн (см. [Поймать ошибки арены](catch-arena-mistakes.md#use-after-free)).
- **Копия удаленного ключа остается.** `StrDict.Remove` оставляет скопированный ключ на арене до арены
  Перезагрузка.

См. также: [Строки без GC](../../concepts/strings.md),
[Память без ГК](../../concepts/memory.md), [`Str`](../../reference/str.html),
[`StrBuilder`](../../reference/strbuilder.html), [`RefList`](../../reference/reflist.html) и
[`StrDict`](../../reference/strdict.html) Справочник, и учебник
[Сохранить ошибки](../../tutorial/keep-the-mistakes.md).
