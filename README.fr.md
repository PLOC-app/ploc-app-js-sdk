# PLOC SDK

🌐 [English](README.md) | **Français**

[![CI](https://github.com/PLOC-app/ploc-app-js-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/PLOC-app/ploc-app-js-sdk/actions/workflows/ci.yml)
[![Licence : MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

[PLOC](https://www.ploc.co) est une application de gestion de cave à vins. Depuis la version 7.0, elle exécute des
**scripts** et des **mini-apps** écrits en JavaScript, et leur fournit un objet `sdk` pour lire et modifier la cave et
piloter l'application.

Ce dépôt est la **référence** publique de ce SDK : son code source, ses déclarations TypeScript et le catalogue de son
API. Ce n'est pas un paquet : l'application **injecte le SDK pour vous**, il n'y a donc rien à installer, à importer ni à
intégrer. Venez y découvrir ce que `sdk` sait faire, puis écrivez votre code pour PLOC.

**Sommaire :** [Script ou mini-app ?](#script-ou-mini-app-) · [Votre premier script](#votre-premier-script) ·
[Votre première mini-app](#votre-première-mini-app) · [Exemples](#exemples) · [Bon à savoir](#bon-à-savoir) ·
[Référence](#référence) · [Éditeurs de code](#éditeurs-de-code) · [En dehors de PLOC](#en-dehors-de-ploc) ·
[Compatibilité](#compatibilité) · [Contribuer](#contribuer)

## Script ou mini-app ?

| | Script | Mini-app |
|---|---|---|
| Ce que c'est | Du JavaScript exécuté par l'application | Une page web que PLOC ouvre dans son propre écran |
| Idéal pour | Un résultat, un export, une automatisation, une action ponctuelle | Quelque chose à regarder et à manipuler : listes, filtres, graphiques, jeu |
| Affichage | La valeur renvoyée, plus `sdk.dialog` et `sdk.ui` | Sa propre page HTML |
| Où il se trouve | Dans l'éditeur de scripts de PLOC | Sur n'importe quel hébergement HTTPS, ajouté à PLOC par son adresse |

Les deux utilisent le même `sdk`. Vous pouvez aussi les faire écrire par un assistant IA avec le
[skill PLOC](https://github.com/PLOC-app/ploc-skills).

## Votre premier script

Collez ceci dans l'éditeur de scripts de PLOC et exécutez-le :

```js
const info = await sdk.cellar.getInfo();
const wines = await sdk.cellar.wine.find("Margaux");

await sdk.dialog.toast(`${wines.count} vin(s) sur ${info.counts.wines}`);
return wines.map(w => w.name).toArray();
```

- `sdk` est déjà là : ne le déclarez pas (`const sdk = ...`), et ne déclarez pas `auth` non plus. Ces deux noms sont pris
  et le script ne s'exécuterait pas.
- L'application exécute le script comme le corps d'une fonction asynchrone : `await` et `return` fonctionnent au premier
  niveau, `import` et `require` non.
- Ce que le script renvoie est son résultat. Renvoyez des données simples (textes, nombres, tableaux, objets simples),
  d'où le `.toArray()`.

## Votre première mini-app

Une mini-app est une page HTML. Celle-ci liste les vins en stock et ouvre celui que vous touchez. Enregistrez-la sous le
nom `index.html` :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<!-- Lus par PLOC : le nom et l'icône de la mini-app. -->
<meta name="ploc:name" content="Mes vins">
<meta name="ploc:icon" content="bottle">
<!-- Lus par la galerie communautaire : utiles seulement pour y publier. -->
<meta name="description" content="Liste les vins en stock et ouvre celui que vous touchez.">
<meta name="author" content="your-github-username">
<meta name="ploc:version" content="1.0.0">
<meta name="ploc:category" content="cellar">
<meta name="ploc:permissions" content="read">
<title>Mes vins</title>
<style>
    :root { color-scheme: light dark; --bg: #f5f0eb; --card: #fff; --text: #2c2c2c; --accent: #7b2d42; }
    @media (prefers-color-scheme: dark) {
        :root { --bg: #1c1a1b; --card: #2a2627; --text: #f1ecea; --accent: #d0657f; }
    }
    * { box-sizing: border-box; }
    body { font-family: -apple-system, system-ui, Arial, sans-serif; margin: 0; padding: 20px; padding-bottom: calc(20px + env(safe-area-inset-bottom)); background: var(--bg); color: var(--text); }
    h1 { color: var(--accent); margin: 0 0 16px; font-size: 1.4rem; }
    button { display: block; width: 100%; min-height: 44px; margin-top: 8px; padding: 12px 16px; border: 0; border-radius: 12px; background: var(--card); color: var(--text); font: inherit; text-align: left; }
</style>
</head>
<body>
<h1>Mes vins</h1>
<div id="summary">Chargement...</div>
<div id="list"></div>

<script>
(() => {
    const summary = document.getElementById("summary");
    const list = document.getElementById("list");

    async function init() {
        if (typeof sdk === "undefined") {
            summary.textContent = "Ouvrez cette mini-app depuis PLOC.";
            return;
        }
        try {
            const wines = await sdk.cellar.wine.getAll();
            const stock = wines.filter(w => (w.bottles ?? 0) > 0).toArray();

            summary.textContent = stock.length ? `${stock.length} vin(s) en stock` : "Aucun vin en stock : ajoutez-en un dans PLOC.";

            for (const wine of stock.slice(0, 20)) {
                const button = document.createElement("button");
                button.textContent = wine.name;
                button.addEventListener("click", () => sdk.ui.openWine(wine.id));
                list.append(button);
            }
        } catch (error) {
            if (error.code === "PERMISSION_DENIED") return sdk.ui.closeWindow();
            summary.textContent = "Une erreur est survenue : " + error.message;
        }
    }

    init();
})();
</script>
</body>
</html>
```

Ensuite :

1. Placez la page sur un hébergement statique en HTTPS (GitHub Pages, par exemple). Elle est publique : n'y mettez ni
   secret ni donnée privée.
2. Dans PLOC, connecté à votre compte PLOC, ouvrez le menu, allez dans **Services > Mini-apps**, touchez
   **Ajouter une mini-app** et collez l'adresse de la page.
3. Ouvrez la mini-app. PLOC vous demande si elle peut lire votre cave ; l'accès en écriture est demandé séparément.

Les règles à suivre :

- **Nom et icône** : `ploc:name` (40 caractères maximum) et `ploc:icon`, à choisir parmi
  [ces icônes](https://github.com/PLOC-app/ploc-miniapps/tree/main/site/icons) (`puzzle` si aucune ne convient).
- **Noms réservés** : PLOC injecte `sdk.js` dans la page. Ne le chargez donc jamais vous-même, et ne déclarez jamais
  `sdk`, `auth` ou un nom du SDK (`Wine`, `Order`, `Rack`...) au premier niveau : la page ne se chargerait pas. Placez
  chaque script dans une IIFE, comme ci-dessus, ou utilisez `<script type="module">`.
- **Accès refusé** : l'appel lève une erreur dont le `code` est `"PERMISSION_DENIED"`. Fermez la mini-app, ne redemandez
  jamais en boucle. Faites la première lecture seule, avant tout `Promise.all` : chaque appel en attente redemanderait
  l'accès.
- **Modifications de la cave** : demandez d'abord confirmation avec `sdk.dialog.confirm`, en disant ce qui va changer, et
  déclarez `ploc:permissions` à `write`.
- **Les données de la cave** sont affichées avec `textContent`, jamais avec `innerHTML`.
- **Interface** : pensée d'abord pour le mobile, thèmes clair et sombre, zones tactiles d'au moins 44 px, listes
  limitées, et un message clair pendant le chargement, quand il n'y a rien à afficher, en cas d'erreur et quand `sdk` est
  absent (navigateur ordinaire). Indiquez la langue de la page dans `<html lang>`.

Pour aller plus loin, partez du [`TEMPLATE.html`](https://github.com/PLOC-app/ploc-miniapps/blob/main/TEMPLATE.html) de la
galerie communautaire. Pour y publier votre mini-app, suivez son
[guide de contribution](https://github.com/PLOC-app/ploc-miniapps/blob/main/CONTRIBUTING.md) (en anglais), qui contient
toutes les règles.

## Exemples

Chaque exemple est un script complet : collez-le dans l'éditeur de scripts. Les mêmes appels fonctionnent dans une
mini-app : placez-les dans une fonction `async`, comme `init()` ci-dessus, et affichez le résultat dans la page au lieu
de le renvoyer.

### Lister les vins en stock, du millésime le plus récent au plus ancien

Lit la cave. `filter`, `sortBy` et `map` sont des méthodes de `Collection`.

```js
const wines = await sdk.cellar.wine.getAll();

return wines
    .filter(w => (w.bottles ?? 0) > 0)
    .sortBy("vintage", "desc")
    .map(w => `${w.name}${w.vintage ? " " + w.vintage : ""} : ${w.bottles} bouteille(s)`)
    .toArray();
```

### Chercher, laisser choisir, ouvrir le vin

Lit la cave, puis utilise les boîtes de dialogue et les écrans de l'application. `prompt` et `pick` renvoient `null`
quand l'utilisateur annule.

```js
const text = await sdk.dialog.prompt("Quel vin ?");
if (!text) return "Annulé";

const wines = await sdk.cellar.wine.find(text);
if (wines.isEmpty) return "Aucun vin trouvé";

const choice = await sdk.dialog.pick({
    title: "Ouvrir un vin",
    items: wines.map(w => ({ id: w.id, text: w.name })).toArray(),
});
if (!choice) return "Annulé";

await sdk.ui.openWine(choice.id);
return choice.text;
```

### Créer un fichier et le partager

Lit la cave, crée un fichier et ouvre la feuille de partage. `writeText` renvoie `{ path, size }`, ou `null` si le
fichier n'a pas pu être créé. Pour un export complet de la cave, voyez `sdk.csv.createFiles()` et `sdk.pdf.createFile()`.

```js
const wines = await sdk.cellar.wine.getAll();
const cell = value => `"${String(value ?? "").replace(/"/g, '""')}"`;
const lines = wines.map(w => [w.name, w.vintage, w.bottles ?? 0].map(cell).join(";")).toArray();

const file = await sdk.files.writeText("vins.csv", ["nom;millesime;bouteilles", ...lines].join("\n"));
if (!file) return "Impossible de créer le fichier";

await sdk.ui.shareFiles(file.path);
return `${wines.count} vins exportés`;
```

### Retenir une valeur d'une exécution à l'autre

`sdk.storage` conserve des valeurs JSON associées à une clé. Le second argument de `get` est la valeur renvoyée quand la
clé n'existe pas.

```js
const runs = (await sdk.storage.get("mon-script.executions", 0)) + 1;
await sdk.storage.set("mon-script.executions", runs);

return `Exécution n° ${runs}`;
```

### Modifier un vin

**Cet exemple modifie la cave.** Rien ne change avant `save()`. Demandez d'abord confirmation, en disant ce qui va
changer. PLOC demande lui-même l'accès en écriture à l'utilisateur quand c'est nécessaire : s'il n'est pas accordé,
`save()` lève une erreur dont le `code` est `"PERMISSION_DENIED"` et rien n'est enregistré.

```js
const wine = await sdk.cellar.wine.findFirst("Margaux");
if (!wine) return "Aucun vin trouvé";

const ok = await sdk.dialog.confirm({
    title: "Favori",
    message: `Ajouter « ${wine.name} » aux favoris ?`,
    okLabel: "Ajouter",
});
if (!ok) return "Annulé";

wine.isFavorite = true;
try {
    await wine.save();
} catch (error) {
    if (error.code === "PERMISSION_DENIED") return "PLOC n'a pas autorisé la modification : rien n'a été enregistré";
    throw error;
}

return `${wine.name} fait maintenant partie des favoris`;
```

Pour aller plus loin : chaque entrée du [catalogue](catalog/catalog.json) contient un exemple, et les galeries
[ploc-scripts](https://github.com/PLOC-app/ploc-scripts/tree/main/scripts) et
[ploc-miniapps](https://github.com/PLOC-app/ploc-miniapps/tree/main/miniapps) proposent des scripts et des mini-apps
complets.

## Bon à savoir

- **Tout est asynchrone.** Mettez `await` devant chaque appel à `sdk`.
- **Les listes sont des `Collection`** : des tableaux avec des raccourcis en plus, comme `.count`, `.isEmpty`, `.first`,
  `.last`, `.filterBy()`, `.sortBy()` et `.toArray()`. `map`, `filter` et `slice` renvoient aussi une `Collection`.
- **`find` attend un texte.** Pour `wine`, `rack` et `tastingNotes`, la recherche fonctionne comme le champ de recherche
  de l'application ; pour les autres modèles, elle porte sur le nom. Pour tout autre critère, appelez `getAll()` et
  filtrez en JavaScript. `findFirst` renvoie le premier résultat ou `null`.
- **Vérifiez les `null` et interceptez les erreurs.** `get` renvoie `null` quand rien n'est trouvé, et les méthodes qui
  produisent un fichier ou une réponse réseau peuvent aussi renvoyer `null`. Les autres échecs lèvent une erreur avec un
  `code` (`INVALID_PARAMS`, `TIMEOUT`, `PERMISSION_DENIED`...) et un `message`.
- **Les modifications ne sont enregistrées qu'à l'appel de `await model.save()`.** `await model.delete()` supprime.
- **Les autorisations sont contrôlées par l'application**, pas par `sdk.js`. `await sdk.app.getPermissions()` renvoie les
  accès `{ read, write }` accordés jusqu'ici.
- **`sdk.storage` est partagé** par tous les scripts et toutes les mini-apps : préfixez vos clés avec le nom du vôtre
  (`"mon-script.executions"`).

## Référence

| Quoi | Où |
|---|---|
| Catalogue de l'API : chaque méthode avec sa description, ses paramètres et un exemple prêt à coller | [`catalog/catalog.json`](catalog/catalog.json) |
| Déclarations TypeScript : signatures exactes, champs des modèles, types de retour | [`types/sdk.d.ts`](types/sdk.d.ts) |
| Code source du SDK, tel qu'injecté par l'application | [`sdk.js`](sdk.js) |
| Changements d'une version à l'autre (en anglais) | [`CHANGELOG.md`](CHANGELOG.md) |

Les services :

`sdk.ui` · `sdk.cellar` · `sdk.network` · `sdk.dialog` · `sdk.haptics` · `sdk.clipboard` · `sdk.backup` · `sdk.ploud` ·
`sdk.observintoire` · `sdk.csv` · `sdk.pdf` · `sdk.files` · `sdk.translations` · `sdk.miniApps` · `sdk.account` ·
`sdk.app` · `sdk.storage`

`sdk.cellar` expose un accès par modèle (`wine`, `rack`, `order`, `tastingNotes`, `document`, `country`, `region`,
`appellation`, `grape`, `classification`, `color`, `bottleFormat`, `vendor`, `owner`, `parameter`), chacun avec `get`,
`getAll`, `find` et `findFirst`, ainsi que `sdk.cellar.getInfo()` pour les totaux.

Les clés du catalogue suivent le code : `ui.openWine` pour `sdk.ui.openWine()`, `cellar.wine.getAll` pour
`sdk.cellar.wine.getAll()`, et `Wine#save` pour une méthode d'une instance de modèle (`Model#save` et `Model#delete` sont
communes aux modèles). Les exemples sont écrits pour des scripts : dans une mini-app, retirez le `return` final.

## Éditeurs de code

Pour l'autocomplétion et la vérification des types, copiez ou clonez le dossier [`types/`](types) et référencez
`sdk-scripts.d.ts` en haut de votre fichier. Il déclare la variable globale `sdk` et inclut `sdk.d.ts` :

```js
// @ts-check
/// <reference path="path/to/types/sdk-scripts.d.ts" />
```

- Dans un script, le vérificateur signale les `await` et `return` de premier niveau (TS1375, TS1108) : il ne peut pas
  savoir que l'application place le script dans une fonction asynchrone. Ces deux erreurs sont normales.
- `sdk.js` remplace le `Document` du navigateur par le modèle `Document` de PLOC, et les déclarations font de même.
  Vérifiez les scripts avec `"lib": ["ES2022"]`, sans `"dom"`. Une mini-app a besoin de `"dom"` : ajoutez
  `"skipLibCheck": true` pour faire taire le conflit.

## En dehors de PLOC

Ouverte dans un navigateur ordinaire, votre mini-app n'a pas de `sdk` : affichez un message ou des données de
démonstration. Cela suffit pour travailler la mise en page ; les vraies données nécessitent PLOC.

Pour des tests, une page à vous qui charge [`sdk.js`](sdk.js) peut créer l'instance elle-même :

```js
globalThis.sdk = new SDK(new Authorization());
```

Sans l'application, le SDK utilise une passerelle fictive : `sdk.isMock` vaut `true` et tout appel qui a besoin de
l'application est rejeté. `Collection` et les classes des modèles fonctionnent toujours. Ne faites jamais cela dans une
mini-app que vous ajoutez à PLOC.

## Compatibilité

Le SDK est livré avec l'application : l'API disponible dépend donc de la version de l'application.

| SDK | `SDK.versionCode` | Application PLOC |
|---|---|---|
| 1.0.0 | 1 | 7.0 et versions ultérieures |

À l'exécution : `SDK.version`, `SDK.versionCode` et `await sdk.app.getInfo()` (nom de l'application, version, build,
plateforme, langue, version du système et paramètres régionaux).

Ce dépôt peut être en avance sur l'application installée sur votre appareil : voyez la section *Unreleased* du
[CHANGELOG](CHANGELOG.md).

## Dépôts associés

| Dépôt | Contenu |
|---|---|
| [ploc-scripts](https://github.com/PLOC-app/ploc-scripts) | Scripts partagés par la communauté : une galerie pour les exécuter, et comment proposer les vôtres |
| [ploc-miniapps](https://github.com/PLOC-app/ploc-miniapps) | Mini-apps partagées par la communauté : une galerie pour les installer, et comment proposer les vôtres |
| [ploc-skills](https://github.com/PLOC-app/ploc-skills) | Un skill qui aide un assistant IA à écrire des scripts et des mini-apps avec ce SDK |

## Communauté

Des questions, des idées, des scripts ou des mini-apps à partager : rejoignez les
[communautés PLOC](https://www.ploc.co/community/).

## Contribuer

Les issues et les pull requests sont les bienvenues : un bug, un type faux ou manquant, une description peu claire, un
meilleur exemple.

- `sdk.js` est une copie du code injecté par l'application : les changements d'API se font donc d'abord dans
  l'application. Pour ceux-là, ouvrez une issue.
- Les descriptions et les exemples se trouvent dans [`catalog/sdk-catalog.js`](catalog/sdk-catalog.js).
  `catalog/catalog.json` est généré à partir de ce fichier : ne le modifiez pas à la main.
- Avant d'ouvrir une pull request, lancez `npm ci && npm run check` (Node 20 ou plus récent). Cette commande régénère
  `catalog/catalog.json`, puis vérifie que le catalogue et `types/` correspondent à `sdk.js` et que les types de chaque
  exemple sont corrects. Commitez le fichier régénéré.

Signalez les vulnérabilités comme indiqué dans [SECURITY.md](SECURITY.md) (en anglais), pas dans une issue publique.

## Licence

[MIT](LICENSE)
