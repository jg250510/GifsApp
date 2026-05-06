# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

This is an Angular 16 CLI project. The dev server runs on port 4200 by default.

```bash
npm start              # ng serve — dev server at http://localhost:4200
npm run build          # production build → dist/gifs-app
npm run watch          # incremental dev build
npm test               # run Karma + Jasmine unit tests (none currently exist)
npm run build:github   # build with relative base href and copy dist/ → docs/ for GitHub Pages hosting
```

`npm run build:github` chains `delete:docs` (uses `del`) and `copy:dist` (uses `copyfiles`); neither package is declared in `package.json`. They must be installed globally or the script must be updated before running.

To run a single test once specs exist, use the standard Angular CLI flag: `ng test --include='**/path/to/file.spec.ts'`.

TypeScript is configured strict (`strict: true`, `strictTemplates: true`, `noPropertyAccessFromIndexSignature: true`). Do not relax these flags casually.

## Architecture

Single-page Giphy search app. There is no router — `app.component.html` directly composes the sidebar and the home page side-by-side.

```
src/app/
├── app.module.ts          # imports BrowserModule, HttpClientModule, GifsModule, SharedModule
├── gifs/                  # feature module (selector prefix: gifs-)
│   ├── gifs.module.ts
│   ├── pages/home-page/
│   ├── components/        # search-box, card, card-list (note folder typo below)
│   ├── services/gifs.service.ts
│   └── interfaces/gifs.interfaces.ts
└── shared/                # shared module (selector prefix: shared-)
    ├── shared.module.ts
    └── components/        # sidebar, lazy-image
```

Two NgModules — `GifsModule` and `SharedModule` — are imported by `AppModule`. `GifsModule` imports `SharedModule` to use `LazyImageComponent`. `SharedModule.SidebarComponent` reaches across the boundary by injecting `GifsService` directly. This is intentional but worth knowing: the sidebar reads `tagHistory` and triggers searches through the same singleton service the gifs feature uses.

### State management — single service, no store

`GifsService` (`providedIn: 'root'`) is the single source of truth:

- `gifList: Gif[]` — current search results, mutated in place when `searchTag()` resolves
- `_tagHistory: string[]` — most-recent-first, capped at 10, persisted to `localStorage` under key `history`
- On construction it calls `loadLocalStorage()` then auto-runs `searchTag(_tagHistory[0])` so the page hydrates with the last query

Components read state via getters (`HomePageComponent.gifs`, `SidebarComponent.tags`) — not via observables. Mutations go through `GifsService.searchTag()` only. There is no NgRx, no Subject/BehaviorSubject, and no change-detection strategy override; updates rely on default zone-based change detection.

### Giphy API

Endpoint: `https://api.giphy.com/v1/gifs/search`. The API key is currently **hardcoded** in `gifs.service.ts` as `apiKey`. Treat any change to that value as a credentials change and route it through environment files (`src/environments/`) rather than committing a new literal — Angular CLI's `fileReplacements` is the standard pattern but is not yet wired up in `angular.json`.

### Styling and assets

Bootstrap 5.3 and Animate.css are loaded from CDNs in `src/index.html`; they are **not** npm dependencies. Templates rely heavily on Bootstrap utility classes (`d-flex`, `card`, `list-group`, `col-md-3`). Global CSS lives in `src/styles.css` (sidebar height/width only). Per-component CSS files exist but are mostly empty.

### Known structural quirks

- `src/app/gifs/components/card-list.component.ts/` — the **directory name has `.ts`** in it, the file is `card-list.component.ts.component.ts`, and the class is `CardListComponentTsComponent`. This is a generation typo, not a convention. When adding components, generate them with `ng generate component gifs/components/<name>` so you get the normal layout (`<name>/<name>.component.ts`).
- Selector prefixes are split per module: `gifs-*` and `shared-*`. The Angular CLI `prefix` in `angular.json` is `app`, but no component actually uses it — follow the per-module convention instead.
- `app.component.html` contains a stray `>` in `<shared-sidebar>>`; harmless but worth fixing if you touch the file.

## Conventions

- Module-based Angular (no standalone components). When adding a feature, declare it in the appropriate `*.module.ts` and export it if used outside the module.
- TypeScript single quotes (`.editorconfig` enforces `quote_type = single` for `.ts`).
- 2-space indentation, LF line endings, final newline.
- Inline templates are used for small components (e.g. `SearchBoxComponent`); larger components use `templateUrl`. Either is fine.
- Components that require an `@Input()` validate it in `ngOnInit` by throwing (see `CardComponent`, `LazyImageComponent`). Follow that pattern instead of silently no-oping.

## Deployment

Production hosting is GitHub Pages from the `docs/` folder. The committed `docs/` directory contains a previous build output; regenerate it with `npm run build:github` before pushing release changes. Do not hand-edit files inside `docs/`.
