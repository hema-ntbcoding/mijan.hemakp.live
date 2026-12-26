<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine.js + lightweight-charts v5 trading platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). The user writes Hinglish, expects polished premium UI/UX, live verification across desktop/mobile, tests/build, and a commit+push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` after each change.

The current task is auditing the Mijan AI bot (“Mijan AI / Trader Bot”) and granting it access to all practical chart features/tools — instrument/chart switching, timeframe switching, custom timeframe creation, Levels/FVG/Blocks indicator setup/filtering, Replay setup/start/control, and other viable workspace actions. Research is done, but no code for this task has been changed yet.
</overview>

<history>
1. **Admin permissions popup with special feature access** — completed earlier, commit `662822b`
   - `Permissions` column in Admin → Traders opens a drawer with toggle switches for all 10 market types + special chart features (`levels`, `fvg`, `blocks`, `replay`); persisted `users.feature_access`; backend APIs return 403 for disallowed features; chart UI hides restricted buttons/disables features.

2. **Trader dashboard quick chart access** — commits `050a9f7`, then `4f86315`
   - First added a large dark “Open Trading Chart” widget; user corrected: wanted a button in the green hero box beside `Manage Profile`.
   - Removed the big widget and added same-style `Open Chart` anchor (`data-trader-chart-action`) next to `Manage Profile` in `resources/views/livewire/panels/trader/dashboard/dashboard-page.blade.php`. Verified desktop/mobile and click → `/trader/chart`. PWA became `1.0.31`.

3. **Instant route navigation feedback + chart prefetch** — commit `a34d63b`, PWA `1.0.32`
   - New `resources/js/navigation.js` + `resources/css/navigation.css` imported in `app.js`/`app.css`: immediate top gradient progress bar, breadcrumb-style loading pill (`Opening chart workspace…` etc.), pending link state. Nodes appended to `document.documentElement` because Livewire `wire:navigate` replaces `<body>`. Hidden built-in `#nprogress`.
   - Added `wire:navigate.hover` prefetch to sidebars, hero/dashboard links; trader hero `Open Chart` swaps to spinner + `Opening Chart…`.
   - Chart `[data-chart-loading]` overlay updated to labeled spinner `Loading chart…`.
   - Fixed desktop invisible mobile sidebar backdrop swallowing clicks by changing backdrop class to `lg:hidden!`.
   - Verified live: 1.2s artificial delay showed progress bar + pill + button pending; prefetch worked; desktop 1280 backdrop `display:none`; mobile 390 pill fits/no overflow; Chart/RoleAccess tests 83 passed / 1047 assertions.

4. **STH/STL default labels** — commit `7f6324e`, PWA `1.0.33`
   - `DEFAULT_SWING_LEVEL_SETTINGS` STH/STL labels now `STH`/`STL`; Blade popup input values STH/STL; one-time `mijan:chart:levels:version = '2'` migration sets legacy blank STH/STL labels to defaults while preserving future explicit clears.
   - Verified popup inputs, legacy migration, 82 levels (`31 STH / 31 STL`), ChartPageTest 7 passed / 221 assertions.

5. **Promotion-aware swing-level filtering** — commit `ef16cab`, PWA `1.0.34`
   - In `resources/js/chart/indicators/swing-levels.js`, added `swingTierChain()`, `resolveSwingDisplayTier(type, settings, property='mark'|'line')`.
   - Promoted swings now fall back down chain independently per layer: `LTH→ITH→STH`, `LTL→ITL→STL`; e.g. ITH/LTH off + STH on renders promoted points as STH dots/tags/lines; mark and line can resolve to different tiers; no duplicates; all tiers off hides point.
   - Verified with Node mock-canvas test + live toggle state; ChartPageTest 7 passed / 221 assertions.

6. **Lazy chart history `has_more` fix** — commit `6fffa92`, PWA `1.0.35`
   - Root cause: recent XAUUSD 1m calendar window contained only 206 candles due holiday/closed market, but `ChartDataService::candles()` only checked on-demand provider for `has_more`; local archive (3.4M 1m candles from 2017) existed but `has_more=false`, so `loadOlder()` never ran when panning.
   - Fixed regular `candles()` to check local archive older than returned window: `MarketCandle` (base `1m` for aggregated TFs, native stored TF for native daily/weekly) or `ChartDatasetCandle`; then on-demand fallback. Added regression test `test_lazy_history_flag_detects_older_stored_candles_outside_initial_window`.
   - Verified live: initial 206 candles `has_more=true`; panning loaded 506→806→1106→1406→1706, earliest moved Dec24 15:19 → Dec23 13:17; full Chart tests 78 passed / 1021 assertions.

