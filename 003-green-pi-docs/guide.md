<!--
  guide.md — подробное руководство пользователя (английская версия).
  Переводы: guide.<код языка>.md — меняй все файлы вместе.
  Названия кнопок, подписей и сообщений пиши так же, как в интерфейсе на этом
  языке (см. src/shared/i18n/messages/<код языка>.json).
  Строку «languages» ниже при публикации на сайте заменяет список языков
  (см. publish-docs.mjs).
-->

# Green π: site.querySelectorAll — user guide

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html" selected>English</option><option value="guide.de.html">Deutsch</option><option value="guide.es.html">Español</option><option value="guide.fr.html">Français</option><option value="guide.it.html">Italiano</option><option value="guide.pl.html">Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html">Português</option><option value="guide.tr.html">Türkçe</option><option value="guide.id.html">Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*Short version: [quick-start.md](quick-start.md)*

Green π is a Chrome extension that searches all pages of a site at once: by visible text, by HTML source, by CSS selector or by XPath.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## Contents

1. [How it works](#how-it-works)
2. [Open the panel](#open-the-panel)
3. [The panel at a glance](#the-panel-at-a-glance)
4. [Scan a site](#scan-a-site)
5. [Search](#search)
6. [Work with the results](#work-with-the-results)
7. [Search from the page menu](#search-from-the-page-menu)
8. [SEO audit](#seo-audit)
9. [Report and deleting saved pages](#report-and-deleting-saved-pages)
10. [Settings](#settings)
11. [Useful queries](#useful-queries)
12. [Privacy](#privacy)
13. [If something goes wrong](#if-something-goes-wrong)

## How it works

![Scan once — search as many times as you like](images/how-it-works.svg)

1. **Scan.** The extension reads the sitemap of the site and downloads every page listed there.
2. **Store.** The HTML of the pages is saved in the browser on your device.
3. **Search.** Every search checks the saved pages, so it is fast and does not load the site again.

Scan the site again when its content has changed: a new scan replaces the saved pages.

## Open the panel

Click the Green π icon in the Chrome toolbar. The side panel opens next to the page. If the icon is hidden, open the Extensions menu (the puzzle icon) and pin Green π.

The extension speaks English by default. To change the language, press the gear button in the corner of the panel and choose it in the **Language** list.

Is your language missing, or have you found a mistake in a translation? Suggestions for translating Green π into any other language are welcome: write to [lecosson@gmail.com](mailto:lecosson@gmail.com).

The panel always works with the site of the active tab. Switch to another tab and the **Site** row changes with it.

## The panel at a glance

![The side panel](images/panel.svg)

| # | Part | What it is for |
|---|------|----------------|
| 1 | **Actions** | `scan site`, `SEO audit`, `report`, `clear log`, `interrupt action` |
| 2 | **Status**, **Site**, **Last scan**, **Scanned** | What the extension is doing, the site of the active tab, when it was scanned and how many pages are saved |
| 3 | **Search** | The list of search types, the query field and the `search` button |
| 4 | **Results** | Buttons for the found pages; the row appears when something is found |
| 5 | Console | Progress messages and the found pages |
| 6 | Settings | The gear button in the corner |

In a narrow panel the controls are at the top and the console is below. Make the panel wide and they stand side by side.

While a scan or a search is running, the controls are disabled. Only `clear log` and `interrupt action` stay available.

## Scan a site

1. Open any page of the site.
2. Press **scan site**.

The extension reads `https://your-site/sitemap.xml`, follows nested sitemaps and then downloads the pages one by one. The **Scanned** row shows the progress, for example `57 / 128`. The console shows every page and, at the end, `✅ Done, pages saved: 128 / 128`.

Good to know:

- **Only pages from the sitemap are scanned.** A page that is not listed there is not saved and cannot be found.
- **The HTML is saved as the server sends it.** Content that JavaScript adds later in the browser is not there.
- **A new scan replaces the old pages** of this site. If the sitemap is empty or cannot be read, the old pages are kept.
- **The scan is polite.** There is a pause between pages (see [Settings](#settings)). If the site answers "too many requests" (HTTP 429), the extension waits and tries again. A request without an answer is stopped after 30 seconds.
- **You can stop it.** Press `interrupt action`. The pages saved so far stay.
- Compressed sitemaps (`.xml.gz`) are supported.

## Search

Choose the search type in the list next to the **Search** label, type the query and press Enter or the `search` button.

![Search types](images/search-types.svg)

| Type | What is searched | Example query | Finds pages where |
|------|------------------|---------------|-------------------|
| **text** | The text of the page, without tags | `free shipping` | a visitor sees these words |
| **text Regex** | The same text, by a regular expression | `\d+ items? left` | the text matches the pattern |
| **source** | The raw HTML: tags, attributes, comments, scripts | `gtm.js` | the HTML contains this string |
| **source Regex** | The raw HTML, by a regular expression | `<meta name="robots"[^>]*noindex` | the HTML matches the pattern |
| **CSS** | Elements, like `document.querySelectorAll()` | `img:not([alt])` | at least one element matches the selector |
| **XPath** | Elements, by an XPath 1.0 expression | `//h2[not(preceding::h1)]` | the expression selects at least one node |

Details:

- **text** and **source** ignore the letter case: `Price` finds `price` and `PRICE`. Regular expressions ignore the case too.
- **The query is checked as you type.** A wrong CSS selector, XPath expression or regular expression is highlighted in red with an explanation, and the search does not start.
- **The query stays in the field when you change the type.** Typed a text and want to look for it in the source? Just switch the type.
- **Every found page is one line in the console**: the link, the title and the number of matches in brackets. A click on the link opens the page in a new tab. After a **text** search the link scrolls the opened page to the found words.
- **Keep the panel open while searching.** Closing it stops the search.

### Search history

Click the query field to see your previous queries of this search type; start typing to filter them. Arrow keys move through the list, Enter chooses.

To remove one query, click the cross in its row or highlight the row and press Shift+Delete. To remove all of them, use [Settings](#settings).

## Work with the results

When a search finds something, the **Results** row appears:

| Button | What it does |
|--------|--------------|
| `open all (N)` | Opens every found page in a new tab. For more than 10 pages it asks first. |
| `copy urls` | Copies the addresses, one per line. |
| `copy table` | Copies a table: title, matches, address. Paste it into a document or a spreadsheet and it stays a table. |
| `export csv` | Downloads `search-results.csv`. |

The results stay until the next search, the next scan or a switch to another site.

## Search from the page menu

![Search from the page context menu](images/context-menu.svg)

Right-click on a page of a scanned site:

| Right-click on | Menu item | What is searched |
|----------------|-----------|------------------|
| A selected text | `Search this site for "…"` | The text, as a **text** search |
| A link | `Find pages linking here` | The address of the link, as a **source** search |
| An image | `Find pages with this image` | The address of the image, as a **source** search |

The panel opens, the search type and the query are filled in, and the search starts. For a link to the same site only the path is searched (`/about`), because the same link can be written in HTML in different ways.

## SEO audit

Press **SEO audit** to check all scanned pages of the current site for common problems at once. Nothing is downloaded: the audit reads the pages saved by the last scan.

The console shows one line per check with the number of pages that have the problem:

- the title is missing or empty, or longer than 60 characters;
- the meta description is missing or empty;
- there is no H1 heading, or more than one;
- the page is closed from indexing (noindex);
- there is no canonical link, no page language (`html lang`) or no viewport meta tag;
- images without alt text, links without text, resources loaded over `http://`.

The `show pages` button in a line runs the usual search for that problem: the pages appear in the console and in the **Results** row, where you can open, copy or export them. The query of the check is put into the search field, so you can see how it works and change it.

## Report and deleting saved pages

Press **report** to see every saved site: its address, the number of pages and the date of the last scan.

Each line starts with the `✕ delete` button. It deletes the saved pages of that site from your device.

## Settings

The gear button in the corner of the panel opens the settings:

- **Language** — the language of the panel, of the page menu items and of this guide when it is opened from the panel. English is the default.
- **Pause between pages during a scan (ms)** — the pause between pages. The default is 100. Increase it if the site is slow or starts refusing requests.
- **Notify when a scan is finished** — shows a system notification at the end of a scan. Chrome asks for your permission once, when you turn it on.
- **Hide the welcome message** — the quick start is no longer printed to the console when the panel opens. The same is done by the button **Don't show this message again** under the quick start.
- **Search history** — the `clear` button removes all remembered queries.
- Links to this guide, to the Privacy policy and to the list of changes.

## Useful queries

**Content**

| Task | Type | Query |
|------|------|-------|
| Pages that mention an old product name | text | `Old Name` |
| Pages with a phone number in any format | text Regex | `\+?\d[\d\s().-]{8,}\d` |
| Pages with "lorem ipsum" left by mistake | text | `lorem ipsum` |

**SEO**

| Task | Type | Query |
|------|------|-------|
| Images without alt text | CSS | `img:not([alt])` |
| Pages closed from indexing | CSS | `meta[name="robots"][content*="noindex"]` |
| Pages with more than one h1 | XPath | `//h1[2]` |
| Pages where h2 comes before any h1 | XPath | `//h2[not(preceding::h1)]` |
| Links that open in a new tab without `rel` | CSS | `a[target="_blank"]:not([rel])` |

**Development and QA**

| Task | Type | Query |
|------|------|-------|
| Pages that load a script | source | `analytics.js` |
| Pages that still use an old CSS class | CSS | `.old-banner` |
| Pages with inline styles | CSS | `[style]` |
| Pages that link to a page | source | `/old-page` |
| Forms without an action | CSS | `form:not([action])` |

## Privacy

The saved pages, the search history and the settings are stored only in your browser. The extension has no server and sends nothing anywhere: it only downloads the pages of the site you scan.

Details: [Privacy Policy](https://lecosson.github.io/001-green-pi-policy/). What is new in each version: [What's changed](https://lecosson.github.io/002-green-pi-changes/).

## If something goes wrong

| What you see | What to do |
|--------------|------------|
| `No scanned pages for this site, run the scan first.` | Press `scan site`, then search again. |
| `❌ Failed to load: HTTP 404` right after the scan starts | The site has no `/sitemap.xml`. Such a site cannot be scanned yet. |
| `Nothing to scan, previously saved pages are kept` | The sitemap has no pages. |
| A page exists but is never found | It is not in the sitemap, or its content is added by JavaScript. |
| The **Site** row is empty | The active tab is not a website (for example, a browser settings page). Open a page of the site. |
| The query field is red | The selector, expression or pattern has a mistake: read the message under the field. |
| `⚠ Busy: …` | Another operation is running. Wait for it or press `interrupt action`. |
| Many `⚠ HTTP 429` lines during a scan | The site limits requests. Increase the pause in [Settings](#settings) and scan again. |
