# PLOC SDK

🌐 **English** | [Français](README.fr.md)

[![CI](https://github.com/PLOC-app/ploc-app-js-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/PLOC-app/ploc-app-js-sdk/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[PLOC](https://www.ploc.co) is a wine cellar management app. From version 7.0, it runs **scripts** and **mini apps**
written in JavaScript, and gives them an `sdk` object to read and change the cellar and to drive the app.

This repository is the public **reference** of that SDK: its source, its TypeScript declarations and its API catalog.
It is not a package: the app **injects the SDK for you**, so there is nothing to install, import or bundle. Come here
to learn what `sdk` can do, then write your code for PLOC.

**Contents:** [Script or mini app?](#script-or-mini-app) · [Your first script](#your-first-script) ·
[Your first mini app](#your-first-mini-app) · [Examples](#examples) · [Good to know](#good-to-know) ·
[Reference](#reference) · [Editor support](#editor-support) · [Outside PLOC](#outside-ploc) ·
[Compatibility](#compatibility) · [Contributing](#contributing)

## Script or mini app?

| | Script | Mini app |
|---|---|---|
| What it is | Plain JavaScript run by the app | A web page that PLOC opens in its own screen |
| Good for | A result, an export, an automation, a one-off action | Something to look at and interact with: lists, filters, charts, a game |
| Output | The value it returns, plus `sdk.dialog` and `sdk.ui` | Its own HTML page |
| Where it lives | In the PLOC script editor | On any HTTPS host, added to PLOC by its address |

Both use the same `sdk`. You can also let an AI assistant write them for you with the
[PLOC skill](https://github.com/PLOC-app/ploc-skills).

## Your first script

Paste this into the PLOC script editor and run it:

```js
const info = await sdk.cellar.getInfo();
const wines = await sdk.cellar.wine.find("Margaux");

await sdk.dialog.toast(`${wines.count} wine(s) out of ${info.counts.wines}`);
return wines.map(w => w.name).toArray();
```

- `sdk` is already there: do not declare it (`const sdk = ...`), nor `auth`. Both names are taken and the script would
  not run.
- The app runs the script as the body of an async function: top-level `await` and `return` work, `import` and
  `require` do not.
- What the script returns is its result. Return plain data (strings, numbers, arrays, plain objects): hence
  `.toArray()`.

## Your first mini app

A mini app is one HTML page. This one lists the wines in stock and opens the one you tap. Save it as `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<!-- Read by PLOC: the name and icon of the mini app. -->
<meta name="ploc:name" content="My wines">
<meta name="ploc:icon" content="bottle">
<!-- Read by the community gallery: only needed to publish there. -->
<meta name="description" content="Lists the wines in stock and opens the one you tap.">
<meta name="author" content="your-github-username">
<meta name="ploc:version" content="1.0.0">
<meta name="ploc:category" content="cellar">
<meta name="ploc:permissions" content="read">
<title>My wines</title>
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
<h1>My wines</h1>
<div id="summary">Loading...</div>
<div id="list"></div>

<script>
(() => {
    const summary = document.getElementById("summary");
    const list = document.getElementById("list");

    async function init() {
        if (typeof sdk === "undefined") {
            summary.textContent = "Open this mini app from PLOC.";
            return;
        }
        try {
            const wines = await sdk.cellar.wine.getAll();
            const stock = wines.filter(w => (w.bottles ?? 0) > 0).toArray();

            summary.textContent = stock.length ? `${stock.length} wine(s) in stock` : "No wine in stock yet: add one in PLOC.";

            for (const wine of stock.slice(0, 20)) {
                const button = document.createElement("button");
                button.textContent = wine.name;
                button.addEventListener("click", () => sdk.ui.openWine(wine.id));
                list.append(button);
            }
        } catch (error) {
            if (error.code === "PERMISSION_DENIED") return sdk.ui.closeWindow();
            summary.textContent = "Something went wrong: " + error.message;
        }
    }

    init();
})();
</script>
</body>
</html>
```

Then:

1. Host the page on any static HTTPS host (GitHub Pages, for example). It is public: no secrets or private data in it.
2. In PLOC, signed in to your PLOC account, open the menu, go to **Services > Mini-apps**, tap
   **Ajouter une mini-app** (*add a mini app*) and paste the address of the page.
3. Open the mini app. PLOC asks you whether it may read your cellar; write access is asked separately.

The rules to follow:

- **Name and icon**: `ploc:name` (40 characters max) and `ploc:icon`, one of
  [these icons](https://github.com/PLOC-app/ploc-miniapps/tree/main/site/icons) (`puzzle` when nothing fits).
- **Reserved names**: PLOC injects `sdk.js` into the page, so never load it yourself, and never declare `sdk`, `auth` or
  a name of the SDK (`Wine`, `Order`, `Rack`...) at the top level: the page would not load. Wrap each script in an IIFE,
  as above, or use `<script type="module">`.
- **Refused access**: the call throws an error whose `code` is `"PERMISSION_DENIED"`. Close the mini app, never ask
  again in a loop. Make the first read alone, before any `Promise.all`: each pending call would ask again.
- **Changes to the cellar**: ask with `sdk.dialog.confirm` first, saying what will change, and declare
  `ploc:permissions` as `write`.
- **Cellar data** goes into the page with `textContent`, never `innerHTML`.
- **Interface**: mobile first, light and dark mode, touch targets of at least 44 px, limited lists, and a clear message
  while loading, when there is nothing to show, on error and when `sdk` is missing (regular browser). Set
  `<html lang>` to the language of the page.

To go further, start from the [`TEMPLATE.html`](https://github.com/PLOC-app/ploc-miniapps/blob/main/TEMPLATE.html) of
the community gallery. To publish your mini app there, follow its
[contribution guide](https://github.com/PLOC-app/ploc-miniapps/blob/main/CONTRIBUTING.md), which has the full rules.

## Examples

Each example is a complete script: paste it into the script editor. The same calls work in a mini app: put them in an
`async` function, as in `init()` above, and show the result in the page instead of returning it.

### List the wines in stock, most recent vintage first

Reads the cellar. `filter`, `sortBy` and `map` are `Collection` helpers.

```js
const wines = await sdk.cellar.wine.getAll();

return wines
    .filter(w => (w.bottles ?? 0) > 0)
    .sortBy("vintage", "desc")
    .map(w => `${w.name}${w.vintage ? " " + w.vintage : ""}: ${w.bottles} bottle(s)`)
    .toArray();
```

### Search, let the user choose, open the wine

Reads the cellar, then uses the app's own dialogs and screens. `prompt` and `pick` resolve `null` when the user
cancels.

```js
const text = await sdk.dialog.prompt("Which wine?");
if (!text) return "Cancelled";

const wines = await sdk.cellar.wine.find(text);
if (wines.isEmpty) return "No wine found";

const choice = await sdk.dialog.pick({
    title: "Open a wine",
    items: wines.map(w => ({ id: w.id, text: w.name })).toArray(),
});
if (!choice) return "Cancelled";

await sdk.ui.openWine(choice.id);
return choice.text;
```

### Write a file and share it

Reads the cellar, writes a file and opens the share sheet. `writeText` resolves `{ path, size }`, or `null` if the
file could not be written. For a full export of the cellar, see `sdk.csv.createFiles()` and `sdk.pdf.createFile()`.

```js
const wines = await sdk.cellar.wine.getAll();
const cell = value => `"${String(value ?? "").replace(/"/g, '""')}"`;
const lines = wines.map(w => [w.name, w.vintage, w.bottles ?? 0].map(cell).join(";")).toArray();

const file = await sdk.files.writeText("wines.csv", ["name;vintage;bottles", ...lines].join("\n"));
if (!file) return "Could not write the file";

await sdk.ui.shareFiles(file.path);
return `${wines.count} wines exported`;
```

### Remember a value between runs

`sdk.storage` keeps JSON values under a key. The second argument of `get` is the value returned when the key does not
exist.

```js
const runs = (await sdk.storage.get("my-script.runs", 0)) + 1;
await sdk.storage.set("my-script.runs", runs);

return `Run number ${runs}`;
```

### Change a wine

**This one writes to the cellar.** Nothing is changed until `save()`. Ask for confirmation first, and say what will
change. PLOC itself asks the user for write access when needed: if it is not granted, `save()` throws an error whose
`code` is `"PERMISSION_DENIED"` and nothing is saved.

```js
const wine = await sdk.cellar.wine.findFirst("Margaux");
if (!wine) return "No wine found";

const ok = await sdk.dialog.confirm({
    title: "Favorite",
    message: `Mark "${wine.name}" as a favorite?`,
    okLabel: "Mark",
});
if (!ok) return "Cancelled";

wine.isFavorite = true;
try {
    await wine.save();
} catch (error) {
    if (error.code === "PERMISSION_DENIED") return "PLOC did not allow the change: nothing was saved";
    throw error;
}

return `${wine.name} is now a favorite`;
```

More: every entry of the [catalog](catalog/catalog.json) has a snippet, and the
[ploc-scripts](https://github.com/PLOC-app/ploc-scripts/tree/main/scripts) and
[ploc-miniapps](https://github.com/PLOC-app/ploc-miniapps/tree/main/miniapps) galleries hold complete scripts and
mini apps.

## Good to know

- **Everything is asynchronous.** `await` every `sdk` call.
- **Lists are a `Collection`**: an array with extra helpers such as `.count`, `.isEmpty`, `.first`, `.last`,
  `.filterBy()`, `.sortBy()` and `.toArray()`. `map`, `filter` and `slice` return a `Collection` too.
- **`find` takes a text.** For `wine`, `rack` and `tastingNotes` it is matched like the app's search field; for the
  other models it is the name. For anything else, call `getAll()` and filter in JavaScript. `findFirst` returns the
  first match or `null`.
- **Check for `null` and catch errors.** `get` resolves `null` when nothing is found, and methods that produce a file
  or a network response can resolve `null` too. Other failures throw an error with a `code` (`INVALID_PARAMS`,
  `TIMEOUT`, `PERMISSION_DENIED`...) and a `message`.
- **Changes are not saved until you call `await model.save()`.** `await model.delete()` deletes.
- **Permissions are enforced by the app**, not by `sdk.js`. `await sdk.app.getPermissions()` returns the
  `{ read, write }` granted so far.
- **`sdk.storage` is shared** by all scripts and mini apps: prefix your keys with the name of yours
  (`"my-script.runs"`).

## Reference

| What | Where |
|---|---|
| API catalog: every method with a description, its parameters and a ready-to-paste snippet | [`catalog/catalog.json`](catalog/catalog.json) |
| TypeScript declarations: exact signatures, model fields, return types | [`types/sdk.d.ts`](types/sdk.d.ts) |
| SDK source, as injected by the app | [`sdk.js`](sdk.js) |
| What changed between versions | [`CHANGELOG.md`](CHANGELOG.md) |

The services:

`sdk.ui` · `sdk.cellar` · `sdk.network` · `sdk.dialog` · `sdk.haptics` · `sdk.clipboard` · `sdk.backup` · `sdk.ploud` ·
`sdk.observintoire` · `sdk.csv` · `sdk.pdf` · `sdk.files` · `sdk.translations` · `sdk.miniApps` · `sdk.account` ·
`sdk.app` · `sdk.storage`

`sdk.cellar` exposes one repository per model (`wine`, `rack`, `order`, `tastingNotes`, `document`, `country`,
`region`, `appellation`, `grape`, `classification`, `color`, `bottleFormat`, `vendor`, `owner`, `parameter`), each with
`get`, `getAll`, `find` and `findFirst`, plus `sdk.cellar.getInfo()` for the counts.

Catalog keys follow the code: `ui.openWine` for `sdk.ui.openWine()`, `cellar.wine.getAll` for
`sdk.cellar.wine.getAll()`, and `Wine#save` for a method of a model instance (`Model#save` and `Model#delete` are shared
by the models). The snippets are written for scripts: in a mini app, drop the final `return`.

## Editor support

For autocompletion and type checking, copy or clone the [`types/`](types) folder and reference
`sdk-scripts.d.ts` at the top of your file. It declares the global `sdk` and includes `sdk.d.ts`:

```js
// @ts-check
/// <reference path="path/to/types/sdk-scripts.d.ts" />
```

- In a script, the type checker reports the top-level `await` and `return` (TS1375, TS1108): it cannot know that the
  app wraps the script in an async function. These two errors are expected.
- `sdk.js` replaces the browser's `Document` with the PLOC `Document` model, and the declarations do the same. Check
  scripts with `"lib": ["ES2022"]`, without `"dom"`. A mini app needs `"dom"`: add `"skipLibCheck": true` to silence the
  conflict.

## Outside PLOC

Open in a regular browser, your mini app has no `sdk`: show a message or demo data. That is enough to work on the
layout; the real data needs PLOC.

For tests, a page of your own that loads [`sdk.js`](sdk.js) can create the instance itself:

```js
globalThis.sdk = new SDK(new Authorization());
```

Without the app, the SDK uses a mock gateway: `sdk.isMock` is `true` and every call that needs the app is rejected.
`Collection` and the model classes still work. Never do this in a mini app you add to PLOC.

## Compatibility

The SDK ships inside the app, so the available API depends on the app version.

| SDK | `SDK.versionCode` | PLOC app |
|---|---|---|
| 1.0.0 | 1 | 7.0 and later |

At runtime: `SDK.version`, `SDK.versionCode` and `await sdk.app.getInfo()` (app name, version, build, platform,
language, OS version and locale).

This repository can be ahead of the app installed on your device: see the *Unreleased* section of the
[CHANGELOG](CHANGELOG.md).

## Related repositories

| Repository | Content |
|---|---|
| [ploc-scripts](https://github.com/PLOC-app/ploc-scripts) | Scripts shared by the community: a gallery to run them, and how to submit yours |
| [ploc-miniapps](https://github.com/PLOC-app/ploc-miniapps) | Mini apps shared by the community: a gallery to install them, and how to submit yours |
| [ploc-skills](https://github.com/PLOC-app/ploc-skills) | A skill that helps an AI assistant write scripts and mini apps with this SDK |

## Community

Questions, ideas, scripts and mini apps to share: join the [PLOC communities](https://www.ploc.co/community/).

## Contributing

Issues and pull requests are welcome: a bug, a wrong or missing type, an unclear description, a better snippet.

- `sdk.js` is a snapshot of the runtime injected by the app, so API changes are made in the app first. For those, open
  an issue.
- Descriptions and snippets live in [`catalog/sdk-catalog.js`](catalog/sdk-catalog.js). `catalog/catalog.json` is
  generated from it: do not edit it by hand.
- Before opening a pull request, run `npm ci && npm run check` (Node 20 or later). It regenerates
  `catalog/catalog.json`, then verifies that the catalog and `types/` match `sdk.js` and that every snippet
  type-checks. Commit the regenerated file.

Report vulnerabilities as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

[MIT](LICENSE)
