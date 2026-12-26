<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine.js + lightweight-charts v5 AI trading chart platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). The user writes Hinglish and expects polished UI/UX, live verification, tests/build, and a commit+push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` after every change.

Latest completed work (HEAD `7d42ee4`): quick range selection with explicit Range mode, desktop auto-reload on PWA updates, bot mascot above Auto control, and consistent AI input/placeholder font scaling. **Current task in progress (uncommitted, incomplete):** port the MT5 MQL5 `SMC_Visual_Engine` swing-level algorithm to the web chart and add a top **Levels** indicator button + x-popup with STH/STL/ITH/ITL/LTH/LTL mark/line toggles, auto-plotting loaded candles and preparing backend/AI reuse.
</overview>

<history>
1. **Origin-lock OHLC crosshair measure** (commit `abca224`)
   - Implemented long-press origin lock, OHLC snap, fixed HUD, endpoint drag.
2. **Trade/Entry-SL HUD attempt → canceled by user**
   - Added trade-style centered HUD, Entry/SL labels; user then asked to cancel it and use default price-range concept with only price labels and click-away removal.
3. **Simplified quick range selection** (commit `282f807`)
   - Removed HUD and trade styling; default `price_range` box + diagonal + markers + axis price labels; click outside/Esc removes; still had implicit gesture triggers.
4. **Restore calculated info chip** (commit `a48589a`)
   - Quick range renders default price_range chip above box once endpoint exists (`hideChip: !hasEndpoint`), price-axis labels remain.
5. **Separate crosshair mode from explicit Range mode** (commit `cfc09e7`)
   - Default cursor mode is pure crosshair/OHLC/pan/zoom; no mouse-drag/double-tap/long-press range boxes.
   - Header Range Measure toggle `[data-chart-range-tool-toggle]`, hint `[data-chart-range-hint]`; single drag creates range; click outside/Esc/toggle clears and exits; switch tools/timeframes disarms.
   - Fixed document pointerdown so clicking toggle while pinned toggles off correctly.
   - Verified desktop/mobile, 224 tests / 4056 assertions.
6. **Desktop “not working” root cause + PWA auto-reload** (commit `c1aedbf`)
   - Access log showed user’s desktop `/trader/chart` tab stayed open on old JS bundle without reload since before deploy.
   - Added `controllerchange` auto-reload in `resources/js/pwa/pwa-engine.js` (skips first install via `hadController`, guards duplicate reload); `applyUpdate()` now just posts SKIP_WAITING or reloads.
   - SW bumped 1.0.11; verified fresh desktop 1920/1366/admin chart + mobile explicit range mode.
7. **Bot mascot above Auto control** (commit `37f3056`)
   - CSS `.ai-mascot` default `right: 11px; bottom: 36px` (mobile `right: 13px; bottom: 36px`), centered above Auto wrapper with ~10.4px gap, verified before/after refresh mobile+desktop.
8. **AI input/placeholder font consistency** (commit `7d42ee4`)
   - Removed coarse-pointer `16px` override; placeholder inherits `font`, size, line-height, letter-spacing; input follows `calc(11px * --ai-scale)`.
   - Verified desktop default/small/large and mobile computed sizes; SW 1.0.13.
9. **Current task — Levels indicator from MQL5 SMC Visual Engine**
   - User pointed to `C:\Users\Administrator\AppData\Roaming\MetaQuotes\Terminal\1E3D7DB6C54F30DF3C421EC8F1FA475A\MQL5\Indicators\mijan` (contains `SMC_Visual_Engine.mq5`/`.ex5`; includes under `MQL5\Include\SMC_Engine\...`).
   - Read `SMC_Visual_Engine.mq5`, `Defines.mqh`, `Swings.mqh`, `SwingsRenderer.mqh`, `Structure.mqh`, `ChartGraphics.mqh`, `ControlHUD.mqh`.
   - Began port: created `resources/js/chart/indicators/swing-levels.js` with exact JS algorithm + canvas painter + settings metadata; integrated into `engine.js` and started `workspace.js`; no Blade/popup/backend/tests/build yet.
</history>

<work_done>
**Committed / pushed (HEAD `7d42ee4`):**
- Range measure explicit mode, PWA auto-reload, mascot placement, input font consistency; SW source currently `1.0.13`.
- Working tree clean before current Levels task.

**Current uncommitted work (Levels indicator, incomplete):**
- **Created** `resources/js/chart/indicators/swing-levels.js`:
  - `SWING_LEVEL_TYPES` metadata for STH/STL/ITH/ITL/LTH/LTL with MQL colors: STH `#f08080`, STL `#3cb371`, ITH `#1e90ff`, ITL `#ff7f50`, LTH `#dc143c`, LTL `#228b22`; ST marker `dot`, IT/LT marker `text`.
  - `DEFAULT_SWING_LEVEL_SETTINGS` (enabled true, every type mark+line true), `normalizeSwingLevelSettings`, `cloneSwingLevelSettings`, `computeSwingLevels(candles, maxBars=5000)`, `summarizeSwingLevels`, `paintSwingLevels`.
  - Algorithm mirrors MQL: last 5000 bars, raw fractal loop chronological `j=1..len-3`, strict H/L alternation (same-type replace higher high/lower low), mitigation first later high>=price / low<=price else latest candle time, ITH/ITL promotion step 2 strict extremes, LTH/LTL promotion among neighboring ITH/ITH or ITL/ITL stepping 2 with >= / <=.
  - Painter draws dotted lines from swing time→mitigation time, ST dots, IT/LT text labels with halo, clipped to pane; respects per-type mark/line + master enabled.
