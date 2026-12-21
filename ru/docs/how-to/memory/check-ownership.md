> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/check-ownership.md)

---
title: Check ownership and borrowing index: 10
---

<a id="check-ownership-and-borrowing"></a>
# Проверить право собственности и заимствования

Два клиента размещают заказы до того, как повар посмотрит на экран. Первый заказывает суп и хлеб. Второй заказывает чай. В конце смены, дождик сообщает **Одно блюдо, подаваемое**Куда делись остальные двое?

<a id="spot-the-two-mistakes"></a>
<a id="give-the-next-customer-a-fresh-list"></a>

<a id="run-the-till"></a>
## Беги, пока не заработаешь.

Начните с рабочего кабеля, затем воспроизведите ошибку, изменив одну строку. [Zero Проект SDK](../../get-started/install-with-dotnet.md) названный `Tickets` (SDK 0.27.0 или более поздней версии) заменить `Program.cs` or
`Program.fs` с этой программой и запускать `dotnet run`.

Повар берет самый старый билет первым, добавляет его количество блюд к общему и печатает имена. Каждый билет - это список струн (`List<string>` in C# or `ResizeArray<string>` in F#Мы вернемся к словам в квадратных скобках.

<!-- sample: sdk/test/fixtures/temporarydocs/Tickets.cs file -->
```csharp
using System;
using System.Collections.Generic;

static class Program
{
    static int CountItems([Borrowed] List<string> order) => order.Count;

    static void Send([BorrowedMut] Queue<List<string>> kitchen,
                     [Owned] List<string> order)
    {
        kitchen.Enqueue(order);
    }

    static void TakeOrders([BorrowedMut] Queue<List<string>> kitchen)
    {
        var first = new List<string> { "Soup", "Bread" };
        Send(kitchen, first);

        var second = new List<string> { "Tea" };
        Send(kitchen, second);
    }

    static void Main()
    {
        var kitchen = new Queue<List<string>>();
        TakeOrders(kitchen);
        int total = 0;
        while (kitchen.Count > 0)
        {
            var ticket = kitchen.Dequeue();
            total += CountItems(ticket);
            Console.WriteLine("Ticket [" + string.Join(", ", ticket) + "]");
        }
        Console.WriteLine($"Dishes served: {total}");
    }
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Tickets.fs file -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
open System
open System.Collections.Generic
open System.Runtime.CompilerServices

[<MethodImpl(MethodImplOptions.NoInlining)>]
let countItems ([<Borrowed>] order: ResizeArray<string>) = order.Count

[<MethodImpl(MethodImplOptions.NoInlining)>]
let send ([<BorrowedMut>] kitchen: Queue<ResizeArray<string>>)
         ([<Owned>] order: ResizeArray<string>) =
    kitchen.Enqueue(order)

[<MethodImpl(MethodImplOptions.NoInlining)>]
let takeOrders ([<BorrowedMut>] kitchen: Queue<ResizeArray<string>>) =
    let first = ResizeArray<string>()
    first.Add("Soup")
    first.Add("Bread")
    send kitchen first

    let second = ResizeArray<string>()
    second.Add("Tea")
    send kitchen second

let kitchen = Queue<ResizeArray<string>>()
takeOrders kitchen
let mutable total = 0
while kitchen.Count > 0 do
    let ticket = kitchen.Dequeue()
    total <- total + countItems ticket
    Console.WriteLine("Ticket [" + String.Join(", ", ticket) + "]")
printfn "Dishes served: %d" total
```

```text
Ticket [Soup, Bread]
Ticket [Tea]
Dishes served: 3
```

<a id="where-did-the-soup-go"></a>
## Куда делся суп?

Предположим, что касса очистит текущий заказ, чтобы подготовиться к следующему клиенту. `dotnet run` Опять.

| Язык языка | Найдите эту линию | Вставить непосредственно под ним |
|---|---|---|
| C# | `Send(kitchen, first);` | `first.Clear();` |
| F# | `send kitchen first` | `first.Clear()` |

```text
Ticket []
Ticket [Tea]
Dishes served: 1
```

Есть еще **Два билета**. `Enqueue` В первом списке сохранилась ссылка на кассу, и кухня может попасть в тот же список.

```text
After Send                           After first.Clear()

first ---------+                     first ---------+
               +--> [Soup, Bread]                   +--> []
queue front ---+                     queue front ---+
```

Повар читает первый список только после того, как касса очистилась. Общая сумма пробега идет от 0 до 0 до 1. Это может произойти на .NET И даже с одной нитью.

Удалить `Clear` Следующий клиент уже получил новый список `second`Первый билет теперь хранит свое содержимое до тех пор, пока повар не прочтет их. Сумма идет от 0 до 2 до 3.

<a id="make-the-rule-checkable"></a>
## Сделайте правило проверяемым

Как мы можем уловить это изменение одной линии, прежде чем кто-либо запустит кассу? [DotNetProve](../../concepts/glossary.md#dotnetprove) - что можно использовать для ссылки. Посмотрите, что делает абонент после каждого звонка.

| аргумент | Что может сделать помощник | Что делает звонивший дальше |
|---|---|---|
| `kitchen` in `Send` | `BorrowedMut` Помощнику предоставляется эксклюзивный доступ для добавления билета во время звонка. | Касса может отправить заказ на чай через ту же очередь. |
| `first` in `Send` | `Owned` Переносит список на помощника, который ставит его в очередь. | Дольщик должен оставить этот список в покое. `first.Clear()` Это использование после переезда. |
| `ticket` in `CountItems` | `Borrowed` Помощник должен прочитать список во время звонка. | Повар все еще может распечатать посуду, и очистка списка внутри помощника сломает заем. |

A **двигаться** Меняет, кто может использовать значение. Оно не копирует блюда. Сохранение другой ссылки `onScreen` Перед звонком и расчисткой
`onScreen` После этого эффект будет одинаковым. Два названия относятся к
Один и тот же объект, шашка следует за обоими именами.

<div class="lang-text" data-lang="fsharp">

The F# Помощники используют `MethodImplOptions.NoInlining` Таким образом, их звонки и атрибуты владения остаются видимыми для проверяющего.

</div>

Атрибуты оставляют запущенную программу без изменений. Вот почему сломанная программа все еще построена. [Проверить право собственности](#run-the-checks) с дополнительной линией на месте. DotNetProve доклады **Возможное использование после переезда** in `TakeOrders` (`takeOrders` in F#Удалите линию и проверьте еще раз. Пропуск программы отдельно подтверждает блюда и общую сумму.

<a id="follow-one-buffer-through-a-scope"></a>
<a id="keep-the-count-for-the-evening-report"></a>
<a id="keep-the-storage-alive"></a>
<a id="what-if-the-cook-still-needs-the-whole-order"></a>

<a id="when-can-we-free-the-orders"></a>
## Когда можно освободить заказы?

The Till останавливается, используя первый билет `Send`. **Повар еще даже не видел его.** Закрытие временного поля вокруг каждого отправителя возвращает список, пока очередь все еще нуждается в нем. Право собственности говорит нам, кто может использовать список. Его срок службы должен охватывать последнее использование.

```text
Till                       Kitchen                      Report
Send soup and bread -----> read and print first  ----+
Send tea ----------------> read and print second ----+--> 3 dishes
                           last use of the lists          only an integer
```

Пример работает один раз и выходит. Обычная куча достаточно. Если касса работает всю неделю, выберите хранилище, исходя из того, как долго повару нужны билеты.

- **Немедленно отдайте приказ.** Если только номер не отзовется,
  Начнем с [`Temporary.Open()`](temporary-scopes.md#count-one-order).
  Подсчитайте блюда внутри поля. [Попробуйте вернуть список](temporary-scopes.md#try-a-mistake)
  и родной SDK сообщает `ZERO035` До того, как программа запустится.
- **Заказы на потом, как в этой программе.** Держите очередь и
  Все билеты живы до последней печати.
  Проверяющий не может проверить эти операции в очереди.
  В момент закрытия очереди, а [Явная арена для смены](run-dotnet-code-in-an-arena.md)
  Дает тебе смысл выпустить все вместе.
  Итого за вечерний доклад.
- **Оставьте заказ на ночь.** Смена закончится слишком рано.
  [Копировать выдающийся заказ](run-dotnet-code-in-an-arena.md#keep-a-result-with-copyout)
  В хранилище, которое длится до пикапа. Перемещение ссылки на новый
  Очередь оставляет список в первоначальном хранилище.

<a id="hand-a-buffer-to-a-queue"></a>
<a id="find-a-use-after-a-move"></a>

<a id="choose-the-contract"></a>
## Выберите договор

| Что нужно методу | Что отметить |
|---|---|
| Возьмите ссылку и сохраните ее | `[Owned]` - по параметру, он предполагает исключительное право собственности на вход. |
| Отдать право собственности на вызывающего | `[return: Owned]` О методе. |
| Читать без права собственности | `[Borrowed]` Написать через эту ссылку - ошибка. |
| Пишите, не имея права собственности | `[BorrowedMut]` Доступ является эксклюзивным, пока используется заем. |
| Вернуться в представление на входе | `[return: BorrowedFrom(nameof(data))]` для общего представления или `[return: BorrowedMutFrom(nameof(data))]` - Назовите все возможные источники. |
| Проверьте абонента, чья подпись не имеет маркеров | `[CheckOwnership]` Отметьте каждого звонящего, которого вы хотите проверить. |
| Проверьте область для ссылок, которые переживают его | Родной SDK проверяет `Temporary.Open()` автоматически. Для отдельного DotNetProve пожизненный контроль, пометьте метод `[NoEscape]`. |

In F#Используйте те же имена внутри `[<...>]`Например,
`[<return: BorrowedFrom("data")>]`Продолжай. `MethodImplOptions.NoInlining` На функциях с
договоры собственности, в том числе помощники в других собраниях.

Для очереди независимых заказов, `[OwnedElements]` Обещает, что ни одна из двух записей не разделяет изменяемые объекты. Это позволяет помощнику вернуть удаленную запись с помощью
`[return: Owned]`Посмотри на это.
[Собственность атрибутов](../../reference/ownership.html) для полного комплекта.

<a id="check-your-own-library"></a>

<a id="run-the-checks"></a>
## Проверь все.

В примере используются атрибуты собственности в Zero SDK. Чтобы проверить их отдельно, установите DotNetProve с помощью .NET SDK. Приведенные ниже команды используют Bash и DotNetProve 0.1.11.

```bash
dotnet tool install --global DotNetProve --version 0.1.11
```

В этом `Tickets` каталог проекта, создайте программу и спросите SDK, где она находится ZeroБиблиотеки, передайте те же файлы доказателю.

```bash
prover="$HOME/.dotnet/tools/dotnet-prove"
ref=$(dotnet build Tickets.csproj -c Release -t:Build \
    -v:q -getProperty:ZeroRefDir)
"$prover" bin/Release/zero03/Tickets.dll \
    --no-neighbours --corelib "$ref/System.Private.CoreLib.dll" \
    --ref "$ref/BflatLib.dll" --widths 32,64
```

<div class="fs-alt" data-format="bash"></div>

```bash
prover="$HOME/.dotnet/tools/dotnet-prove"
ref=$(dotnet build Tickets.fsproj -c Release -t:Build \
    -v:q -getProperty:ZeroRefDir)
"$prover" bin/Release/zero03/Tickets.dll \
    --no-neighbours --corelib "$ref/fsharp/System.Runtime.dll" \
    --ref "$ref/fsharp/System.Runtime.Extensions.dll" \
    --ref "$ref/fsharp/FSharp.Core.dll" --ref "$ref/BflatLib.dll" \
    --ref "$ref/FSharp.Printf.dll" --ref "$ref/FSharp.Control.dll" \
    --ref "$ref/Thoth.Json.dll" --widths 32,64
```

Ищите `CountItems`, `Send` и `TakeOrders` как 32, так и 64 бита
(Перенаправлено с F# Имена начинаются с строчных букв. У каждого помощника есть хотя бы
один отмеченный параметр, то есть DotNetProve Проверяет. Выходной цикл не имеет маркера собственности и не проверяется. Проверить абонента без отмеченных параметров, добавьте `[CheckOwnership]` or `[<CheckOwnership>]`.

| Перемены в кассе | Ожидаемый вердикт |
|---|---|
| Проверьте программу как напечатано | Все три помощника показаны на обеих ширинах. |
| Добавить `first.Clear()` После первого отправления | Помощник, который принимает заказы, сообщает `possible use after move`. |
| Удалите эту линию | Все три помощника были вновь доказаны. |

Пропущенная, пропущенная или отсроченная проверка оставляет вопрос открытым. Доказательство предполагает заявленное право собственности на вход. Оно не устанавливает общую сумму, границы, поведение исключения или синхронизацию.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

`sdk/test/run.sh temporary_docs` Создает программы и проверяет
- билеты и итоговый итог. - Провести отдельные регрессионные дела в
`scripts/prove/ownership`Используется Python 3, .NET 11 SDK и другие .NET 10
Время выполнения. хост CI вакансии DotNetProve 0.1.8 для таких случаев.

```bash
dotnet tool install DotNetProve --version 0.1.8 --tool-path ./tools/ownership
DOTNET_PROVE="$PWD/tools/ownership/dotnet-prove" \
    python3 scripts/prove/ownership/check.py
```

Бегун требует ожидаемого вердикта на обеих ширинах.
`ClearAfterSend` Вы должны обнаружить запись через сохраненную ссылку.
`LateCount` и `CountBeforeClosing` Тестовые жизни на арене с
Старый пословица. `NoEscape` Проверка перед поддержкой временных областей. [Проверка арены во время выполнения](catch-arena-mistakes.md) Включен при тестировании ручного времени жизни.
