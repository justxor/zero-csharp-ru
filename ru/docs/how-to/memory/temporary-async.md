> Машинный перевод · [Оригинал](../../../../docs/how-to/memory/temporary-async.md)

---
title: Keep temporary objects across an await index: 1
---

<a id="keep-temporary-objects-across-an-await"></a>
# Держите временные объекты в ожидании

Кафе принимает заказ, ждет второй товар и добавляет его в тот же список. [Синхронный временный размах](temporary-scopes.md) Как мы можем сохранить список живым, пока заказ не будет завершен?

Использовать `Temporary.AsyncHandler` Для этого небольшого экспериментального набора операций асинхронизации. [Zero Проект SDK](../../get-started/install-with-dotnet.md) использовать 0.27.0 или более поздней версии и нативную цель с [волокна](../concurrency/use-fibers.md)Если вся работа в списке может произойти после ожидания, откройте обычный временный диапазон в помощнике после ожидания.

<a id="count-one-order-in-two-steps"></a>
## Считайте один заказ в два шага

Блюда имеют числовые идентификаторы. Каждый клиент заказывает две порции одного блюда. Добавьте одну порцию, сделайте паузу с `Task.Yield()`Затем добавьте другую паузу, чтобы проверить, выдержит ли список ожидание.

**Ты пишешь `CountAsync`** (`countAsync` in F#Это функция, которая
Делает работу за один заказ. Zero поставки `Temporary.AsyncHandler`Вы даете ему свою функцию один раз, а затем называете его `RunAsync` Способ для каждого заказа. `Program.cs` or `Program.fs` с программой ниже и запускать
`dotnet run`.

<!-- sample: sdk/test/fixtures/temporarydocs/OrdersAsync.cs file -->
```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

static class Program
{
    static async Task<int> CountAsync(int dish)
    {
        var order = new List<int> { dish };
        await Task.Yield();
        order.Add(dish);
        return order.Count;
    }

    static async Task Main()
    {
        var count = new Temporary.AsyncHandler(CountAsync);
        int total = 0;
        for (int dish = 7; dish <= 8; dish++)
            total += await count.RunAsync(dish);

        Console.WriteLine(total);
    }
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/OrdersAsync.fs file -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
open System
open System.Threading.Tasks

let countAsync (dish: int) = task {
    let order = ResizeArray<int>()
    order.Add(dish)
    do! Task.Yield()
    order.Add(dish)
    return order.Count
}

let run () = task {
    let count = Temporary.AsyncHandler(fun dish -> countAsync dish)
    let mutable total = 0
    for dish in 7 .. 8 do
        let! n = count.RunAsync(dish)
        total <- total + n

    Console.WriteLine(total)
}

(run ()).Wait()
```

<div class="lang-text" data-lang="csharp">

Читать далее `Main`В. `new Temporary.AsyncHandler(CountAsync)`, название без скобок проходит сам метод. Конструктор ожидает, что `Func<int, Task<int>>` - функция, принимающая целое число и возвращающая задачу, результатом которой является целое число.
`static async Task<int> CountAsync(int dish)`Звоню. `CountAsync(7)`
непосредственно пропустит временное хранение обработчика.

</div>

<div class="lang-text" data-lang="fsharp">

Читать далее `(run ()).Wait()`Внутри `run`, функция
`fun dish -> countAsync dish` Скажите обработчику, какая работа выполняется.
Он берет номер блюда и возвращает задачу, результат которой - целое число. `countAsync 7` непосредственно пропустит временное хранение обработчика.

</div>

```text
Caller            Handler calls your function         Back in the caller
RunAsync(7)       [7] -> yield -> [7, 7] -> 2         total = 2
RunAsync(8)       [8] -> yield -> [8, 8] -> 2         total = 4
```

Программа печатает **4**Функция возвращает a `Task<int>`Обработчик сохраняет список и эту задачу в ожидании, сохраняет результат целого числа, освобождает хранилище заказа и завершает
`ValueTask<int>` Он копирует поддерживаемое исключение.
Если функция не работает.

Ожидайте каждый результат **один раз**, на владеющей нитью, перед повторным использованием обработчика. Для двух одновременных заказов подготовьте два обработчика. Проверенное подмножество включает в себя целочисленные вводы и результаты, локальные списки целых чисел,
`Task.Yield()` и статический только для чтения `TaskCompletionSource<int>` Ворота.
Используйте прямой статический метод или незахват F# SDK отклоняет неизвестные звонки, в том числе `Task.Delay`, отдельные задачи, нити и волокна.

<a id="wait-for-a-timer"></a>
## Подожди таймера

Этот пример требует построения Zero которая включает `Temporary.Delay`SDK 0.27.0 пользователи могут запускать счетчик с помощью `Task.Yield()`.

В функции подсчета выше, заменить выход с
`await Temporary.Delay(10);` in C# or `do! Temporary.Delay(10)` in F#.
Список остается в живых до тех пор, пока не закончит обработчик.

`Temporary.Delay` Описывает длительность в миллисекундах. Каждое ожидание начинается
Свежий таймер. Отбрасывая ценностные графики, ничего не теряешь. Zero Миллисекунды завершаются немедленно. Отрицательные длительности, включая `-1`Отмена запроса ожидает, пока таймер и остальная часть обработчика закончат, прежде чем выпустить хранилище. Выберите короткую задержку, когда отмена должна быть отзывчивой.

`Task.Delay` Начинается сразу, поэтому игнорирование его задачи может оставить таймер.
Указывая на закрытую арену, местная шашка все еще отказывается `Task.Delay` и ручной регистрации обратного вызова внутри обработчиков.

<a id="read-a-buffered-http-response"></a>
## Прочитайте буферизованный HTTP-ответ

Для этого необходимо построить SDK и `ZeroCSharp.Http` SDK 0.27.0 отклоняет их с помощью проверенных HTTP-звонков. `ZERO036`.

Если вам нужен только код состояния или длина тела, повторно используйте код состояния. `HttpClient` из `ZeroCSharp.Http` и пусть каждый раунд восстановит свой ответ. Создайте клиента до первого раунда и удалите его после последнего. Связной пул клиента и хранилище файлов cookie выживают между раундами.

- Внутри `Temporary.Open()`Звони. `client.Get(url)` читать
  `response.StatusCode` or `response.IsSuccessStatusCode` Перед тем как уйти
  Вы также можете взять длину `GetString(url)` or
  `GetByteArray(url)`Возврат ответа или сохранение его в поле
  Не проходит пожизненный контроль.
- В одном `Temporary.AsyncHandler`Держите клиента в статической только для чтения
  Поле или неизменяемое F# Подождите звонка напрямую с помощью модуля связывания.
  `var response = await Client.GetAsync(Url);` in C# or
  `let! (response: HttpResponseMessage) = client.GetAsync(url)` in F#.
  Также чекеры узнают, что их ждут. `GetStringAsync` и
  `GetByteArrayAsync`Возвращай целое число от обработчика.

SDK проверяет, что обработчик ждет запроса до окончания раунда. Сохранение задачи ждать позже, опрос ее получателя или отказ от задачи не удается. `ZERO036`Для потоковой передачи используйте отдельный раздел, который остается открытым до тех пор, пока вы не закончите чтение и не удалите поток.

<a id="wait-for-every-child"></a>
## Ждать каждого ребенка

Предположим, что два повара готовят по одной порции. Заказ должен оставаться открытым до тех пор, пока оба повара не закончат. На этот раз вы пишете две функции. Родитель начинает обе работы, и ребенок возвращает количество сделанных порций. Zero проходит `Temporary.Group` Родителям и знак отмены для каждого ребенка.

<!-- sample: sdk/test/fixtures/temporarydocs/Group.cs file -->
```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

static class Program
{
    static async Task<int> CountPortion(int dish, CancellationToken token)
    {
        await Task.Yield();
        token.ThrowIfCancellationRequested();
        return 1;
    }

    static async Task<int> CountOrder(Temporary.Group group, int dish)
    {
        var first = group.Run(dish);
        var second = group.Run(dish);
        return await first + await second;
    }

    static async Task Main()
    {
        var count = new Temporary.AsyncHandler(CountOrder, CountPortion);
        int portions = await count.RunAsync(7);
        Console.WriteLine(portions);
    }
}
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/temporarydocs/Group.fs file -->
```fsharp no-check reason="The temporary_docs SDK test builds and runs both programs"
open System
open System.Threading
open System.Threading.Tasks

let countPortion (dish: int) (token: CancellationToken) = task {
    do! Task.Yield()
    token.ThrowIfCancellationRequested()
    return 1
}

let countOrder (group: Temporary.Group) (dish: int) = task {
    let first = group.Run(dish)
    let second = group.Run(dish)
    let! a = first
    let! b = second
    return a + b
}

let count = Temporary.AsyncHandler(
    (fun group dish -> countOrder group dish),
    (fun dish token -> countPortion dish token))
let portions = count.RunAsync(7).Result
Console.WriteLine(portions)
```

Программа печатает **2**Каждый `group.Run(dish)` запускает функцию ребенка с собственным временным хранением и возвращает `Task<int>`Обе работы начинаются до того, как родитель ожидает любого результата. Они по очереди выполняют одну нить планировщика. F# Пример читается `.Result` Один раз на высшем уровне. Внутри задачи, используйте `let!` Как и в первой программе.

```text
Parent    open --- start A --- start B --- await A --- await B --- return
Cook A               open --- yield --- return 1
Cook B                           open --- yield --- return 1
Caller    RunAsync(7) -------------------------------------------- 2
```

Возвращение или бросание печатей группы. Даже проигнорированное детское задание должно закончиться до закрытия родителей. Неисправность требует отмены других детей. Неисправность имеет приоритет над отменой. Отмена перед входом пропускает раунд. Как только работа началась, отмена ждет, когда ребенок будет уволен. Ребенок, который никогда не закончит, может держать группу открытой бесконечно.

<a id="await-requests-in-an-f-loop"></a>

<a id="what-happens-in-the-callers-loop"></a>
## Что происходит в петле звонящего?

В этом [Первая программа](#count-one-order-in-two-steps), обработчик владеет временным хранилищем для каждого заказа. Звонящий владеет обработчиком и запущенным общим числом. Создание нового обработчика на каждом повороте само бы выделило за пределами заказа. Держите его за пределами цикла на обоих языках.

<details class="lesson">
<summary>Почему F# Сверхмощный петля может вызвать ZERO037</summary>

F# может выделить функцию для работы, оставшейся после каждого `let!`Это происходит в абоненте, вне обработчика. В первой программе нативный SDK может дать каждой итерации собственное временное хранилище для этих функций.

The F# Оптимизация применяется к проверенному целому числу `for` и `while` петли в нативной сборке ввода с отключенным отражением. Держите обработчик и скалярные счетчики в локальных переменных. Целая арифметика, такая как
`total <- total + n % 2` Может оставаться внутри петли.

Если итерация сохраняет список во внешней коллекции, ее хранение должно пережить итерацию. SDK оставляет этот цикл в покое.
`ZERO037` когда распознает цикл запросов, который будет использовать обычный абонент
Хранилище, в том числе в родной библиотеке. Продолжения звонящего могут накапливаться даже тогда, когда заканчивается каждый запрос.
`dotnet build -warnaserror:ZERO037` И не справится с этим предостережением.
Косвенные звонки могут скрыть запрос от чекера.

</details>

<a id="measure-reuse-after-warm-up"></a>
## Мера повторного использования после разогрева

При нормальном объединении процесс может сохранить четыре первых блока для работы с асинхронизацией. F# Итерация, ее запрос и два ребенка могут использовать по одному. Синхронные прицелы используют только первый слот. Более одновременная работа может создавать дополнительные арены, которые разрушаются при заполнении бассейна. Более крупные запросы могут выделять дополнительные блоки. Страницы охраны и проверки отладки отключают повторное использование.

На родных постройках, сравните `Temporary.AsyncHandler.ArenasCreated` - через партии, чтобы увидеть, все ли раунды асинка создают арены. `RetainedCapacity` когда бассейн простаивает. Оба счетчика покрывают процесс. После слива запросов каждый обработчик должен сообщить ноль `Outstanding` ноль
`LiveCapacity`Сравните `PeakUsed` и `PeakCapacity` для фиксированных входов.
мера `GC.GetTotalAllocatedBytes()` отдельно для выделения вне арен.

Сводные тесты измеряют C# `await` и F# `let!` В двух партиях из
10 000 запросов, включая абонента, оба повторно используют подготовленный обработчик.
Создание обработчиков или задач вне временного хранилища цикла, сохранение исключений и удержание одноразовых ресурсов все еще может увеличить память.Измерьте фактический цикл запроса, прежде чем полагаться на ограниченную память.
