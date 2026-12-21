> Машинный перевод · [Оригинал](../../../dotnet/ZeroScript/README.md)

<a id="zeroscript"></a>
# ZeroScript

Пусть люди меняют цену, выбирают метки или корректируют порог датчика без переделки приложения. Хост выбирает данные и операции, которые может использовать правило. Он может приостановить правило, возобновить его позже и остановить его, когда иссякнет его бюджет исполнения.

[Автономный гид](https://onurgumus.github.io/zero-csharp/zeroscript/index.html) ·
[Языковая ссылка](https://onurgumus.github.io/zero-csharp/zeroscript/language.html) ·
[VS код](https://onurgumus.github.io/zero-csharp/zeroscript/vscode.html)

[Попробуйте игровую площадку браузера](https://onurgumus.github.io/zero-csharp/how-to/libraries/run-zeroscript.html)
или добавить библиотеку в .NET 8, 10 или 11 проект.

```sh
dotnet add package ZeroScript --version 0.1.0-preview.9
```

Использование командной строки без проекта:

```sh
dotnet tool install --global ZeroScript.Cli --version 0.1.0-preview.9
zeroscript eval 'return input * 2;' --input 21
```

В отдельной библиотеке нет зависимостей от пакетов. Zero C# Если вы также выбрали приложение с нулевой 03, выберите `ZeroCSharp.Script` Вместо этого обе библиотеки составляют один и тот же интерпретатор. Ссылка только одна в каждом приложении.

```csharp
using ZeroScript;

var vm = new ScriptEngine();
if (vm.Compile("return input * 2;") == ScriptStatus.Ready)
{
    if (vm.Start(input: 21, fuel: 100, heapWords: 0, stackSlots: 2)
        == ScriptStatus.Running && vm.Run() == ScriptStatus.Completed)
        Console.WriteLine(vm.Value);  // 42
}
```

Используйте один двигатель на активное исполнение. Конструкция выделяет все буферы. Повторное использование двигателя в нулевом режиме или конструирование его в пределах подходящей объектной области. Компиляция заменяет предыдущую программу, даже при отказе. `ErrorOffset` UTF-16 - это позиция с нулевой базой для компиляции ошибок. `Start` начинается с того, что
`Step(n)` резюме на сумму до n единиц первоначального топливного бюджета.
Шаг ничего не делает. `Completed`читать `TextValue` if `HasTextValue` Это правда и `Value` Иначе.

Для исполнения бюджетов, обратных вызовов хоста, разрешений и изоляции см. [встраиваемый путеводитель](https://github.com/OnurGumus/zero-csharp/blob/master/libs/Script/README.md)Для ненадежных источников изолируйте компиляцию и исполнение вместе.
