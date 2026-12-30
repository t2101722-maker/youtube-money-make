# YouTube Money Make

Набор для подготовки качественных YouTube-видео с coding-агентом: исследование темы, сценарии, озвучка, визуалы, монтаж, субтитры, контроль качества и упаковка выпуска.

> Доход от канала не гарантируется. Результат зависит от оригинальности, качества, аудитории и правил платформы.

## Быстрый старт

1. Прочитай [docs/SETUP.md](docs/SETUP.md) и [docs/LOCAL-INVENTORY.md](docs/LOCAL-INVENTORY.md).
2. Для стратегии NeonRush и анализа ниши прочитай [docs/NEONRUSH_NICHE_RESEARCH.md](docs/NEONRUSH_NICHE_RESEARCH.md).
3. Перед каждым новым географическим видео NeonRush обязательно прочитай [docs/NEONRUSH_WINNER_LED_VISUAL_PRODUCTION.md](docs/NEONRUSH_WINNER_LED_VISUAL_PRODUCTION.md). Документ задаёт vidIQ research, отбор успешных видео, анализ кадров и визуальный стандарт.
4. Для Claude Code project skills уже находятся в `.claude/skills/`; остальные coding-агенты могут прочитать [AGENTS.md](AGENTS.md).
5. Выбери нужные программы в [docs/TOOLS.md](docs/TOOLS.md). Они не устанавливаются вместе с клоном.
6. Создай выпуск по [templates/episode-brief.md](templates/episode-brief.md).
7. Храни исходники и рендеры в `work/` — эта папка исключена из Git.
8. Для загрузки настрой OAuth отдельно по [docs/YOUTUBE.md](docs/YOUTUBE.md).

## Папки

- `.claude/skills/` — 11 YouTube skills и 9 HyperFrames skills, собранных из локальных upstream-репозиториев с сохранением лицензий.
- `skills/video-production/` — универсальная инструкция для других coding-агентов.
- `docs/` — настройка, подбор программ, рабочий процесс, OAuth, локальный инвентарь, стратегия ниши и стандарт визуального исследования NeonRush.
- `templates/` — бриф и чеклист упаковки выпуска.

## Лицензии и секреты

У каждого внешнего инструмента свои условия. Для скопированного набора YouTube skills сохранена MIT-лицензия в `THIRD-PARTY-YOUTUBE-AGENT-LICENSE`. Не коммить OAuth client secrets, `token.json`, API-ключи, cookies, медиа или финальные видео.
