<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine 3 + lightweight-charts v5 trading platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). User writes Hinglish, expects live verification in the shared browser, targeted tests/build, PWA version bump, and commit+push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` after every change.

Current task (just started investigation, no code changes yet): user says the AI bot still marks wrong levels/FVG many times. It should take data from **our own chart tools/algorithms** and mark the exact same accurate levels as the chart shows, for **any requested timeframe while staying on the current chart timeframe**, and be better trained to use all our tools for marking.

</overview>

<history>
1. **Grant Mijan AI bot full chart workspace tool access** — commit `d63cbf2`, PWA `1.0.36`
   - Added 9 workspace tools to the existing 8 drawing/scanner tools (17 total): `get_chart_state`, `set_timeframe`, `set_custom_timeframe`, `set_instrument`, `configure_indicator`, `control_replay`, `set_chart_view`, `focus_drawing`, `drawing_history`.
   - Added workspace AI-safe methods (`getChartStateForAi`, `getIndicatorStateForAi`, `configureIndicatorForAi`, `selectCustomTimeframeForAi`, `resolveInstrumentForAi`, `controlReplayForAi`, `setChartViewForAi`, `drawingHistoryForAi`), timeframe picker `resolveToken`, replay shared `performReplayStart`.
   - Live-tested real DeepSeek calls + direct workspace tools; cleaned test state.

2. **Instrument restore intent fix** — commit `faba231`
   - `XAUUSD pe wapas aao` missed tool intent and model emitted raw DSML text. Added `wapas/back/return` to instrument verb matcher + test; live re-test worked.

3. **Curated 3 quick prompts** — commit `1417333`, PWA `1.0.37`
   - Replaced 6 prompts with 3 dual-line premium cards (Chart Setup / STH-STL Trend / Entry SL Target), live tested all three; cleaned state.

4. **Fix overlay clean commands + prevent false success claims** — commit `9de8f6c`, PWA `1.0.38`
   - DB inspection of user Deepak conv43 `"Clean kro"`: no tool was called, yet model claimed Levels/FVG OFF. Root cause: intent matcher didn't cover clean/saaf/overlays prompts.
   - Added `configure_indicator indicator:"all"` support (turns all three overlays off/on, drawings untouched), expanded clean/overlay intent matchers, strengthened system prompt/guide so no success claim without `ok:true` tool result.
   - Live verified overlays ON (96 swing / 356 FVG engine items) → bot `"Clean kro"` → all state/buttons false + engine arrays 0.

5. **Multi-timeframe scanner support** — commit `4eb3a34`, PWA `1.0.39`
   - Added optional `source_timeframe` to `scan_fvgs`, `scan_swings`, `scan_levels`, `scan_candle_patterns`; removed drawing-visibility `timeframe` from scanner schemas.
   - Added `ChartWorkspace.resolveTimeframeTokenForAi`, `fetchCandlesForAiTimeframe` (`fetchCandles` from `/chart/data/candles`), MagicPrompt `collectCandlesForScan` fetching `AI_CONTEXT_CANDLES = 140` for other timeframes.
   - Cross-TF drawings use `timeframe:null` (visible on current chart), labels include source TF suffix; multi-timeframe marking prompts include `configure_indicator` for clean chart and skip `set_timeframe`.
   - Live verified exact user example on 1m admin: 1H STH/STL + 15m FVG plotted, overlays OFF, values matched independent recomputation of the *simple scanner* logic.

6. **Simple / Medium / Advanced quick prompts + instant focus** — commit `b85c73c`, PWA `1.0.40`
   - New 3 cards:
     - Simple: title `Chart 15m Karo`, badge Simple, template `{chart} ko 15m timeframe pe set karo`
     - Medium: title `Swing Levels + Trend`, badge Medium, template `{chart} pe latest 3 STH aur 3 STL mark karo aur short-term trend simple Hinglish me batao`
     - Advanced: title `Multi-Timeframe SMC`, badge Advanced, template `{focus} chart pe 1H candle ka STH/STL aur 15m ki FVG mark karo, overlays OFF rakho`
   - Added level pill CSS, `.is-picked` card state; click handler synchronously fills input, focuses (`preventScroll:false`), sets caret at end, scrollIntoView, mascot listening.
   - Live verified desktop + 390×844 mobile: activeElement TEXTAREA, caret at end, mobile typing works, all 3 prompts executed and drawings created; clean state afterwards.

7. **Compact labels + right-edge extension** — commit `a97642b`, PWA `1.0.41` (LATEST COMMIT)
   - Scanner labels shortened:
     - Swings: `STH 3662.637 1h` (or `STH 3639.907` current)
     - Levels: `R 3639.907` / `S 3635.058` (+ ` 1h` cross-TF)
     - FVG: `15m 3635.745-3633.524` / `1m 3634.904-3634.618`; painter renders `▲ <label>` (removed duplicate `Bullish FVG · ...` prefix via `fvgLabelText`)
     - Candle patterns: `Bull Engulf`, `Bear Engulf`, `Hammer`, `Shoot Star`, `Doji`; `candleMarkerText` no longer appends duplicate pattern
   - `compactAiLabel(value, maxLength=24)` in MagicPrompt enforces compact labels/text in `create_drawings` and `update_drawing`; manual long label auto-truncated at 24 chars.
   - Enforced `extendRight:true` on AI `horizontal_line`, `rectangle`, `fvg_zone` in create/update + scanner drawings; FVG painter `paintFvgZone` and engine `isBodyHit` extend right when `settings.extendRight !== false`; `fvgLabelText`/`candleMarkerText` compact; guide/schema updated.
   - Live verified: bot prompt `Latest 3 STH mark karo aur latest unused FVG mark karo` → compact labels, all `extendRight:true`; FVG right-edge hit test true at pane edge; long manual rectangle label truncated; cleaned state.

8. **CURRENT TASK (in progress, only investigation started)** — user:
   `nhi bhut baar galat bhi lga rha h isko data apne tools se lena chahiye na taki same accurate whi aaye wha pe chart me dekho thoda or dhyan se or deeply analyse kro or isko or ache se train kro humare sare tools ka use krek marking krne k liye taki hum kisi bhi timeframe pe rhke kisi bhi timframe k level ki info bol k wo mark krwa paye easily bina wha pe jaye`
   - Created temp inspection script `C:\Users\Administrator\.copilot\session-state\013ae3b9-af2c-40f7-ab8d-f8e432908964\inspect_mtf.php` (NOT yet deleted) to dump recent AI messages/drawings.
   - Recent real user conv57 (`user ntb`) findings:
     - Prompt `10 minute k according fvg mark kro or usme 10 FVG likho bss` → bot called `scan_fvgs({direction:"any", count:5, unused_only:true, plot:true, source_timeframe:"10m"})`; tool max count 5; found 4 unused; bot replied only 4 valid unused FVG found / marked 4, user asked for 10.
     - Prompt `5 minutes k according 2 fvg mark kro niche ki` → bot called `scan_fvgs({direction:"bullish", count:2, unused_only:true, plot:true, source_timeframe:"5m"})` → found 2; likely does not match chart's actual FVG indicator or "niche ki" (lower zones) semantics.
     - Prompt `XAUUSD · 1m chart pe 1H candle ka STH/STL aur 15m ki FVG mark karo, overlays OFF rakho` → bot called `scan_swings(kind both,count3,plot true,source_timeframe 1h)` + `scan_fvgs(direction any,count1,unused_only true,plot true,source_timeframe 15m)` and plotted 6 swings + 1 FVG.
     - `Clear` prompts correctly called `delete_drawings({scope:"all"})` and deleted all (ntb has separate user drawings; do not delete).
   - Inspection of backend chart indicator endpoints/services started:
     - `ChartDataController::levels/fvg/blocks` (lines 128–232) validate `instrument`, `timeframe`, `limit` default 300; call `ChartDataService::candles(...)` then `SwingLevelsService::payload`, `FvgZonesService::payload`, `BlockZonesService::payload`; endpoints return server-parity chart indicator data.
     - `SwingLevelsService`: MQL-parity raw fractals → strict high/low alternation → STH/STL → ITH/ITL promotion → LTH/LTL promotion, mitigation time/broken per swing; counts/types `STH,STL,ITH,ITL,LTH,LTL`.
     - `FvgZonesService`: MQL-parity 3-candle BISI/SIBI, Volume Imbalance, inversion IFVG on mitigation body close, ray mitigation from center+2, midpoint CE; types `FVG_BULL,FVG_BEAR,IFVG_BULL,IFVG_BEAR,VOL_IMB`; payload `{zones:[{type,time,time_start,top,bottom,mid,mitigation_time,mitigated,bar_index}], counts,total,candles}`.
   - No code edits for current task yet.

</history>

<work_done>
**Completed/pushed commits (working tree clean after `a97642b` except temp script in session folder):**
- `d63cbf2` full AI workspace tools
- `faba231` instrument restore intent
- `1417333` curated quick prompts
- `9de8f6c` overlay clean control + no false claims
- `4eb3a34` multi-timeframe scanner support
- `b85c73c` Simple/Medium/Advanced prompts + focus
- `a97642b` compact labels + right-edge extension

**Current investigation findings:**
- Bot scanners are still **approx/simple algorithms**:
  - `scan_swings` uses `aiFindPivots` plain fractal pivots, default `pivot_strength=2`, over `collectAiCandles()` = last 140 candles (`AI_CONTEXT_CANDLES=140`); chart Levels indicator uses MQL-parity `computeSwingLevels` / backend `SwingLevelsService` (strict alternation + tier promotion) over 300 loaded candles.
  - `scan_fvgs` uses simple 3-candle BISI/SIBI scan over last 140 candles, ignores inversion/volume imbalance and chart mitigation rules; chart FVG indicator uses MQL-parity `computeFvgZones` / backend `FvgZonesService` over 300 candles.
  - Chart Blocks indicator uses `computeBlockZones` / backend `BlockZonesService` over 300 candles; there is **no bot `scan_blocks` tool** currently.
  - Count caps: `scan_fvgs` max 5, `scan_swings` max 10, `scan_levels` max 5 per side, `scan_candle_patterns` max 5 — this directly caused ntb's request for 10 FVG to only mark 4/5.
  - `scan_fvgs` unused_only default skips mitigated/marked gaps; user asking 10 got only 4 unmitigated; needs configurable filters/type/price side and larger count, plus explain/handle "niche ki" (lower/support zones) properly.
  - Bot context snapshot only has current chart timeframe data; multi-TF fetch currently 140 candles and simple algorithm; needs fetch same candle window as chart (300 default / chart loaded count) or call server indicator endpoints/clients algorithms.
  - Temp script `inspect_mtf.php` exists in session folder and must be cleaned up.

**Current live/browser state:**
- Shared page `9445af48-6cfa-4a96-bbbb-881c6bb48790` at `https://app.mijan.live/admin/chart`, logged in admin, clean `XAUUSD · 1m`, overlays OFF, only original user drawing id `582`; admin AI test drawings deleted.
- Other shared page `7ea9e705-8ba1-4f56-8fa2-7235c142c300` (Server Error `/admin/dashboard`) not visible.
- PWA `APP_VERSION = '1.0.41'`.
</work_done>

