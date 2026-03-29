# Render Room Modx 3 Template

MODX 3 / PageBlocks проект на PHP 8.3 и MySQL 8 с Docker-окружением, Fenom-шаблонами и frontend-сборкой на Tailwind CSS 4.

## Текущее состояние проекта

- Активная тема и PageBlocks-элементы лежат в `modx/core/elements/`
- В текущей БД `pageblocks_elements_path` указывает на `/var/www/html/core/elements/`
- Локальный `site_url` сейчас настроен на `http://renderroom.test`
- Канонические friendly URL используются без завершающего `/`
- Popup/live-search работает на JSON-индексах из `modx/assets/data/search/`
- `modx/core/App/` и часть Sass/Tailwind-артефактов остаются в репозитории как legacy-слой

## Локальный запуск

### 1. Поднять Docker

```bash
docker compose up -d
```

По умолчанию порты берутся из `.env`:

- `APP_PORT=80`
- `DB_PORT=3306`
- `PMA_PORT=8081`

### 2. Проверить локальный домен

BrowserSync и MODX в текущем проекте ориентируются на `renderroom.test`.

Если домен не настроен локально, добавь в `/etc/hosts`:

```text
127.0.0.1 renderroom.test
```

После этого сайт открывается по адресу:

- [http://renderroom.test](http://renderroom.test)

### 3. Установить frontend-зависимости

```bash
cd modx
npm install
```

## Frontend workflow

Активная точка входа для CSS:

- `modx/assets/styles/main.css`

Сборка пишет результат в:

- `modx/assets/css/main.css`

### Основные команды

```bash
cd modx
npm run vendor:sync
npm run css:watch
npm run dev
npm run lint
```

### Скрипты

- `npm run css:watch` — Tailwind CLI watch для `assets/styles/main.css`
- `npm run bs` — BrowserSync через proxy на `http://renderroom.test`
- `npm run dev` — параллельно `css:watch` и BrowserSync
- `npm run dev:postcss` — альтернативный watch через PostCSS
- `npm run vendor:sync` — копирует frontend-библиотеки из `node_modules` в публичный `assets/libs`
- `npm run lint:js` — ESLint для `assets/js/`
- `npm run lint:css` — Stylelint для `assets/styles/**/*.css`
- `npm run lint` — оба линтера подряд
- `npm install` / `npm ci` — после установки автоматически запускают `postinstall` и синхронизируют vendor-файлы в `assets/libs`

## Структура проекта

```text
pB-modx3/
├── modx/
│   ├── core/elements/             ← активные шаблоны, чанки, сниппеты, плагины
│   ├── core/components/           ← установленные компоненты, кастомный SearchIndex
│   ├── assets/                    ← JS, CSS, изображения, JSON-индексы поиска
│   └── manager/                   ← MODX manager
├── docker/
├── docker-compose.yml
├── AGENTS.md
└── .env
```

## Ключевые директории

- Шаблоны: `modx/core/elements/templates/`
- Чанки: `modx/core/elements/chunks/`
- Формы: `modx/core/elements/chunks/forms/`
- Фильтры UI: `modx/core/elements/chunks/filters/`
- Обвязка `mFilter`: `modx/core/elements/chunks/mfilter/`
- JS: `modx/assets/js/`
- CSS-части: `modx/assets/styles/parts/`

## Поиск (SearchIndex)

Кастомный поиск не использует внешние search-библиотеки.

- PHP-генератор: `modx/core/components/searchindex/`
- JS-клиент: `modx/assets/js/search.js`
- Popup-разметка: `modx/core/elements/chunks/blocks/search_modal.tpl`
- Индексы: `modx/assets/data/search/projects.json`, `photoreports.json`, `pages.json`

Индексы сейчас генерируются с root-relative URL, поэтому не привязаны к `localhost`.

### Регенерация индекса

```bash
docker compose exec app php /var/www/html/core/components/searchindex/regenerate.php
```

Либо через браузер по `/core/components/searchindex/regenerate.php` при авторизации в manager.

## Vendor-библиотеки в assets

Публичные библиотеки, которые сайт подключает из `assets/libs`, теперь должны приезжать из `node_modules`, а не обновляться вручную.

Текущая схема:

- версия контролируется через `modx/package.json`
- файлы копируются командой `npm run vendor:sync`
- после `npm install` sync запускается автоматически через `postinstall`
- sync-скрипт лежит в `modx/scripts/vendor-sync.mjs`
- скопированные файлы в `modx/assets/libs` можно версионировать в git

Сейчас через этот механизм обслуживается:

- `@fancyapps/ui` -> `modx/assets/libs/fancybox/dist`

После `npm install` или изменения версии библиотеки нужно выполнить:

```bash
cd modx
npm run vendor:sync
```

### Новый способ подключения скриптов и стилей

Для внешних browser-библиотек в проекте теперь используется одна схема:

1. библиотека фиксируется в `modx/package.json`
2. устанавливается в `modx/node_modules`
3. копируется в публичный `modx/assets/libs` через `npm run vendor:sync`
4. в Fenom-шаблонах подключается уже из `/assets/libs/...`

То есть `node_modules` для сайта не является public source. Публичным слоем остается `assets/libs`, но его содержимое теперь управляется через npm и sync-скрипт.

Если нужно добавить новую библиотеку:

- добавить пакет в `modx/package.json`
- расширить manifest в `modx/scripts/vendor-sync.mjs`
- выполнить `npm install` или `npm run vendor:sync`
- после этого подключать библиотеку в шаблонах из `/assets/libs/...`

## Tailwind и package.json

Да, Tailwind уже контролируется через ту же npm-инфраструктуру, но не через `vendor:sync`.

- версия Tailwind управляется через `modx/package.json`
- используются пакеты `tailwindcss` и `@tailwindcss/cli`
- входной файл: `modx/assets/styles/main.css`
- выходной файл: `modx/assets/css/main.css`

Разница такая:

- browser-вендоры вроде Fancybox: `package.json` -> `vendor:sync` -> `assets/libs`
- build-инструменты вроде Tailwind: `package.json` -> build command -> итоговый `assets/css/main.css`

## Важные замечания

- Не редактируй вручную `modx/assets/data/search/*.json`
- Не редактируй вручную `modx/assets/libs/*`: источник истины для них теперь `modx/package.json` и `modx/scripts/vendor-sync.mjs`
- Не редактируй `modx/core/cache/`, `modx/core/packages/`, `modx/node_modules/`
- `modx/core/App/` сейчас не является основной темой, даже если отдельные legacy-файлы там еще лежат
- `modx/assets/styles/tailwind.css`, `main.sass` и `_config.sass` не являются активной точкой входа для текущей сборки
- Часть критичного состояния живет в БД, а не в git: `site_url`, `pageblocks_elements_path`, шаблоны ресурсов и системные настройки MODX
