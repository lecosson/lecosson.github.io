# What's changed — Green π: site.querySelectorAll

Changes of the extension by version, newest first.
See also the [Privacy Policy](../001-green-pi-policy/) and the documentation: [Quick start](../003-green-pi-docs/) · [User guide](../003-green-pi-docs/guide.html), both in 18 languages.

---

## 1.5 — not released yet

**Languages**

- Three new languages: Українська, Беларуская and עברית — the interface, the quick start and the user guide. The Hebrew interface is laid out right to left. There are 18 languages now.
- The language list in Settings and on the documentation pages starts with English, Deutsch, Español, Français, Italiano and Polski.

**Welcome message**

- The quick start in the extension console can be turned off: press the button "Don't show this message again" under it, or tick "Hide the welcome message" in Settings. Untick the setting to get it back.

**Links**

- Settings, the quick start and the user guide link to the extension page in the Chrome Web Store.

---

## 1.4 — 2026-12-08

**Languages**

- The interface is available in 15 languages: English, Русский, Español, Italiano, Deutsch, Français, Português, Polski, Türkçe, Bahasa Indonesia, हिन्दी, 中文, 한국어, 日本語 and العربية. Choose the language in Settings; English is the default. Buttons, messages in the extension console, the items of the page context menu and the notification all follow the choice, and the Arabic interface is laid out right to left.
- The quick start and the user guide are translated into the same languages. Every page of the documentation has a language list at the top; the guide link in Settings opens the guide in the chosen language. Suggestions for translating the extension into any other language are welcome: [lecosson@gmail.com](mailto:lecosson@gmail.com).

**Notifications**

- A new checkbox in Settings, "Notify when a scan is finished": ticking it asks Chrome for the optional `notifications` permission, unticking it gives the permission back. Before, there was no way to allow the notification from the interface.

**SEO audit**

- A new button, "SEO audit", checks all scanned pages of the current site for twelve common problems at once: a missing or too long title, a missing meta description, no H1 heading or several of them, noindex, a missing canonical link, page language or viewport meta tag, images without alt text, links without text and resources loaded over `http://`. The console shows the number of pages for every problem; the "show pages" button in a line runs the usual search for it, so the pages can be opened, copied or exported. Nothing is downloaded: the audit reads the pages saved by the last scan.
- Settings and the end of the audit summary link to the new page of [paid services](../004-green-pi-services/): a full site audit, custom checks and features.

**Search**

- One search row instead of four: choose the search type — text, text Regex, source, source Regex, CSS or XPath — in the list next to the "Search" label, type the query and press Enter or the search button. The query stays in the field when the type is changed; the history is still kept per type. The separate regex buttons and the Shift+Enter shortcut are gone: regex is now a search type.
- A single q``uery can be removed from the history of a search field: click the cross in its row of the suggestion list, or highlight the row with the arrow keys and press Shift+Delete.

**Documentation**

- A [quick start](../003-green-pi-docs/) and a detailed [user guide](../003-green-pi-docs/guide.html) with illustrations. The quick start, with its illustration, is shown as one message in the extension console when the panel opens; the guide is linked from Settings.

**Console**

- A link in the extension console always opens in a new tab of the same window.

**Appearance**

- The side panel is dark in incognito windows, like the rest of the Chrome interface there. Before, it followed only the system theme.

**Permissions**

- `tabs` and `activeTab` are removed: the access to sites, which the scan needs anyway, already lets the extension know the address of the current tab.

---

## 1.3 — 2026-12-03

**Context menu**

- Right-click a selected text, a link or an image on a page to search the scanned pages of the site for it: "Search this site for …", "Find pages linking here", "Find pages with this image".

**Permissions**

- `contextMenus` is added: it is needed for the items of the page context menu.

**Privacy Policy**

- The [Privacy Policy](../001-green-pi-policy/) now describes exactly what is stored on your device (scanned pages, search history, settings) and what every permission is used for.

---

## 1.2 — 2026-12-02

**Scan**

- The scan now runs as a queue of small tasks: read the sitemap, read nested sitemaps, scan every page, report the result.
- More sitemaps are understood: gzip-compressed files, CDATA sections, XML entities, namespace prefixes.
- A request that gets no answer is stopped after 30 seconds, sitemaps that reference each other no longer loop the scan.
- Scan errors are written to the extension console, the status always returns to `idle`.
- If the sitemap contains no pages, the pages saved by the previous scan are kept.
- When the scan is finished, a system notification is shown — only if you have allowed notifications for the extension.

**Search**

- The search runs through the same queue, found pages appear in the console one by one.
- Search by regular expression, the domain report, "copy table" and "export csv" are available to everyone.
- Search fields remember previous queries and offer them as suggestions. The history is stored locally and can be cleared in Settings.
- Search fields check the query: a wrong CSS selector or XPath expression is highlighted while you type, a wrong regular expression — when you run the regex search.

**Interrupt**

- "Interrupt action" stops the current operation immediately, including a waiting network request.
- The console shows why the operation was stopped and how many queued tasks were dropped. Pages found before the stop stay in the results.

**Interface**

- New look of buttons and input fields, one style for the whole panel.
- A running operation is shown on its button.
- "Clear log" is always available, also while an operation is running.
- Search fields take the whole width in the wide layout.
- Settings contain links to the Privacy Policy and to this page.

**Permissions**

- `scripting` is no longer requested.
- `notifications` is optional: it is not requested at install time.

---

## 1.0 — 2026-04-11

First version.

- Scan of a site by its `sitemap.xml`, scanned pages are stored locally in the browser.
- Search in the scanned pages: by text, by HTML source, by CSS selector, by XPath expression.
- Open all found pages, copy their URLs.
- Report of scanned domains with the ability to delete the stored pages of a domain.
- Settings: delay between page requests.
- Light and dark theme.

