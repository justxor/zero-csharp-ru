> Машинный перевод · [Оригинал](../../../docs/how-to/index.md)

---
title: Task guides index: 0
---

<a id="task-guides"></a>
# Руководящие указания по задачам

Что бы ты хотел построить, если бы только начал,
[Запустите свою первую программу](../get-started/index.md) or
[Попробуйте викторину в вашем браузере](../tutorial/index.md)Если у вас есть
существующий .NET проект, [Проверьте, что портировать](../from-dotnet/index.md).

Для краткого урока выберите проблему, которую вы можете увидеть.

| Что пошло не так? | Работать через пример |
|---|---|
| В доске прислали суп и хлеб, но на кухню достался пустой билет. | [Отследить две ссылки на один порядок](memory/check-ownership.md). |
| Второе сообщение в файле натолкнулось на первое. | [Узнай, кто пишет окончание строки](system/read-and-write-files.md). |
| Медленный клиент задержал всех остальных клиентов. | [Выполняйте три функции по очереди](concurrency/use-fibers.md). |
| Депозит прошел тесты, но превысил лимит счета. | [Найдите несостоявшийся баланс и исправьте правило](errors/prove-with-contracts.md). |

Заголовки раздела ниже открытые руководства по выбору между подходами.

<a id="ffsharpindexhtml"></a>
## [F#](fsharp/index.md)

