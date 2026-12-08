<!--
  quick-start.md — краткая документация (английская версия).

  Этот же файл расширение показывает в своей консоли при открытии панели
  (см. src/frontend/utils/welcome.ts), на языке, выбранном в настройках. Поэтому пиши просто: заголовки, абзацы,
  списки, ссылки и картинки из images/. Таблицы в консоли не поддерживаются,
  HTML-комментарии в неё не попадают.
  Переводы: quick-start.<код языка>.md — меняй все файлы вместе.
  Строку «languages» ниже при публикации на сайте заменяет список языков
  (см. publish-docs.mjs).
-->

# Green π — search a whole site, not one page

<select aria-label="Language" onchange="location.href = this.value"><option value="quick-start.html" selected>English</option><option value="quick-start.de.html">Deutsch</option><option value="quick-start.es.html">Español</option><option value="quick-start.fr.html">Français</option><option value="quick-start.it.html">Italiano</option><option value="quick-start.pl.html">Polski</option><option value="quick-start.ru.html">Русский</option><option value="quick-start.uk.html">Українська</option><option value="quick-start.be.html">Беларуская</option><option value="quick-start.pt.html">Português</option><option value="quick-start.tr.html">Türkçe</option><option value="quick-start.id.html">Bahasa Indonesia</option><option value="quick-start.hi.html">हिन्दी</option><option value="quick-start.zh.html">简体中文</option><option value="quick-start.ko.html">한국어</option><option value="quick-start.ja.html">日本語</option><option value="quick-start.ar.html">العربية</option><option value="quick-start.he.html">עברית</option></select>

*Green π 1.4*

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

Everything stays on your device: nothing is sent anywhere. The language of the extension is chosen in Settings (the gear button).

Full guide: [guide.md](guide.md)

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)