<technical_details>
- **Env:** Laravel 13 / PHP 8.6, Livewire 4, Tailwind 4, Alpine 3, Vite 8, MySQL; Windows path `E:\laragon\www\mijan\app.mijan.live`; live site `https://app.mijan.live`; real DeepSeek API key saved in DB (`ai_settings`); prompt quota 20/min.
- **Tests/build commands:** `php artisan test tests/Feature/Ai tests/Feature/Chart/ChartPageTest.php tests/Feature/Chart/ChartDrawingApiTest.php --compact` (67 passed/841 assertions at latest); `vendor\bin\pint --test ...`; `npm run build`; after build/Blade change run `php artisan view:clear; php artisan view:cache`.
- **Windows view cache quirk:** concurrent browser request + `view:clear`/build can cause transient 500 `rename(): Access is denied`; fix by `php artisan view:clear; php artisan view:cache` then reload. PWA version bump auto-reloads open tabs.
- **AI architecture:** server sends tool definitions filtered by user prompt via `AiToolCatalog::definitionsForPrompt()`; model streams SSE `tool_calls`; client `MagicPromptBox.executeToolCalls/executeToolCall` executes; results sent back via `/ai/chat` with refreshed context/candles. If prompt doesn't match intent regex, no tools sent and model may hallucinate success — fixed for clean/overlay/multi-TF prompts; need guard/complete intent coverage for new tools/marking requests.
- **Existing tools/schemas (current):**
  - 17 tools in `AiToolCatalog::definitions()`: `get_drawings`, `create_drawings`, `update_drawing`, `delete_drawings`, `scan_fvgs`, `scan_swings`, `scan_levels`, `scan_candle_patterns`, `get_chart_state`, `set_timeframe`, `set_custom_timeframe`, `set_instrument`, `configure_indicator` (enum levels/fvg/blocks/all), `control_replay`, `focus_drawing`, `set_chart_view`, `drawing_history`.
  - Scanner schemas now have `source_timeframe` optional; no `timeframe` visibility param.
  - `scan_fvgs`: direction any|bullish|bearish; count 1–5; unused_only; plot; source_timeframe.
  - `scan_swings`: kind high|low|both; count 1–10; pivot_strength 1–10; plot; source_timeframe.
  - `scan_levels`: count_per_side 1–5; pivot_strength; plot; source_timeframe.
  - `scan_candle_patterns`: pattern enum; count 1–5; plot; source_timeframe.
