> Машинный перевод · [Оригинал](../../../../docs/how-to/text/match-patterns.md)

---
title: Match text with regular expressions index: 3
---

<a id="match-text-with-regular-expressions"></a>
# Совместите текст с регулярными выражениями

Вы хотите найти дату в строке текста и разделить ее год, месяц и день. В библиотеке есть регулярные выражения с .NETсинтаксис шаблонов для общих случаев, и .NETИмена:
`IsMatch`, `Match`, `NextMatch`, `Matches`, `Count`, `Groups[n].Value`, `Replace` и `Split`.

<a id="find-a-match"></a>
## Найдите матч

Образец создает `Arena arena = Arena.Create(64 * 1024);` Один раз.
`Regex.Create` сохраняет скомпилированный шаблон там, так что вы можете повторно использовать его
для каждой строки в файле. [временный охват](../memory/temporary-scopes.md) не может обеспечить `Arena` Параметр. Держите арену живой в последнем матче. Первая линия ниже должна дать год `2026` День и день `24`.

<!-- sample: samples/Patterns.cs match -->
```csharp
Regex date = Regex.Create(arena, @"(\d{4})-(\d\d)-(\d\d)");
RegexMatch m = date.Match("released on 2026-11-24, at last");
Check("a match and its groups", m.Success && m.Index == 12
    && Is(m.Value, "2026-11-24") && Is(m.Groups[1].Value, "2026")
    && Is(m.Groups[3].Value, "24"));
```

Что собой представляет матч:

```text
"released on 2026-11-24, at last"
             ^ m.Index is 12
             2026-11-24      m.Value
             2026            m.Groups[1].Value
                     24      m.Groups[3].Value
m.Success is true
```

`Check` и `Is` Это помощники образца: условие удерживает, а пролет удерживает этот текст.
Две вещи отличаются от .NET's `new Regex(pattern)`:

