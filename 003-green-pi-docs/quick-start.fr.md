<!-- quick-start.fr.md: translation of quick-start.md. Change all languages together. -->

# Green π — cherchez dans tout un site, pas dans une seule page

<select aria-label="Language" onchange="location.href = this.value"><option value="quick-start.html">English</option><option value="quick-start.de.html">Deutsch</option><option value="quick-start.es.html">Español</option><option value="quick-start.fr.html" selected>Français</option><option value="quick-start.it.html">Italiano</option><option value="quick-start.pl.html">Polski</option><option value="quick-start.ru.html">Русский</option><option value="quick-start.uk.html">Українська</option><option value="quick-start.be.html">Беларуская</option><option value="quick-start.pt.html">Português</option><option value="quick-start.tr.html">Türkçe</option><option value="quick-start.id.html">Bahasa Indonesia</option><option value="quick-start.hi.html">हिन्दी</option><option value="quick-start.zh.html">简体中文</option><option value="quick-start.ko.html">한국어</option><option value="quick-start.ja.html">日本語</option><option value="quick-start.ar.html">العربية</option><option value="quick-start.he.html">עברית</option></select>

*Green π 1.4*

Quelles pages affichent encore l'ancien prix ? Où se trouve une image sans `alt` ? Quelles pages renvoient vers celle que vous allez supprimer ? Green π répond à ces questions en quelques secondes.

![Analysez une fois, cherchez autant de fois que vous voulez](images/how-it-works.svg)

## Trois étapes

1. Ouvrez une page de votre site et cliquez sur l'icône Green π dans la barre d'outils.
2. Cliquez sur **Analyser le site** : les pages listées dans le sitemap sont enregistrées sur votre appareil.
3. Choisissez le type de recherche, saisissez une requête et appuyez sur Entrée.

## Essayez ces recherches

- texte `free shipping` — les pages où le visiteur voit ces mots
- source `gtm.js` — les pages dont le HTML contient cette chaîne
- CSS `img:not([alt])` — les pages avec des images sans texte alternatif
- XPath `//h2[not(preceding::h1)]` — les pages où un h2 apparaît avant tout h1

Vous pouvez aussi faire un clic droit sur un texte sélectionné, un lien ou une image de la page et lancer la recherche depuis le menu.

Tout reste sur votre appareil : rien n'est envoyé ailleurs. La langue de l'extension se choisit dans les Paramètres (le bouton en forme d'engrenage).

Guide complet : [guide.fr.md](guide.fr.md)

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)
