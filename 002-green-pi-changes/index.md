# What's changed — Green π: site.querySelectorAll

Changes of the extension by version, newest first.
See also the [Privacy Policy](../001-green-pi-policy/).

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