- **Модель компилируется в [арена](../../concepts/glossary.md#arena)** Что ты проходишь:
  блок памяти, который программа освобождает сразу. `Regex` и сопоставить с ним как
  Как часто, как вам нравится. Нет статических ярлыков, таких как `Regex.IsMatch(text, pattern)`.
- **Матч ничего не выделяет.** A `RegexMatch` это `ref struct`и `Value` и каждой группы
  `Value` Это пролеты: кусочки текста, который вы искали, а не новые строки.

Поскольку совпадение относится к тексту, оно живет только до тех пор, пока этот промежуток делает. Чтобы сохранить текст совпадения, скопируйте его, например, с `Str.Format(arena, $"{m.Value}")`.

В приведенных ниже примерах, `R(pattern)` является кратким описанием образца для
`Regex.Create(arena, pattern)`.

<a id="what-a-pattern-can-contain"></a>
## Что может содержать шаблон

| Поддерживаемый | Не поддерживается |
|---|---|
| Литературные; побеги `\t \n \r \f \v \e \0 \xHH \uHHHH`и `\` перед пунктуацией | Ссылки (на английском)`\1`) |
| `.` (все, кроме `\n`); классы `[abc]`, `[a-z]`, `[^...]` | Смотрим вперед и смотрим сзади: `(?=...)`, `(?<=...)` и их отрицания |
| `\d \w \s` и `\D \W \S`Только ASCII: `\d` is `[0-9]`, `\w` is `[A-Za-z0-9_]` | `\d`, `\w`, `\s` для других сценариев |
| якоря `^`, `$` (также перед финалом) `\n`), `\A`, `\z`, `\Z`, `\b`, `\B` | Атомные группы |
| `(...)` захваты, до 15 групп; `(?:...)` не захватывает | Группы, названные по номеру: `(?<2>...)` |
| `(?<name>...)` и `(?'name'...)`имена букв ASCII, цифры и `_` | Встроенные опции, такие как `(?i)` |
| Альтернативы, с вертикальной полосой между ними | |
| `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}`Каждый ленивец с `?` после того, как | |
| Варианты `IgnoreCase` (письма ASCII), `Multiline`, `Singleline` | `IgnoreCase` Письма за пределами АСКИ |

A `{` что не начинается счет - это буквальный `{`как в .NETУзор, который использует конструкцию из правой колонны, отклоняется при его создании (см.
[Недействительные паттерны](#what-they-cant)Два ограничения ASCII не отклоняются, они просто не
матч: `\d` не соответствует цифре другого сценария, и `IgnoreCase` не парный `é` с `É`.

Когда несколько матчей начинаются в одном месте, вы получаете один. .NETДвигатель находит первым: `a|ab` матчи `a`Жадный квантификатор берет столько, сколько может, и ленивый — как можно меньше.

<a id="every-match"></a>
## Каждый матч

`foreach` над `Matches` Проходит через каждый матч, слева направо, без перекрытий.
Введите цифры в тексте и `total` Начало 60:

<!-- sample: samples/Patterns.cs matches -->
```csharp
int total = 0;
foreach (RegexMatch number in Regex.Create(arena, @"\d+").Matches("10 20 30"))
{
    Str.TryParse(number.Value, out int value);
    total += value;
}
Check("foreach over the matches", total == 60);
```

После пустого совпадения поиск перемещается на одного персонажа, поэтому цикл всегда заканчивается. `NextMatch` переходить от одного матча к другому вручную, и `Count` Подсчитывает матчи.

<a id="replace"></a>
## Заменить

`Replace` брать .NETзаменяющие шаблоны, и записывают результат как новую строку на арене
Вы проходите:

<!-- sample: samples/Patterns.cs replace -->
```csharp
string? swapped = date.Replace(arena,
    "on 2026-11-25 and 2025-01-02", "$3/$2/$1");
// "on 25/11/2026 and 02/01/2025"
```

| В случае замены | Стоять за |
|---|---|
| `$1`, `${1}` | Группа 1 (пустая, если не участвовала) |
| `${name}` | Группа называется `name` |
| `$&` | Весь матч |
| `` $` ``, `$'` | Ввод до матча, после него |
| `$+` | Последняя группа |
| `$_` | Весь входной |
| `$$` | a `$` |

Все остальное после `$`таких как `$x` или группа, которой у шаблона нет, сохраняется как есть, как
.NET Последний аргумент ограничивает количество спичек, а другие перегрузки добавляются к одному из них.
`StrBuilder` (Библиотечный струнный конструктор) вместо этого или для `ScratchText` внутри `Arena.Scratch`
(см. [царапина памяти](../../concepts/glossary.md#scratch-memory)).

Для замены, которая зависит от матча, передайте функцию, как при .NET's `MatchEvaluator`Он добавляет то, что заменяет каждый матч, к разработчику, который он дается, поэтому ничего не выделяется на матч:

<!-- sample: samples/Patterns.cs evaluator -->
```csharp
// A MatchEvaluator: appends what replaces each match.
static void Doubled(RegexMatch match, StrBuilder output)
{
    Str.TryParse(match.Value, out long number);
    output.Append(2 * number);
}
```

<!-- sample: samples/Patterns.cs evaluator-use -->
```csharp
string? doubled = R(@"\d+").Replace(arena, "3 apples, 12 pears", &Doubled);
```

`doubled` is `"6 apples, 24 pears"`.

<a id="split"></a>
## Разделение

`Split` Они дают части входа между матчами. Они являются кусочками входа, так что это
Не выделяет ничего:

<!-- sample: samples/Patterns.cs split -->
```csharp
int fields = 0;
foreach (ReadOnlySpan<char> field in R(@"\s*,\s*").Split("a , b,c,,d"))
    fields++;           // "a", "b", "c", "", "d"
```

Как и в .NET:

- Текст каждой группы, которая принимала участие в матче, находится между фрагментами вокруг него:
  расщепление `1-2+3` on `(-)|(\+)` давать `1`, `-`, `2`, `+`, `3`.
- Количество выше 0 ограничивает количество частей; последняя часть входа.

<a id="name-the-groups"></a>
## Назовите группы

У группы может быть имя, которое `Groups[...]` и `${...}` Вместо его номера возьмите:

<!-- sample: samples/Patterns.cs named -->
```csharp
Regex stamp = R(@"(?<year>\d{4})-(?<month>\d\d)");
RegexMatch when = stamp.Match("since 2026-11");
ReadOnlySpan<char> year = when.Groups["year"].Value;     // "2026"
string? swappedNamed = stamp.Replace(arena, "2026-11", "${month}/${year}");
```

`swappedNamed` is `"11/2026"`.

- Названные группы нумеруются как .NET Их число: после всех безымянных, в порядке их
  Первые имена появляются в `(?<y>\d)(\d)` Неназванная группа 1 и `y` 2.
- Две группы с одинаковым названием - это одна группа, которая держит то, что последняя из них соответствует.
  Пойман.
- `GroupNumberFromName` и `GroupNameFromNumber` переходить от одного к другому.
  Для группы без названия, где .NET Приведем его номер в виде текста.

<a id="options"></a>
## Варианты

Варианты идут в a `RegexOptions` аргумент:

<!-- sample: samples/Patterns.cs options -->
```csharp
var hello = Regex.Create(arena, "hello", RegexOptions.IgnoreCase);
Check("IgnoreCase", hello.Match("Say HeLLo").Index == 4);
```

| Вариант | Эффект |
|---|---|
| `IgnoreCase` | Письма ASCII соответствуют любому случаю |
| `Multiline` | `^` и `$` Матч на каждой линии |
| `Singleline` | `.` матчи `\n` слишком |

<a id="what-they-cant"></a>

<a id="invalid-patterns"></a>
## Недействительные паттерны

`Regex.Create` Бросает, когда не может использовать шаблон:

| шаблон | `Regex.Create` бросать |
|---|---|
| Конструкция, которой у нее нет: обратная ссылка, обход, атомная группа, группа, названная числом, встроенный вариант | `ArgumentException` |
| Синтаксическая ошибка, такая как `(abc` | `System.Text.RegularExpressions.RegexParseException` |

Бросок завершает программу, если только [`Catch.Run`](../../concepts/glossary.md#catch.run)Замена этой библиотеки `try`/`catch`И ждет его (см.)
[Восстановление от ошибок](../errors/recover-from-errors.md)Исключение `Offset` Где находится
Парсер обнаружил ошибку: `(abc` Это 4, конец шаблона.

Для шаблона от пользователя, `TryCreate` Вместо этого, его позиция указывает на проблему, здесь начальный скобка на 0:

<!-- sample: samples/Patterns.cs errors -->
```csharp
bool valid = Regex.TryCreate(arena, "(abc", RegexOptions.None,
    out Regex _, out string? error, out int position);
Check("TryCreate gives the reason",
    !valid && error == "missing )" && position == 0);
```

<a id="why-it-cant-hang"></a>
## Почему нельзя вешать

.NETдвижок отступает: когда один из способов сопоставления терпит неудачу, он пробует следующий, и некоторые шаблоны
Это происходит во всех направлениях одновременно, один персонаж за раз (Пайк ВМ). Соответствие занимает время, пропорциональное длине текста, умноженной на размер шаблона, независимо от шаблона, поэтому нет `matchTimeout` Нужны:

<!-- sample: samples/Patterns.cs linear -->
```csharp
// A backtracking engine tries 2^40 ways to split the a's before it
// gives up; this one looks at each character once per instruction.
string aaa = "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
Check("no catastrophic backtracking",
    !Regex.Create(arena, "(a+)+b").IsMatch(aaa));
```

Вот почему отсутствуют ссылки и обходные пути: им нужно отступать.

<a id="differences-from-net"></a>
## Различия между .NET

| .NET | Здесь |
|---|---|
| `new Regex(pattern)`, `Regex.IsMatch(text, pattern)` | `Regex.Create(arena, pattern)`, сохранены и повторно использованы; нет статических ярлыков |
| `Match`класс; `m.Value` Новая строка | `RegexMatch`, a `ref struct`; `m.Value` Отрывок из вашего текста |
| `\d`, `\w`, `\s` и `IgnoreCase` Знай каждый сценарий | Только АССИИ: `\d` is `[0-9]` |
| обратные ссылки, обходные пути, атомные группы, `(?i)` | Отказ по какой-либо причине ([выше](#what-they-cant)) |
| отступление, `matchTimeout` | линейное время, поэтому не требуется тайм-аут ([почему](#why-it-cant-hang)) |
| Недействительный шаблон бросает `RegexParseException` | `Regex.Create` И его тоже бросают; `TryCreate` Вернуть причину |
| `GroupNameFromNumber` Неназванная группа дает свой номер в виде текста. | дает нулевой |
| a `Regex` Используется из многих нитей | Один поток за раз: дайте каждой нити свою собственную |

<a id="limits"></a>
## пределы

- **Один поток за раз.** Память, в которой работает матч, является частью компилируемой `Regex`Дай.
  Каждая нить имеет свою `Regex`С собственной арены.
- **15 групп захвата** максимум.
- **Глубокое гнездование.** Компилятор сохраняет открытые группы в скретч-памяти, а не в стеке, настолько глубоко.
  гнездование не переполняется даже [волокно](../../concepts/glossary.md#fiber)Маленький стек, как
  in .NETВместо этого вложение ограничено памятью на царапинах (около 56 байт на три уровня).
  `(?:`): слишком большой шаблон для него по-прежнему заканчивает программу, как и в случае с закончившейся памятью
  где угодно.

Смотрите также: The [`Regex` ссылка](../../reference/regex.html).

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой четкостью, а не для проектов SDK.

- Двигатель является `lib/Regex.cs`.
- `samples/Patterns.cs` Запустите каждый пример на этой странице; запустите его с помощью `./run.sh Patterns`.