7. **Current task (in progress, only research done)** — user: “chlo ab ye confirm krlo or dekho ki kya sbhi features ka ya tools ka access mijan bot k pass h ya nhi agr nhi h to dedo jaise ki timframe change krna, chart change krna, custom timframe set krna, levels, fvg, blocks, replay k liye set krke start krwana iss trh se jo jo possible ho wo dekho or isko access do”
   - Audited AI tool catalog/server/executor/workspace; no files edited for this task yet.
</history>

<work_done>
**Completed and pushed (latest commit `6fffa92`, working tree clean at last check):**
- `662822b` admin permissions popup with market + special-feature toggles.
- `050a9f7` quick chart widget (later superseded).
- `4f86315` trader hero `Open Chart` button beside `Manage Profile`.
- `a34d63b` route nav feedback/prefetch/chart loader/desktop backdrop fix.
- `7f6324e` STH/STL labels default to STH/STL + migration.
- `ef16cab` promoted swing-level fallback filtering.
- `6fffa92` lazy history `has_more` local archive fix.

**Current task — research findings only (no edits yet):**

- **Existing AI tools** in `app/Services/Ai/AiToolCatalog.php::definitions()`:
  - `get_drawings`, `create_drawings`, `update_drawing`, `delete_drawings`, `scan_fvgs`, `scan_swings`, `scan_levels`, `scan_candle_patterns`.
  - `definitionsForPrompt(string $prompt)` filters by Hinglish/English intent regexes; `systemGuide()` describes drawing/scanner tools.
  - `AiChatService::toolDefinitionsFor()` calls `AiToolCatalog::definitionsForPrompt($prompt)`.
  - `AiChatService::systemPrompt()` includes lines around 760-762: `Chart drawing tools ARE connected...`, `No chart drawing tools are available for this turn...`, and `AiToolCatalog::systemGuide()` when tools exist.
  - `AiChatService::formatContext()` currently renders instrument/timeframe/candles/visible window, server-computed SMC swing levels/FVG/blocks, drawings. It does not render indicator UI states/replay state/available custom timeframes.
  - `MagicPrompt` `collectAiContext()` uses `workspace.getChartContext({ includeDrawings: true })`.

- **Existing client executor** `resources/js/chart/magic-prompt.js::executeToolCall(name, args)` currently handles only 8 tools: `get_drawings`, `create_drawings`, `update_drawing`, `delete_drawings`, `scan_fvgs`, `scan_swings`, `scan_levels`, `scan_candle_patterns`. Anything else throws `Unknown chart tool`.
  - `executeToolCalls()` parses args, catches errors and returns `{tool_call_id,name,result:{ok:true/false,...},is_error?}`.

- **Existing workspace AI action API** `resources/js/chart/workspace.js::runAiAction(action)` supports:
  - `get_context`, `get_candles`, `list_drawings`, `create_drawings`, `update_drawing`, `delete_drawings`, `focus_drawing`, `set_timeframe` (`selectTimeframeForAi`), `set_instrument` (`selectInstrumentForAi`).
  - `getChartContext()` returns instrument, instrumentMeta, timeframe, timeframeMinutes, digits, candleCount, latestCandle, first/lastVisibleCandleTime, visibleRange, selectedDrawingId, activeTool, canUndo/canRedo, drawings. Missing: indicator states, replay state, custom timeframes, view mode/volume/legend/available instruments.
  - `selectTimeframeForAi(token)` currently validates `config.timeframes.includes(next)` OR `/^\d+(m|h|d|w|M|y)$/` — does NOT correctly accept uppercase `D/W/Y` custom tokens (e.g. `7D`, `2W`, `1Y`), needs fix.
  - `selectInstrumentForAi(key)` simply calls `selectInstrument(key)` + waits for engine load; `selectInstrument` only accepts keys in config `symbols/datasets` or key matching `/^(symbol|dataset):\d+$/`. Does NOT resolve code/name via search endpoint.
  - Search API: `GET {searchUrl}?q=&limit=&offset=` returns `{items:[{key, code, name, ...}], facets, types, total, has_more, next_offset}`; instrument picker uses `this.config`/picker `searchUrl` (`/chart/data/search`). Backend validates market access and chart load errors are caught into `errorEl` rather than thrown; AI wrapper should check/throw on failed load.