- **Modified** `resources/js/chart/drawings/engine.js`:
  - Import `paintSwingLevels` from `../indicators/swing-levels`.
  - Constructor fields `this.swingLevels = []`, `this.swingLevelSettings = null`.
  - `setSwingLevels(levels=[], settings=null)` method; clears these fields in `resetForInstrument()`.
  - In `paint()` before visible drawings: paint swing levels when enabled.
- **Modified** `resources/js/chart/workspace.js`:
  - Imports `DEFAULT_SWING_LEVEL_SETTINGS, SWING_LEVEL_TYPES, computeSwingLevels, normalizeSwingLevelSettings, summarizeSwingLevels` from `./indicators/swing-levels`.
  - Constants `LEVELS_STORAGE_KEY = 'mijan:chart:levels'`, `LEVELS_POPUP = 'chart-levels'`.
  - Constructor refs: `levelsToggleBtn`, `levelsEnabledEl`, `levelsMarkInputs`, `levelsLineInputs`, `levelsCountEls`, `levelsSummaryEl`, `levelsResetBtn`, `levelsState`, `swingLevels`.
  - Calls `this.initLevels()` after `this.initDrawingEngine()`.
  - Added methods: `initLevels`, `loadLevelsSettings`, `saveLevelsSettings`, `openLevelsPopup`, `updateLevelsState`, `syncLevelsPanel`, `syncLevelsSummary`, `applyLevelsToChart`, `refreshSwingLevels`.
  - Added `refreshSwingLevels()` calls after `applySeriesData()` in `loadInitial` success, in `loadInitial` catch, after `onCandlesChanged()` in `loadOlder`, and before `engine.onCandlesChanged()` at end of `mergeLiveCandles`.
  - **Failed edit:** the `loadNewer` refresh hook was not added (`No match found` for old_str). Must add `this.refreshSwingLevels();` after `this.engine?.onCandlesChanged();` in `loadNewer` success branch.
  - `destroy()` cleanup of `window.removeEventListener('popup-closed', this.onLevelsPopupClosed)` still not added.

**Not started yet for Levels task:**
- Blade header button + x-popup markup + CSS.
- Backend PHP `SwingLevelsService` + `/chart/data/levels` endpoint + tests.
- Optional AI context summary wiring.
- README / SW bump (next `1.0.14`) / build / live verification / commit+push.
- No temp QA users currently exist.
</work_done>

<technical_details>
**MQL5 source semantics (`Swings.mqh`):**
- `ENUM_SWING_TYPE`: STH=1, STL=2, ITH=3, ITL=4, LTH=5, LTL=6.
- Raw candidates use series-index loop `i=limit..2` (`limit=min(rates_total-2, InpMaxHistoryBars=5000)`); chronological equivalent `j=1..len-3`; high fractal: `(high[j]>high[j-1] && high[j]>=high[j+1]) || (high[j]>=high[j-1] && high[j]>high[j+1])`; low analogous.
- Alternation: consecutive highs replace if new >= old; consecutive lows replace if new <= old; else append.
- Mitigation: scan newer candles for high>=price (highs) or low<=price (lows); first touch sets `mitigation_time` + `broken=true`; otherwise `mitigation_time = latest candle time`.
- ITH/ITL: `i=2..total-3`, STH price > both `i±2`; STL price < both `i±2`.
- LTH/LTL: for ITH/ITL find previous/next index stepping 2 whose type is ITH/LTH (or ITL/LTL); promote if price >= both (high) / <= both (low). Uses in-place promotions.
- Renderer (`SwingsRenderer.mqh`): ST = dots `•` (LightCoral/MediumSeaGreen), IT = labels `ITH`/`ITL` (DodgerBlue/Coral), LT = labels `LTH`/`LTL` (Crimson/ForestGreen); dotted `STYLE_DOT` width 1 lines from swing time to mitigation time. EQH/EQL exists but user asked only STH/STL/ITH/ITL/LTH/LTL.
- ControlHUD existing toggles are grouped (`ST Dots`, `ST Lines`, `IT Tags`, `IT Lines`, `LT Tags`, `LT Lines`, all default false); user explicitly wants per-level/line toggles via new Levels popup, so planned granular Mark + Line switches per type, x-popup name `chart-levels`.

