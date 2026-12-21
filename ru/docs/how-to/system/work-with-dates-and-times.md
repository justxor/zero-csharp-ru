> Машинный перевод · [Оригинал](../../../../docs/how-to/system/work-with-dates-and-times.md)

---
title: Work with dates and times index: 6
---

<a id="work-with-dates-and-times"></a>
# Работа с датами и временем

В 09:00 открывается магазин. Клиент разместил заказ в 09:00 в Осло. Повару потребовалось девять минут. Каждое заявление предполагает время, но они отвечают на разные вопросы.

- **Когда магазин открывается каждый день?** `TimeOnly` Хранит часы для чтения.
- **В какой день магазин закрыт?** `DateOnly` Сохраняет календарную дату.
- **Какой порядок был первым даже в разных городах?** Запись даты и времени
  с его зачетом от UTC использования `DateTimeOffset`Для будущего местного
  Приём, сохраняйте часовой пояс, его смещение может измениться.
- **Сколько времени заняла подготовка?** `TimeSpan` Представляет собой длительность.

Таблица использует одну и ту же дату и часы чтения, чтобы вы могли видеть, какая информация каждая из них. .NET Тип держится в нулевом режиме.

```text
  DateOnly  2026-12-24            a day, no time            (days since 0001-01-01)
  TimeOnly             22:30      a time of day, no date    (ticks since midnight)
  DateTime  2026-12-24 22:30      both, and a Kind:         (ticks of 100 ns)
                                  Utc, Local or Unspecified
  DateTimeOffset
            2026-12-24 22:30 +03:00
                                  both, and its offset from UTC: one instant
  TimeSpan  1.02:03:04.5          a length of time          (ticks of 100 ns)
```

Приходит из .NETРазличаются две вещи:

- **Парсинг охватывает общие форматы.** Использовать [Парс и TryParse](#read-a-date-from-text) для числового
  Даты, временные метки ISO и продолжительность. `ParseExact` и `TimeOnly.Parse` Они недоступны.
- **Нет базы данных часовых поясов.** `FindSystemTimeZoneById` знает только UTC и местную зону (см.
  [Чем отличается от .NET](#whats-different-from.net)).

`samples/Dates.cs` На этой странице приведено большинство примеров, `samples/Dice.cs` Те, что с `Clock`.

<a id="build-dates-and-do-arithmetic"></a>
## Постройте даты и сделайте арифметику

<!-- sample: samples/Dates.cs build -->
```csharp
DateTime landing = new DateTime(1969, 7, 20, 20, 17, 40, DateTimeKind.Utc);
Check("parts", landing.Year == 1969 && landing.Month == 7
    && landing.Day == 20 && landing.Hour == 20 && landing.Minute == 17);
Check("day of the week", landing.DayOfWeek == DayOfWeek.Sunday);
Check("day of the year", landing.DayOfYear == 201);
Check("Kind", landing.Kind == DateTimeKind.Utc);

DateTime later = landing.AddDays(1.5).AddMonths(6);
Is("AddDays, AddMonths", later.ToString("o"), "1970-01-22T08:17:40.0000000Z");
TimeSpan between = new DateTime(2026, 1, 1) - new DateTime(2000, 1, 1);
Check("subtracting gives a TimeSpan", between.Days == 9497);
```

`AddMonths` Он держит день там, где может, и переносит его туда, где не может (31 января плюс месяц).
28 февраля), и дата вне диапазона бросков `ArgumentOutOfRangeException` с .NETПослание.
`DateTime`, `DateOnly` и `TimeOnly` 8 байтов или меньше, поэтому здесь ничего не выделяется.

<a id="format-them"></a>
## Форматировать их

`ToString` и `TryFormat` брать .NETстандартные форматы (`"o"`, `"s"`, `"R"`, `"d"`...) и обычаи
шаблоны`"yyyy-MM-dd HH:mm"`), в современной культуре, которая является инвариантной, если программа не устанавливает другую:

<!-- sample: samples/Dates.cs formats -->
```csharp
Is("round trip", t.ToString("o"), "2026-03-05T14:07:09.0450000");
Is("sortable", t.ToString("s"), "2026-03-05T14:07:09");
Is("RFC 1123", t.ToString("R"), "Thu, 05 Mar 2026 14:07:09 GMT");
Is("short date", t.ToString("d"), "03/05/2026");
Is("long date", t.ToString("D"), "Thursday, 05 March 2026");
Is("custom", t.ToString("yyyy-MM-dd HH:mm:ss.fff"), "2026-03-05 14:07:09.045");
Is("names and 12 hours", t.ToString("dddd d MMMM, h:mm tt"),
    "Thursday 5 March, 2:07 PM");
Is("literals", t.ToString("'at' HH\\h"), "at 14h");
```

Если вы хотите распечатать только дату, `Console.WriteLine($"{t:yyyy-MM-dd}")` Для цикла, форматирующего даты в буфер многоразового использования, используйте `TryFormat`. `ToString` делает строку, которая остается на куче по умолчанию в родном ZeroПри хранении партии дат до момента печати отчета,
`Str.Format(arena, $"{t:o}")` Поместите текст на арену доклада.
Недействительный формат бросок `FormatException`.

A `DateTimeFormatInfo` Изменяйте имена, шаблоны, разделители и AM/PM-назначения, которые `ToString` (o), «r», «s» и «u» остаются одинаковыми везде, как и в .NET):

