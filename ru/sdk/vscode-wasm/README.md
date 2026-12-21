> Машинный перевод · [Оригинал](../../../sdk/vscode-wasm/README.md)

<a id="zero-c-wasm-previews"></a>
# Zero C# WASM Previews

в состоянии `zeroWasm.previews` в рабочем пространстве VS Code и отладке a C# Страница с Chrome и The WebAssembly Расширение DWARF отладки. **WASM ценности** появляется в Run and Debug для кадров с примитивными массивами или пролетами.
256 кодовых единиц UTF-16 или 64 номера. Расширить строку для отдельных элементов.

Создайте страницу с `ZeroWasmDebug=true` Использование SDK в этом хранилище.

<a id="install-locally"></a>
## Устанавливать локально

Из корня репозитория запустите следующее с помощью Node 24 и VS Code на PATH.

```sh
cd sdk/vscode-wasm
node --test preview.test.js
mkdir -p ../feed
npx --yes @vscode/vsce@4.1.0 package --no-dependencies --allow-missing-repository --out ../feed/zero-wasm-previews.vsix
code --install-extension ../feed/zero-wasm-previews.vsix
```

Для рабочего пространства, отличного от TodoMVCустановленный `"zeroWasm.previews": true` in
`.vscode/settings.json`Расширение считывает выбранный кадр Chrome
локальные параметры через адаптер отладки. Он считывает длину каждой поддерживаемой переменной и ограниченный префикс базовых данных. Первый элемент пролета расположен с помощью оценщика DWARF. На страницу не вводится код и не нужны помощники по времени выполнения. Неподдерживаемые типы сохраняют свои Обычные переменные отображения.