**Planned Levels UI/refs (workspace already expects these exact attributes):**
- Header fixed button `[data-chart-levels-toggle]` (recommended outside `[data-chart-toolbar-scroll]` before next arrow so always visible on mobile), text **Levels**, `aria-haspopup="dialog"`, `aria-controls="chart-levels-popup"`, `aria-expanded`, style `.chart-levels-toggle` + `.is-active`.
- x-popup `<x-popup name="chart-levels" :drawer="true" :mobile-sheet="true" size="sm" :title="false" :closable="false">` in chart page.
- Inputs/refs: `[data-chart-levels-enabled]` master switch, `[data-chart-levels-mark="STH"]`, `[data-chart-levels-line="STH"]` (same STL/ITH/ITL/LTH/LTL), count spans `[data-chart-levels-count="STH"]`, summary `[data-chart-levels-summary]`, reset `[data-chart-levels-reset]`, close via `$store.popup.close('chart-levels')`.
- Default settings currently all enabled/mark/line true; persisted localStorage `mijan:chart:levels`.
- `syncLevelsSummary` writes e.g. `N levels · M loaded candles` or `Levels hidden · ...`.
- Chart computes client-side with `computeSwingLevels(this.candles, 5000)` so all loaded candles (up to MAX_LOADED_CANDLES 4200) auto-plot and recompute on history/live updates; toggles update engine immediately.
- Future backend plan: `app/Services/Chart/SwingLevelsService.php` same exact algorithm returning `{type,time,price,mitigation_time,mitigationTime,broken,bar_index}`; `ChartDataController::levels` + route `GET /chart/data/levels` in `routes/web.php` chart/data auth group; for AI/research optionally call service in `AiChatService::formatContext` to append latest SMC swing levels summary. Note `ChartDataService::candles` caps limit via `config('market.candles.max_limit', 1500)` and accepts `(instrumentKey,timeframe,limit,before,user,ensureHistory,after)`; endpoint can cap accordingly while JS handles all loaded bars.
- Engine paint env fields available: `mapper`, `digits`, `dark`, `paneWidth`, `paneHeight`, `insetLeft`, `lastPrice`, `priceLabel`, `timeLabel`.
- Draw levels before drawings in engine layer so user drawings stay above.

**Environment / quirks:**
- Windows PowerShell 5.1; `php artisan view:clear` before/seq with tests; never `npm run dev` (public/hot causes SSL/mixed content). Build with `npm run build`; verify `public/hot` absent.
- Shared browser tools: `runPlaywrightCode` currently works with pageId `cf942b44-8675-41a4-a324-bd6644f1840c` using fresh contexts via `page.context().browser()`; `openBrowserPage` returns a different pageId that `runPlaywrightCode` rejected as not found. Admin credentials `admin` / `password` work for live read-only tests; avoid modifying admin data; create temporary QA trader via `php artisan tinker` factory and clean up after (`chart_drawings` delete + `forceDelete`).
- `page.screenshot` in fresh mobile context can corrupt layout/viewport; desktop screenshots okay. Playwright high-level mascot click can timeout due hover transform/animation; use `page.evaluate(() => document.querySelector('[data-ai-mascot]')?.click())` to open AI panel.
- PWA SW source `public/pwa-sw.js`; current `APP_VERSION = '1.0.13'`; SW install `skipWaiting`, activate deletes old caches + `clients.claim`; `pwa-engine.js` now auto-reloads on `controllerchange` when `hadController` true.
- PWA assets stale-while-revalidate; after deploy users may need reload but auto-reload handles future updates.
- Chart toolbar structure in `chart-page.blade.php`: `[data-chart-toolbar]` → prev button → `[data-chart-toolbar-scroll]` (instrument, timeframe, right `.ml-auto` group with OHLC, drawings, volume, range, settings, fullscreen) → next button. Header currently has range toggle/hint; no Levels button yet.
- `x-popup` popup store in `resources/js/app.js`: `Alpine.store('popup')` supports dynamic names `open/close/isOpen`; existing canvas settings popup pattern at chart-page lines ~590–733.
- `ChartPageTest` currently asserts `data-chart-levels...` absent? No, last tests assert `data-chart-range-tool-toggle`, `aria-label="Range measure mode"`, `data-chart-range-hint`, and `assertDontSee('data-chart-measure-hud')`. Will need new assertions for Levels button/popup inputs.
- Last test counts: full suite 224 passed/4056 assertions before current task; ChartPageTest 7 passed/155 assertions.
</technical_details>

