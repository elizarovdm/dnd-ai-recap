# Скилы для dnd-ai-recap

Набор скилов для работы с репозиторием пересказов D&D 5e (Tomb of Annihilation) и добавления новых кампаний.

## Созданные скилы

| Скил | Файл | Назначение | Статус |
|---|---|---|---|
| `write-recap-using-subs` | `.opencode/skills/write-recap-using-subs/SKILL.md` | написание/правка пересказа сессии из субтитров | ✅ подключён |
| `state-updater` | `.opencode/skills/state-updater/SKILL.md` | обновление общих файлов кампании | ✅ подключён |
| `check-consistency` | `.opencode/skills/check-consistency/SKILL.md` | проверка согласованности имён, ссылок, дублей, противоречий | ✅ подключён |
| `add-empty-session` | `.opencode/skills/add-empty-session/SKILL.md` | каркас новой сессии | ✅ подключён |
| `new-image` | [SKILL.md](skills/new-image/SKILL.md) | `@new-image` — иллюстрация сцены по образам героев из `appearance.md` с сохранением в папку сессии | ✅ подключён |
| `new-fact` | [SKILL.md](skills/new-fact/SKILL.md) | `@new-fact` — записать факт текущей игры в `facts.md` для будущего рекапа | ✅ подключён |
| `add-campaign` | `.opencode/skills/add-campaign/SKILL.md` | новая кампания из готовой папки с рекапами, по правилам `AGENTS.md` и `chult/` | ✅ подключён |
| `check-recap` | `.opencode/skills/check-recap/SKILL.md` | сверка пересказа с сырыми субтитрами | ✅ подключён |
| `add-recap-from-vk` | `.opencode/skills/add-recap-from-vk/SKILL.md` | выгрузка полного рекапа из статьи VK с локальными картинками и обновлением общих файлов | ✅ подключён |
| `fact` | `.opencode/skills/fact/SKILL.md` | поиск конкретного факта по кампании; если нет в пересказах — предложить поиск на ngrpg.ru | ✅ подключён |

## Подключение

Скилы лежат в `.opencode/skills/` и подхватываются OpenCode автоматически: отдельный `opencode.json(c)` для этого не нужен. ID скила — имя его папки, например `write-recap-using-subs`.

OpenCode показывает агенту только имя и `description` из frontmatter; при нужной задаче агент сам загружает текст скила через инструмент `skill`. Вызвать скилл вручную можно, упомянув его в промпте: `@write-recap-using-subs`.

Новый скилл: добавьте папку `<id>/SKILL.md` в `.opencode/skills/` и заполните `description` во frontmatter. Не ставьте `metadata.opencode/autoinvoke: false` — иначе агент не увидит скилл в списке.

Корневая папка `skills/` больше не используется для загрузки: здесь осталась только эта документация.
