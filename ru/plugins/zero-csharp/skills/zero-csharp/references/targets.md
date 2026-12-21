> Машинный перевод · [Оригинал](../../../../../../plugins/zero-csharp/skills/zero-csharp/references/targets.md)

<a id="building-and-running-zero-projects"></a>
# Строительство и управление Zero проекты

Использовать `dotnet build -p:ZeroTarget=NAME`Явная нативная цель получает
`bin/Debug/zero03/NAME/`.Опустив цель, строит для хозяина в
`bin/Debug/zero03/`Построить хостов Linux x64 или arm64, Windows x64
Apple Silicon Macs. `docs/how-to/platforms/build-for-another-target.md`.

| ZeroTarget | Что проверить или проверить |
| --- | --- |
| `linux-x64`, `linux-arm64` | Linux Исполняемый с помощью glibc |
| `linux-musl-x64`, `linux-musl-arm64` | Статический исполняемый для Alpine, scratch или glibc LinuxДоступно в 0.27.0 |
| `win-x64`, `win-arm64` | Windows Исполняемый для выбранной архитектуры |
| `osx-arm64` | Apple Silicon исполняемый |
| `iossimulator-arm64` | Консольное приложение через `dotnet run` на Mac с Xcode и симулятором |
| `android-arm64` | Консольное приложение через `dotnet run` и адб |
| `uefi-x64`, `uefi-arm64` | Загрузить `.efi` с QEMU и OVMF |
| `wasm` | WASI модуль через Wasmtime или браузерный модуль `ZeroWasmModule=page` |
| `c64`, `cx16` | Открой. `.prg` VICE или x16emu соответственно |
| `pico2`, `r4` | `dotnet run` QEMU. Pico 2 также выпускает готовые к использованию планшеты `.uf2` |
| `dotnet` | Linux или macOS с .NET SDK 11.0.100 или более поздней версии. `dotnet bin/Debug/net11.0/App.dll` |

Перечислить несколько целей в `<ZeroTargets>linux-musl-x64;win-arm64;wasm</ZeroTargets>`Постройте один раз, затем запускайте или публикуйте одну цель за раз. Дайте каждой публикации свое собственное назначение, чтобы предотвратить более поздние сборки от замены более ранних выходов.

```bash
dotnet publish -p:ZeroTarget=win-arm64 -o publish/win-arm64
dotnet publish -p:ZeroTarget=linux-musl-x64 -o publish/linux-musl-x64
```

Для платформо-специфических путей в общем коде, предпочтите тесты функций компиляции времени, такие как: `Mos6502.IsSupported`Нативные цели делятся одной компиляцией IL.
`ZERO` идентифицирует a Zero Проект SDK и `ZERO_DOTNET` его .NET строить.
Использовать `ZeroDotnetTypes=Net` когда делиться .NETЗадача, поток или разъем с обычными библиотеками. Проверить расписание и поведение GC на обеих сборках. `docs/how-to/platforms/build-for-dotnet.md`.

<a id="templates-and-special-targets"></a>
## Шаблоны и специальные цели

- Использовать `dotnet new zerolib` для библиотеки, `zeropico` для досок, `zerosdl`
  Для SDL-окна, `zerollama` Для языковой модели и `zerogpu` для
  Металлические ядра. `ZeroGpu=Metal` Требуется Xcode на Apple Silicon.
  `ZeroGpu=Cuda` экспериментально на LinuxСоставление PTX в одиночку не может
  Проверить поведение на GPU.
- `dotnet new zerotodo -o Shopping` создает WebAssembly клиент и родной
  Правила обмена серверами. `-lang 'F#'` для F#Следуйте.
  `docs/how-to/web/todomvc.md` Для отдельных клиентских и серверных сборок.
- SDK 0.22.0 и более поздние версии `wasm`Запустите WASI приложение
  `dotnet run -p:ZeroTarget=wasm`Для страницы, подавайте сгенерированные файлы
  - через HTTP и выполнять обратные вызовы браузера.
  `docs/how-to/web/build-for-webassembly.md`Пробег WASI не может проверить DOM.
- Первый WebAssembly6502 или микроконтроллер создает дополнительные инструменты для загрузки.
  On macOS Сначала начните с Докера. Linux Arm64 не хватает llvm-mos сборок для
  C64 и X16. DOS и RISC-V используют скрипты репозитория, например.
  `./build.sh --dos Casts` или `./build.sh --riscv`.

<a id="fitting-a-program-on-the-c64"></a>
## Подборка программы на C64

Читать `docs/how-to/retro/build-for-c64.md` перед выбором структуры данных. Программа, куча и стек имеют общую площадь около 50 Кб. Измерить сборку выпуска. Проверить `.prg.elf` с llvm-mos `llvm-nm` для `__heap_start` и рутинные процедуры, которые должны выполняться при проверке переполненности канала
`obj/**/bitcode/mos/link.log`.

Предпочитаю фиксированные буферы с известными ограничениями. Выращивание словаря арены оставляет старые таблицы на арене. `Console.Write` или `Console.WriteLine` - Обработчики интерполяции, где это возможно. `String.Format` может вытягивать десятки килобайт. Запускать увеличивающиеся входы в VICE и сообщать о наблюдаемой емкости. Линия, содержащая только левую стрелку, завершает вход. F# Большие таблицы, проверьте ZERO024 и изолируйте постоянные массивы в файле без другой инициализации.
