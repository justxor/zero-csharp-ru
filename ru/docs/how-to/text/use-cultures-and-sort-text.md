> Машинный перевод · [Оригинал](../../../../docs/how-to/text/use-cultures-and-sort-text.md)

---
title: Use cultures and sort text index: 9
---

<a id="use-cultures-and-sort-text"></a>
# Используйте культуры и сортируйте текст

Немецкий читатель ожидает 1234,5 написанных как `1.234,5` и дату как `Donnerstag, 5. März 2026`Шведский читатель ожидает `öl` после `zon` В сортировочном списке, где немец ожидает его раньше.
`ost`. .NET Обе культуры связаны с культурами (`CultureInfo`), а также библиотека, с .NETAPI:
Около 80 культурных традиций, построенных на .NETсобственные данные, а также инвариантная культура для текста, которая не должна зависеть от того, где работает программа.

Программа несет данные культуры только в том случае, если она просит эту культуру по имени. .NETПрограмма не запускается в культуре системы: `CultureInfo.CurrentCulture` Начинается как инвариантный.

<a id="built-in-cultures"></a>

<a id="format-numbers-and-dates-for-a-culture"></a>
## Форматные цифры и даты для культуры

`CultureInfo.GetCultureInfo("de-DE")` or `new CultureInfo("de-DE")` Дает культуру: ее цифры,
даты, имена и гильзы, как .NET Дает им с помощью реанимации. `ToString`, `Parse` or
`string.Format` как `IFormatProvider`:

<!-- sample: samples/Locales.cs numbers -->
```csharp
var german = CultureInfo.GetCultureInfo("de-DE");
var hindi = CultureInfo.GetCultureInfo("hi-IN");
Is("German", 1234567.891.ToString("N2", german), "1.234.567,89");
Is("German euros", 1234.5m.ToString("C", german), "1.234,50 €");
Is("Indian grouping", 12345678.ToString("N0", hindi), "1,23,45,678");
Check("parse German", double.Parse("1.234,5", german) == 1234.5);
```

`Is(name, actual, expected)` Проверка образца, что `actual` Это текст `expected`; это
Текст — это то, что получает программа, то же самое, что и текст. .NET Идет реанимация. `1234.5m.ToString("C", german)` is `1.234,50 €`и `double.Parse("1.234,5", german)` 1234.5.

Даты тоже следуют за культурой. `day` 5 марта 2026 года, 14:07:09 и `japanese` и `french` есть `ja-JP` и `fr-FR`:

<!-- sample: samples/Locales.cs dates -->
```csharp
Is("German date", day.ToString("D", german), "Donnerstag, 5. März 2026");
Is("Japanese date", day.ToString("D", japanese), "2026年3月5日 木曜日");
Is("French short", day.ToString("d", french), "05/03/2026");
var american = CultureInfo.GetCultureInfo("en-US");
Is("US", day.ToString("g", american), "3/5/2026 2:07\u202FPM");
```