- **MagicPrompt scanners:**
  - `collectCandlesForScan(args)` (~line 1139): raw `args.source_timeframe`; canonical via `workspace.resolveTimeframeTokenForAi`; if same as current uses `collectAiCandles()` (140 candles), else `workspace.fetchCandlesForAiTimeframe(canonical,{limit:AI_CONTEXT_CANDLES=140})`.
  - `aiFindPivots(candles, strength)` simple fractal pivots; `scan_fvgs` simple BISI/SIBI + later-candle mitigation + existingBoxes overlap check; `scan_levels` nearest pivots above/below current; `scan_candle_patterns` simple pattern matching.
  - `createDrawingsFromScanner(drawings, drawingTimeframe)` calls workspace `create_drawings`; compact labels generated in each scanner; `settings.extendRight:true` on horizontal lines/rect/FVG.
  - `create_drawings` preparation enforces `extendRight:true` for horizontal_line/rectangle/fvg_zone; `compactAiLabel` max 24 for `label`, settings.text/label; `update_drawing` similarly.
- **Chart indicator algorithms / backend endpoints:**
  - Client: `resources/js/chart/indicators/swing-levels.js` (`computeSwingLevels`, `normalizeSwingLevelSettings`, `SWING_LEVEL_TYPES`), `fvg-zones.js` (`computeFvgZones`, `FVG_TYPES`, `normalizeFvgSettings`), `block-zones.js` (`computeBlockZones`, `BLOCK_TYPES`, `normalizeBlockSettings`). Workspace computes over `this.candles` (loaded 300 default; some 1m windows only ~185 due holiday/weekend).
  - Backend parity: `app/Services/Chart/SwingLevelsService.php`, `FvgZonesService.php`, `BlockZonesService.php`; API `/chart/data/levels`, `/chart/data/fvg`, `/chart/data/blocks` in `ChartDataController` (feature-gated via `ensureFeature`; default limit 300; accept `instrument,timeframe,limit,before,after`).
  - `SwingLevelsService` output levels include `type` promoted STH/STL/ITH/ITL/LTH/LTL, `time`, `price`, `mitigation_time`, `broken`, `bar_index`; counts via summarize.
  - `FvgZonesService` output zones `{type FVG_BULL|FVG_BEAR|IFVG_BULL|IFVG_BEAR|VOL_IMB, time/time_start, top, bottom, mid/mid_price, mitigation_time, mitigated, bar_index}`; counts.
  - `ChartDataService::candles` / `replayCandles` etc; `fetchCandles` in `resources/js/chart/api.js` handles AJAX with Accept/X-Requested-With/credentials and error message extraction.
