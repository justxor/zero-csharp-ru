# Первый запуск

[Оригинал на английском](../../../docs/get-started/index.md) · [Все разделы](../../INDEX-RU.md)

Соберём программу на C# или F#, которая спрашивает имя и здоровается. SDK нужен на машине разработчика. Готовый исполняемый файл можно запустить и на компьютере без .NET.

<a id="run-your-first-program"></a>
## Запускаем программу

Подойдёт .NET SDK 10.0.400 или новее на Linux (x64 или arm64), Windows x64 либо Mac с Apple Silicon. [Проверьте окружение](install-with-dotnet.md#what-you-need) или [откройте пример в браузере](browser.md).

Выберите язык. Первая команда устанавливает шаблоны, её достаточно выполнить один раз.

### C#

```bash
dotnet new install ZeroCSharp.Templates
dotnet new zero -o Hello
cd Hello
dotnet run
```

### F#

```bash
dotnet new install ZeroCSharp.Templates
dotnet new zero -lang F# -o Hello
cd Hello
dotnet run
```

Введите `Ann` и нажмите Enter.

```text
What's your name? Ann
Hello, Ann!
```

Запустите файл, который собрала команда `dotnet run`. На Linux или macOS выполните `./bin/Debug/zero03/Hello`, а в Windows PowerShell — `.\bin\Debug\zero03\Hello.exe`. На этот раз сразу нажмите Enter. Программа напечатает `Hello, world!`.

Откройте `Program.cs` или `Program.fs`. Замените `"world"` на `"friend"`, повторите `dotnet run` и снова нажмите Enter без ввода имени. Теперь программа выведет `Hello, friend!`.

<a id="the-biggest-difference"></a>
<a id="what-if-you-greet-a-thousand-people"></a>
## А если поздороваться с тысячей человек?

Программа читает имя в буфер на 64 символа. После вывода приветствия это место можно использовать для следующего имени. Так устроен ввод ответов в [учебной викторине](../tutorial/index.md).

В .NET сборщик мусора может освободить память, когда строка становится недоступной. В нативной программе Zero строка, созданная в обычной куче, остаётся там до завершения процесса. Для одного приветствия разница невелика.

Если на каждой итерации нужны новые объекты, откройте [временную область](../how-to/memory/temporary-scopes.md) вызовом `Temporary.Open()` внутри цикла. После закрытия области Zero сможет повторно использовать занятую память.

<a id="where-to-go-next"></a>
## Что дальше

- [Разобрать программу по строкам](install-with-dotnet.md#read-it-and-change-it) и собрать файл для распространения.
- [Сделать викторину](../tutorial/index.md), которая задаёт вопросы, проверяет ответы и показывает ошибки.
- [Перенести существующий проект .NET](../from-dotnet/index.md).
- [Разобраться в режиме zero](../concepts/zero-mode.md) и узнать, как он работает с памятью, исключениями и рефлексией.

<a id="building-for-another-machine"></a>
## Сборка для другой машины

По умолчанию программа собирается для текущего компьютера. В [руководстве по кросс-компиляции](../how-to/platforms/build-for-another-target.md) показано, как собрать тот же проект под Windows, WebAssembly, Commodore 64 и другие платформы. [Таблица платформ](../concepts/targets.md) поможет проверить зависимости.

<details>
<summary>Где запускаются программы Zero?</summary>

- Linux и Windows на x64 и arm64, macOS на Apple Silicon.
- Android arm64 и симулятор iOS поддерживают консольные программы.
- WebAssembly работает в окружении WASI, например wasmtime, или как модуль веб-страницы.
- На UEFI x64 и arm64 прошивка запускает программу без ОС.
- Raspberry Pi Pico 2 и Arduino Uno R4 доступны в QEMU. На настоящей Pico 2 тоже можно запускать программы. Для ядер RISC-V на Pico 2 используется QEMU.
- Для DOS нужен 386 с сопроцессором 387. На Commodore 64 под код, кучу и стек остаётся 50 КБ, тесты идут в эмуляторе. Порт Commander X16 поддерживает сообщество, CI проверяет только сборку.
- На Mac с Apple Silicon вычислительные ядра выполняются на GPU. Поддержка NVIDIA экспериментальная, авторы пока не проверяли её на физическом GPU.
- Сборка для обычной .NET позволяет использовать привычные отладчики и профилировщики.

Для DOS и RISC-V нужна [сборка из репозитория](../how-to/platforms/build-from-the-repository.md). Для остальных целей используйте `dotnet build`. Некоторым целям понадобятся дополнительные инструменты, например Docker на Mac.

</details>