<!-- sample: samples/CustomFormats.cs dates -->
```csharp
string[] months = { "Januar", "Februar", "März", "April", "Mai", "Juni",
    "Juli", "August", "September", "Oktober", "November", "Dezember", "" };
var german = new DateTimeFormatInfo
{
    ShortDatePattern = "dd.MM.yyyy",
    LongTimePattern = "HH:mm:ss",
    DayNames = new[] { "Sonntag", "Montag", "Dienstag", "Mittwoch",
        "Donnerstag", "Freitag", "Samstag" },
    // Next to a day number .NET uses the genitive names: set both.
    MonthNames = months,
    MonthGenitiveNames = months,
};
var day = new DateTime(2026, 3, 5, 14, 7, 9);
Is("d", day.ToString("d", german), "05.03.2026");
Is("names", day.ToString("dddd, d. MMMM yyyy", german),
    "Donnerstag, 5. März 2026");
```

Встроенная культура имеет свои особенности: `day.ToString("D", CultureInfo.GetCultureInfo("de-DE"))` дает одинаковый `Donnerstag, 5. März 2026` (см.
[Встроенные культуры](../text/use-cultures-and-sort-text.md#built-in-cultures)).

<a id="offsets-one-instant-anywhere"></a>
## Оффсеты: один момент, в любом месте

A `DateTime` Часы для чтения; а `DateTimeOffset` Это чтение и насколько далеко оно от UTC, поэтому оно называет один момент. Два равны, когда они являются одним и тем же моментом, независимо от их смещения:

<!-- sample: samples/Dates.cs offsets -->
```csharp
DateTimeOffset meeting =
    new DateTimeOffset(2026, 6, 1, 9, 0, 0, TimeSpan.FromHours(3));
Is("with its offset", meeting.ToString("o"),
    "2026-06-01T09:00:00.0000000+03:00");
Is("the same instant in UTC", meeting.ToUniversalTime().ToString("o"),
    "2026-06-01T06:00:00.0000000+00:00");
Check("equal across offsets",
    meeting == meeting.ToOffset(TimeSpan.FromHours(-5)));
Check("Unix seconds", meeting.ToUnixTimeSeconds() == 1780293600
    && DateTimeOffset.FromUnixTimeSeconds(1780293600) == meeting);
```

<a id="dates-without-times-times-without-dates"></a>
## Даты без времени, времена без даты

<!-- sample: samples/Dates.cs dateonly -->
```csharp
DateOnly due = new DateOnly(2026, 12, 24);
Is("a date", due.ToString("o"), "2026-12-24");
Check("days between",
    due.DayNumber - new DateOnly(2026, 11, 28).DayNumber == 26);
TimeOnly start = new TimeOnly(22, 30);
TimeOnly end = start.Add(TimeSpan.FromHours(3), out int wrappedDays);
Check("wraps past midnight", end == new TimeOnly(1, 30) && wrappedDays == 1);
Check("IsBetween across midnight", new TimeOnly(23, 0).IsBetween(start, end));
```

<a id="lengths-of-time"></a>
## Длительность времени

<!-- sample: samples/Dates.cs timespan -->
```csharp
TimeSpan span = new TimeSpan(1, 2, 3, 4, 500);
Is("constant", span.ToString(), "1.02:03:04.5000000");
Is("general", span.ToString("g"), "1:2:03:04.5");
Is("custom", span.ToString("hh\\:mm\\:ss"), "02:03:04");
Check("exact from integers",
    TimeSpan.FromHours(1, 30) == TimeSpan.FromMinutes(90));
Check("multiply", span * 2 == new TimeSpan(2, 4, 6, 9));
```

The `From*` перегрузки, которые принимают целые числа (.NET 9) являются точными; те, которые принимают `double` усечение до клеща, как в .NET.

<a id="read-a-date-from-text"></a>
## Прочитайте дату из текста

Использовать `TryParse` для ввода пользователем. Он возвращает ложные данные и устанавливает результат на его значение по умолчанию, когда ввод недействителен. `Parse` Когда недействительный текст должен быть выброшен.

<!-- sample: samples/DateParsing.cs parse-date -->
```csharp
DateOnly day = DateOnly.Parse("2024-02-29");
DateTimeOffset instant = DateTimeOffset.Parse("2024-02-29T10:45:00+02:00");
TimeSpan duration = TimeSpan.Parse("1.02:03:04.005");
bool valid = DateTime.TryParse("2024-02-29T08:45:00Z", out var local);
```

Временная метка без зоны дает `DateTime` с `Kind` устанавливать `Unspecified`- Прогулка
`Z` или числовое смещение преобразует момент в местное время. `DateTimeOffset` Чтобы сохранить
Без него он использует местный зачет на эту дату.

Парсеры принимают даты ISO, числовые даты в заказе поставщика на месяц / день и даты, такие как: `1 Dec 2026`Используйте четырехзначный год для обмена. Длительность принимает только дни,
`hh:mm` и `[d.]hh:mm:ss[.fffffff]`Это подмножество .NETФорматы. Полный ассортимент
Флаги, специфичные для культуры, и флаги стилей недоступны.

Для свиданий внутри Джона, [Читатель JSON](../text/read-and-write-json.md#dates) непосредственно применяет правила даты JSON, включая сохранение UTC для отслеживания `Z`.

<a id="measure-how-long-something-takes"></a>
## Как измерить, сколько времени что-то занимает

`Stopwatch` работает как в .NET:

<!-- sample: samples/Dates.cs stopwatch -->
```csharp
Stopwatch watch = Stopwatch.StartNew();
long sum = 0;
for (int i = 0; i < 100_000; i++)
    sum += i;
watch.Stop();
TimeSpan took = watch.Elapsed;
```

Его клещи наносекунды на каждой цели.`Stopwatch.Frequency` 1000 000 000, то есть код, который делится на `Frequency` Дает правильный ответ и код, который принимает их за `TimeSpan` клещи
(100 нс) Не используется: `Elapsed` or `GetElapsedTime` для `TimeSpan`Он читает монотонные часы, которые
Это только движение вперед: изменение времени суток не влияет на него.

Под ней находится `Clock.Monotonic` (`lib/Clock.cs`), a `long` Количество наносекунд, которые вы можете прочитать самостоятельно, без каких-либо объектов:

<!-- sample: samples/Dice.cs time -->
```csharp
long start = Clock.Monotonic;
long sum = 0;
for (int i = 0; i < 1_000_000; i++)
    sum += Opaque(i);
long elapsed = Clock.Monotonic - start; // nanoseconds
```

Разрешение зависит от цели: хорошо под микросекунду на Linux, macOS, Windows и UEFIПримерно миллисекунда на DOS и шестьдесят секунды на C64. Измерьте что-то, что занимает достаточно много времени, или повторите это.

`TimeProvider.System` И здесь тоже, с `GetUtcNow`, `GetTimestamp` и `CreateTimer`и a
`TimeProvider` Вы можете сами зайти на часы в тестах: см.
[Используйте другие часы](../concurrency/use-async-and-await.md#use-another-clock).

<a id="the-date-on-a-small-target-clock-and-calendartime"></a>
## Дата на небольшой цели: часы и часы CalendarTime

`DateTime` приносить .NETКалендарный код и, как только вы его отформатируете, .NETНа мишени, где
каждый килобайт, например, C64 или микроконтроллер; `lib/Clock.cs` Есть более короткий путь к дате: `Clock.UnixSeconds` и `Clock.UnixMilliseconds` отсчет с 197001-01 00:00 UTC, и
`Clock.UtcNow` превращает время в `CalendarTime`, структура с годом, месяцем, днем, временем суток
День недели в виде полей:

<!-- sample: samples/Dice.cs calendar -->
```csharp
CalendarTime now = Clock.UtcNow;
var text = StrBuilder.Create(arena);   // such as 2026-11-22 18:05:09
text.Append($"{now.Year}-{now.Month:D2}-{now.Day:D2} ");
text.Append($"{now.Hour:D2}:{now.Minute:D2}:{now.Second:D2}");
```

`CalendarTime.FromUnixMilliseconds` и `ToUnixMilliseconds` Преобразовать в обоих направлениях в любое время
с 1 по 9999 год. часовых поясов нет: время UTC, кроме как на DOS и UEFIгде это все, что говорят часы ПК, обычно местное время. У C64 нет даты: оба часа насчитали шестьдесят секунды с момента включения машины. `DateTime` Это тот, который нужно использовать: он делает то же самое и многое другое. .NETИмена.

<a id="time-zones-and-local-time"></a>
## часовые пояса и местное время

`DateTime.Now`, `ToLocalTime` и `DateTimeOffset.Now` использовать часовой пояс системы через C
библиотека `localtime_r`, которая знает зону и правила ее светосбережения на любой год. Обычная зона с фиксированным смещением преобразует, как и любая другая:

<!-- sample: samples/Dates.cs zones -->
```csharp
TimeZoneInfo india = TimeZoneInfo.CreateCustomTimeZone(
    "India", new TimeSpan(5, 30, 0), "India", "India Standard Time");
DateTime noonUtc = new DateTime(2026, 1, 15, 12, 0, 0, DateTimeKind.Utc);
Is("to a zone", TimeZoneInfo.ConvertTime(noonUtc, india).ToString("o"),
    "2026-01-15T17:30:00.0000000");
DateTime inIndia = new DateTime(2026, 1, 15, 17, 30, 0);
Check("and back",
    TimeZoneInfo.ConvertTimeToUtc(inIndia, india) == noonUtc);

TimeSpan local = TimeZoneInfo.Local.GetUtcOffset(DateTime.UtcNow);
Check("Now is UtcNow plus the local offset",
    Math.Abs((DateTime.Now - DateTime.UtcNow - local).TotalSeconds) < 2);
```

```text
  target                             local time comes from
  ---------------------------------  ------------------------------------------
  Linux, macOS, iOS, Android         the tz database, through localtime_r
                                     (Id: TZ, or where /etc/localtime points)
  Windows                            the system's settings (Id: TZ or "Local")
  WebAssembly, DOS, UEFI, C64,       nothing: local time is UTC
  microcontrollers
```

Неоднозначные и пропущенные местные времена (когда часы идут назад или вперед) считаются стандартным временем, а старые местные средние времена округляются до целых минут. .NET На DOS и на DOS. UEFI Часы — это ПК, который обычно сохраняет местное время, поэтому здесь `UtcNow` Это действительно местное время.

<a id="whats-different-from-net"></a>
## Чем отличается от .NET

- **Нет базы данных часовых поясов.** `FindSystemTimeZoneById` знать `"UTC"` и локальной зоны Id; любой
  Другие Id бросает `TimeZoneNotFoundException`. `CreateCustomTimeZone` Создает зоны с фиксированным
  Смещение без правил корректировки.
- **On Windows** Идентификатор местной зоны и ее названия `TZ` or `"Local"`Нет. Windowsназвания зон и
  дат до 1970 года или после 3000 года, снимают смещение в конце.
- **No `Calendar` перегрузка** (Календарь всегда григорианский), нет `IConvertible`и нет
  Сериализация.
- **No `ParseExact`и нет `TimeOnly.Parse`.** `Parse` и `TryParse` Читайте общие форматы:
  смотреть [Прочитайте дату из текста](#read-a-date-from-text).
- **`Stopwatch` Клещи — это наносекунды** На каждую цель, как .NET"С" включатся Linux (Включено) Windows .NET's
  100 ns: читать: `Stopwatch.Frequency` Вместо того, чтобы предполагать.

`scripts/datetime-check/check-datetime.sh` Сравните все это с .NETболее чем миллионы ценностей,
В девяти часовых поясах.
