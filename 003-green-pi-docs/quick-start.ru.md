<!-- quick-start.ru.md: translation of quick-start.md. Change all languages together. -->

# Green π — поиск по всему сайту, а не по одной странице

<select aria-label="Language" onchange="location.href = this.value"><option value="quick-start.html">English</option><option value="quick-start.de.html">Deutsch</option><option value="quick-start.es.html">Español</option><option value="quick-start.fr.html">Français</option><option value="quick-start.it.html">Italiano</option><option value="quick-start.pl.html">Polski</option><option value="quick-start.ru.html" selected>Русский</option><option value="quick-start.uk.html">Українська</option><option value="quick-start.be.html">Беларуская</option><option value="quick-start.pt.html">Português</option><option value="quick-start.tr.html">Türkçe</option><option value="quick-start.id.html">Bahasa Indonesia</option><option value="quick-start.hi.html">हिन्दी</option><option value="quick-start.zh.html">简体中文</option><option value="quick-start.ko.html">한국어</option><option value="quick-start.ja.html">日本語</option><option value="quick-start.ar.html">العربية</option><option value="quick-start.he.html">עברית</option></select>

*Green π 1.4*

На каких страницах осталась старая цена? Где картинка без `alt`? Какие страницы ссылаются на ту, которую вы собираетесь удалить? Green π отвечает на такие вопросы за секунды.

![Сканируете один раз — ищете сколько угодно](images/how-it-works.svg)

## Три шага

1. Откройте страницу своего сайта и нажмите значок Green π на панели инструментов.
2. Нажмите **сканировать сайт** — страницы, перечисленные в sitemap, сохранятся на вашем устройстве.
3. Выберите вид поиска, введите запрос и нажмите Enter.

## Попробуйте

- текст `free shipping` — страницы, где посетитель видит эти слова
- код `gtm.js` — страницы, в HTML которых есть эта строка
- CSS `img:not([alt])` — страницы с картинками без текста alt
- XPath `//h2[not(preceding::h1)]` — страницы, где h2 стоит раньше любого h1

Или щёлкните правой кнопкой по выделенному тексту, ссылке или картинке на странице и запустите поиск из меню.

Всё остаётся на вашем устройстве: расширение никуда ничего не отправляет. Язык расширения выбирается в окне «Настройки» (кнопка-шестерёнка).

Подробное руководство: [guide.ru.md](guide.ru.md)

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)
