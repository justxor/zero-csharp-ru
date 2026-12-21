> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/use-reflection.md)

---
title: Use reflection in zero mode index: 40
---

<a id="use-reflection-in-zero-mode"></a>
# Используйте отражение в нулевом режиме

Предположим, в отчете указаны колонки, которые нужно показать. Вы знаете, что строки являются приказами при создании программы, но вы узнаете, какие свойства читать, только когда кто-то открывает отчет. `Zero.Reflection` Вы можете найти объект по имени и прочитать его стоимость. Вы также можете назвать метод или конструктор, или создать F# профсоюзное дело.

SDK находит ваши звонки на `Reflect` в момент сборки и генерирует код для типов и членов, которых вы просите. Во время запуска программа выбирает среди этих членов.
.NET Такие звонки, как `typeof(Order).GetProperties()` Недоступны в нулевом режиме.

**Экспериментально.** The [`ZeroCSharp.Reflection` проект](https://github.com/OnurGumus/zero-csharp/tree/master/sdk/ZeroCSharp.Reflection)
корабли с SDK 0.27.0 и более поздними. Когда вы включаете отражение, SDK поставляет
`Zero.Reflection.dll`Нет отдельного NuGet Нужен пакет.

<a id="read-a-property-by-name"></a>
## Прочитайте недвижимость по имени

В исполняемом `.csproj` or `.fsproj`Добавьте эту группу свойств внутрь. `Project`.

```xml
<PropertyGroup>
  <ZeroReflection>Automatic</ZeroReflection>
</PropertyGroup>
```

Добавить `using Zero.Reflection;` in C# or `open Zero.Reflection` in F#Вот тип строки.

<!-- sample: sdk/test/fixtures/csreflect/Program.cs order -->
```csharp no-check reason="Built by the SDK reflection test"
sealed record Order(int Total, string Tier);
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsreflect/Program.fs order -->
```fsharp no-check reason="Built by the SDK reflection test"
type Order = { Total: int; Tier: string }
```

Внутри точки входа найдите колонку, называемую `Total`Каждый дескриптор свойств сообщает вам имя и тип, прежде чем вы назовете его геттер. `GetValue` возвращает объект, поэтому проверьте тип, прежде чем отсоединять его.

<!-- sample: sdk/test/fixtures/csreflect/Program.cs read-total -->
```csharp no-check reason="Built by the SDK reflection test"
var order = new Order(42, "gold");
int total = 0;
foreach (var property in Reflect.GetProperties<Order>())
    if (property.Name == "Total" && property.PropertyType == typeof(int))
        total = (int)property.GetValue(order);
```

<div class="fs-alt"></div>

<!-- sample: sdk/test/fixtures/fsreflect/Program.fs read-total -->
```fsharp no-check reason="Built by the SDK reflection test"
let order = { Total = 42; Tier = "gold" }
let fields = Reflect.GetProperties<Order>()
let mutable total = 0
for property in fields do
    if property.Name = "Total" && property.PropertyType = typeof<int> then
        total <- unbox<int> (property.GetValue order)
```

Здесь `total` заканчивается как `42`Вы можете заменить `"Total"` Если не совпадает целое число свойств, петля уходит. `total` при его первоначальной стоимости `0`Отследите, нашли ли вы совпадение, если ноль является действительным общим.

Полное [C# программа](https://github.com/OnurGumus/zero-csharp/tree/master/sdk/test/fixtures/csreflect) и [F# программа](https://github.com/OnurGumus/zero-csharp/tree/master/sdk/test/fixtures/fsreflect) Это тесты SDK. [Проверить примеры из источника](#run-the-examples-from-source) Построить локальный SDK и попробовать оба.

<a id="choose-which-types-to-include"></a>
## Выберите, какие типы включать

Прямой звонок, как `Reflect.GetProperties<Order>()` всегда описывает `Order`Чтобы проверить фактический класс ценности, позвоните `Reflect.GetProperties(order.GetType())`SDK нужен набор типов, чтобы выбрать из этого вызова.

The `ZeroReflection` Устанавливайте элементы управления, которые установлены.

- **Ни одного** (по умолчанию) не включает API и этап сборки.
- **автоматический** Включает в себя типы, названные в прямых вызовах, такие как: `Reflect.GetProperties<Order>()`
  or `Reflect.GetProperties(typeof(Order))`плюс типы, зарегистрированные в `ReflectAttribute`.
- **Полный** добавляет подходящие необычные классы и интерфейсы, объявленные в исполняемом файле
  и закрытые классы общих приложений, построенные непосредственно в его компилируемом коде.

Например, если `Invoice` Вы приходите из библиотеки, и вы запрашиваете его только через переменную типа. `Type`Положи `[assembly: ReflectAttribute(typeof(Invoice))]` в C# Исполняемый, после импорта и до объявления типа. Зарегистрируйте каждый возможный производный тип. Поиск во время выполнения соответствует точному типу. Звонок через базовый класс или интерфейс по-прежнему использует переопределение или реализацию получателя.

`Full` Это может сделать программу больше. Она по-прежнему генерирует только запрошенные виды
Члены. Зарегистрируйте внешние типы и другие закрытые общие типы явно.

<a id="inspect-or-call-a-member"></a>
## Проверить или позвонить члену

- `Reflect.GetTypeInfo<T>()` Приведены тип, простое название, базовый тип и реализованные интерфейсы.
- `Reflect.GetProperties<T>()` - список публичных экземпляров без индексных параметров.
  Проверить `CanWrite` перед `SetValue`Частные и только init-настройщики исключены.
- `Reflect.GetMethods<T>()` Перечислите методы публичных экземпляров и методы публичной статики
  объявленный тип. `Invoke(instance, args)`, пропуская нуль для статического метода.
- `Reflect.GetConstructors<T>()` Список общественных экземпляров конструкторов бетонных классов.
  Использовать `Invoke(args)` Чтобы создать пример.
- `Reflect.GetUnionCases<T>()` Списки публичных F# Справочные дела профсоюза в порядке тега.
  проверять `Name`, `Tag` и типы полей, затем вызов `Create(fields)`.

Первые четыре запроса также принимают `Type`Чтобы выбрать перегрузку, проверьте `Name`,
`DeclaringType`, `ParameterCount` и `GetParameterType(i)`Приведите аргументы в порядок
с точными типами. Zero Режим отбрасывает и отбрасывает их без численного расширения. Нулевой аргумент обеспечивает значение по умолчанию параметра типа. Пустотный метод возвращает нуль.

Описатели, массивы аргументов и упакованные значения выделяют в текущем
[объектная область](../../concepts/glossary.md#object-scope)Держите их и предметы
Если вы называете живое, пока используете его, то для фиксированной прогулки по значению, например, хеширования каждого поля, подумайте о том, чтобы [генерируемые формы](walk-a-type-without-reflection.md).

<a id="when-a-query-fails"></a>
## Когда запрос не удается

- **ZERO034 в момент сборки.** Запрос на время выполнения может не иметь типов кандидатов.
  тип или название в прямом запросе. Также проверьте открытый параметр типа, такой как
  `T` в родовом помощнике или в собственности, которая возвращает пролет.
  такого типа, как `Box<int>` свойства, ценности которых могут перемещаться как объекты.
- **`NotSupportedException` Во время бега.** SDK нашла несколько кандидатов, но пропустила
  - Зарегистрируйте этот тип и перестройте его.
  Даже если бы [.NET 11 Строить](../platforms/build-for-dotnet.md) Проходит. Используется.
  .NET Они могут видеть и другие виды.
- **Метод отсутствует.** Общие методы, методы, унаследованные от `object`Особенный
  имена, методы, не управляемые, списки с переменными аргументами и подписи, включающие
  указатели, посредственные или поперечные значения исключаются.
  Реализация, запрос самого интерфейса.

Сделай это `Reflect` Звонки в исполняемом файле. SDK может проверять публичные типы из ссылающихся нулевых библиотек. Подписанные сборки, проекты GPU и настольные компьютеры C# Программы с названным родным экспортом не поддерживаются.Включение отражения также отключает пропуск специализации родного цикла SDK.

<a id="run-the-examples-from-source"></a>
## Проверить примеры из источника

Следуйте за мной. [Построить из репозитория](../platforms/build-from-the-repository.md) чтобы построить вилку с нулевой резьбой. Запускайте команды ниже из нулевой резьбы. Упаковка SDK требует Docker для обрезки Linux компиляторы, то .NET SDK 10.0.400 или новее и Clang. Установите .NET 11 SDK для сравнения с .NET 11.

`ZERO_HOSTS` Выбирает компиляторы для упаковки. По умолчанию пытается упаковать все четыре,
В том числе и macOS Компилятор, который изначально строится на бфлате, не используется.

On **Linux**, установить бинутилы как для x64, так и для ARM64. SDK строит нативные объекты для обоих. На Debian или Ubuntu, добавьте `binutils-aarch64-linux-gnu` x64 или
`binutils-x86-64-linux-gnu` На ARM64, запустите линию для вашей машины.

```bash
ZERO_HOSTS=linux-x64 sdk/test/run.sh reflection     # Linux x64
ZERO_HOSTS=linux-arm64 sdk/test/run.sh reflection   # Linux ARM64
```

On **Apple Silicon**Вы можете запустить только Linux Тесты в Docker с помощью Linux Схема из руководства по установке.

```bash
ZERO_HOSTS=linux-arm64 sdk/test/linux.sh reflection
```

Чтобы провести тесты **нативный на macOS**установить инструменты командной строки Xcode и
.NET 10 SDK. Если у вас нет ни одного `../bflat/layouts/osx-arm64/bflat` не предустановленным
`sdk/trimmed/osx-arm64/bflat`Постройте macOS Компилятор из The Linux Арм64 макет.
Сценарий вилки требует доступа к тому же GitHub Упаковка корма, используемого во время установки. `GITHUB_TOKEN` Может храниться в ясном тексте в местном NuGet - конфигурация при добавлении корма. Используйте уже настроенный корм, если он доступен.

```bash
../bflat/tools/build-macos-layout.sh \
    ../bflat/layouts/linux-glibc-arm64 ../bflat/layouts/osx-arm64
```

Пакет Linux ARM64 первый. macOS Шаг обрезки использует список файлов.

```bash
ZERO_HOSTS="linux-arm64 osx-arm64" sdk/test/run.sh reflection
```
