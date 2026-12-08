<!-- guide.fr.md: translation of guide.md. Change all languages together. -->

# Green π: site.querySelectorAll — guide d'utilisation

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html">English</option><option value="guide.de.html">Deutsch</option><option value="guide.es.html">Español</option><option value="guide.fr.html" selected>Français</option><option value="guide.it.html">Italiano</option><option value="guide.pl.html">Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html">Português</option><option value="guide.tr.html">Türkçe</option><option value="guide.id.html">Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*Les illustrations montrent l'interface en anglais.*

*Version courte : [quick-start.fr.md](quick-start.fr.md)*

Green π est une extension Chrome qui cherche dans toutes les pages d'un site à la fois : dans le texte visible, dans le code source HTML, par sélecteur CSS ou par XPath.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## Sommaire

1. [Comment ça marche](#comment-ça-marche)
2. [Ouvrir le panneau](#ouvrir-le-panneau)
3. [Le panneau en bref](#le-panneau-en-bref)
4. [Analyser un site](#analyser-un-site)
5. [Recherche](#recherche)
6. [Utiliser les résultats](#utiliser-les-résultats)
7. [Recherche depuis le menu de la page](#recherche-depuis-le-menu-de-la-page)
8. [Audit SEO](#audit-seo)
9. [Rapport et suppression des pages enregistrées](#rapport-et-suppression-des-pages-enregistrées)
10. [Paramètres](#paramètres)
11. [Requêtes utiles](#requêtes-utiles)
12. [Confidentialité](#confidentialité)
13. [En cas de problème](#en-cas-de-problème)

## Comment ça marche

![Analysez une fois, cherchez autant de fois que vous voulez](images/how-it-works.svg)

1. **Analyse.** L'extension lit le sitemap du site et télécharge toutes les pages qui y figurent.
2. **Enregistrement.** Le HTML des pages est enregistré dans le navigateur, sur votre appareil.
3. **Recherche.** Chaque recherche parcourt les pages enregistrées : elle est donc rapide et ne recharge pas le site.

Quand le contenu du site a changé, analysez-le à nouveau : une nouvelle analyse remplace les pages enregistrées.

## Ouvrir le panneau

Cliquez sur l'icône Green π dans la barre d'outils de Chrome. Le panneau latéral s'ouvre à côté de la page. Si l'icône est masquée, ouvrez le menu Extensions (l'icône en forme de pièce de puzzle) et épinglez Green π.

Au départ, l'extension est en anglais. Pour changer de langue, cliquez sur le bouton en forme d'engrenage dans le coin du panneau et choisissez-la dans la liste **Langue**.

Votre langue manque, ou vous avez trouvé une erreur dans une traduction ? Les suggestions pour traduire Green π dans toute autre langue sont les bienvenues : écrivez à [lecosson@gmail.com](mailto:lecosson@gmail.com).

Le panneau travaille toujours avec le site de l'onglet actif. Passez à un autre onglet, et la ligne **Site** change avec lui.

## Le panneau en bref

![Le panneau latéral](images/panel.svg)

| # | Partie | À quoi elle sert |
|---|--------|------------------|
| 1 | **Actions** | `Analyser le site`, `Audit SEO`, `Rapport`, `Vider le journal`, `Interrompre` |
| 2 | **État**, **Site**, **Dernière analyse**, **Analysées** | Ce que fait l'extension, le site de l'onglet actif, la date de son analyse et le nombre de pages enregistrées |
| 3 | **Recherche** | La liste des types de recherche, le champ de requête et le bouton `Rechercher` |
| 4 | **Résultats** | Les boutons pour les pages trouvées ; la ligne apparaît dès que quelque chose est trouvé |
| 5 | Console | Les messages de progression et les pages trouvées |
| 6 | Paramètres | Le bouton en forme d'engrenage dans le coin |

Dans un panneau étroit, les commandes sont en haut et la console en dessous. Élargissez le panneau, et elles se placent côte à côte.

Pendant une analyse ou une recherche, les commandes sont désactivées. Seuls `Vider le journal` et `Interrompre` restent disponibles.

## Analyser un site

1. Ouvrez n'importe quelle page du site.
2. Cliquez sur **Analyser le site**.

L'extension lit `https://your-site/sitemap.xml`, suit les sitemaps imbriqués, puis télécharge les pages une par une. La ligne **Analysées** indique la progression, par exemple `57 / 128`. La console affiche chaque page et, à la fin, `✅ Terminé, pages enregistrées : 128 / 128`.

Bon à savoir :

- **Seules les pages du sitemap sont analysées.** Une page qui n'y figure pas n'est pas enregistrée et ne peut pas être trouvée.
- **Le HTML est enregistré tel que le serveur l'envoie.** Le contenu que JavaScript ajoute ensuite dans le navigateur n'y est pas.
- **Une nouvelle analyse remplace les anciennes pages** de ce site. Si le sitemap est vide ou illisible, les anciennes pages sont conservées.
- **L'analyse ménage le site.** Une pause est faite entre les pages (voir [Paramètres](#paramètres)). Si le site répond « trop de requêtes » (HTTP 429), l'extension attend puis réessaie. Une requête restée sans réponse est abandonnée au bout de 30 secondes.
- **Vous pouvez l'arrêter.** Cliquez sur `Interrompre`. Les pages déjà enregistrées sont conservées.
- Les sitemaps compressés (`.xml.gz`) sont pris en charge.

## Recherche

Choisissez le type de recherche dans la liste à côté du libellé **Recherche**, saisissez la requête et appuyez sur Entrée ou sur le bouton `Rechercher`.

![Types de recherche](images/search-types.svg)

| Type | Où l'on cherche | Exemple de requête | Trouve les pages où |
|------|-----------------|--------------------|---------------------|
| **texte** | Le texte de la page, sans les balises | `free shipping` | le visiteur voit ces mots |
| **texte Regex** | Le même texte, avec une expression régulière | `\d+ items? left` | le texte correspond au motif |
| **source** | Le HTML brut : balises, attributs, commentaires, scripts | `gtm.js` | le HTML contient cette chaîne |
| **source Regex** | Le HTML brut, avec une expression régulière | `<meta name="robots"[^>]*noindex` | le HTML correspond au motif |
| **CSS** | Les éléments, comme `document.querySelectorAll()` | `img:not([alt])` | au moins un élément correspond au sélecteur |
| **XPath** | Les éléments, avec une expression XPath 1.0 | `//h2[not(preceding::h1)]` | l'expression sélectionne au moins un nœud |

En détail :

- **texte** et **source** ne tiennent pas compte de la casse : `Price` trouve `price` et `PRICE`. Les expressions régulières non plus.
- **La requête est vérifiée pendant la saisie.** Un sélecteur CSS, une expression XPath ou une expression régulière incorrects sont signalés en rouge avec une explication, et la recherche ne démarre pas.
- **La requête reste dans le champ quand vous changez de type.** Vous avez saisi un texte et voulez le chercher dans le code source ? Changez simplement de type.
- **Chaque page trouvée occupe une ligne de la console** : le lien, le titre et le nombre d'occurrences entre parenthèses. Un clic sur le lien ouvre la page dans un nouvel onglet. Après une recherche de type **texte**, le lien fait défiler la page ouverte jusqu'aux mots trouvés.
- **Gardez le panneau ouvert pendant la recherche.** Le fermer arrête la recherche.

### Historique des recherches

Cliquez dans le champ de requête pour voir vos requêtes précédentes pour ce type de recherche ; commencez à saisir pour les filtrer. Les touches fléchées parcourent la liste, Entrée valide le choix.

Pour retirer une requête, cliquez sur la croix de sa ligne, ou sélectionnez la ligne et appuyez sur Maj+Suppr. Pour les retirer toutes, passez par les [Paramètres](#paramètres).

## Utiliser les résultats

Quand une recherche trouve quelque chose, la ligne **Résultats** apparaît :

| Bouton | Ce qu'il fait |
|--------|---------------|
| `Tout ouvrir (N)` | Ouvre chaque page trouvée dans un nouvel onglet. Au-delà de 10 pages, une confirmation est demandée. |
| `Copier les URL` | Copie les adresses, une par ligne. |
| `Copier le tableau` | Copie un tableau : titre, occurrences, adresse. Collez-le dans un document ou un tableur, il reste un tableau. |
| `Exporter en CSV` | Télécharge `search-results.csv`. |

Les résultats restent affichés jusqu'à la prochaine recherche, la prochaine analyse ou le passage à un autre site.

## Recherche depuis le menu de la page

![Recherche depuis le menu contextuel de la page](images/context-menu.svg)

Faites un clic droit sur une page d'un site analysé :

| Clic droit sur | Élément du menu | Ce qui est recherché |
|----------------|-----------------|----------------------|
| Un texte sélectionné | `Rechercher « … » sur ce site` | Le texte, avec une recherche de type **texte** |
| Un lien | `Trouver les pages qui pointent ici` | L'adresse du lien, avec une recherche de type **source** |
| Une image | `Trouver les pages avec cette image` | L'adresse de l'image, avec une recherche de type **source** |

Le panneau s'ouvre, le type de recherche et la requête sont remplis, et la recherche démarre. Pour un lien vers le même site, seul le chemin est recherché (`/about`), car un même lien peut s'écrire de plusieurs façons dans le HTML.

## Audit SEO

Cliquez sur **Audit SEO** pour vérifier d'un coup toutes les pages analysées du site actuel à la recherche des problèmes courants. Rien n'est téléchargé : l'audit lit les pages enregistrées lors de la dernière analyse.

La console affiche une ligne par vérification avec le nombre de pages concernées :

- le titre est absent, vide ou dépasse 60 caractères ;
- la meta description est absente ou vide ;
- il n'y a aucun titre H1, ou plus d'un ;
- la page est fermée à l'indexation (noindex) ;
- il manque le lien canonical, la langue de la page (`html lang`) ou la balise meta viewport ;
- images sans texte alt, liens sans texte, ressources chargées en `http://`.

Le bouton `voir les pages` d'une ligne lance la recherche habituelle de ce problème : les pages apparaissent dans la console et dans la ligne **Résultats**, où vous pouvez les ouvrir, les copier ou les exporter. La requête de la vérification est placée dans le champ de recherche : vous voyez comment elle fonctionne et pouvez la modifier.

## Rapport et suppression des pages enregistrées

Cliquez sur **Rapport** pour voir tous les sites enregistrés : l'adresse, le nombre de pages et la date de la dernière analyse.

Chaque ligne commence par le bouton `✕ Supprimer`. Il supprime de votre appareil les pages enregistrées de ce site.

## Paramètres

Le bouton en forme d'engrenage dans le coin du panneau ouvre les paramètres :

- **Langue** — la langue du panneau, des éléments du menu de la page et de ce guide lorsqu'il est ouvert depuis le panneau. L'anglais est la langue par défaut.
- **Pause entre les pages pendant l'analyse (ms)** — la pause entre deux pages. La valeur par défaut est 100. Augmentez-la si le site est lent ou commence à refuser les requêtes.
- **Notifier à la fin de l'analyse** — affiche une notification système à la fin d'une analyse. Chrome vous demande l'autorisation une seule fois, au moment où vous activez l'option.
- **Masquer le message de bienvenue** — le guide rapide n'est plus affiché dans la console à l'ouverture du panneau. Le bouton **Ne plus afficher ce message**, sous le guide rapide, fait la même chose.
- **Historique des recherches** — le bouton `Effacer` supprime toutes les requêtes mémorisées.
- Des liens vers ce guide, vers la Politique de confidentialité et vers la liste des nouveautés.

## Requêtes utiles

**Contenu**

| Objectif | Type | Requête |
|----------|------|---------|
| Pages qui mentionnent l'ancien nom d'un produit | texte | `Old Name` |
| Pages avec un numéro de téléphone, quel que soit son format | texte Regex | `\+?\d[\d\s().-]{8,}\d` |
| Pages où un « lorem ipsum » a été oublié | texte | `lorem ipsum` |

**SEO**

| Objectif | Type | Requête |
|----------|------|---------|
| Images sans texte alternatif | CSS | `img:not([alt])` |
| Pages exclues de l'indexation | CSS | `meta[name="robots"][content*="noindex"]` |
| Pages avec plus d'un h1 | XPath | `//h1[2]` |
| Pages où un h2 apparaît avant tout h1 | XPath | `//h2[not(preceding::h1)]` |
| Liens qui s'ouvrent dans un nouvel onglet sans `rel` | CSS | `a[target="_blank"]:not([rel])` |

**Développement et QA**

| Objectif | Type | Requête |
|----------|------|---------|
| Pages qui chargent un script | source | `analytics.js` |
| Pages qui utilisent encore une ancienne classe CSS | CSS | `.old-banner` |
| Pages avec des styles en ligne | CSS | `[style]` |
| Pages qui renvoient vers une page donnée | source | `/old-page` |
| Formulaires sans action | CSS | `form:not([action])` |

## Confidentialité

Les pages enregistrées, l'historique des recherches et les paramètres sont stockés uniquement dans votre navigateur. L'extension n'a pas de serveur et n'envoie rien nulle part : elle télécharge seulement les pages du site que vous analysez.

En détail : [Politique de confidentialité](https://lecosson.github.io/001-green-pi-policy/) (en anglais). Les nouveautés de chaque version : [Nouveautés](https://lecosson.github.io/002-green-pi-changes/) (en anglais).

## En cas de problème

| Ce que vous voyez | Ce qu'il faut faire |
|-------------------|---------------------|
| `Aucune page analysée pour ce site : lancez d'abord l'analyse.` | Cliquez sur `Analyser le site`, puis relancez la recherche. |
| `❌ Échec du chargement : HTTP 404` juste après le début de l'analyse | Le site n'a pas de `/sitemap.xml`. Un tel site ne peut pas encore être analysé. |
| `Rien à analyser, les pages déjà enregistrées sont conservées` | Le sitemap ne contient aucune page. |
| Une page existe mais n'est jamais trouvée | Elle n'est pas dans le sitemap, ou son contenu est ajouté par JavaScript. |
| La ligne **Site** est vide | L'onglet actif n'est pas un site web (par exemple, une page de paramètres du navigateur). Ouvrez une page du site. |
| Le champ de requête est rouge | Le sélecteur, l'expression ou le motif contient une erreur : lisez le message sous le champ. |
| `⚠ Occupé : …` | Une autre opération est en cours. Attendez qu'elle se termine ou cliquez sur `Interrompre`. |
| Beaucoup de lignes `⚠ HTTP 429` pendant une analyse | Le site limite les requêtes. Augmentez la pause dans les [Paramètres](#paramètres) et relancez l'analyse. |