[Построй свой первый родной F# программа](fsharp/write-fsharp.md)Тогда
[Пробежать пять таймеров вместе](fsharp/fsharp-async-and-agents.md) смотреть
Что происходит с другими работами, когда функция ждет?

<a id="memory-and-collectionsmemoryindexhtml"></a>
## [Память и коллекции](memory/index.md)

**Когда программа может отбросить данные?** [Проверить один временный интервал за раунд](memory/temporary-scopes.md),
[Поставка арены](memory/run-dotnet-code-in-an-arena.md),
[Заимствовать пространство для одного расчета](memory/use-scratch-memory.md),
[Держите только те струны, которые вам нужны](memory/keep-a-string.md) or
[Увольнять рабочие места самостоятельно](memory/remove-items-one-by-one.md).

**Кто должен быть в состоянии изменить его?** [Выберите коллекцию](memory/choose-a-collection.md),
[Проверьте, кто владеет заказом](memory/check-ownership.md) и
[Отредактировать оригинальную точку вместо ее копии](memory/pass-structs-by-ref.md).
Попробуй [Найти объезд на изменяющейся карте](memory/road-map.md) or
[Вычисление общего количества без временных списков](memory/query-data.md).

**Откуда ты знаешь, что это работает?** [Поймать чтение из свободной памяти](memory/catch-arena-mistakes.md),
[Найти утечку](memory/find-memory-leaks.md), [Тестирование памяти](memory/test-memory-usage.md)
or [Скрытые флаги в момент сборки](memory/check-a-method-never-allocates.md)Для блока со своей собственной жизнью, [Освободите себя](memory/free-memory-yourself.md).

<a id="text-and-data-formatstextindexhtml"></a>
## [Текстовые и форматы данных](text/index.md)

[Прочитайте строку](text/read-input.md), [Найти дату в нем](text/match-patterns.md)
и [выравнивать выход](text/format-text.md)Если ваши читатели ожидают разные форматы даты или номера, [Выберите культуру](text/use-cultures-and-sort-text.md).

- Для Джона, [Читать по одному полю за раз](text/read-and-write-json.md),
  [Посмотреть или изменить поле](text/use-json-documents.md) or
  [Сохранить и перезагрузить весь объект](text/serialize-json.md).
- Для XML, [Читать и писать ноды](text/read-and-write-xml.md) or
  [Опишите формат файла в классе](text/serialize-xml.md).

<a id="files-processes-and-timesystemindexhtml"></a>
## [Файлы, процессы и время](system/index.md)

[Сохранить файл](system/read-and-write-files.md), [Выберите свою папку](system/work-with-paths-and-directories.md)
or [Редактировать два байта в середине](system/use-streams.md)- Используй.
[даты и время](system/work-with-dates-and-times.md) группировать записи
Днем и в [повторяющиеся случайные числа](system/use-random-numbers.md) воспроизводить тестовый прогон.

Для командного инструмента, [Принять аргументы и вернуть код выхода](system/use-the-environment.md)Чтобы вызвать другой инструмент, [Начните процесс и соберите его выход](system/start-programs.md).

<a id="network-and-securitynetworkindexhtml"></a>
## [Сеть и безопасность](network/index.md)

[Отправка байтов на сервер эхо](network/use-the-network.md) следовать за
сообщение туда и обратно для веб-приложения, [Обслуживание HTTP API](network/serve-http.md) or [отправлять запросы с HttpClient](libraries/optional-libraries.md#http-and-https).

[Следуйте HTTPS-соединению](network/use-https.md) or
[Посмотреть криптографические API](network/use-cryptography.md).

<a id="concurrencyconcurrencyindexhtml"></a>
## [параллелизм](concurrency/index.md)

[Перевернуть два ожидания](concurrency/use-async-and-await.md) Чтобы получить оба ответа
Скорее. [Поверните каждый разговор](concurrency/use-fibers.md) Если один клиент медленный, если программа занята расчетами, [Разделите работу между процессорами](concurrency/run-in-parallel.md).

<a id="errors-and-checkserrorsindexhtml"></a>
## [Ошибки и проверки](errors/index.md)

[Отчёт об одном отсутствующем файле и продолжение](errors/recover-from-errors.md),
[Проверьте, какие ошибки хост может восстановить после](errors/catch-null-references.md)
or [Найти, где остановилась программа](errors/debug-a-program.md)Чтобы раньше ловить ошибки, [Читать предостережения](errors/check-at-build-time.md) и [проверить арифметическое правило для каждого разрешенного ввода](errors/prove-with-contracts.md).

<a id="speed-and-mathspeedindexhtml"></a>
## [Скорость и математика](speed/index.md)

[Смешайте четыре аудио образца одновременно](speed/use-simd.md),
[Добавьте один ряд к каждой строке таблицы](speed/use-tensors.md) or
[Проверьте расчет GPU против CPU](speed/run-code-on-the-gpu.md).
Для полного применения, [Пусть маленькая языковая модель продолжит историю.](speed/run-a-language-model.md).

<a id="the-webwebindexhtml"></a>
## [Интернет](web/index.md)

[Запускай счетчик слов WebAssembly](web/build-for-webassembly.md),
[Подключить кнопку к C# or F#](web/make-web-components.md)или
[Сохранить список задач для SQLite](web/todomvc.md) Таким образом, он выживает при перезагрузке страницы.

<a id="platformsplatformsindexhtml"></a>
## [Платформы](platforms/index.md)

[Построить на одной машине для другой](platforms/build-for-another-target.md),
[производить сразу несколько исполняемых](platforms/build-for-several-targets.md)
or [Отладка того же источника .NET](platforms/build-for-dotnet.md).

- [Откройте окно игры](platforms/make-a-game-window.md) or [Связь существующей библиотеки C](platforms/call-c-libraries.md).
- [Загрузите программу без операционной системы](platforms/build-for-uefi.md).
- [Создать микроконтроллер](platforms/build-for-microcontrollers.md) и [Читать книгу Пико 2](platforms/use-pico2-hardware.md).
- [Запустите программу командной строки на Android или симуляторе iOS](platforms/build-for-android-and-ios.md).
- [Создайте образцы из этого хранилища](platforms/build-from-the-repository.md).

<a id="retro-machinesretroindexhtml"></a>
## [Ретро-машины](retro/index.md)

[Запуск программы DOS](retro/build-for-dos.md) и [рисовать картинку без мерцания](retro/draw-on-vga.md).
Над [Коммодор 64](retro/build-for-c64.md)Научиться [Код и данные в 50 КБ](retro/fit-in-50-kb.md)Для банковской памяти, попробуйте [Командир X16](retro/build-for-cx16.md).

<a id="libraries-and-interoplibrariesindexhtml"></a>
## [Библиотеки и интероп](libraries/index.md)

- **Запускай службу.** [Переопределить порт по умолчанию](libraries/configuration.md),
  [Хранить данные в базе данных](libraries/databases.md) и
  [Найти каждый вход для одного заказа](libraries/structured-logging.md).
- **Код обмена.** [Создать библиотеку](libraries/create-a-library.md),
  [Экспорт функций на другие языки](libraries/build-a-native-library.md)
  or [Изменить правила без восстановления программы](libraries/run-zeroscript.md).
- **Используйте родной код.** [Вызов функции C](libraries/call-c-directly.md)
  or [Добавить рутину в C или сборку](libraries/write-c-and-assembly.md).
- **Подготовьте данные перед запуском.** [Создайте код из файла](libraries/generate-code-at-build-time.md)
  or [Создайте таблицу поиска](libraries/build-tables-at-compile-time.md).
- **Проверяйте объекты.** [Ищите свойства по имени](libraries/use-reflection.md)
  or [Печать полей, которые вы уже знаете](libraries/walk-a-type-without-reflection.md).

[Просмотр дополнительных пакетов](libraries/optional-libraries.md) для сжатия, кэширования, HTTP и многое другое.

<a id="tools"></a>
## Инструменты

- [Пишите программы с кодексом или кодом Клода](write-with-claude-code.md)
  и держать Zero мастерство до настоящего времени с .NET инструмент.
