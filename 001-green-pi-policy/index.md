# Privacy Policy — Green π: site.querySelectorAll

**Effective date:** 2026-12-07

**Extension changes by version:** [What's changed](../002-green-pi-changes/)

**How to use the Extension:** [Quick start](../003-green-pi-docs/) · [User guide](../003-green-pi-docs/guide.html) — both are available in 15 languages, choose yours at the top of the page

---

## 1. Overview

Green π: site.querySelectorAll ("the Extension") is a browser extension for Google Chrome. This policy explains what data the Extension accesses, how it is handled, and the terms under which you may use the Extension.

---

## 2. Data Collection and Storage

**The Extension does not collect, transmit, or share any data.**

What the Extension does with data:

- **Scanned pages.** When you press "scan site", the Extension downloads the pages listed in the sitemap of the site opened in the current tab and saves their HTML **locally on your device** (`IndexedDB`). The saved pages are used only for your searches. A new scan of a site replaces its saved pages, and the "report" lets you delete the saved pages of any site.
- **Search history.** The queries you run are remembered locally (`IndexedDB`) and offered as suggestions in the search field. You can clear the history in Settings.
- **Settings.** The interface language, the last search query, the selected search type and the scan delay are stored locally (`chrome.storage.local`).
- Nothing is saved until you start a scan or run a search.
- Data saved locally never leaves your device. It is not sent to any server, third-party service, cloud storage, or any other external destination — under any circumstances, with no exceptions.
- The Extension contains **no analytics, no tracking scripts, no telemetry, and no advertising**.

---

## 3. Permissions

Every permission is used solely to provide the functions described above. No permission is used to collect or transmit user data.

- `sidePanel` — shows the interface of the Extension in the browser side panel.
- `storage` — keeps your settings on your device.
- Access to all sites — needed to download the pages of the site you scan and to know the address of the site opened in the current tab: this is the site that is scanned and searched. The Extension is a tool for any site, so the site is not known in advance. Pages are downloaded only when you start a scan.
- `contextMenus` — adds the search items to the page context menu (selected text, link, image).
- `notifications` (optional) — shows a notification when a scan is finished. It is not requested at install time: Chrome asks for it only when you tick "Notify when a scan is finished" in Settings, and unticking the box gives the permission back.

---

## 4. Third Parties

The Extension does not integrate with, communicate with, or send data to any third-party service or API.

The only network requests the Extension makes are the downloads of pages from the site you scan — the same requests your browser makes when you open these pages. The links in Settings (the user guide, this policy and the list of changes) open in a new tab only when you click them.

---

## 5. License and Acceptable Use

You may use the Extension in any manner you see fit, without restriction, provided your use complies with applicable law. No additional conditions, registration, or account are required.

---

## 6. Disclaimer of Warranties

The Extension is provided **"as is"**, without warranty of any kind, express or implied. The author makes no representations regarding the accuracy, reliability, or fitness of the Extension for any particular purpose. Use of the Extension is at your own risk.

---

## 7. Limitation of Liability

To the maximum extent permitted by applicable law, the author of the Extension shall not be liable for any direct, indirect, incidental, special, or consequential damages arising out of or in connection with the use or inability to use the Extension.

---

## 8. Changes to This Policy

If this policy is updated, the revised version will be published at this URL with an updated effective date.

---

## 9. Version History

The list of changes made in every version of the Extension is published on the [What's changed](../002-green-pi-changes/) page.

---

## 10. Contact

If you have questions about this policy, you can send me a mail to [lecosson@gmail.com](mailto:lecosson@gmail.com).