Культура также имеет свои названия.`EnglishName` is `German (Germany)`и его оболочка (см.
[Верхний и нижний корпус](#upper-and-lower-case)). [Культуры в столе](#the-cultures-in-the-table)
Перечислите их.

<a id="make-a-culture-the-default"></a>
## Сделайте культуру по умолчанию

Создание культурного тока делает его по умолчанию для `ToString()`, `Parse`, `ToUpper()` и
`string.Compare`На этой нити. `turkish` is `CultureInfo.GetCultureInfo("tr-TR")`:

<!-- sample: samples/Locales.cs current -->
```csharp
CultureInfo.CurrentCulture = turkish;
Is("ToUpper() follows the current culture", "i".ToUpper(), "İ");
Is("so does char.ToUpper", char.ToUpper('i').ToString(), "İ");
Is("and number text", 1.5.ToString(), "1,5");
Check("and string.Compare", string.Compare("ılık", "ilaç") < 0);
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;
```

`CurrentCulture` и `CurrentUICulture` Также следуйте
[асинхронная операция](../concurrency/use-async-and-await.md#keep-a-value-across-awaits)Ребенок
Изменение любой установки в ребёнке оставляет настройку звонящего в покое, даже если они возобновляются на той же самой [волокно](../../concepts/glossary.md#fiber).

<a id="sorting-in-a-languages-order"></a>
## Сортировка в порядке языка

Сортировка по коду символа ставит каждый капитал перед каждой маленькой буквой.`"Zebra"` перед
`"apple"`и каждое письмо с акцентом после `z`Каждый язык имеет свой собственный алфавит: турецкий.
имеет бездонный `ı` перед `i`Шведский пут `ö` после `z` Где немцы сортируют его `o`Чешский ставят
`ch` после `h`И китайский отсортированный по пиньину список, отсортированный по коду, выглядит неверным для всех.

Культура `CompareInfo` Сравнение в порядке. Образец `Sorted(culture, words)` Сортирует копию слов с ним:

<!-- sample: samples/Sorting.cs sort-copy -->
```csharp
var compare = CultureInfo.GetCultureInfo(culture).CompareInfo;
string[] sorted = new string[words.Length];
for (int i = 0; i < words.Length; i++)
    sorted[i] = words[i];
new Span<string>(sorted).Sort((a, b) => compare.Compare(a, b, options));
```

и соединяет их с пробелами.Одни и те же слова в разных порядках выводятся на каждом языке:

<!-- sample: samples/Sorting.cs sorting -->
```csharp
string[] words = { "ılık", "ilaç", "çay", "cami", "ısı", "İzmir" };
Is("Turkish", Sorted("tr-TR", words), "cami çay ılık ısı ilaç İzmir");
Is("English", Sorted("en-US", words), "cami çay ilaç İzmir ılık ısı");
Is("Swedish", Sorted("sv-SE", "öl", "zon", "ost"), "ost zon öl");
Is("German", Sorted("de-DE", "öl", "zon", "ost"), "öl ost zon");
Is("pinyin", Sorted("zh-CN", "中国", "北京", "上海"), "北京 上海 中国");
```

`string.Compare(a, b, culture, CompareOptions.None)` Если вы делаете культуру актуальной, то и вы сравниваете.
`string.Compare(a, b)`, `CompareTo`, `StartsWith` и `IndexOf`.

<a id="letters-then-accents-then-case"></a>
### Письма, затем акценты, затем случай

Порядок приходит в уровнях, как в алгоритме коллации Unicode, который .NET Тексты сравниваются сначала по буквам; только если они одинаковы, то решаются акценты, и только если они одинаковы, то дело:

```text
  French:  cote < Cote < coté < côte < Côte

           letters    accents    case
  cote     c o t e    . . . .    small
  Cote     c o t e    . . . .    capital    same letters and accents:
  coté     c o t e    . . . ´               the case decides
  côte     c o t e    . ^ . .    small      an accent nearer the start
  Côte     c o t e    . ^ . .    capital    weighs more: côte > coté

  French (Canada) reads the accents from the end: coté > côte
```

Варианты оставляют уровни: `IgnoreNonSpace` акценты, `IgnoreCase` в случае, и
`IgnoreSymbols` Пространства, пунктуация и символы. Игнорирование случая следует за языком тоже
(`turkish`, `american` и `french` есть `tr-TR`, `en-US` и `fr-FR`):

<!-- sample: samples/Sorting.cs ignorecase -->
```csharp
var ignoreCase = CompareOptions.IgnoreCase;
Check("Turkish İ is i, ignoring case",
    string.Compare("İSTANBUL", "istanbul", turkish, ignoreCase) == 0);
Check("but not in English",
    string.Compare("İSTANBUL", "istanbul", american, ignoreCase) != 0);
var loose = CompareOptions.IgnoreNonSpace | CompareOptions.IgnoreCase;
Check("accents ignored",
    french.CompareInfo.IndexOf("Un résumé", "RESUME", loose) == 3);
```

Приказ является .NETДля каждого символа Unicode присваивает:

- письма каждой культуры, включая сокращения, такие как чешский язык; `ch` Датский и датский `aa`;
- акценты, сравниваемые с конца на французском языке (Канада);
- Верхний регистр сначала на датском языке;
- Идеографы по пиньину на китайском языке, по штрихам на китайском (Тайвань и Гонконг), в Японии
  Порядок на японском языке, а слогом хангуля их чтение на корейском.

<a id="numbers-in-text"></a>
### Числа в тексте

`NumericOrdering` сравнивает пробеги цифр по их значению, как это делает ICU: цифры любого сценария,
ведущие нули не подсчитаны, десятичная точка не является частью числа:

<!-- sample: samples/Sorting.cs numeric -->
```csharp
var numeric = CompareOptions.NumericOrdering;
string[] files = { "file10", "file2", "File3", "file1" };
Is("by value", Sorted("en-US", numeric, files), "file1 file2 File3 file10");
Is("digit by digit", Sorted("en-US", CompareOptions.None, files),
    "file1 file10 file2 File3");
Check("leading zeros don't count",
    american.CompareInfo.Compare("file02", "file2", numeric) == 0);
```

<a id="japanese-kana-and-full-width-letters"></a>
### Японская кана и полноразмерные буквы

`IgnoreKanaType` и `IgnoreWidth` лечит хирагану и катакану, а также полные и полуширинные формы
буквы, цифры, пунктуация, катакана и хангул, как одно и то же:

<!-- sample: samples/Sorting.cs kana -->
```csharp
var japanese = CultureInfo.GetCultureInfo("ja-JP").CompareInfo;
var noCase = CompareOptions.IgnoreCase;
Check("hiragana and katakana apart",
    japanese.Compare("あい", "アイ", noCase) < 0);
Check("alike with IgnoreKanaType",
    japanese.Compare("あい", "アイ", noCase | CompareOptions.IgnoreKanaType) == 0);
Check("full width alike with IgnoreWidth",
    japanese.Compare("ＡＢＣ", "abc", noCase | CompareOptions.IgnoreWidth) == 0);
Check("half width katakana found",
    japanese.IndexOf("ファイル名", "ｲﾙ", CompareOptions.IgnoreWidth) == 2);
```

<a id="upper-and-lower-case"></a>
## Верхний и нижний корпус

У турок и азербайджанцев есть свой корпус: пунктирный и без пунктирный i — отдельные буквы, поэтому
`i` становится `İ`Код, который понижает ключевое слово с текущей культурой, ломается в Турции для этого.
Причина, и именно поэтому `ToUpperInvariant` существует:

<!-- sample: samples/Locales.cs turkish -->
```csharp
var turkish = CultureInfo.GetCultureInfo("tr-TR");
Is("Turkish upper case", "istanbul".ToUpper(turkish), "İSTANBUL");
Is("Turkish lower case", "ISPARTA".ToLower(turkish), "ısparta");
Is("invariant upper case", "istanbul".ToUpperInvariant(), "ISTANBUL");
```

<a id="the-invariant-culture"></a>
## Инвариантная культура

Текст для файла или другой программы должен выходить одинаково везде, где программа работает.
`CultureInfo.InvariantCulture` Вот где это происходит. `CurrentCulture` Начинается.
`InvariantCulture` Одинокий оставляет [Названы столы культуры](#what-it-costs).

<!-- sample: samples/Cultures.cs invariant -->
```csharp
CultureInfo invariant = CultureInfo.InvariantCulture;
Check("format", 1234.5.ToString("N1", invariant) == "1,234.5");
Check("parse", double.Parse("1,234.5", invariant) == 1234.5);
Check("string.Format",
    string.Format(invariant, "{0:F2}", 2.5) == "2.50");
Check("the current culture is the invariant one",
    CultureInfo.CurrentCulture.Name == ""
    && CultureInfo.CurrentCulture.Equals(invariant));
Check("its numbers",
    NumberFormatInfo.CurrentInfo.NumberDecimalSeparator == "."
    && invariant.NumberFormat.NumberGroupSeparator == ",");
```

Инвариантная культура сравнивается по коду символов, как .NETРежим инвариантности (см.
[Чем отличается от .NET](#what-differs-from.net)).

<a id="formats-of-your-own"></a>
## Форматы собственных

Форматы любой культуры могут быть и вашими. `NumberFormatInfo` Вы начинаете как копия инвариантного, и можно установить все свойства: разделители, знаки, размеры группы, валюту и процентные символы и узоры. `ToString`, `TryFormat` и `Parse` Используйте их, чтобы .NETРезультаты:

<!-- sample: samples/CustomFormats.cs numbers -->
```csharp
var turkish = new NumberFormatInfo
{
    NumberDecimalSeparator = ",",
    NumberGroupSeparator = ".",
    CurrencySymbol = "₺",
    CurrencyDecimalSeparator = ",",
    CurrencyGroupSeparator = ".",
    CurrencyPositivePattern = 2,
    CurrencyNegativePattern = 1,
};
Is("N", 1234567.891.ToString("N2", turkish), "1.234.567,89");
Is("C", 1234.5m.ToString("C", turkish), "₺ 1.234,50");
Is("negative C", (-5m).ToString("C", turkish), "-₺5,00");
Check("Parse", double.Parse("1.234,5", NumberStyles.Number, turkish) == 1234.5);
```

Культура, которую вы создаете `new CultureInfo("")` or `Clone()` имеет собственные форматы (а)
`DateTimeFormatInfo` и для тех, кто уже был, и для тех, кто `CurrentCulture`, `ToString()` и `Parse`
Без провайдера следуйте ему:

<!-- sample: samples/CustomFormats.cs culture -->
```csharp
CultureInfo mine = (CultureInfo)CultureInfo.InvariantCulture.Clone();
mine.NumberFormat.NumberDecimalSeparator = ",";
mine.DateTimeFormat.ShortDatePattern = "dd.MM.yyyy";
CultureInfo.CurrentCulture = mine;
Is("ToString follows the current culture", 3.25.ToString(), "3,25");
Is("so does a date", new DateTime(2026, 11, 28).ToString("d"), "28.11.2026");
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;
Is("and back", 3.25.ToString(), "3.25");
```

- Программа, которая никогда не делает письменной `NumberFormatInfo` or `DateTimeFormatInfo` не несет
  Код, который их читает: создание одного — это то, что связывает его.
- `Console.WriteLine($"{n}")` с целым числом и без формата записывает сами цифры, с `-`,
  Какой бы ни была нынешняя культура, придайте ей формат (`{n:D}`) или звонить `n.ToString()` для
  Отрицательный знак культуры.

<a id="the-cultures-in-the-table"></a>
## Культуры в столе

В таблице представлено около 80 культур: английский, немецкий, французский, испанский, итальянский, португальский, голландский, скандинавские языки, польский, чешский, словацкий, венгерский, румынский, болгарский, турецкий, азербайджанский, русский, украинский, иврит, арабский (Египет), хинди, японский, корейский, китайский, индонезийский, Вьетнамцы и малайцы в своих основных странах и их нейтральные культуры (см.`de`,
`zh-Hans`). `CultureInfo.GetCultures` Имя, которого нет в столе, бросает
`CultureNotFoundException`:

<!-- sample: samples/Cultures.cs other -->
```csharp
CultureInfo german = new CultureInfo("de-DE");
Check("a culture from the table", german.EnglishName == "German (Germany)"
    && 1234.5.ToString("N1", german) == "1.234,5");
string? message = Thrown(() => new CultureInfo("@@"));
Check("a name it doesn't know throws", message == "Culture is not supported."
    + " (Parameter 'name')\n@@ is an invalid culture identifier.");
```

`Thrown` Помощник образца: он управляет лямбдой в
[`Catch.Run`](../../concepts/glossary.md#catch.run) И возвращает то, что он бросил.

Существует только григорианский календарь, поэтому культуры, чей календарь по умолчанию является другим (Саудовская Аравия, Таиланд, Иран), не включены в таблицу.

<a id="what-it-costs"></a>
## Сколько это стоит

Если посмотреть хотя бы одну культуру по имени или номеру, то можно увидеть общую таблицу для всех 81 культуры. Это занимает около 35 КБ перед любыми сортирующими таблицами.
`CultureInfo.InvariantCulture` Если вам нужно только инвариантное форматирование.

Вот размеры таблиц в байтах для четырех небольших программ, построенных с SDK 0.25.0 в режиме Release on: macOS ARM64. Они подсчитывают данные таблицы в исполняемом файле. Код, выравнивание и память, используемые во время выполнения, стоят дороже. Например, первое сравнение, которое требует порядка идеографа, распаковывает его в массив и сохраняет для последующих сравнений.

| Что делает программа | Стол культуры | Сортировка столов |
|---|---:|---:|
| Использует только `CultureInfo.InvariantCulture` | 0 | 0 |
| Выглядит `"de-DE"` и читает свое имя | 34,697 | 0 |
| Сравнение двух струн с немецкой культурой `CompareInfo.Compare` | 34,697 | 798,339 |
| Проведено такое же сравнение с `ZeroIdeographOrders` устанавливать `false` | 34,697 | 496,413 |

Переключатель сохраняет 301 926 байт сортировки данных. Он оставляет таблицу общей культуры нетронутой. Китайский, японский и корейский затем сортируют идеографы по радикальному и инсультному подсчету.

Программа, которая никогда не сортирует китайский, японский или корейский текст в своем собственном порядке, может оставить эти заказы с собственностью в своем проекте.

```xml
<ZeroIdeographOrders>false</ZeroIdeographOrders>
```

Даже если вы установили `CurrentCulture` Только для форматирования, программе все еще могут понадобиться таблицы сортировки. `string.Compare`, `CompareTo`, `StartsWith(string)` or `IndexOf(string)` Для порядковых сравнений, используйте `string.CompareOrdinal` or `==` Эти звонки сами по себе оставляют таблицы сортировки.

<a id="what-differs-from-net"></a>
## Чем отличается от .NET

```text
  what you write                      what zero mode does
  ----------------------------------  ---------------------------------------
  CultureInfo.InvariantCulture        the invariant culture
  CultureInfo.CurrentCulture          the invariant culture, until you set it
                                      (not the system's, as .NET would)
  new CultureInfo("de-DE")            German, from the table (writable)
  CultureInfo.GetCultureInfo("de-DE") German, read-only, the same object
                                      each time
  new CultureInfo("sw-KE")            CultureNotFoundException: not in the
                                      table (.NET with ICU knows it)
  x.ToString(provider)                the provider's formats
  "i".ToUpper(turkish)                "İ"
  string.Compare(a, b, turkish,       Turkish order: ı before i
      CompareOptions.None)
  string.Compare(a, b, invariant,     by character code (.NET's invariant
      CompareOptions.None)            mode)
```

- **Инвариантная культура** Сопоставляется по коду символа, как в .NETИнвариантный режим (с
  В реанимации. .NET сортирует его в корневом порядке, поэтому программы, которые не используют культуры, остаются маленькими.
  игнорировать `NumericOrdering`Как .NETИнвариантный режим делает.
- **Неназначенные и используемые в частном порядке персонажи** Сортировать после всех остальных.
- **Редкие случаи:** несколько редких пробегов сочетания знаков в необычных порядках, и несколько японских
  Совместимость символов под `IgnoreCase`Сравните по-разному (проверка против) .NET
  Найдено около одного текста из 300 000.
- **Один снимок из реанимации.** Орден представляет собой снимок одного ICU: одного .NET Используется на машине
  Это и породило таблицы. macOS, Linux и Windows Отправьте свой собственный ICU и каждую версию
  Изменить некоторые правила, поэтому .NET В другом месте можно сортировать редких персонажей, новых смайликов или азиатских персонажей.
  Форматы культур - это снимок, сделанный таким же образом.

См. также: [Строки без GC](../../concepts/strings.md) для облицовки и сравнения в инвариантной культуре, и [Текст формата](format-text.md) для .NETФорматные строки.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- `samples/Cultures.cs`, `samples/Locales.cs`, `samples/Sorting.cs` и
  `samples/CustomFormats.cs` Запустите примеры на этой странице.
- `scripts/gen-cultures` восстанавливает культуральный стол и сортировочные столы, читая
  приказы от .NETСобственные сравнения. Запуск его на другой машине может изменить таблицы:
  генерируемый `CollationData.cs` Имена, из которых они вышли.
- `scripts/cultures-check/check-cultures.sh` Сравнивает все культуры в таблице с .NET's.
- `scripts/collation-check/check-collation.sh` Сравнение миллионов случайных текстов в каждом
  Культура с собою .NETСравнение, `IsPrefix`, `IsSuffix`, `IndexOf` и `LastIndexOf`.
- `scripts/culture-check/check-culture.sh` Сравнивайте свои форматы с .NETконец
  миллионов ценностей.
- С `./build.sh`, `ZeroIdeographOrders=false` Блефет
  `--feature Zero.Globalization.IdeographOrders=false`.
