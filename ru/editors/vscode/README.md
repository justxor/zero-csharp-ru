> Машинный перевод · [Оригинал](../../../editors/vscode/README.md)

<a id="zeroscript-for-vs-code"></a>
# ZeroScript VS код для

Открыть `.zs` Файл или выберите **ZeroScript** как язык безымянного редактора. `zsprice`, `zsfn`, `zsquery` или `zssum` и выберите фрагмент.
`input`, `text`, `array` или `fn` За помощью.

```text
if (text == "gold") { return input - input / 5; }
return input;
```

Использовать **ZeroScriptRun Rule with Inputs (Править с помощью входов)** В командной палитре.
`2500` и `gold`- Вон там. ZeroScript выходной канал показывает результат `2000`,
Затраченное топливо и использованные слова. Кнопка воспроизведения работает с нулевым и пустым текстом. **ZeroScriptПроверить правило** Эти команды используют текущий буфер, включая несохраненные правки.

<a id="requirements"></a>
## Требования

VSIX содержит автономный CLI. Установите .NET время выполнения (8, 10 или 11) на хосте расширения и убедитесь, что `dotnet` Только доверенные рабочие места позволяют компиляцию и выполнение. В ограниченном режиме вы все еще можете использовать фрагменты, подсветку и помощь при наведении.

Live checks сообщает о первой ошибке компилятора в Problems. `input` и `text`Для правил, которые требуют собственных полей вашего приложения или обратных вызовов, отключите `zeroscript.liveChecks` и проверьте их в приложении. `zeroscript.fuel` - изменить стандартные 100 000 единиц за пробег. Только правила запуска, которым вы доверяете локально.

<a id="build-from-the-repository"></a>
## Построить из репозитория

С помощью .NET 11 SDK и Node.js 22 или новее, из корня репозитория:

```sh
npm --prefix editors/vscode test
npm --prefix editors/vscode run package
code --install-extension bin/packages/zeroscript.vsix
```

Запустить интеграционный тест редактора во временном профиле после создания:

```sh
profile=$(mktemp -d)
code --user-data-dir "$profile/data" --extensions-dir "$profile/extensions" \
    --extensionDevelopmentPath="$PWD/editors/vscode" \
    --extensionTestsPath="$PWD/editors/vscode/test/host.js" \
    --disable-extensions --skip-welcome --skip-release-notes --wait
```
