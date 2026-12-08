<!-- guide.de.md: translation of guide.md. Change all languages together. -->

# Green π: site.querySelectorAll — Anleitung

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html">English</option><option value="guide.de.html" selected>Deutsch</option><option value="guide.es.html">Español</option><option value="guide.fr.html">Français</option><option value="guide.it.html">Italiano</option><option value="guide.pl.html">Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html">Português</option><option value="guide.tr.html">Türkçe</option><option value="guide.id.html">Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*Die Abbildungen zeigen die englische Oberfläche.*

*Kurzfassung: [quick-start.de.md](quick-start.de.md)*

Green π ist eine Chrome-Erweiterung, die alle Seiten einer Website auf einmal durchsucht: nach sichtbarem Text, im HTML-Quelltext, mit einem CSS-Selektor oder mit XPath.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## Inhalt

1. [So funktioniert es](#so-funktioniert-es)
2. [Seitenleiste öffnen](#seitenleiste-öffnen)
3. [Die Seitenleiste im Überblick](#die-seitenleiste-im-überblick)
4. [Website scannen](#website-scannen)
5. [Suchen](#suchen)
6. [Mit den Ergebnissen arbeiten](#mit-den-ergebnissen-arbeiten)
7. [Suche über das Kontextmenü](#suche-über-das-kontextmenü)
8. [SEO-Audit](#seo-audit)
9. [Bericht und Löschen gespeicherter Seiten](#bericht-und-löschen-gespeicherter-seiten)
10. [Einstellungen](#einstellungen)
11. [Nützliche Suchanfragen](#nützliche-suchanfragen)
12. [Datenschutz](#datenschutz)
13. [Wenn etwas nicht klappt](#wenn-etwas-nicht-klappt)

## So funktioniert es

![Einmal scannen — beliebig oft suchen](images/how-it-works.svg)

1. **Scannen.** Die Erweiterung liest die Sitemap der Website und lädt jede dort aufgeführte Seite herunter.
2. **Speichern.** Das HTML der Seiten wird im Browser auf Ihrem Gerät gespeichert.
3. **Suchen.** Jede Suche prüft die gespeicherten Seiten. Deshalb ist sie schnell und lädt die Website nicht noch einmal.

Scannen Sie die Website erneut, wenn sich ihr Inhalt geändert hat: Ein neuer Scan ersetzt die gespeicherten Seiten.

## Seitenleiste öffnen

Klicken Sie in der Chrome-Symbolleiste auf das Symbol von Green π. Die Seitenleiste öffnet sich neben der Seite. Ist das Symbol nicht zu sehen, öffnen Sie das Menü „Erweiterungen“ (Puzzle-Symbol) und heften Sie Green π an.

Standardmäßig ist die Erweiterung auf Englisch. Um die Sprache zu ändern, klicken Sie auf die Zahnrad-Schaltfläche in der Ecke der Seitenleiste und wählen Sie die Sprache in der Liste **Sprache**.

Ihre Sprache fehlt oder Sie haben einen Fehler in einer Übersetzung gefunden? Vorschläge zur Übersetzung von Green π in jede weitere Sprache sind willkommen: Schreiben Sie an [lecosson@gmail.com](mailto:lecosson@gmail.com).

Die Seitenleiste arbeitet immer mit der Website des aktiven Tabs. Wechseln Sie zu einem anderen Tab, ändert sich auch die Zeile **Website**.

## Die Seitenleiste im Überblick

![Die Seitenleiste](images/panel.svg)

| # | Bereich | Wozu er dient |
|---|---------|---------------|
| 1 | **Aktionen** | `Website scannen`, `SEO-Audit`, `Bericht`, `Protokoll leeren`, `Vorgang abbrechen` |
| 2 | **Status**, **Website**, **Letzter Scan**, **Gescannt** | Was die Erweiterung gerade tut, die Website des aktiven Tabs, wann sie gescannt wurde und wie viele Seiten gespeichert sind |
| 3 | **Suche** | Die Liste der Sucharten, das Eingabefeld und die Schaltfläche `Suchen` |
| 4 | **Ergebnisse** | Schaltflächen für die gefundenen Seiten; die Zeile erscheint, sobald etwas gefunden wurde |
| 5 | Konsole | Meldungen zum Fortschritt und die gefundenen Seiten |
| 6 | Einstellungen | Die Zahnrad-Schaltfläche in der Ecke |

In einer schmalen Seitenleiste stehen die Bedienelemente oben und die Konsole darunter. Ziehen Sie die Seitenleiste breiter, stehen beide nebeneinander.

Während ein Scan oder eine Suche läuft, sind die Bedienelemente gesperrt. Nur `Protokoll leeren` und `Vorgang abbrechen` bleiben verfügbar.

## Website scannen

1. Öffnen Sie eine beliebige Seite der Website.
2. Klicken Sie auf **Website scannen**.

Die Erweiterung liest `https://your-site/sitemap.xml`, folgt verschachtelten Sitemaps und lädt dann die Seiten nacheinander herunter. Die Zeile **Gescannt** zeigt den Fortschritt, zum Beispiel `57 / 128`. In der Konsole erscheint jede Seite und am Ende `✅ Fertig, Seiten gespeichert: 128 / 128`.

Gut zu wissen:

- **Gescannt werden nur Seiten aus der Sitemap.** Eine Seite, die dort nicht aufgeführt ist, wird nicht gespeichert und kann nicht gefunden werden.
- **Das HTML wird so gespeichert, wie der Server es sendet.** Inhalte, die JavaScript erst später im Browser hinzufügt, fehlen.
- **Ein neuer Scan ersetzt die alten Seiten** dieser Website. Ist die Sitemap leer oder nicht lesbar, bleiben die alten Seiten erhalten.
- **Der Scan ist rücksichtsvoll.** Zwischen den Seiten gibt es eine Pause (siehe [Einstellungen](#einstellungen)). Antwortet die Website mit „zu viele Anfragen“ (HTTP 429), wartet die Erweiterung und versucht es erneut. Eine Anfrage ohne Antwort wird nach 30 Sekunden abgebrochen.
- **Sie können den Scan anhalten.** Klicken Sie auf `Vorgang abbrechen`. Die bis dahin gespeicherten Seiten bleiben erhalten.
- Komprimierte Sitemaps (`.xml.gz`) werden unterstützt.

## Suchen

Wählen Sie in der Liste neben der Beschriftung **Suche** die Suchart, geben Sie die Suchanfrage ein und drücken Sie die Eingabetaste oder klicken Sie auf `Suchen`.

![Sucharten](images/search-types.svg)

| Suchart | Was durchsucht wird | Beispielanfrage | Findet Seiten, auf denen |
|---------|---------------------|-----------------|--------------------------|
| **Text** | Der Text der Seite, ohne Tags | `free shipping` | Besucher diese Wörter sehen |
| **Text Regex** | Derselbe Text, mit einem regulären Ausdruck | `\d+ items? left` | der Text zum Muster passt |
| **Quelltext** | Das rohe HTML: Tags, Attribute, Kommentare, Skripte | `gtm.js` | das HTML diese Zeichenfolge enthält |
| **Quelltext Regex** | Das rohe HTML, mit einem regulären Ausdruck | `<meta name="robots"[^>]*noindex` | das HTML zum Muster passt |
| **CSS** | Elemente, wie bei `document.querySelectorAll()` | `img:not([alt])` | mindestens ein Element zum Selektor passt |
| **XPath** | Elemente, mit einem XPath-1.0-Ausdruck | `//h2[not(preceding::h1)]` | der Ausdruck mindestens einen Knoten auswählt |

Im Einzelnen:

- **Text** und **Quelltext** unterscheiden nicht zwischen Groß- und Kleinschreibung: `Price` findet auch `price` und `PRICE`. Das gilt auch für reguläre Ausdrücke.
- **Die Anfrage wird schon beim Tippen geprüft.** Ein fehlerhafter CSS-Selektor, XPath-Ausdruck oder regulärer Ausdruck wird rot markiert und erklärt, und die Suche startet nicht.
- **Die Anfrage bleibt im Feld, wenn Sie die Suchart wechseln.** Sie haben einen Text eingegeben und möchten ihn im Quelltext suchen? Wechseln Sie einfach die Suchart.
- **Jede gefundene Seite ist eine Zeile in der Konsole**: der Link, der Titel und in Klammern die Zahl der Treffer. Ein Klick auf den Link öffnet die Seite in einem neuen Tab. Nach einer Suche vom Typ **Text** springt die geöffnete Seite zu den gefundenen Wörtern.
- **Lassen Sie die Seitenleiste während der Suche geöffnet.** Wenn Sie sie schließen, wird die Suche abgebrochen.

### Suchverlauf

Klicken Sie in das Eingabefeld, um Ihre früheren Anfragen dieser Suchart zu sehen; tippen Sie los, um sie zu filtern. Mit den Pfeiltasten bewegen Sie sich durch die Liste, mit der Eingabetaste wählen Sie aus.

Um eine einzelne Anfrage zu entfernen, klicken Sie auf das Kreuz in ihrer Zeile oder markieren Sie die Zeile und drücken Sie Umschalt+Entf. Alle Anfragen entfernen Sie in den [Einstellungen](#einstellungen).

## Mit den Ergebnissen arbeiten

Wenn eine Suche etwas findet, erscheint die Zeile **Ergebnisse**:

| Schaltfläche | Was sie tut |
|--------------|-------------|
| `Alle öffnen (N)` | Öffnet jede gefundene Seite in einem neuen Tab. Bei mehr als 10 Seiten wird vorher nachgefragt. |
| `URLs kopieren` | Kopiert die Adressen, eine pro Zeile. |
| `Tabelle kopieren` | Kopiert eine Tabelle: Titel, Treffer, Adresse. In einem Dokument oder einer Tabellenkalkulation eingefügt, bleibt sie eine Tabelle. |
| `CSV exportieren` | Lädt die Datei `search-results.csv` herunter. |

Die Ergebnisse bleiben bis zur nächsten Suche, bis zum nächsten Scan oder bis zum Wechsel auf eine andere Website erhalten.

## Suche über das Kontextmenü

![Suche über das Kontextmenü der Seite](images/context-menu.svg)

Klicken Sie auf einer Seite einer gescannten Website mit der rechten Maustaste:

| Rechtsklick auf | Menüeintrag | Was gesucht wird |
|-----------------|-------------|------------------|
| Einen markierten Text | `Diese Website nach „…“ durchsuchen` | Der Text, als Suche vom Typ **Text** |
| Einen Link | `Seiten finden, die hierher verlinken` | Die Adresse des Links, als Suche vom Typ **Quelltext** |
| Ein Bild | `Seiten mit diesem Bild finden` | Die Adresse des Bildes, als Suche vom Typ **Quelltext** |

Die Seitenleiste öffnet sich, Suchart und Anfrage werden eingetragen, und die Suche startet. Bei einem Link auf dieselbe Website wird nur der Pfad gesucht (`/about`), denn derselbe Link kann im HTML unterschiedlich geschrieben sein.

## SEO-Audit

Klicken Sie auf **SEO-Audit**, um alle gescannten Seiten der aktuellen Website auf einmal auf häufige Probleme zu prüfen. Es wird nichts heruntergeladen: Das Audit liest die Seiten, die beim letzten Scan gespeichert wurden.

Die Konsole zeigt pro Prüfung eine Zeile mit der Anzahl der Seiten, die das Problem haben:

- der Titel fehlt, ist leer oder länger als 60 Zeichen;
- die Meta-Beschreibung fehlt oder ist leer;
- es gibt keine H1-Überschrift oder mehr als eine;
- die Seite ist von der Indexierung ausgeschlossen (noindex);
- es fehlt der Canonical-Link, die Seitensprache (`html lang`) oder das Viewport-Meta-Tag;
- Bilder ohne Alt-Text, Links ohne Text, über `http://` geladene Ressourcen.

Die Schaltfläche `Seiten zeigen` in einer Zeile startet die gewöhnliche Suche nach diesem Problem: Die Seiten erscheinen in der Konsole und in der Zeile **Ergebnisse**, wo Sie sie öffnen, kopieren oder exportieren können. Die Suchanfrage der Prüfung wird in das Suchfeld eingetragen, sodass Sie sehen, wie sie funktioniert, und sie ändern können.

## Bericht und Löschen gespeicherter Seiten

Klicken Sie auf **Bericht**, um alle gespeicherten Websites zu sehen: die Adresse, die Zahl der Seiten und das Datum des letzten Scans.

Jede Zeile beginnt mit der Schaltfläche `✕ löschen`. Sie löscht die gespeicherten Seiten dieser Website von Ihrem Gerät.

## Einstellungen

Die Zahnrad-Schaltfläche in der Ecke der Seitenleiste öffnet die Einstellungen:

- **Sprache** — die Sprache der Seitenleiste, der Einträge im Kontextmenü und dieser Anleitung, wenn sie aus der Seitenleiste geöffnet wird. Standard ist Englisch.
- **Pause zwischen den Seiten beim Scan (ms)** — die Pause zwischen zwei Seiten. Standard ist 100. Erhöhen Sie den Wert, wenn die Website langsam ist oder Anfragen ablehnt.
- **Nach Abschluss des Scans benachrichtigen** — zeigt am Ende eines Scans eine Systembenachrichtigung. Chrome fragt einmal nach Ihrer Erlaubnis, wenn Sie die Option einschalten.
- **Willkommensnachricht ausblenden** — die Kurzanleitung wird beim Öffnen der Seitenleiste nicht mehr in der Konsole ausgegeben. Dasselbe bewirkt die Schaltfläche **Diese Nachricht nicht mehr anzeigen** unter der Kurzanleitung.
- **Suchverlauf** — die Schaltfläche `leeren` entfernt alle gemerkten Anfragen.
- Links zu dieser Anleitung, zur Datenschutzerklärung und zur Liste der Änderungen.

## Nützliche Suchanfragen

**Inhalt**

| Aufgabe | Suchart | Anfrage |
|---------|---------|---------|
| Seiten, die einen alten Produktnamen nennen | Text | `Old Name` |
| Seiten mit einer Telefonnummer in beliebiger Schreibweise | Text Regex | `\+?\d[\d\s().-]{8,}\d` |
| Seiten, auf denen versehentlich „lorem ipsum“ stehen geblieben ist | Text | `lorem ipsum` |

**SEO**

| Aufgabe | Suchart | Anfrage |
|---------|---------|---------|
| Bilder ohne Alternativtext | CSS | `img:not([alt])` |
| Seiten, die von der Indexierung ausgeschlossen sind | CSS | `meta[name="robots"][content*="noindex"]` |
| Seiten mit mehr als einer h1 | XPath | `//h1[2]` |
| Seiten, auf denen eine h2 vor der ersten h1 steht | XPath | `//h2[not(preceding::h1)]` |
| Links, die sich ohne `rel` in einem neuen Tab öffnen | CSS | `a[target="_blank"]:not([rel])` |

**Entwicklung und Qualitätssicherung**

| Aufgabe | Suchart | Anfrage |
|---------|---------|---------|
| Seiten, die ein Skript laden | Quelltext | `analytics.js` |
| Seiten, die noch eine alte CSS-Klasse verwenden | CSS | `.old-banner` |
| Seiten mit Inline-Styles | CSS | `[style]` |
| Seiten, die auf eine Seite verlinken | Quelltext | `/old-page` |
| Formulare ohne action | CSS | `form:not([action])` |

## Datenschutz

Die gespeicherten Seiten, der Suchverlauf und die Einstellungen liegen nur in Ihrem Browser. Die Erweiterung hat keinen Server und sendet nichts irgendwohin: Sie lädt lediglich die Seiten der Website herunter, die Sie scannen.

Einzelheiten: [Datenschutzerklärung](https://lecosson.github.io/001-green-pi-policy/) (auf Englisch). Was in jeder Version neu ist: [Was ist neu](https://lecosson.github.io/002-green-pi-changes/) (auf Englisch).

## Wenn etwas nicht klappt

| Was Sie sehen | Was zu tun ist |
|---------------|----------------|
| `Für diese Website gibt es keine gescannten Seiten. Starten Sie zuerst den Scan.` | Klicken Sie auf `Website scannen` und suchen Sie dann erneut. |
| `❌ Laden fehlgeschlagen: HTTP 404` direkt nach dem Start des Scans | Die Website hat keine `/sitemap.xml`. Eine solche Website lässt sich noch nicht scannen. |
| `Nichts zu scannen, die zuvor gespeicherten Seiten bleiben erhalten` | Die Sitemap enthält keine Seiten. |
| Eine Seite existiert, wird aber nie gefunden | Sie steht nicht in der Sitemap, oder ihr Inhalt wird von JavaScript hinzugefügt. |
| Die Zeile **Website** ist leer | Der aktive Tab ist keine Website (zum Beispiel eine Einstellungsseite des Browsers). Öffnen Sie eine Seite der Website. |
| Das Eingabefeld ist rot | Der Selektor, der Ausdruck oder das Muster enthält einen Fehler: Lesen Sie die Meldung unter dem Feld. |
| `⚠ Beschäftigt: …` | Ein anderer Vorgang läuft. Warten Sie, bis er endet, oder klicken Sie auf `Vorgang abbrechen`. |
| Viele Zeilen mit `⚠ HTTP 429` während eines Scans | Die Website begrenzt die Anfragen. Erhöhen Sie die Pause in den [Einstellungen](#einstellungen) und scannen Sie erneut. |
