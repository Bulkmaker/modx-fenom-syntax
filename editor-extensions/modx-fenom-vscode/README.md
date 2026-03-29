# MODX + Fenom Syntax

Расширение для Cursor/VSCode: подсветка синтаксиса MODX (`[[...]]`, `{{...}}`) и Fenom в `.tpl`.

## Установка в Cursor / VSCode

1) Откройте командную палитру.
2) Выполните команду **Developer: Install Extension from Location...** и выберите папку:

`editor-extensions/modx-fenom-vscode`

3) Перезапустите Cursor (или Reload Window).

После этого файлы `*.tpl` будут открываться как язык **MODX Fenom** (или выберите язык вручную один раз).

## Что подсвечивается

- Fenom: `{if}`, `{foreach}`, `{set}`, `{include}`, `{insert}`, `{block}`, `{$var}`, фильтры `| escape`, комментарии `{* ... *}`
- MODX: `[[Snippet]]`, `[[!Snippet]]`, `[[+placeholder]]`, свойства `&prop=...`, а также `{{...}}`

