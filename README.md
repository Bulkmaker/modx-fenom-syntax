# MODX + Fenom — подсветка синтаксиса

## Cursor / VS Code: установка

**Папка расширения** (внутри клонированного репозитория):

`editor-extensions/modx-fenom-vscode`

В ней в корне должен лежать `package.json`.

Команда: **Developer: Install Extension from Location...** → выбери эту папку → **Developer: Reload Window**.

## Почему «ничего не изменилось»

Чаще всего расширение уже стоит, но **открытый `.tpl` всё ещё в режиме другого языка** (HTML, Smarty, Plain Text). Грамматика `modx-fenom` применяется только если выбран язык **MODX Fenom**.

### Что сделать

1. Открой любой `.tpl`.
2. Внизу справа клик по названию языка (например «HTML»).
3. Выбери **MODX Fenom** (или **modx-fenom**).

Чтобы не выбирать каждый раз, в **User Settings (JSON)**:

```json
"files.associations": {
  "*.tpl": "modx-fenom"
}
```

4. В списке расширений (**Extensions**) найди **MODX + Fenom Syntax** — если его нет, установка из папки не сработала (повтори шаг с папкой и Reload Window).

## Альтернатива: корень репозитория

В корне репозитория есть `package.json` — можно указывать **корень клона** `modx-fenom-syntax` в **Install Extension from Location** (те же шаги + Reload).

## JetBrains

См. [editor-extensions/README.md](editor-extensions/README.md).

Коротко для WebStorm:

1. Убедись, что включён встроенный плагин **TextMate Bundles**.
2. Открой `Settings → Editor → TextMate Bundles`.
3. Добавь либо `editor-extensions/modx-fenom-textmate/MODX-Fenom.tmbundle`, либо папку `editor-extensions/modx-fenom-vscode`.
4. Если `.tpl` не подхватился автоматически, проверь `Settings → Editor → File Types` и убери конфликтующее сопоставление для `*.tpl`.