- **Drawing painter/engine (latest compact/right-extension):**
  - `painter.js`: `compactLabel` max 24; `fvgLabelText` returns `${arrow} ${label || direction}`; `paintFvgZone` right = `settings.extendRight !== false ? env.paneWidth : max(points x)`, fills/strokes extended; `candleMarkerText` returns arrow+label or pattern; horizontal lines always paint full pane width 0→paneWidth.
  - `engine.js` `isBodyHit` fvg_zone uses right = `extendRight !== false ? this.paneSize.width : max(x)`; rectangle already supports `extendRight`; quick edit anchor still based on points/label.
  - `DrawingService::sanitizeSettings` accepts `extendRight` flag globally; `fvg_zone`/`candle_marker` labels max 80 server-side; client caps 24.
- **Prompt intent matcher notes (AiToolCatalog ~lines 370–480):**
  - `wantsCreate` excludes timeframe custom "banao" when timeframe words present & no drawing verbs.
  - `scanMatchers`: fvg/imbalance, sth/stl/swings/pivot, support/resistance/levels, patterns.
  - `$mentionsTimeframe` regex covers spaced forms like `1 H`, `15m`, `1m`, minute/hour words.
  - `$wantsTimeframeControl` = switch/change/set/badal/khol/le jao/chart karo/timeframe karo; set_timeframe only included if `!isMarkingWorkflow || wantsTimeframeControl`; marking workflow + mentionsTimeframe adds configure_indicator.
  - `$wantsOverlayClean` handles clean/saaf/overlays off/sab band/sirf price action.
  - Instrument verb includes switch/change/set/select/open/load/khol/badal/le jao/pe jao/par jao/wapas/back/return; noun includes instrument/symbol/pair/chart/known symbols.
