# Editor extensions

В этом репозитории лежит подсветка синтаксиса MODX + Fenom для:

- VSCode / Cursor
- JetBrains (PhpStorm / WebStorm) через TextMate bundle

## VSCode / Cursor

Папка: `editor-extensions/modx-fenom-vscode`

Установка:
- Открой Command Palette
- Выполни **Developer: Install Extension from Location...**
- Выбери папку `editor-extensions/modx-fenom-vscode`
- Перезапусти редактор (или Reload Window)

**JSON-LD** (`<script type="application/ld+json">`): внутри JSON-строк подсвечиваются вставки Fenom (`{$var}`) и MODX (`[[...]]`, `{{...}}`) — см. injection-грамматику в `modx-fenom-vscode/syntaxes/modx-fenom-injection.tmLanguage.json`.

## JetBrains (PhpStorm / WebStorm)

Папки:
- `editor-extensions/modx-fenom-textmate/MODX-Fenom.tmbundle`
- `editor-extensions/modx-fenom-vscode` (WebStorm умеет импортировать папки VS Code extension, где есть `package.json`)

Установка:
- Settings → Plugins → проверь, что включён плагин **TextMate Bundles**
- Settings → Editor → TextMate Bundles
- `+` → Add Bundle → выбери одну из папок выше
- Apply / OK
- Перезапусти IDE, если подсветка не подхватилась сразу
- Открой `.tpl` и при необходимости выбери язык вручную (нижний статусбар → File Type)

Что поддерживается:
- подсветка HTML + Fenom/MODX в `.tpl`
- подсветка Fenom/MODX внутри HTML-атрибутов в кавычках: `class="..."`, `href="..."`, `src="..."`, `alt="..."`

Если `.tpl` открылся как Plain Text / HTML:
- Settings → Editor → File Types
- найди тип, который перехватил `*.tpl`, и убери это расширение оттуда
- затем открой файл заново, чтобы его забрал TextMate bundle
