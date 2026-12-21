> Машинный перевод · [Оригинал](../../../../docs/how-to/speed/run-a-language-model.md)

---
title: Run a language model index: 4
---

<a id="run-a-language-model"></a>
# Запуск языковой модели

Вы даете программе начало рассказа, а она пишет остальное, одно слово за раз. Модель - это рассказы260К: около 260 тысяч параметров, обученных на детских рассказах. Она компилируется в программу, поэтому программе не нужны ни файлы, ни сеть. Та же программа работает на Linux, macOS, WindowsRaspberry Pi Pico 2, DOS на 386, UEFI и
[В вашем браузере](../../get-started/browser.md).

<a id="make-the-program"></a>
## Сделайте программу

Шаблон делает проект с моделью и программой в нем:

```bash
dotnet new install ZeroCSharp.Templates
dotnet new zerollama -o Story
cd Story
dotnet run -c Release
```

```text
Once upon a time, there was a little girl named Lily. She loved to play outside in the park. One day, she saw a big, red ball. She wanted to play with it, but it was too high.
L
```

Это 64 токена (кусочка слов) во всем, считая «Однажды в то время» и стартовый токен, который не печатается. Он останавливается на 64 даже в середине слова, которое является одним из самых популярных. `L` По умолчанию программа всегда выбирает самый вероятный следующий токен, поэтому она рассказывает эту же историю каждый запуск, на каждой машине.

Программа использует эти опции после `--`:

| Вариант | Делает | по умолчанию |
|---|---|---|
| `-n 200` | Сколько токенов нужно сделать, включая подсказку | 64 |
| `-i "The dragon"` | Начало истории | `"Once upon a time"` |
| `-t 0.8` | Выберите слова случайно; чем выше, тем удивительнее | 0, самое вероятное слово (0.8 с `-c`) |
| `-p 0.9` | с `-t`Выберите только одно из самых вероятных слов | 0.9 |
| `-s 7` | Семя случайное для `-t`Таким образом, история может быть повторена. | 42 |
| `-c` | По очереди рассказывая историю с ним | |
| `-e` | с `-c`, распечатать каждую строку читать, для поворотов из файла | |
| `-v` | Также печатайте Token IDs | |

```bash
dotnet run -c Release -- -t 0.8 -s 7 -i "The dragon"
dotnet build -p:ZeroTarget=win-x64      # the same program for Windows
```

`dotnet run` без `-c Release` Создает Debug, который не оптимизирован и рассказывает истории в
- около половины скорости. `.vscode` Отладка папок в VS Code
([Отладить программу](../errors/debug-a-program.md)).
[Ваша первая программа](../../get-started/install-with-dotnet.md) Покрывает сам SDK.

<a id="what-is-in-the-project"></a>
## Что находится в проекте

Файл проекта ссылается на один пакет, `ZeroCSharp.Stories260K`, который удерживает модель в виде двух байтовых массивов, `Stories260K.Model` и `Stories260K.Tokenizer`Программа посвящена
1.1 МБ, и 1 МБ из них - модель. Код, который запускает модель, `Llama` и
`LlamaSampler`Он находится в библиотеке SDK.

Модель в формате llama2.c Андрея Карпати: файл модели и файл токенизатора. Чтобы использовать другую модель этого формата, передайте байты на `Llama.Create` вместо
`Stories260K.Model` и `Stories260K.Tokenizer`.

<a id="load-the-model"></a>
## Загрузите модель

