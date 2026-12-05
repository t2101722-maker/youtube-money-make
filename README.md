# YouTube Money Make

Набор для подготовки качественных YouTube-видео с coding-агентом: исследование темы, сценарии, озвучка, визуалы, монтаж, субтитры, контроль качества и упаковка выпуска.

> Доход от канала не гарантируется. Результат зависит от оригинальности, качества, аудитории и правил платформы.

## Быстрый старт

1. Прочитай [docs/SETUP.md](docs/SETUP.md) и [docs/LOCAL-INVENTORY.md](docs/LOCAL-INVENTORY.md).
2. Для Claude Code project skills уже находятся в `.claude/skills/`; остальные coding-агенты могут прочитать [AGENTS.md](AGENTS.md).
3. Выбери нужные программы в [docs/TOOLS.md](docs/TOOLS.md). Они не устанавливаются вместе с клоном.
4. Создай выпуск по [templates/episode-brief.md](templates/episode-brief.md).
5. Храни исходники и рендеры в `work/` — эта папка исключена из Git.
6. Для загрузки настрой OAuth отдельно по [docs/YOUTUBE.md](docs/YOUTUBE.md).

## Папки

- `.claude/skills/` — 11 YouTube skills и 9 HyperFrames skills, собранных из локальных upstream-репозиториев с сохранением лицензий.
- `skills/video-production/` — универсальная инструкция для других coding-агентов.
- `docs/` — настройка, подбор программ, рабочий процесс, OAuth и локальный инвентарь.
- `templates/` — бриф и чеклист упаковки выпуска.

## Лицензии и секреты

У каждого внешнего инструмента свои условия. Для скопированного набора YouTube skills сохранена MIT-лицензия в `THIRD-PARTY-YOUTUBE-AGENT-LICENSE`. Не коммить OAuth client secrets, `token.json`, API-ключи, cookies, медиа или финальные видео.
