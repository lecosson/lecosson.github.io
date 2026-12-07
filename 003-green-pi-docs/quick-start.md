<!--
  quick-start.md — краткая документация (английская версия).

  Этот же файл расширение показывает в своей консоли при открытии панели
  (см. src/frontend/utils/welcome.ts). Поэтому пиши просто: заголовки, абзацы,
  списки, ссылки и картинки из images/. Таблицы в консоли не поддерживаются,
  HTML-комментарии в неё не попадают.
  Русская версия: quick-start.ru.md — меняй оба файла вместе.
-->

# Green π — search a whole site, not one page

*Русская версия: [quick-start.ru.md](quick-start.ru.md)*

Which pages still mention the old price? Where is an image without `alt`? Which pages link to the page you are about to delete? Green π answers such questions in seconds.

![Scan once — search as many times as you like](images/how-it-works.svg)

## Three steps

1. Open a page of your site and click the Green π icon in the toolbar.
2. Press **scan site** — the pages listed in the sitemap are saved on your device.
3. Pick the search type, type a query and press Enter.

## Try these

- text `free shipping` — pages where a visitor sees these words
- source `gtm.js` — pages whose HTML contains this string
- CSS `img:not([alt])` — pages with images that have no alt text
- XPath `//h2[not(preceding::h1)]` — pages where an h2 comes before any h1

Or right-click a selected text, a link or an image on the page and search for it from the menu.

Everything stays on your device: nothing is sent anywhere.

Full guide: [guide.md](guide.md)