`Llama.Create` берет модель и токенизатор, как байт пролетает и читает их там, где они
Весы никогда не копируются, а то, что работает в модели, когда она работает, происходит от модели, которая работает в режиме реального времени.
[арена](../../concepts/glossary.md#arena), блок памяти, программа берет кусочки
и освобождает всех сразу:

<!-- sample: samples/Llama.cs create -->
```csharp
Arena arena = Arena.Create(64 * 1024, "llama", throwOnOutOfMemory: true);
// Room for the tokens this run makes: -n of them, or all the model
// allows when taking turns.
int positions = turns ? 0 : steps;
Llama llama = Llama.Create(
    Stories260K.Model, Stories260K.Tokenizer, arena, positions);
```

Последний аргумент - сколько позиций (токенов) будет использовать забег; 0 означает, что вся модель позволяет, 512 для этого. Пролеты могут быть любыми, которые остаются на месте, пока используется модель. Здесь они представляют собой байтовые массивы, скомпилированные в программу; файл, прочитанный на арене, работает одинаково.

`llama.IsCreated` является ложным, когда модель или токенизатор неправильно сформированы.

<a id="how-much-memory"></a>
### Сколько памяти

```text
 the program (1.1 MB)              the arena
 +---------------------+           +---------------------------------+
 | model bytes, 1 MB   | <- read   | activations | key/value cache   |
 | tokenizer bytes     |   in      |             | grows with the    |
 | code                |   place   |             | positions         |
 +---------------------+           +---------------------------------+
```

Ключ/кэш-значение - это память модели токенов до сих пор, и это большая часть арены:

| Позиции | Ключ/значение кэша |
|---|---|
| 512, все модели позволяют | 655 КБ |
| 64 | 82 КБ |

Запрос только позиций, которые нужны для запуска, позволяет программе работать на Raspberry Pi Pico 2, который имеет 520 КБ оперативной памяти.

<a id="generate-text"></a>
## Создайте текст

Каждый шаг запускает модель на одном токене в одной позиции и получает оценку (логит) за каждый токен в словаре. Пока длится подсказка, следующий токен - подсказка. После этого сэмплер выбирает один. `Decode` Токен возвращается в UTF-8 байт:

<!-- sample: samples/Llama.cs generate -->
```csharp
int token = promptIds[0]; // BOS
for (int position = 0; position + 1 < steps; position++)
{
    unsafe
    {
        // SAFETY: Forward's logits are read before the next call.
        float* logits = llama.Forward(token, position);
        int next = position + 1 < promptCount
            ? promptIds[position + 1]           // still reading the prompt
            : sampler.Sample(logits, llama.VocabSize);
        if (next == 1)
            break; // BOS: the story is over
        Out.WriteUtf8(llama.Decode(token, next));
        if (verbose)
            Console.Write($"[{next}]");
        token = next;
    }
}
Console.WriteLine();
```

Генерация ничего не выделяет: `Forward` Работает в буферах `Create` Выбрав из арены, и `Decode` Включает в себя токенизатор. `Forward` возвращает указатель в эти буферы, поэтому результаты должны быть прочитаны до следующего звонка. `Out.WriteUtf8` записывает байты на стандартный выход
([Вне и внутри](../../concepts/glossary.md#out-and-in)).

<a id="choose-how-words-are-picked"></a>
## Выберите, как слова выбираются

`LlamaSampler.Create(vocabSize, temperature, topP, seed, arena)` Изготовляет пробоотборник.

- **Жадный** (`-t 0`, по умолчанию: всегда самый вероятный токен.
  Одна и та же история, каждый бег, каждая цель.
- **температура** (`-t 0.8`): разделить баллы по температуре и выбрать случайно.
  Это безопаснее, чем выше, тем удивительнее.
- **Верхний пучок** (`-p 0.9`): с температурой, выбрать только среди наиболее вероятных токенов, которые
  Вероятности складываются в p, поэтому маловероятный хвост никогда не поднимается.

`-s` Семена случайных чисел, поэтому выборочный рассказ может быть повторен.

<a id="take-turns-telling-a-story"></a>
## По очереди рассказывайте историю

С `-c`, вы и модель по очереди: каждая строка, которую вы вводите, присоединяется к истории, и модель добавляет предложение или два. Пустая строка позволяет ей идти сама по себе; конец ввода (Ctrl-D) останавливается. `-t`Слова выбираются случайно с температурой 0,8, так как жадный выбор заставляет модель повторяться.

```text
> Tom found a tiny robot in the garden.
 He was very fast and could not pick it up. He wanted to make a big, soft, store, but it was not bad.
> The robot said hello.

Tom was surprised.
```

Модель обучалась только продолжению детских историй, поэтому вопрос становится началом одного.

Повороты работают, потому что кэш ключа / значения сохраняет каждый токен истории до сих пор, поэтому каждый поворот запускает только новые токены. Программа кодирует вашу линию и подает свои токены на
`Forward` по одному, игнорируя оценки, затем очередь модели: каждый `Forward`
дает баллы для следующего токена, сэмплер выбирает один, и `Decode` печатает его, пока не закончатся два предложения или не выйдет 48 токенов:

<!-- sample: samples/Llama.cs turns -->
```csharp
for (int i = 1; i < count; i++)
{
    // SAFETY: the logits aren't used.
    unsafe { llama.Forward(token, position++); }
    token = ids[i];
}

// The model's turn.
int sentences = 0;
for (int produced = 0; produced < 48 && sentences < 2; produced++)
{
    int next;
    unsafe
    {
        // SAFETY: the logits are sampled before the next Forward.
        float* logits = llama.Forward(token, position++);
        next = sampler.Sample(logits, llama.VocabSize);
    }
    if (next == 1)
    {
        Console.WriteLine();
        Console.WriteLine("(The end. A new story begins.)");
        position = 0;
        token = 1;
        break;
    }
    ReadOnlySpan<byte> piece = llama.Decode(token, next);
    Out.WriteUtf8(piece);
    byte last = piece.Length > 0 ? piece[piece.Length - 1] : (byte)0;
    if (last == '.' || last == '!' || last == '?' || last == '\n')
        sentences++;
    token = next;
}
```

Когда история достигает 512 токенов, которые модель может запомнить, или модель заканчивает ее, начинается новая история.

<a id="where-it-runs"></a>
## Где он бежит

Он работает на всех мишенях, кроме C64 и Uno R4.

| Машина | |
|---|---|
| Linux, macOS, WindowsAndroid, iOS | да |
| WebAssembly | Да, [В вашем браузере](../../get-started/browser.md) слишком |
| UEFI | да |
| Raspberry Pi Pico 2 | Да, с меньшим количеством позиций (см. [Сколько памяти](#how-much-memory)) |
| ДОС | Да, на 386 тоже: 64 токена за несколько секунд эмулированного 386 |
| Коммодор 64 | Программа, которая работает по той же модели от RAM Expansion Unit (англ.)[Постройка для C64](../retro/build-for-c64.md#a-language-model)) |
| Arduino Uno R4 | no |

<a id="how-it-works"></a>
## Как это работает

Передний проход llama2.c: на слой, нормализация RMS, внимание с кодированием поворотного положения и сгруппированными головками ключа / значения, затем SwiGLU - блок "подача-передачи". - Продукты "матричный вектор", `RmsNorm`, `Softmax` и `Silu` Готовые ядра библиотеки
([Используйте готовые ядра](use-simd.md#use-the-ready-made-kernels)), которые используют SIMD
где набор инструкций сборки позволяет
([Назовите набор инструкций в проекте](use-simd.md#name-an-instruction-set-in-the-project)).
Токенизатор превращает текст в токены так же, как и llama2.c: кусок на персонажа, возвращаясь к байтам, затем сливая лучшую оценку соседней пары, пока не останется ни одного.

Жадная история модели была проверена на токен для токена против независимой реализации Python того же алгоритма.

<a id="in-the-zero-csharp-repository"></a>
## В репозитории нулевой формы

Этот раздел предназначен для людей, работающих над самой нулевой кшарпкой, с клоном хранилища.

Двигатель является `lib/Llama.cs`, ядра `lib/Kernels.cs`, и программа
`samples/Llama.cs`, который также является шаблоном `Program.cs`. `build.sh` компиляции
`models/stories260K.bin` и `models/tok512.bin` в программу как байтовые буквы, и
Для этого нужно создать образец с включенным SIMD, как Simd и Kernels.

```bash
./build.sh Llama
./run.sh Llama                              # "Once upon a time", the likeliest word each time
./run.sh Llama -t 0.8 -s 7 -i "The dragon"  # a different start, words picked by chance
./run.sh Llama -c                           # take turns telling a story with it
```

`test.sh` Проверяет жадную историю, которая одинакова на каждой цели.
