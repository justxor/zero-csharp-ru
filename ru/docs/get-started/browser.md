> Машинный перевод · [Оригинал](../../../docs/get-started/browser.md)

---
title: Try the samples in your browser index: 2
---

<a id="try-the-samples-in-your-browser"></a>
# Попробуйте образцы в вашем браузере

Запускайте реальные программы нулевого режима прямо здесь, ничего не устанавливая. WebAssembly, так что ваш браузер запускает его: по несколько десятков килобайт каждый, и 1,1 Мб для языковой модели, вес которой находится внутри нее. Это те же программы, которые проверяют тесты проекта.

<a id="pick-a-sample-and-run-it"></a>
## Выберите образец и проведите его

Каждый образец запускается, как только вы его выбираете: терминал показывает команду и то, что программа печатает, а источник программы находится ниже него. Измените аргументы или ввод и запустите его снова.

<div data-wasm-runner="../wasm/" class="not-prose wasm-runner">
  <div class="runner-picks" role="group" aria-label="Samples">
    <button type="button" data-sample="Llama" data-args="-n 200 -t 0.8 -s 7 -i &quot;The dragon&quot;" data-note="A language model of 260,000 parameters telling a story. Its weights are compiled into the 1.1 MB module. Change the length (-n), the seed (-s) or the start (-i).">Story model</button>
    <button type="button" data-sample="Llama" data-args="-c -s 3" data-stdin="Tom found a tiny robot in the garden.&#10;The robot said hello.&#10;&#10;Then they went home.&#10;" data-note="The same model taking turns: each line of standard input joins the story, and the model continues it. An empty line lets it go on by itself.">Take turns</button>
    <button type="button" data-sample="Quiz" data-stdin="46&#10;seven&#10;5&#10;17&#10;44&#10;&#10;74&#10;" data-note="The tutorial's quiz, answered from standard input: one line per question, and an empty line skips one.">Quiz</button>
    <button type="button" data-sample="Queries" data-note="Where, Select and GroupBy with no allocations during the query.">Queries</button>
    <button type="button" data-sample="Records" data-note="Records, anonymous types and the ToString they generate.">Records</button>
    <button type="button" data-sample="Core" data-note="Math, Interlocked, extension members and C# 15 unions.">C# 15</button>
    <button type="button" data-sample="Strings" data-note="Strings without a garbage collector.">Strings</button>
    <button type="button" data-sample="Collections" data-note="Lists and maps.">Collections</button>
    <button type="button" data-sample="Casts" data-note="Casts, is, as and type patterns.">Casts</button>
    <button type="button" data-sample="Threads" data-note="Parallel.For. WebAssembly in a page has one thread, so the loop runs on it.">Threads</button>
    <button type="button" data-sample="Guards" data-args="restore-order" data-note="See how a failed memory check stops the program. Try throw as the argument too.">Guards</button>
    <button type="button" data-sample="Tiny" data-note="The smallest program.">Tiny</button>
  </div>
  <p data-sample-note></p>
  <div class="runner-panes">
    <div class="runner-term">
      <label class="term-command"><span aria-hidden="true">$ wasmtime <span data-module-name></span></span>
        <span class="visually-hidden">Arguments</span><input type="text" spellcheck="false"></label>
      <output aria-live="polite"></output>
      <p class="term-status" data-status></p>
      <details class="term-input">
        <summary>Standard input</summary>
        <textarea rows="4" spellcheck="false" aria-label="Standard input"></textarea>
      </details>
      <button type="button" data-run>Run</button>
    </div>
    <figure class="runner-source">
      <figcaption data-source-name>samples/</figcaption>
      <pre><code class="language-csharp" data-source></code></pre>
    </figure>
  </div>
</div>

<a id="what-the-page-does"></a>
## Что делает страница

Страница дает каждой программе то, что терминал: его аргументы, стандартный вход из коробки, и стандартный вывод и ошибка, напечатанные ниже, с кодом выхода. `docs/content/run-wasm.js`Вместо загрузки библиотеки, в ней нет файлов, каталогов или переменных среды, так что `File.Exists` Отказ и открытие файла не удается, как это было бы в системе без них; образцы, которые пишут файлы, не запускаются здесь.

Программы работают так же, как и в режиме реального времени, по одной нити: WebAssembly Здесь нет ниток, так что
`Parallel.For` Запускает петлю на нити вызова. [Строить для WebAssembly](../how-to/web/build-for-webassembly.md) показывает как
Создавайте и запускайте те же модули самостоятельно.