- **Timeframe picker** `resources/js/chart/timeframe-picker.js`:
  - localStorage `mijan:chart:custom-timeframes`, max 24; `limits` from `chartConfig.custom_timeframes.limits` (`m:9999,h:8760,d:365,w:52,M:120,Y:20` in prod config); `presetMinutes`, `canonicalToken(amount, unit)`, `ensureSaved(token)`, `renderSaved()`, `select(token)`, `applyCustom()`.
  - Need add programmatic AI-safe method to validate/canonicalize/save custom timeframe token and apply candidate; config standard tokens: `["1m","3m","5m","15m","30m","1h","2h","4h","6h","8h","12h","1D","3D","1W"]`; backend `Timeframe::parse()` accepts `^(\d{1,4})\s*([mMhHdDwWyY])$`, preserves `m` vs `M`, canonicalizes standard aliases (60m→1h, 24h→1D, etc.) and custom limits.

- **Indicators (client state + setters already available):**
  - Levels (`isFeatureAllowed('levels')`): `levelsState` normalized by `normalizeSwingLevelSettings`; type keys `STH,STL,ITH,ITL,LTH,LTL`, each `{mark,line,color,label}`; global `enabled,greyUsed,showUsed,usedColor,usedLabel,opacity`; `updateLevelsState(patch)` saves localStorage, refreshes panel, recomputes/applies chart. `SWING_LEVEL_TYPES` imported in workspace.
  - FVG (`'fvg'`): `fvgState`, keys `FVG_BULL,FVG_BEAR,IFVG_BULL,IFVG_BEAR,VOL_IMB`, each `{visible,color,label}`; global `enabled,midline,unmitigatedOnly,greyUsed,showUsed,usedColor,usedLabel,fillOpacity`; `updateFvgState(patch)`.
  - Blocks (`'blocks'`): `blocksState`, keys `OB_BULL,OB_BEAR,BREAKER_BULL,BREAKER_BEAR,REJECT_BULL,REJECT_BEAR`, each `{visible,color,label}`; same globals as FVG; `updateBlocksState(patch)`.
  - All feature-gated via `isFeatureAllowed(feature)`; user restriction should throw clear error if disallowed.

- **Replay (client state + methods):**
  - `replayState`: `active, playing, busy, speed, cursor, bucketStart, bucketEnd, remainingSeconds, partial, atEnd, bounds, boundsLoading, timer, uiTimer, requestSeq, abort`.
  - UI speed options: `[0.25,0.5,0.75,1,1.25,1.5,1.75,2]`; `normalizeReplaySpeed` clamps 0.25–2; default cursor = `max - 60` (`defaultReplayStartTime`); history bounds via `fetchReplayBounds(this.replayBoundsUrl, this.instrument)` / `loadReplayBounds()`.
  - Existing methods: `startReplayFromInput()` (reads UI datetime input; shows UI errors), `loadReplaySnapshot({limit,asOf,before,initial})`, `playReplay()`, `pauseReplay()`, `toggleReplayPlayback()`, `stepReplay()` async, `exitReplay()` (returns `loadInitial()`), `syncReplayUi()`, `formatReplayUtc`, `normalizeReplaySpeed`.
  - Plan: refactor start into shared `startReplayAt(pickedEpoch,{speed,autoPlay})` so UI and AI both use it; AI method parses UTC ISO/unix timestamp, validates feature/instrument/bounds, updates speed select, optionally auto-plays, returns compact replay state; methods for play/pause/step/set_speed/exit/status.