- **Known current bug/gaps to fix next:**
  1. Scanner algorithms don't match chart overlays (MQL parity) → wrong STH/STL/FVG marking vs chart. Must use exact chart algorithms/data.
  2. Scanner window 140 vs chart 300 loaded candles → different results. Fetch 300 (or chart-equivalent loaded) candles for source timeframe.
  3. Count caps too low (FVG max 5; user asked 10) → raise/remove caps; support filters/types/side/count limits model can use.
  4. No `scan_blocks` tool for Blocks indicator (OB/BB/RB) — "all our tools" implies add exact Blocks marking.
  5. `scan_swings` simple pivot algorithm doesn't emit/preserve promotion types (STH/ITH/LTH etc) or mitigation/used status matching Levels indicator.
  6. `scan_fvgs` simple scanner lacks IFVG/Volume Imbalance/used-filter/type filtering/CE label; chart FVG overlay supports those types and used styling.
  7. Bot may call manual `create_drawings` with hallucinated coordinates; guide says use scanners; enforce/verify labels by exact tool outputs; maybe add server-side validation or tool result formatting.
  8. “niche ki” / lower zones semantic filters: current count takes latest N matching zones, not lowest by price; need optional price/side filters (`below_price`, `above_price`, `type`, etc.) and guide model to use them.
  9. Feature access: chart indicator endpoints `ensureFeature` may 403 for restricted traders; decide fallback/behavior and test.
- **Temp files to clean:** `C:\Users\Administrator\.copilot\session-state\013ae3b9-af2c-40f7-ab8d-f8e432908964\inspect_mtf.php` (inspection script; delete after use).

</technical_details>

<important_files>
- `app/Services/Ai/AiToolCatalog.php` — tool definitions, prompt-intent filtering, `systemGuide()`; central for adding/upgrading `scan_swings`/`scan_fvgs`/new `scan_blocks`/filters/count limits/marking guidance.
- `resources/js/chart/magic-prompt.js` — client scanner implementations (`scan_fvgs`, `scan_swings`, `scan_levels`, `scan_candle_patterns` ~1600–2030), `collectCandlesForScan` (~1139), `aiFindPivots`, FVG scan, labels, `createDrawingsFromScanner`, compact label helpers, create/update drawing normalization, prompt request/tool loop.
- `resources/js/chart/workspace.js` — chart state/algorithms, `fetchCandlesForAiTimeframe` (~1520), `resolveTimeframeTokenForAi`, `selectTimeframeForAi`, `configureIndicatorForAi(all)`, `getChartStateForAi`, `getChartContext`; indicator compute/apply methods `refreshSwingLevels` (~4193), `refreshFvgZones` (~4451), `refreshBlockZones` (~4721); replay/view/drawing AI methods.
- `resources/js/chart/indicators/swing-levels.js` — exact chart Levels algorithm `computeSwingLevels`, types/config.
- `resources/js/chart/indicators/fvg-zones.js` — exact chart FVG algorithm `computeFvgZones`, types/config.
- `resources/js/chart/indicators/block-zones.js` — exact chart Blocks algorithm `computeBlockZones`, types/config.
- `app/Http/Controllers/Chart/ChartDataController.php` — `/chart/data/levels`, `/chart/data/fvg`, `/chart/data/blocks` endpoints (lines 128–232), `/chart/data/candles`, search, replay; feature gates.
- `app/Services/Chart/SwingLevelsService.php`, `FvgZonesService.php`, `BlockZonesService.php` — server parity MQL algorithms/payload shapes.
- `app/Services/Chart/ChartDataService.php` — candles loading/lazy history/search/config/timeframes; `replayCandles`.
- `resources/js/chart/drawings/painter.js` — compact labels, FVG right extension (`paintFvgZone`, `fvgLabelText`), `candleMarkerText`; horizontal full-width line.
- `resources/js/chart/drawings/engine.js` — `isBodyHit` extended FVG hit testing, undo/redo, selection.
- `resources/views/livewire/common/chart/partials/ai-prompt.blade.php` — 3 Simple/Medium/Advanced quick prompt cards, level pills, prompts templates.
- `resources/css/ai-prompt.css` — card level pills/subline/`.is-picked`, composer focus styles.
- `tests/Feature/Ai/AiChatTest.php` — catalog/intent/schema/formatContext tests; latest 25 tests/233 assertions passed for AI file; full AI+Chart tests 67/841 passed.
- `tests/Feature/Chart/ChartPageTest.php` — quick prompt markup/templates + welcome.
- `resources/js/chart/api.js` — `fetchCandles` etc.
- `public/pwa-sw.js` — `APP_VERSION = '1.0.41'`.
- `README.md` — feature documentation updated through latest multi-TF/compact/right-extension/focus notes.
</important_files>

