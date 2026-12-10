<!-- guide.it.md: translation of guide.md. Change all languages together. -->

# Green π: site.querySelectorAll — guida per l'utente

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html">English</option><option value="guide.de.html">Deutsch</option><option value="guide.es.html">Español</option><option value="guide.fr.html">Français</option><option value="guide.it.html" selected>Italiano</option><option value="guide.pl.html">Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html">Português</option><option value="guide.tr.html">Türkçe</option><option value="guide.id.html">Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*Le illustrazioni mostrano l'interfaccia in inglese.*

*Versione breve: [quick-start.it.md](quick-start.it.md)*

Green π è un'estensione per Chrome che cerca in tutte le pagine di un sito contemporaneamente: nel testo visibile, nel sorgente HTML, con un selettore CSS o con XPath.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## Indice

1. [Come funziona](#come-funziona)
2. [Aprire il pannello](#aprire-il-pannello)
3. [Il pannello in breve](#il-pannello-in-breve)
4. [Scansionare un sito](#scansionare-un-sito)
5. [Ricerca](#ricerca)
6. [Lavorare con i risultati](#lavorare-con-i-risultati)
7. [Ricerca dal menu della pagina](#ricerca-dal-menu-della-pagina)
8. [Audit SEO](#audit-seo)
9. [Report ed eliminazione delle pagine salvate](#report-ed-eliminazione-delle-pagine-salvate)
10. [Impostazioni](#impostazioni)
11. [Query utili](#query-utili)
12. [Privacy](#privacy)
13. [Se qualcosa va storto](#se-qualcosa-va-storto)

## Come funziona

![Scansiona una volta, cerca quante volte vuoi](images/how-it-works.svg)

1. **Scansione.** L'estensione legge la sitemap del sito e scarica tutte le pagine che vi sono elencate.
2. **Salvataggio.** L'HTML delle pagine viene salvato nel browser, sul tuo dispositivo.
3. **Ricerca.** Ogni ricerca controlla le pagine salvate: per questo è veloce e non carica di nuovo il sito.

Quando il contenuto del sito cambia, scansionalo di nuovo: una nuova scansione sostituisce le pagine salvate.

## Aprire il pannello

Fai clic sull'icona di Green π nella barra degli strumenti di Chrome. Il pannello laterale si apre accanto alla pagina. Se l'icona è nascosta, apri il menu Estensioni (l'icona a forma di puzzle) e fissa Green π.

All'inizio l'estensione è in inglese. Per cambiare lingua, premi il pulsante con l'ingranaggio nell'angolo del pannello e sceglila nell'elenco **Lingua**.

Manca la tua lingua o hai trovato un errore in una traduzione? I suggerimenti per tradurre Green π in qualsiasi altra lingua sono benvenuti: scrivi a [lecosson@gmail.com](mailto:lecosson@gmail.com).

Il pannello lavora sempre con il sito della scheda attiva. Se passi a un'altra scheda, cambia anche la riga **Sito**.

## Il pannello in breve

![Il pannello laterale](images/panel.svg)

| # | Parte | A cosa serve |
|---|-------|--------------|
| 1 | **Azioni** | `Scansiona sito`, `Audit SEO`, `Report`, `Svuota log`, `Interrompi` |
| 2 | **Stato**, **Sito**, **Ultima scansione**, **Scansionate** | Che cosa sta facendo l'estensione, il sito della scheda attiva, quando è stato scansionato e quante pagine sono salvate |
| 3 | **Ricerca** | L'elenco dei tipi di ricerca, il campo della query e il pulsante `Cerca` |
| 4 | Console | I messaggi di avanzamento, le pagine trovate e, dopo una ricerca con risultati, in fondo i pulsanti per i risultati |
| 5 | Impostazioni | Il pulsante con l'ingranaggio nell'angolo |

In un pannello stretto i comandi stanno in alto e la console sotto. Se allarghi il pannello, si dispongono uno accanto all'altra.

Durante una scansione o una ricerca i comandi sono disattivati. Restano disponibili solo `Svuota log` e `Interrompi`.

## Scansionare un sito

1. Apri una pagina qualsiasi del sito.
2. Premi **Scansiona sito**.

L'estensione legge `https://your-site/sitemap.xml`, segue le sitemap annidate e poi scarica le pagine una alla volta. La riga **Scansionate** mostra l'avanzamento, per esempio `57 / 128`. La console mostra ogni pagina e, alla fine, `✅ Fatto, pagine salvate: 128 / 128`.

Buono a sapersi:

- **Vengono scansionate solo le pagine della sitemap.** Una pagina che non vi è elencata non viene salvata e non può essere trovata.
- **L'HTML viene salvato così come lo invia il server.** Il contenuto che JavaScript aggiunge in seguito nel browser non c'è.
- **Una nuova scansione sostituisce le vecchie pagine** di questo sito. Se la sitemap è vuota o non si riesce a leggerla, le vecchie pagine restano.
- **La scansione è rispettosa.** Tra una pagina e l'altra c'è una pausa (vedi [Impostazioni](#impostazioni)). Se il sito risponde "troppe richieste" (HTTP 429), l'estensione aspetta e riprova. Una richiesta che resta senza risposta viene interrotta dopo 30 secondi.
- **Puoi fermarla.** Premi `Interrompi`. Le pagine salvate fino a quel momento restano.
- Le sitemap compresse (`.xml.gz`) sono supportate.

## Ricerca

Scegli il tipo di ricerca nell'elenco accanto all'etichetta **Ricerca**, scrivi la query e premi Invio o il pulsante `Cerca`.

![Tipi di ricerca](images/search-types.svg)

| Tipo | Dove si cerca | Query di esempio | Trova le pagine in cui |
|------|---------------|------------------|------------------------|
| **testo** | Il testo della pagina, senza tag | `free shipping` | il visitatore vede queste parole |
| **testo Regex** | Lo stesso testo, con un'espressione regolare | `\d+ items? left` | il testo corrisponde al modello |
| **sorgente** | L'HTML grezzo: tag, attributi, commenti, script | `gtm.js` | l'HTML contiene questa stringa |
| **sorgente Regex** | L'HTML grezzo, con un'espressione regolare | `<meta name="robots"[^>]*noindex` | l'HTML corrisponde al modello |
| **CSS** | Gli elementi, come `document.querySelectorAll()` | `img:not([alt])` | almeno un elemento corrisponde al selettore |
| **XPath** | Gli elementi, con un'espressione XPath 1.0 | `//h2[not(preceding::h1)]` | l'espressione seleziona almeno un nodo |

Dettagli:

- **testo** e **sorgente** non distinguono maiuscole e minuscole: `Price` trova `price` e `PRICE`. Lo stesso vale per le espressioni regolari.
- **La query viene controllata mentre scrivi.** Un selettore CSS, un'espressione XPath o un'espressione regolare sbagliati vengono evidenziati in rosso con una spiegazione, e la ricerca non parte.
- **La query resta nel campo quando cambi tipo.** Hai scritto un testo e vuoi cercarlo nel sorgente? Basta cambiare tipo.
- **Ogni pagina trovata occupa due righe nella console**: il link e, sotto, il titolo e il numero di corrispondenze tra parentesi. Un link o un titolo lungo viene troncato con i puntini di sospensione. Un clic sul link apre la pagina in una nuova scheda. Dopo una ricerca di tipo **testo**, il link fa scorrere la pagina aperta fino alle parole trovate.
- **CSS e XPath possono mostrare gli elementi stessi.** È una funzione sperimentale, vedi [Funzioni sperimentali](#funzioni-sperimentali). Quando è attiva, sotto la riga di ricerca compare la casella **Cerca nodi**.
- **Tieni aperto il pannello durante la ricerca.** Se lo chiudi, la ricerca si ferma.

### Cronologia delle ricerche

Fai clic sul campo della query per vedere le query precedenti di questo tipo di ricerca; inizia a scrivere per filtrarle. Con i tasti freccia ti sposti nell'elenco, con Invio scegli.

Per rimuovere una query, fai clic sulla croce nella sua riga oppure evidenzia la riga e premi Maiusc+Canc. Per rimuoverle tutte, usa le [Impostazioni](#impostazioni).

## Lavorare con i risultati

Quando una ricerca trova qualcosa, i pulsanti per i risultati compaiono in fondo alla console, sotto le pagine trovate:

| Pulsante | Che cosa fa |
|----------|-------------|
| `Apri tutte (N)` | Apre ogni pagina trovata in una nuova scheda. Se le pagine sono più di 10, prima chiede conferma. |
| `Copia URL` | Copia gli indirizzi, uno per riga. |
| `Copia tabella` | Copia una tabella: titolo, corrispondenze, indirizzo. Incollala in un documento o in un foglio di calcolo e resterà una tabella. |
| `Esporta CSV` | Scarica `search-results.csv`. |
| `copia nodi` | Solo dopo una ricerca con **Cerca nodi** attiva: copia tutti i nodi trovati di tutte le pagine, uno per riga. |
| `copia risultato` | Solo dopo una ricerca con **Postprocessing** attivo: copia il risultato del tuo codice, un elemento per riga. |

I pulsanti restano in fondo alla console fino alla ricerca successiva, alla scansione successiva, a un clic su `Svuota log` o al passaggio a un altro sito.

## Funzioni sperimentali

Due funzioni sono sperimentali. Entrambe sono disattivate per impostazione predefinita. Attivale in [Impostazioni](#impostazioni), nella sezione **Funzioni sperimentali**:

- **Cerca nodi** — la casella **Cerca nodi** sotto la riga di ricerca, solo per CSS e XPath;
- **Postprocessing** — la casella **Postprocessing**, attivabile solo quando **Cerca nodi** è attiva. Disattivando **Cerca nodi** si disattiva anche **Postprocessing**.

Le funzioni sperimentali possono cambiare o essere rimosse nelle versioni successive.

### Cerca nodi

Con la casella **Cerca nodi** attiva, la console elenca sotto ogni pagina trovata gli elementi trovati (nodi):

- un elemento viene mostrato come il suo HTML, per esempio `<a href="/about">About</a>`;
- per XPath un attributo mostra il suo valore, per esempio `https://example.com` per `//a/@href`, e un nodo di testo mostra il suo testo;
- ogni elemento occupa una riga; un elemento lungo viene troncato con i puntini di sospensione nella console e mostrato per intero in `copia nodi`, `copia tabella` e nel file CSV;
- la console mostra i primi 10 elementi di una pagina e indica quanti ce ne sono in più.

**Limiti — leggili.** Una ricerca può trovare moltissimi nodi (per esempio `div` su una pagina grande), quindi l'estensione mantiene il risultato entro questi limiti:

- **fino a 1000 nodi per pagina** — i nodi restanti della pagina non vengono conservati;
- **ogni nodo fino a 10000 caratteri** — un nodo più lungo viene troncato con i puntini di sospensione;
- nella console vengono mostrati i primi 10 nodi di una pagina, ciascuno troncato a 500 caratteri.

Con la casella attiva, `copia tabella` e il file CSV contengono una riga per nodo, e i dati della pagina si ripetono in ogni riga.

### Postprocessing

**Postprocessing** ti permette di scrivere un tuo JavaScript che elabora tutti i nodi trovati in una volta sola, dopo che la ricerca ha controllato ogni pagina. Il suo risultato sostituisce l'elenco dei nodi.

Scrivi nel campo di testo solo il corpo della funzione. L'estensione lo racchiude così:

```
function postprocess(found) {
    ...your code...
}
```

`found` è un array di oggetti `{ url, node }`: l'indirizzo della pagina e un nodo trovato su di essa. L'array contiene i nodi di tutte le pagine trovate, nell'ordine delle pagine. Qualunque cosa la funzione restituisca (`return`) è il risultato. Un risultato che non è un array conta come un solo elemento.

Esempi:

```
return found.map(({url, node}) => url + " " + node.outerHTML);
```

```
return [...new Set(found.map(({node}) => node.outerHTML))];
```

```
return found.map(({url}) => url);
```

Da sapere:

- **Il codice viene eseguito una sola volta**, al termine della ricerca, sui nodi di tutte le pagine.
- **Confronta stringhe, non nodi.** Due nodi con lo stesso HTML sono due oggetti diversi per il codice, quindi un `Set` di nodi non elimina i duplicati. Usa invece `node.outerHTML` (o `node.value` per un attributo).
- **Il risultato viene mostrato dopo l'elenco delle pagine**: la console mostra le prime 10 righe e la riga `✅ Risultato del postprocessing: N` ne indica il totale. `copia risultato` copia tutte le righe, fino a 100000 righe di al massimo 10000 caratteri ciascuna.
- **Gli stessi limiti valgono per i nodi di Cerca nodi**: fino a 1000 nodi per pagina.
- **Il codice viene controllato mentre scrivi.** Un errore di sintassi viene mostrato sotto il campo, e la ricerca non parte finché è presente.
- **Un errore durante l'esecuzione** (per esempio `found[0].node.foo.bar`) interrompe la ricerca e viene mostrato nella console.
- **Il codice può essere eseguito per al massimo 30 secondi.** Un'esecuzione più lunga viene interrotta con un messaggio.
- **Memoria.** I nodi di ogni pagina trovata restano in memoria fino al termine della ricerca. Su un sito molto grande con una query che corrisponde quasi a tutte le pagine, questo può occupare molta memoria; in quel caso usa una query più restrittiva.
- **Il codice non può raggiungere la rete.** Viene eseguito in una pagina separata dell'estensione, senza accesso a internet né al sito.

## Ricerca dal menu della pagina

![Ricerca dal menu contestuale della pagina](images/context-menu.svg)

Fai clic con il tasto destro su una pagina di un sito scansionato:

| Clic destro su | Voce di menu | Che cosa si cerca |
|----------------|--------------|-------------------|
| Un testo selezionato | `Cerca "…" in questo sito` | Il testo, con una ricerca di tipo **testo** |
| Un link | `Trova le pagine che rimandano qui` | L'indirizzo del link, con una ricerca di tipo **sorgente** |
| Un'immagine | `Trova le pagine con questa immagine` | L'indirizzo dell'immagine, con una ricerca di tipo **sorgente** |

Il pannello si apre, il tipo di ricerca e la query vengono compilati e la ricerca parte. Per un link allo stesso sito si cerca solo il percorso (`/about`), perché lo stesso link può essere scritto nell'HTML in modi diversi.

## Audit SEO

Premi **Audit SEO** per controllare in una volta tutte le pagine scansionate del sito corrente alla ricerca dei problemi più comuni. Non viene scaricato nulla: l'audit legge le pagine salvate dall'ultima scansione.

La console mostra una riga per ogni controllo con il numero di pagine che presentano il problema:

- il titolo manca, è vuoto o supera i 60 caratteri;
- la meta description manca o è vuota;
- non c'è alcun titolo H1 oppure ce n'è più di uno;
- la pagina è esclusa dall'indicizzazione (noindex);
- manca il link canonical, la lingua della pagina (`html lang`) o il meta tag viewport;
- immagini senza testo alt, link senza testo, risorse caricate tramite `http://`.

Il pulsante `mostra pagine` nella riga avvia la normale ricerca di quel problema: le pagine compaiono nella console, dove i pulsanti alla fine ti permettono di aprirle, copiarle o esportarle. La query del controllo viene inserita nel campo di ricerca, così puoi vedere come funziona e modificarla.

## Report ed eliminazione delle pagine salvate

Premi **Report** per vedere tutti i siti salvati: l'indirizzo, il numero di pagine e la data dell'ultima scansione.

Ogni riga inizia con il pulsante `✕ Elimina`. Elimina dal tuo dispositivo le pagine salvate di quel sito.

## Impostazioni

Il pulsante con l'ingranaggio nell'angolo del pannello apre le impostazioni:

- **Lingua** — la lingua del pannello, delle voci del menu della pagina e di questa guida quando viene aperta dal pannello. La lingua predefinita è l'inglese.
- **Pausa tra le pagine durante la scansione (ms)** — la pausa tra una pagina e l'altra. Il valore predefinito è 100. Aumentalo se il sito è lento o inizia a rifiutare le richieste.
- **Avvisa al termine della scansione** — mostra una notifica di sistema alla fine della scansione. Chrome ti chiede l'autorizzazione una sola volta, quando attivi l'opzione.
- **Nascondi il messaggio di benvenuto** — la guida rapida non viene più mostrata nella console all'apertura del pannello. Lo stesso fa il pulsante **Non mostrare più questo messaggio** sotto la guida rapida.
- **Cronologia delle ricerche** — il pulsante `Cancella` rimuove tutte le query memorizzate.
- **Funzioni sperimentali** — gli interruttori di [Cerca nodi e Postprocessing](#funzioni-sperimentali). Entrambi sono disattivati per impostazione predefinita.
- I link a questa guida, all'Informativa sulla privacy e all'elenco delle novità.

## Query utili

**Contenuti**

| Obiettivo | Tipo | Query |
|-----------|------|-------|
| Pagine che citano il vecchio nome di un prodotto | testo | `Old Name` |
| Pagine con un numero di telefono in qualsiasi formato | testo Regex | `\+?\d[\d\s().-]{8,}\d` |
| Pagine con un "lorem ipsum" rimasto per errore | testo | `lorem ipsum` |

**SEO**

| Obiettivo | Tipo | Query |
|-----------|------|-------|
| Immagini senza testo alternativo | CSS | `img:not([alt])` |
| Pagine escluse dall'indicizzazione | CSS | `meta[name="robots"][content*="noindex"]` |
| Pagine con più di un h1 | XPath | `//h1[2]` |
| Pagine in cui un h2 compare prima di qualsiasi h1 | XPath | `//h2[not(preceding::h1)]` |
| Link che si aprono in una nuova scheda senza `rel` | CSS | `a[target="_blank"]:not([rel])` |

**Sviluppo e QA**

| Obiettivo | Tipo | Query |
|-----------|------|-------|
| Pagine che caricano uno script | sorgente | `analytics.js` |
| Pagine che usano ancora una vecchia classe CSS | CSS | `.old-banner` |
| Pagine con stili inline | CSS | `[style]` |
| Pagine che rimandano a una certa pagina | sorgente | `/old-page` |
| Moduli senza action | CSS | `form:not([action])` |

## Privacy

Le pagine salvate, la cronologia delle ricerche e le impostazioni sono conservate solo nel tuo browser. L'estensione non ha un server e non invia nulla altrove: scarica soltanto le pagine del sito che scansioni.

Dettagli: [Informativa sulla privacy](https://lecosson.github.io/001-green-pi-policy/) (in inglese). Le novità di ogni versione: [Novità](https://lecosson.github.io/002-green-pi-changes/) (in inglese).

## Se qualcosa va storto

| Che cosa vedi | Che cosa fare |
|---------------|---------------|
| `Nessuna pagina scansionata per questo sito: avvia prima la scansione.` | Premi `Scansiona sito`, poi ripeti la ricerca. |
| `❌ Caricamento non riuscito: HTTP 404` subito dopo l'avvio della scansione | Il sito non ha un file `/sitemap.xml`. Per ora un sito così non può essere scansionato. |
| `Niente da scansionare, le pagine salvate in precedenza restano` | La sitemap non contiene pagine. |
| Una pagina esiste ma non viene mai trovata | Non è nella sitemap, oppure il suo contenuto viene aggiunto da JavaScript. |
| La riga **Sito** è vuota | La scheda attiva non è un sito web (per esempio, è una pagina delle impostazioni del browser). Apri una pagina del sito. |
| Il campo della query è rosso | Il selettore, l'espressione o il modello contiene un errore: leggi il messaggio sotto il campo. |
| `⚠ Occupato: …` | È in corso un'altra operazione. Attendi che finisca o premi `Interrompi`. |
| Molte righe `⚠ HTTP 429` durante una scansione | Il sito limita le richieste. Aumenta la pausa nelle [Impostazioni](#impostazioni) e ripeti la scansione. |
| `❌ Il codice di postprocessing ha un errore: …` | Il codice contiene un errore; il messaggio indica quale. Correggi il codice e ripeti la ricerca. |
| `❌ Il codice di postprocessing è durato più di 30 s ed è stato interrotto` | Il codice impiega troppo tempo, di solito per un ciclo che non termina mai. Semplificalo. |
| La casella **Postprocessing** nelle Impostazioni è grigia | Attiva prima **Cerca nodi**. |
