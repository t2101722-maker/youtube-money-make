# Инвентарь найденных инструментов и Claude-настроек

Проверены папки текущего рабочего проекта: `repos/`, `tools/`, `shorts/`, `longform/`, `.claude/` и файлы `CLAUDE.md` / `AGENTS.md`. Это инвентарь локального рабочего места, а не журнал истории Claude: по этим файлам нельзя доказать, какой инструмент запускался в прошлых сессиях.

## Навыки YouTube, найденные локально

В `repos/youtube-agent-skill` найдены 11 skills; их исходники скопированы в `.claude/skills/` вместе с MIT-лицензией (`THIRD-PARTY-YOUTUBE-AGENT-LICENSE`). Из `repos/hyperframes` скопированы 9 релевантных видео-skills вместе с Apache 2.0 лицензией (`THIRD-PARTY-HYPERFRAMES-LICENSE`). Так они переносятся с репозиторием и Claude Code распознаёт их как project skills. Источники: [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill), [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes).

- `yt-audit` — аудит канала/контента.
- `yt-chapters` — главы по транскрипту.
- `yt-comment` — работа с комментариями.
- `yt-edit` — монтажный план/EDL.
- `yt-package` — упаковка выпуска.
- `yt-plan` — план канала/выпуска.
- `yt-retention` — разбор удержания.
- `yt-script` — сценарии и хуки.
- `yt-seo` — поисковая оптимизация.
- `yt-shorts` — короткие версии.
- `yt-viral` — анализ вирусных паттернов.
- `video-production` — наш проектный production-процесс и контроль качества.
- HyperFrames skills: `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `remotion-to-hyperframes`, `reverse-any-video`, `style-sampling`, `figma` и `slideshow`.

## Другие локальные проекты по теме

Это уже присутствовало в рабочей папке, но не копируется внутрь нового репозитория. Устанавливай/клонируй отдельно по ссылкам и проверяй требования и лицензии каждого проекта.

| Локальная папка | Upstream | Назначение |
|---|---|---|
| `repos/hyperframes` | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Видео как HTML/CSS/GSAP-композиции, preview и рендер через CLI. Основные skills также включены в `.claude/skills/`. |
| `repos/openfilm` | [openfilm/openfilm](https://github.com/openfilm/openfilm) | Открытый видеоредактор/проект для создания и монтажа. |
| `repos/OpenMontage` | [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Редактор/пайплайн монтажа, включая локальные skill-файлы. |
| `repos/TTS` | [coqui-ai/TTS](https://github.com/coqui-ai/TTS) | Синтез речи. Требования к моделям/языкам и лицензии весов проверять отдельно. |
| `repos/MoneyPrinterTurbo` | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Автоматизация коротких роликов; проверь источники, права на медиа, поддерживаемые сервисы и качество до использования. |
| `repos/stickman-video-director` | [kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director) | Скилл и материалы для stickman-видео. |
| `tools/freellmapi` | Локальный проект; источник не подтверждён в этом аудите | Интерфейс/API для языковых моделей; не обязателен для монтажа и публикации. |

В `shorts/` и `longform/` также есть локальные HyperFrames-проекты и их `build`-выходы. В этот публичный starter-kit они не включены: там могут быть пользовательские медиа, исходники и крупные сгенерированные артефакты.

## Claude / плагины

В `.claude/settings.json` текущего рабочего проекта включён только `hermoso@hermoso`. Другой YouTube-плагин в этом файле не указан. Этот файл не является доказательством, что плагин реально использовался; история вызовов и аккаунтные подключения сюда не входят. Machine-specific настройки плагинов и авторизации намеренно не копируются.

Для Claude Code skills уже включены в `.claude/skills/`. Для другого агента попроси его прочитать корневой `AGENTS.md`, `README.md` и при необходимости применить нужную инструкцию из `.claude/skills/`.

## Что не переносится автоматически

- Установленные приложения (FFmpeg, Node.js, DaVinci Resolve и др.).
- Большие модели TTS/изображений/видео и их веса.
- Авторизованные сессии Claude, Google/YouTube OAuth, cookies и API-ключи.
- Локальные исходники и финальные видео из `shorts/` и `longform/`.

Все перечисленное на втором компьютере настраивается отдельно. Не загружай личные медиа и секреты в публичный GitHub.