<next_steps>
Current task: make bot markings use exact chart algorithms/tools so any timeframe level info can be marked accurately without switching chart timeframe.
1. Finish inspecting `BlockZonesService` payload/types and decide exact architecture:
   - Preferred: add workspace AI methods to fetch exact indicator data for arbitrary timeframe: either (a) call backend `/chart/data/levels|fvg|blocks` with `instrument,timeframe,limit=300` and/authorized feature handling, or (b) fetch 300 candles and run client `computeSwingLevels`/`computeFvgZones`/`computeBlockZones` (same code as chart overlays) — ensure parity with chart when switching timeframe.
   - Cache per source timeframe/instrument; clear on instrument/timeframe changes maybe.
2. Upgrade bot scanner tools:
   - `scan_swings`: use `computeSwingLevels` / chart Levels output (STH/STL/ITH/ITL/LTH/LTL with promotion & mitigation), support filters/types/count (raise caps), current/cross timeframe; plot horizontal lines with compact labels + `extendRight:true` exact levels & times.
   - `scan_fvgs`: use `computeFvgZones` / chart FVG output including FVG_BULL/FVG_BEAR/IFVG_BULL/IFVG_BEAR/VOL_IMB, mitigated/used status, midpoint CE, filters (type/direction/unmitigated/price side below/above/current), higher count limits; plot exact zones with compact labels/right extension; maybe add source timeframe exact 300 candle fetch.
   - Add `scan_blocks` (OB_BULL/OB_BEAR/BREAKER_BULL/BREAKER_BEAR/REJECT_BULL/REJECT_BEAR) using chart Blocks algorithm; plot exact zones/drawings; intent matcher for blocks/order blocks/breaker/rejection.
   - `scan_levels`/patterns should also use 300 fetched candles or clarify algorithms; raise count caps and add filters where needed.
   - Ensure `scan_*` results return exact metadata/tool names and model instructed NEVER to hallucinate coordinates / always call scanner plot:true; no manual create_drawings for scanner-requested levels.
3. Prompt matcher/guide updates:
   - Ensure prompts like “10 minute ke according 10 FVG mark karo”, “5m ke 2 FVG niche ki”, “1H Levels mark karo”, “15m blocks mark karo”, arbitrary timeframe names/time formats map to right `source_timeframe` + parameters.
   - Guide model about count/filter semantics, "niche ki" = lower/below price zones, and that data fetched from our tools.
4. Live verify against real chart overlays:
   - Switch chart to source timeframe (e.g. 10m/5m/1H) and compare indicator engine arrays/levels/zones with bot-created drawings on 1m chart; exact match required.
   - Test real DeepSeek prompts including 10m FVG count 10 (or available count), 5m lower 2 bullish FVG, 1H STH/STL exact Levels, blocks; verify clean chart drawing-only; cleanup AI drawings after tests (do not touch ntb's user data).
   - Possibly inspect ntb conv57 drawings with corrected enum `$d->tool->value`/model casting to understand wrong markings; don't delete user data.
5. Update tests/PHPUnit for new tool schemas/intents/exact algorithm helpers if backend endpoints used; run targeted tests + Pint + Vite build; bump PWA to `1.0.42`; update README; commit+push with trailer; delete temp `inspect_mtf.php`.
</next_steps>