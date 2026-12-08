<!-- guide.pl.md: translation of guide.md. Change all languages together. -->

# Green π: site.querySelectorAll — przewodnik użytkownika

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html">English</option><option value="guide.de.html">Deutsch</option><option value="guide.es.html">Español</option><option value="guide.fr.html">Français</option><option value="guide.it.html">Italiano</option><option value="guide.pl.html" selected>Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html">Português</option><option value="guide.tr.html">Türkçe</option><option value="guide.id.html">Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*Ilustracje pokazują interfejs w języku angielskim.*

*Wersja skrócona: [quick-start.pl.md](quick-start.pl.md)*

Green π to rozszerzenie Chrome, które przeszukuje wszystkie strony witryny naraz: według widocznego tekstu, kodu źródłowego HTML, selektora CSS lub wyrażenia XPath.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## Spis treści

1. [Jak to działa](#jak-to-działa)
2. [Otwieranie panelu](#otwieranie-panelu)
3. [Panel w skrócie](#panel-w-skrócie)
4. [Skanowanie witryny](#skanowanie-witryny)
5. [Wyszukiwanie](#wyszukiwanie)
6. [Praca z wynikami](#praca-z-wynikami)
7. [Wyszukiwanie z menu strony](#wyszukiwanie-z-menu-strony)
8. [Audyt SEO](#audyt-seo)
9. [Raport i usuwanie zapisanych stron](#raport-i-usuwanie-zapisanych-stron)
10. [Ustawienia](#ustawienia)
11. [Przydatne zapytania](#przydatne-zapytania)
12. [Prywatność](#prywatność)
13. [Gdy coś nie działa](#gdy-coś-nie-działa)

## Jak to działa

![Skanujesz raz — szukasz, ile chcesz](images/how-it-works.svg)

1. **Skanowanie.** Rozszerzenie odczytuje mapę witryny (sitemap) i pobiera każdą wymienioną w niej stronę.
2. **Przechowywanie.** Kod HTML stron jest zapisywany w przeglądarce na Twoim urządzeniu.
3. **Wyszukiwanie.** Każde wyszukiwanie sprawdza zapisane strony, dlatego jest szybkie i nie wczytuje witryny od nowa.

Gdy treść witryny się zmieni, zeskanuj ją ponownie: nowe skanowanie zastępuje zapisane strony.

## Otwieranie panelu

Kliknij ikonę Green π na pasku narzędzi Chrome. Obok strony otworzy się panel boczny. Jeśli ikona jest ukryta, otwórz menu rozszerzeń (ikona puzzla) i przypnij Green π.

Domyślnie rozszerzenie działa po angielsku. Aby zmienić język, naciśnij przycisk z kołem zębatym w rogu panelu i wybierz go z listy **Język**.

Brakuje Twojego języka albo widzisz błąd w tłumaczeniu? Propozycje przetłumaczenia Green π na dowolny inny język są mile widziane: napisz na adres [lecosson@gmail.com](mailto:lecosson@gmail.com).

Panel zawsze pracuje z witryną z aktywnej karty. Przejdź na inną kartę, a wiersz **Witryna** zmieni się razem z nią.

## Panel w skrócie

![Panel boczny](images/panel.svg)

| # | Część | Do czego służy |
|---|-------|----------------|
| 1 | **Akcje** | `skanuj witrynę`, `Audyt SEO`, `raport`, `wyczyść dziennik`, `przerwij działanie` |
| 2 | **Status**, **Witryna**, **Ostatni skan**, **Zeskanowano** | Co robi rozszerzenie, witryna z aktywnej karty, kiedy ją skanowano i ile stron zapisano |
| 3 | **Szukaj** | Lista rodzajów wyszukiwania, pole zapytania i przycisk `szukaj` |
| 4 | **Wyniki** | Przyciski dla znalezionych stron; wiersz pojawia się, gdy coś zostanie znalezione |
| 5 | Konsola | Komunikaty o postępie i znalezione strony |
| 6 | Ustawienia | Przycisk z kołem zębatym w rogu |

W wąskim panelu przyciski i pola są u góry, a konsola pod nimi. Poszerz panel, a ustawią się obok siebie.

Podczas skanowania lub wyszukiwania przyciski i pola są zablokowane. Dostępne pozostają tylko `wyczyść dziennik` i `przerwij działanie`.

## Skanowanie witryny

1. Otwórz dowolną stronę witryny.
2. Naciśnij **skanuj witrynę**.

Rozszerzenie odczytuje `https://your-site/sitemap.xml`, przechodzi przez zagnieżdżone mapy witryny, a potem pobiera strony jedna po drugiej. Wiersz **Zeskanowano** pokazuje postęp, na przykład `57 / 128`. W konsoli widać każdą stronę, a na końcu — `✅ Gotowe, zapisane strony: 128 / 128`.

Warto wiedzieć:

- **Skanowane są tylko strony z mapy witryny.** Strona, której tam nie ma, nie zostanie zapisana i nie da się jej znaleźć.
- **Kod HTML jest zapisywany w takiej postaci, w jakiej wysyła go serwer.** Nie ma w nim treści, które JavaScript dodaje później w przeglądarce.
- **Nowe skanowanie zastępuje stare strony** tej witryny. Jeśli mapa witryny jest pusta albo nie da się jej odczytać, stare strony zostają.
- **Skanowanie jest oszczędne dla serwera.** Między stronami jest przerwa (zobacz [Ustawienia](#ustawienia)). Jeśli witryna odpowie „zbyt wiele żądań” (HTTP 429), rozszerzenie poczeka i spróbuje ponownie. Żądanie bez odpowiedzi jest przerywane po 30 sekundach.
- **Możesz je zatrzymać.** Naciśnij `przerwij działanie`. Zapisane do tej pory strony zostaną.
- Skompresowane mapy witryny (`.xml.gz`) są obsługiwane.

## Wyszukiwanie

Wybierz rodzaj wyszukiwania z listy obok etykiety **Szukaj**, wpisz zapytanie i naciśnij Enter lub przycisk `szukaj`.

![Rodzaje wyszukiwania](images/search-types.svg)

| Rodzaj | Co jest przeszukiwane | Przykładowe zapytanie | Znajduje strony, na których |
|--------|-----------------------|-----------------------|-----------------------------|
| **tekst** | Tekst strony, bez znaczników | `free shipping` | odwiedzający widzi te słowa |
| **tekst Regex** | Ten sam tekst, według wyrażenia regularnego | `\d+ items? left` | tekst pasuje do wzorca |
| **źródło** | Surowy HTML: znaczniki, atrybuty, komentarze, skrypty | `gtm.js` | HTML zawiera ten ciąg znaków |
| **źródło Regex** | Surowy HTML, według wyrażenia regularnego | `<meta name="robots"[^>]*noindex` | HTML pasuje do wzorca |
| **CSS** | Elementy, tak jak `document.querySelectorAll()` | `img:not([alt])` | do selektora pasuje co najmniej jeden element |
| **XPath** | Elementy, według wyrażenia XPath 1.0 | `//h2[not(preceding::h1)]` | wyrażenie wybiera co najmniej jeden węzeł |

Szczegóły:

- **tekst** i **źródło** nie rozróżniają wielkości liter: `Price` znajdzie `price` i `PRICE`. Wyrażenia regularne także jej nie rozróżniają.
- **Zapytanie jest sprawdzane podczas pisania.** Błędny selektor CSS, wyrażenie XPath lub wyrażenie regularne zostaje podświetlone na czerwono wraz z wyjaśnieniem, a wyszukiwanie się nie uruchamia.
- **Po zmianie rodzaju zapytanie zostaje w polu.** Wpisałeś tekst i chcesz poszukać go w kodzie źródłowym? Wystarczy przełączyć rodzaj.
- **Każda znaleziona strona to jeden wiersz konsoli**: link, tytuł i liczba dopasowań w nawiasie. Kliknięcie linku otwiera stronę w nowej karcie. Po wyszukiwaniu rodzaju **tekst** link przewija otwartą stronę do znalezionych słów.
- **Nie zamykaj panelu podczas wyszukiwania.** Zamknięcie panelu zatrzymuje wyszukiwanie.

### Historia wyszukiwania

Kliknij pole zapytania, aby zobaczyć wcześniejsze zapytania tego rodzaju; zacznij pisać, aby je przefiltrować. Strzałki przesuwają zaznaczenie po liście, Enter wybiera zapytanie.

Aby usunąć jedno zapytanie, kliknij krzyżyk w jego wierszu albo podświetl wiersz i naciśnij Shift+Delete. Wszystkie zapytania usuniesz w [ustawieniach](#ustawienia).

## Praca z wynikami

Gdy wyszukiwanie coś znajdzie, pojawia się wiersz **Wyniki**:

| Przycisk | Co robi |
|----------|---------|
| `otwórz wszystkie (N)` | Otwiera każdą znalezioną stronę w nowej karcie. Jeśli stron jest więcej niż 10, najpierw pyta. |
| `kopiuj adresy` | Kopiuje adresy, po jednym w wierszu. |
| `kopiuj tabelę` | Kopiuje tabelę: tytuł, dopasowania, adres. Po wklejeniu do dokumentu lub arkusza kalkulacyjnego pozostaje tabelą. |
| `eksport CSV` | Pobiera plik `search-results.csv`. |

Wyniki zostają do następnego wyszukiwania, następnego skanowania albo przejścia na inną witrynę.

## Wyszukiwanie z menu strony

![Wyszukiwanie z menu kontekstowego strony](images/context-menu.svg)

Kliknij prawym przyciskiem myszy na stronie zeskanowanej witryny:

| Kliknięcie w | Pozycja menu | Co jest wyszukiwane |
|--------------|--------------|---------------------|
| Zaznaczony tekst | `Szukaj w tej witrynie: „…”` | Ten tekst, wyszukiwaniem rodzaju **tekst** |
| Link | `Znajdź strony z linkiem do tego adresu` | Adres linku, wyszukiwaniem rodzaju **źródło** |
| Obraz | `Znajdź strony z tym obrazem` | Adres obrazu, wyszukiwaniem rodzaju **źródło** |

Panel się otworzy, rodzaj wyszukiwania i zapytanie zostaną wpisane, a wyszukiwanie się rozpocznie. Dla linku do tej samej witryny wyszukiwana jest tylko ścieżka (`/about`), bo ten sam link można zapisać w HTML na różne sposoby.

## Audyt SEO

Naciśnij **Audyt SEO**, aby za jednym razem sprawdzić wszystkie zeskanowane strony bieżącej witryny pod kątem typowych problemów. Nic nie jest pobierane: audyt czyta strony zapisane podczas ostatniego skanowania.

W konsoli pojawia się jeden wiersz na każdą kontrolę z liczbą stron, na których występuje problem:

- brak tytułu, tytuł jest pusty lub dłuższy niż 60 znaków;
- brak opisu meta description lub opis jest pusty;
- brak nagłówka H1 albo jest ich więcej niż jeden;
- strona jest zamknięta dla indeksowania (noindex);
- brak linku canonical, języka strony (`html lang`) lub metatagu viewport;
- obrazy bez tekstu alt, linki bez tekstu, zasoby ładowane przez `http://`.

Przycisk `pokaż strony` w wierszu uruchamia zwykłe wyszukiwanie tego problemu: strony pojawiają się w konsoli i w wierszu **Wyniki**, gdzie można je otworzyć, skopiować lub wyeksportować. Zapytanie kontroli trafia do pola wyszukiwania, więc widać, jak działa, i można je zmienić.

## Raport i usuwanie zapisanych stron

Naciśnij **raport**, aby zobaczyć wszystkie zapisane witryny: adres, liczbę stron i datę ostatniego skanowania.

Każdy wiersz zaczyna się od przycisku `✕ usuń`. Usuwa on zapisane strony tej witryny z Twojego urządzenia.

## Ustawienia

Przycisk z kołem zębatym w rogu panelu otwiera ustawienia:

- **Język** — język panelu, pozycji menu strony i tego przewodnika, gdy otwierasz go z panelu. Domyślnie jest to angielski.
- **Przerwa między stronami podczas skanowania (ms)** — przerwa między stronami. Domyślnie 100. Zwiększ ją, jeśli witryna działa wolno albo zaczyna odrzucać żądania.
- **Powiadom o zakończeniu skanowania** — pokazuje powiadomienie systemowe po zakończeniu skanowania. Chrome jeden raz poprosi o zgodę, gdy włączysz tę opcję.
- **Ukryj wiadomość powitalną** — skrócony przewodnik nie jest już wypisywany w konsoli po otwarciu panelu. To samo robi przycisk **Nie pokazuj więcej tej wiadomości** pod skróconym przewodnikiem.
- **Historia wyszukiwania** — przycisk `wyczyść` usuwa wszystkie zapamiętane zapytania.
- Linki do tego przewodnika, do polityki prywatności i do listy zmian.

## Przydatne zapytania

**Treść**

| Zadanie | Rodzaj | Zapytanie |
|---------|--------|-----------|
| Strony ze starą nazwą produktu | tekst | `Old Name` |
| Strony z numerem telefonu w dowolnym formacie | tekst Regex | `\+?\d[\d\s().-]{8,}\d` |
| Strony, na których przez pomyłkę zostało „lorem ipsum” | tekst | `lorem ipsum` |

**SEO**

| Zadanie | Rodzaj | Zapytanie |
|---------|--------|-----------|
| Obrazy bez tekstu alt | CSS | `img:not([alt])` |
| Strony wyłączone z indeksowania | CSS | `meta[name="robots"][content*="noindex"]` |
| Strony z więcej niż jednym h1 | XPath | `//h1[2]` |
| Strony, na których h2 pojawia się przed pierwszym h1 | XPath | `//h2[not(preceding::h1)]` |
| Linki, które otwierają się w nowej karcie bez `rel` | CSS | `a[target="_blank"]:not([rel])` |

**Programowanie i testy**

| Zadanie | Rodzaj | Zapytanie |
|---------|--------|-----------|
| Strony, które wczytują skrypt | źródło | `analytics.js` |
| Strony, które wciąż używają starej klasy CSS | CSS | `.old-banner` |
| Strony ze stylami wpisanymi w znaczniki | CSS | `[style]` |
| Strony, które prowadzą do wybranej strony | źródło | `/old-page` |
| Formularze bez action | CSS | `form:not([action])` |

## Prywatność

Zapisane strony, historia wyszukiwania i ustawienia są przechowywane tylko w Twojej przeglądarce. Rozszerzenie nie ma serwera i niczego nigdzie nie wysyła: pobiera jedynie strony witryny, którą skanujesz.

Szczegóły: [Privacy Policy](https://lecosson.github.io/001-green-pi-policy/) (po angielsku). Co nowego w każdej wersji: [What's changed](https://lecosson.github.io/002-green-pi-changes/) (po angielsku).

## Gdy coś nie działa

| Co widzisz | Co zrobić |
|------------|-----------|
| `Brak zeskanowanych stron tej witryny, najpierw uruchom skanowanie.` | Naciśnij `skanuj witrynę`, a potem wyszukaj ponownie. |
| `❌ Nie udało się wczytać: HTTP 404` zaraz po rozpoczęciu skanowania | Witryna nie ma pliku `/sitemap.xml`. Takiej witryny na razie nie da się zeskanować. |
| `Nie ma czego skanować, wcześniej zapisane strony zostają` | W mapie witryny nie ma stron. |
| Strona istnieje, ale nie daje się znaleźć | Nie ma jej w mapie witryny albo jej treść dodaje JavaScript. |
| Wiersz **Witryna** jest pusty | Aktywna karta nie jest witryną (na przykład to strona ustawień przeglądarki). Otwórz stronę witryny. |
| Pole zapytania jest czerwone | W selektorze, wyrażeniu lub wzorcu jest błąd: przeczytaj komunikat pod polem. |
| `⚠ Zajęte: …` | Trwa inna operacja. Poczekaj na jej koniec albo naciśnij `przerwij działanie`. |
| Wiele wierszy `⚠ HTTP 429` podczas skanowania | Witryna ogranicza żądania. Zwiększ przerwę w [ustawieniach](#ustawienia) i zeskanuj ponownie. |
