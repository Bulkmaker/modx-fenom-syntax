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

Папка: `editor-extensions/modx-fenom-textmate`

Установка:
- Settings → Editor → TextMate Bundles
- `+` → Add Bundle → выбери `editor-extensions/modx-fenom-textmate/MODX-Fenom.tmbundle`
- Apply / OK
- Открой `.tpl` и при необходимости выбери язык вручную (нижний статусбар → File Type)

