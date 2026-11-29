# Скилы для dnd-ai-recap

Набор скилов для работы с репозиторием пересказов D&D 5e (Tomb of Annihilation).

## Созданные скилы

| Скил | Файл | Назначение | Статус |
|---|---|---|---|
| `recap-author` | `skills/recap-author/SKILL.md` | написание/правка пересказа сессии из субтитров | ✅ создан |
| `state-updater` | `skills/state-updater/SKILL.md` | обновление общих файлов кампании | ✅ создан |
| `consistency-checker` | `skills/consistency-checker/SKILL.md` | проверка согласованности имён, ссылок, дублей, противоречий | ✅ создан |
| `session-scaffolder` | `skills/session-scaffolder/SKILL.md` | каркас новой сессии | ✅ создан |
| `source-verifier` | `skills/source-verifier/SKILL.md` | сверка пересказа с сырыми субтитрами | ✅ создан |

## Подключение

- пользовательский уровень: `~/.config/opencode/skills/<name>/SKILL.md`;
- проектный уровень: папка `skills/` в корне репозитория + путь в `skills`-поле конфига (`opencode.json(c)` / `.opencode/opencode.json(c)`), см. https://opencode.ai/docs/config.