- **Other workspace capabilities potentially grantable:**
  - `focusDrawingForAi(id)` exists in workspace but not exposed in catalog/magic-prompt.
  - `setViewMode('auto'|'free')`, `jumpToLatest()`, `setLegendVisible(bool)`, `setVolumeVisible(bool)`, engine `undo()`/`redo()` exist; fullscreen `requestFullscreen` needs user gesture (not reliable via AI; skip or don't promise).
  - `getChartContext`, `getCandlesForAi`, list drawings exist.

- **Tests to update/add (`tests/Feature/Ai/AiChatTest.php`):**
  - Line ~316 asserts system prompt for no-tools turn includes `'No chart drawing tools are available for this turn'`, excludes `'Chart drawing tools ARE connected'`, `'## Chart drawing tools'`, `'scan_fvgs'`.
  - Line ~558 expects tools `['create_drawings','scan_swings']` for prompt `'Latest STH mark karo'` and system contains `'Chart drawing tools ARE connected'` + `'## Chart drawing tools'`.
  - Lines ~1014-1028 `test_tool_definitions_are_selected_by_prompt_intent`: exact expected arrays:
    - `[]` for `'SBIN ka trend batao'`, `'Structure samjhao'`
    - `['get_drawings']` `'Drawings dikhao'`
    - `['get_drawings','delete_drawings']` `'Last drawing hatao'`
    - `['scan_fvgs']` `'Latest FVG scan karo'`
    - `['create_drawings','scan_swings']` `'Latest STH mark karo'`
    - `['get_drawings','update_drawing']` `'Latest drawing ka color change karo'`
  - Adding new intent matchers must not accidentally change these exact expectations; new tests should verify new tools selected for timeframe/instrument/indicator/replay prompts and runtime paths.
  - `AiPromptHistoryTest`, `AiChatTest` other flows; `tests/Feature/Chart/ChartPageTest.php`; `tests/Feature/RoleAccessTest.php`.
</work_done>

<technical_details>
- **Stack/env:** Laravel 13 / PHP 8.6, Livewire 4, Tailwind 4, Alpine 3, Vite 8, MySQL `mijan`; test PHPUnit 13; Windows path `E:\laragon\www\mijan\app.mijan.live`; live site `https://app.mijan.live`. Build with `npm run build`; after Blade edits `php artisan view:clear`.
- **Git commit trailer required:** `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`; always test then commit + push `origin main`.
- **PWA:** `public/pwa-sw.js` currently `APP_VERSION = '1.0.35'`; bump after UI/asset updates (next likely `1.0.36`). New version auto-reloads open tab; Playwright `page.goto` can throw `Execution context was destroyed` during auto-reload, retry/wait.
- **Live browser:** integrated browser shared page `9445af48-6cfa-4a96-bbbb-881c6bb48790` currently logged in as admin at `/admin/chart`; other page `7ea9e705-8ba1-4f56-8fa2-7235c1...` not visible. Browser pane sometimes clamps viewport to ~963×542; to test true 1280 use `page.context().newPage()` + `setViewportSize({width:1280,height:720})` then close it.
- **Alpine sidebar backdrop:** `.fixed.inset-0.z-40` mobile backdrop uses inline `x-show="sidebarOpen"`, which overrides `lg:hidden`; fixed with `lg:hidden!` in `resources/views/components/dashboard-shell.blade.php`. At <1024 sidebar is drawer/backdrop intentionally; close backdrop via JS before Playwright locator clicks if blocked. Playwright may still scroll sticky-header-covered elements under header; use JS `.click()` for those UI tests.
- **Windows test quirk:** concurrent browser requests + `view:clear`/compile can cause transient `rename(): Access is denied` 500 in tests; re-run after `php artisan view:clear` fixes.
- **LocalStorage shared across panel users on same browser origin:**
  - `mijan:chart:levels` (+ `mijan:chart:levels:version='2'`), `mijan:chart:fvg`, `mijan:chart:blocks` (+ version `'2'`), `mijan:chart:viewport`, `mijan:chart:custom-timeframes`, `mijan:chart:replay-widget`, etc. Clean test keys when done.
- **Chart history fix:** `ChartDataService::candles()` initial window uses `symbolWindowBuckets` = `(limit+2)*6` minutes; during holidays/weekends returns fewer than limit. `has_more` now checks `MarketCandle` source timeframe (`native ? tf->token : '1m'`) or `ChartDatasetCandle` older than `$window->first()->time`, then `onDemand->canFetchOlder()`. Replay already had this local archive check.
- **Swing-level fallback:** high chain base→top `['STH','ITH','LTH']`, low `['STL','ITL','LTL']`; paint resolves marker and line tiers separately via `resolveSwingDisplayTier`; used suffix/grey accent apply to chosen tier; counts/summary still final promoted type counts.
- **Route nav feedback:** `resources/js/navigation.js` nodes `#route-progress` + `#route-loading-pill` appended to `document.documentElement` (survives body replace); listens `livewire:navigate`, `livewire:navigating`, `livewire:navigated`, pointerdown/click on `a[wire:navigate*]`; CSS hides `#nprogress`.
- **AI prompt/tool architecture:** server sends tool definitions based on user prompt only; if no regex matches, no tools and model cannot act. New tools MUST be added to `AiToolCatalog::definitions()`, prompt matchers in `definitionsForPrompt()`, `systemGuide()`, `MagicPrompt.executeToolCall()`, and workspace `runAiAction()`/methods. One bad/tool schema can break DeepSeek API; keep JSON schemas simple (`type: object`, `additionalProperties: false`, standard types).
- **AI runtime lifecycle:** model streams `tool_calls` SSE → client `executeToolCalls()` runs tools locally → client sends `tool_results` to `/ai/chat` via `streamChat` → server records tool messages and asks model final reply. Tool results must be JSON-serializable & concise; model only claims success when result `ok:true`.
- **Replay details:** countdown/play ticks use `1000/speed` ms; `playReplay()` immediately calls `stepReplay()` then schedules; `stepReplay()` awaits `fetchReplay`; `replayState.atEnd` stops and shows history-end; `loadReplayBounds` returns cached bounds and sets `replayState.bounds`; `fetchReplayBounds` sends `instrument`, `replayUrl` etc.
- **Timeframe canonicalization:** `Timeframe.php` case rules: `m` minute, `M` month; `h/H`, `d/D`, `w/W`, `y/Y` map lowercase except month/year; token suffix output uses `D`/`W` for day/week; standard alias map uses minutes only for m/h/d/w; custom month max 120, year max 20, others max minutes.
- **Other APIs:** `/chart/data/search` requires `Accept: application/json`, `X-Requested-With: XMLHttpRequest`, `credentials:'same-origin'`; market access restrictions applied. Chart config `searchUrl`, `dataUrl`, `replayUrl`, `replayBoundsUrl`, `drawingsUrl`, `aiChatUrl`; config `symbols` limited to 12 and `datasets` 50 so arbitrary instrument lookup should use search API.
</technical_details>

<important_files>
- `app/Services/Ai/AiToolCatalog.php` — all tool JSON schemas, prompt-intent filtering (`definitionsForPrompt`), `systemGuide()`; primary target for new tools.
- `resources/js/chart/magic-prompt.js` — client tool executor `executeToolCall()` (~line 1290 switch), `executeToolCalls()` (~1193), scanner implementations; must add cases for new tools.
- `resources/js/chart/workspace.js` — `ChartWorkspace`, `runAiAction()` (~879), `getChartContext()` (~713), `getCandlesForAi`, `selectTimeframeForAi` (~854), `selectInstrumentForAi` (~868), indicators `updateLevelsState` (~3433), `updateFvgState` (~3695), `updateBlocksState` (~3965), replay state/methods (~233, 2053–2820, 3236), view controls (`setViewMode` ~4724, `jumpToLatest` ~4985, `setLegendVisible` ~6719, `setVolumeVisible` ~6759), drawings `engine.undo()/redo()`. Main place to add AI-safe methods/state.
- `resources/js/chart/timeframe-picker.js` — custom timeframe validation/canonicalization/save (`TOKEN_RE`, `limits`, `presetMinutes`, `canonicalToken`, `ensureSaved`, `applyCustom`); add programmatic method for AI custom timeframe.
- `app/Services/Ai/AiChatService.php` — prompt/system guide wiring (`toolDefinitionsFor` ~465, `systemPrompt` ~733–780, `formatContext` ~824–985); may extend context display for indicator/replay/custom timeframe states and update “drawing tools” wording.
- `tests/Feature/Ai/AiChatTest.php` — exact tool-selection and system-prompt assertions that must be updated/extended; mock SSE tool-call helpers.
- `tests/Feature/Ai/AiPromptHistoryTest.php` — prompt history regression tests.
- `app/Services/Chart/ChartDataService.php` — chart config (`special_features`, `timeframes`, `custom_timeframes`, URLs), candles lazy history logic (recently fixed), replayCandles, searchInstruments; likely unchanged for AI task unless adding available instruments state/context.
- `resources/js/chart/indicators/swing-levels.js` — level defaults/normalization/compute/paint fallback logic (recently modified); key names/labels for AI indicator config.
- `resources/js/chart/indicators/fvg-zones.js` / `block-zones.js` — settings defaults, type keys, normalize functions for AI indicator config.
- `public/pwa-sw.js` — PWA `APP_VERSION` currently `1.0.35`; bump after task.
- `README.md` — feature docs; add AI tool access documentation after implementation.
- `resources/views/livewire/panels/trader/dashboard/dashboard-page.blade.php` — hero `Manage Profile` + `Open Chart` (`wire:navigate.hover`, pending attr) recent work.
- `resources/views/layouts/panels/{trader,admin,default}/_sidebarMenu.blade.php` — `wire:navigate.hover` prefetch.
- `resources/views/components/dashboard-shell.blade.php` — `lg:hidden!` backdrop fix.
- `resources/js/navigation.js` + `resources/css/navigation.css` + `resources/js/app.js` — route loading feedback/prefetch support (recent work).
</important_files>

<next_steps>
1. **Implement AI chart tool access** (no edits yet for this task):
   - Add new `AiToolCatalog` definitions + prompt matchers + system guide for at least:
     - `get_chart_state` — current instrument/timeframe/custom timeframes/indicator settings/replay state/view state, available instruments/timeframes/limits.
     - `set_timeframe` — switch standard/existing token; fix `selectTimeframeForAi` token validation to accept canonical/custom tokens incl. uppercase `D/W/Y` and limits (or delegate to shared validator).
     - `set_custom_timeframe` — validate amount+unit or token against limits, canonicalize, save into picker `mijan:chart:custom-timeframes`, apply; return updated state/context.
     - `set_instrument` — resolve key/code/name via config + `/chart/data/search`; reject not-found/inaccessible with clear error; await load and check errorEl so failed instrument load returns `ok:false`.
     - `configure_indicator` (or separate tools) — `levels`/`fvg`/`blocks` master enable/disable, type visibility/filter (`mark`/`line`/`visible`), colors, labels, grey/showUsed/usedColor/usedLabel, opacity/fillOpacity, midline/unmitigatedOnly; respect `isFeatureAllowed(feature)` and normalize via existing normalize functions. Consider alias `visible` for levels → mark+line.
     - `control_replay` (or split start/control) — actions `start|play|pause|step|set_speed|exit|status`; UTC ISO/unix `at`, `speed` snapped to UI options, `auto_play`; refactor `startReplayFromInput` into shared `startReplayAt`; return compact replay state; respect `isFeatureAllowed('replay')`; validate bounds and available candles; errors thrown for AI executor.
     - Expose `focus_drawing` (already in workspace) and possibly `set_chart_view` (auto/free, jump latest, volume/legend) and drawing undo/redo if practical.
   - Implement corresponding workspace methods/action types and `MagicPrompt.executeToolCall` cases; ensure tool result objects are concise and JSON-serializable; errors handled as `{ok:false,error}` retry-friendly.
   - Optionally enrich `getChartContext`/`AiChatService::formatContext` with concise indicator/replay/view state and available instrument/timeframe hints; avoid bloating prompt token budget (AI token optimization is a prior priority).
2. **Tests** in `tests/Feature/Ai/AiChatTest.php`:
   - Update/extend `test_tool_definitions_are_selected_by_prompt_intent` for new prompts (timeframe change, instrument change, custom timeframe, Levels/FVG/Blocks on/off/settings, Replay start/play/exit) while preserving existing exact expectations unless intentionally changed.
   - Add/adjust system prompt assertions if wording changes; keep test around line 316/558 consistent.
   - Add regression tests for custom timeframe validation/canonicalization and prompt matchers; backend PHP tool catalog tests sufficient for prompt matching; JS tool execution needs live Playwright validation.
3. **Build & live verify** in admin chart (and maybe trader chart):
   - `npm run build; php artisan view:clear; php artisan test tests/Feature/Ai tests/Feature/Chart/ChartPageTest.php` (targeted; run broader Ai tests if prompt wiring changes).
   - Use browser/Playwright to call `window.mijanChart.getWorkspace().runAiAction(...)` or mock AI tool executor / `MagicPrompt` to verify instrument/timeframe/custom timeframe/indicator/replay actions actually mutate workspace state and chart; verify restricted trader features (levels/fvg/blocks/replay disabled) return proper errors; clean localStorage test keys and leave browser admin chart clean.
4. **Docs + PWA + commit**: update README with new AI tool list/guide; bump `APP_VERSION` to next version (`1.0.36`); commit with trailer and push `origin main`; report Hinglish concise summary with tests/live verification/commit hash.
</next_steps>