<important_files>
- `resources/js/chart/indicators/swing-levels.js` — new uncommitted file; exact JS swing algorithm, metadata/colors, settings normalize/defaults/summary, canvas painter. Central for Levels chart plotting.
- `resources/js/chart/drawings/engine.js` — imports/paints swing levels via `setSwingLevels` in overlay layer; already modified uncommitted.
- `resources/js/chart/workspace.js` — Levels state/refs/init/open popup/toggle handlers/auto-refresh hooks; already modified uncommitted; missing `loadNewer` refresh hook and destroy listener cleanup.
- `resources/views/livewire/common/chart/chart-page.blade.php` — needs Levels button in toolbar and x-popup markup matching workspace data attrs.
- `resources/css/chart.css` — needs `.chart-levels-toggle` active styling and popup row/toggle layout CSS if desired.
- `app/Services/Chart/SwingLevelsService.php` — not created yet; planned canonical PHP port for AI/research.
- `app/Http/Controllers/Chart/ChartDataController.php` + `routes/web.php` — planned `/chart/data/levels` endpoint.
- `app/Services/Ai/AiChatService.php` — `formatContext(array $context, array $candles)` at ~line 590; optional place to pass levels to AI snapshot.
- `tests/Feature/Chart/ChartPageTest.php` — markup assertions; add Levels button/popup assertions.
- `C:\Users\Administrator\AppData\Roaming\MetaQuotes\Terminal\1E3D7DB6C54F30DF3C421EC8F1FA475A\MQL5\Include\SMC_Engine\Core\Swings.mqh` — reference algorithm; `Renderers\SwingsRenderer.mqh` — reference visuals/colors; `UI\ControlHUD.mqh` — original toggle semantics.
- `public/pwa-sw.js`, `README.md` — update docs and bump `APP_VERSION` (likely `1.0.14`) for current task.
</important_files>

<next_steps>
1. Finish `workspace.js`: add missing `refreshSwingLevels()` after `this.engine?.onCandlesChanged();` in `loadNewer`; add `window.removeEventListener('popup-closed', this.onLevelsPopupClosed)` in `destroy()`; verify no accidental issues from failed edit.
2. Add Blade Levels UI:
   - Fixed header button `[data-chart-levels-toggle]` labeled `Levels` with icon/layers, active style, `aria-controls="chart-levels-popup"`.
   - x-popup `chart-levels` with master switch (`data-chart-levels-enabled`), summary (`data-chart-levels-summary`), grouped rows Short-Term (STH/STL), Intermediate-Term (ITH/ITL), Long-Term (LTH/LTL), each row showing color dot, code/name, count `[data-chart-levels-count]`, Mark switch `[data-chart-levels-mark]`, Line switch `[data-chart-levels-line]`; footer Reset `[data-chart-levels-reset]` + Done closing popup.
   - Add CSS for active Levels button + clean row/switch layout in `chart.css`; mirror existing canvas settings visual language.
3. Build backend: create `SwingLevelsService` exact parity algorithm; controller `levels` method + route; add focused PHP unit/service test with synthetic candle fixture covering STH/STL/ITH/ITL/LTH/LTL promotion & mitigation; optionally verify parity with JS via live chart endpoint. Optionally add levels summary to `AiChatService::formatContext`.
4. Update ChartPageTest for Levels markup; update README; bump `public/pwa-sw.js` version to `1.0.14`.
5. Build `npm run build`, `php artisan view:clear` (sequential), verify no `public/hot`; run full `php artisan test` + Pint.
6. Live verify with temporary QA trader (cleanup after):
   - Levels button visible top mobile/desktop; popup opens; defaults plot on all loaded candles automatically; per-type mark/line toggles update immediately; master off hides; reset restores; state persists reload.
   - Pan/zoom/history load/live candle refresh keeps levels aligned; ST dots, IT/LT labels, dotted lines/colors/positions; no console errors; parity counts/points vs server endpoint/service.
   - Ensure existing range mode/crosshair/drawing tools/AI mascot/input unaffected.
7. Commit and push with trailer.
</next_steps>