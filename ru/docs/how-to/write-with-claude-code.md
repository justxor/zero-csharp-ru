> Машинный перевод · [Оригинал](../../../docs/how-to/write-with-claude-code.md)

---
title: Write programs with Codex or Claude Code index: 13
---

<a id="write-programs-with-codex-or-claude-code"></a>
# Пишите программы с кодексом или кодом Клода

Помощник написал цикл, в котором использовал `Console.ReadLine()` Чтобы прочитать миллион строк. Итоги были верны, но программе понадобилось 274 Мб. Zero, струны [Оставайся на куче](../concepts/memory.md) Даже после того, как петля их сбросит. `In.ReadLine` Это позволило снизить его до 1,7 МБ в том же тесте с SDK 0,17.0.

The `zero-csharp` мастерство помогает помощнику выбрать, где выделить, справиться с неудачей и протестировать нативную сборку. Она включает в себя отдельные руководства к срокам службы, команды для конкретных целей и API. Помощник читает каждое руководство по мере необходимости.

<a id="follow-tool-updates"></a>
## Следите за обновлениями инструментов

The `skill` В нем было добавлено руководство [Проверка совместимости](../from-dotnet/check-compatibility.md) после 0.27.0 Проверить `dotnet zero --help` для `skill` Если в последнем пакете по-прежнему отсутствует команда, используйте
[автономный плагин](#use-the-claude-code-marketplace) в соответствии с Кодексом или
Кодекс в точке [мастерство в репозитории](https://github.com/OnurGumus/zero-csharp/tree/master/plugins/zero-csharp/skills/zero-csharp).

Установите инструмент один раз. Если он у вас уже есть, используйте его.
`dotnet tool update --global ZeroCSharp.Check` Вместо этого.

```bash
dotnet tool install --global ZeroCSharp.Check
dotnet zero skill
```

Вторая команда печатает каталог, содержащий `SKILL.md`.Этот путь меняется с версией. Чтобы следить за обновлениями, запустите строку для каждого используемого вами помощника. Эти команды работают в Bash и PowerShell.

```bash
dotnet zero skill install "$HOME/.agents/skills"  # Codex
dotnet zero skill install "$HOME/.claude/skills"  # Claude Code
```

Каждая команда пишет небольшую `zero-csharp/SKILL.md` В справочнике, который вы предоставили, помощнику предлагается спросить у глобального инструмента, где в начале каждого из них живет текущее умение. Zero Запуск одной и той же команды снова оставляет один файл, если у вас есть свой
`zero-csharp/SKILL.md`установщик останавливается и оставляет ваш файл на месте.

Когда появится новая версия, обновите инструмент один раз для обоих помощников.

```bash
dotnet tool update --global ZeroCSharp.Check
```

Проверить `dotnet zero --version` и `dotnet zero skill` чтобы увидеть, какую версию и каталог использует инструмент. Начните новый сеанс и попросите помощника использовать `zero-csharp` чтобы просмотреть цикл роста нативных куч. Обновление инструмента оставляет ваш проект `ZeroCSharp.Sdk` версия неизменна.

<a id="use-the-claude-code-marketplace"></a>
## Используйте рынок Claude Code

Если вы предпочитаете обновляться через рынок, пропустите погрузчик Claude Code выше и установите автономный плагин в Claude Code.

```text
/plugin install zero-csharp --marketplace OnurGumus/zero-csharp
```

В коде Claude, старше 2.1.275, сначала добавьте маркетплейс:

```text
/plugin marketplace add OnurGumus/zero-csharp
/plugin install zero-csharp@zero-csharp
```

Из раковины то же самое `claude plugin marketplace add OnurGumus/zero-csharp`Тогда
`claude plugin install zero-csharp@zero-csharp`В настольном приложении Claude,
**Настройка > Плагины > Добавить маркетплейс** принимает тот же `OnurGumus/zero-csharp`.

Чтобы предложить плагин всем, кто клонирует ваш проект, поместите как рынок, так и плагин в проект. `.claude/settings.json`Клод Код просит каждого из них установить его, как только они доверятся папке:

```json
{
  "extraKnownMarketplaces": {
    "zero-csharp": {
      "source": { "source": "github", "repo": "OnurGumus/zero-csharp" }
    }
  },
  "enabledPlugins": { "zero-csharp@zero-csharp": true }
}
```

Claude Code использует плагин, когда проект использует `ZeroCSharp.Sdk` или вы просите программу нулевого режима. `/zero-csharp:zero-csharp` Начать его по имени.

Обновление плагина независимо от .NET Инструмент.
`/plugin marketplace update zero-csharp` или включите автоматическое обновление
**/plugin > Рыночные площадки**.
