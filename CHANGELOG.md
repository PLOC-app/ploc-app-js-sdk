# Changelog

All notable changes to the PLOC SDK are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `sdk.ploud.lock()`, `unlock()` and `isLocked()` lock the synchronization with Ploud during a batch of changes. The lock is released when the script ends, when the mini app is closed or reloaded, and after 2 minutes.
- `sdk.observintoire.open(query)` opens the Observintoire view with a search.
- `sdk.observintoire.startScan(fileOrUrl)` starts a label scan with the camera, an image URL or a script file (iOS only for now).
- `Collection#find` also accepts a function, like `Array#find`.
- `sdk.ui.openDevCommunity()` opens the developer community forum.
- `Wine#getRacks()`, `Wine#getTastingNotes()` and `Wine#getOrders()` return the racks, tasting notes and orders of a wine (each a `Collection`). They use `find({ wineId })` and throw `INVALID_PARAMS` if the wine has no id.

### Changed
- **BREAKING** `Collection` now extends `Array`: index access, `length`, `reduce`, `slice`, `some`... work, `Array.isArray` is `true` and `JSON.stringify` gives an array. As on any array, `sort`, `reverse`, `splice` and writing `length` change the list, and `concat` flattens it. The internal `_items` is gone.
- **BREAKING** The model lists (`Wine#orders`, `documents`, `rackItems`, `tastingNotes`, `TastingNotes#documents`, `Rack#rackItems`, `intervals`) are Collections: `map`, `filter` and `slice` on them return a Collection, and `find(prop, value)` is available. An array you assign yourself stays a plain array.
- `sdk.pdf.createFile` and `sdk.dialog.pick`/`pickMany` now accept a Collection like an array. Before, `createFile(collection)` printed every wine.
- `sdk.cellar.wine.find`, `sdk.cellar.tastingNotes.find` and `sdk.cellar.rack.find` take a search `query` (a string, or `{ query }`) instead of a `name`, and match like the app's search field. `tastingNotes.find` and `rack.find` also accept `{ wineId }`, alone or with `query`, to restrict to one wine.

## [1.0.0] - 2026-11-21

Requires PLOC 7.0 or later.

### Added
- First public release of the SDK reference: `sdk.js`, TypeScript declarations (`types/`) and the machine-readable API catalog (`catalog/catalog.json`).
- Services: `ui`, `cellar` (one repository per model), `network`, `dialog`, `haptics`, `clipboard`, `backup`, `ploud`, `csv`, `pdf`, `files`, `translations`, `miniApps`, `account`, `app`, `storage`.
- Models: `Wine`, `Rack`, `RackItem`, `Order`, `TastingNotes`, `Document`, `Country`, `Region`, `Appellation`, `Grape`, `Classification`, `Color`, `BottleFormat`, `Vendor`, `Owner`, `Parameter`, and the `Collection` result type.

[Unreleased]: https://github.com/PLOC-app/ploc-app-js-sdk/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/PLOC-app/ploc-app-js-sdk/releases/tag/v1.0.0
