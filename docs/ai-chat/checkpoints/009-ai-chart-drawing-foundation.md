<overview>
User (Hinglish) is building a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine + lightweight-charts v5 AI-assisted trading chart platform at `E:\laragon\www\mijan\app.mijan.live` (repo `https://github.com/hema-ntbcoding/app.mijan.live`, branch `main`, MySQL `mijan`). Working pattern: implement → `npm run build` / `php artisan view:clear` / `php artisan test --compact` / `vendor\bin\pint --test` → verify live in shared integrated browser tab → commit + push with `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` → record in session SQLite `planning_notes`. Latest explicit request: implement the foundation so AI can plot markings/drawings on the chart, including data/metadata, batch action APIs, AI-friendly drawing tools, and chart/timeframe context. Only research and planning for this request have been done; no code changes yet for it.
</overview>

<history>
1. Prior work (already committed before this segment): timeframe picker mobile/desktop x-popup, default 1m, responsive candle density, instrument picker drawer, live-candle/timer gap fix, Auto/Free view controls and auto-switch, viewport persistence, popup corner rounding.
2. User requested long/short position tools: default SL/TP 1:2, single-click placement with entry at clicked point and TP/SL properly above/below.
   - Commit `75a22e0`: `engine.js` `buildPositionAt()` places entry exactly at click, pixel risk/reward scaled/clamped near pane edges, shared right edge flips near right edge; single click creates drawing and resets tool; Space+B/S reuse helper; README updated.
3. User requested editable Fibonacci levels (add/remove ratios in properties).
   - Commit `5b0b1c1`: `tools.js` FIB limits/helpers (`normalizeFibLevels`, `fibLevelsFor`), default `fibLevels`, fib capability; `painter.js` uses per-drawing levels; `engine.js` reset restores defaults; blade pin/new fib section chips + add input + validation; `workspace.js` add/remove handlers; `chart.css`; `DrawingService` validates `settings.fibLevels`; tests added.
4. User asked default horizontal & vertical line color: first light red, then corrected to the grey they used.
   - Commit `ceb6d78` changed both to light red `#f87171`; commit `c14372c` changed both to grey `#64748b` in `tools.js` + engine fallback + README.
5. User asked whether cursor should change contextually according to drawings; requested update.
   - Commit `ba5a6d2`: discovered lightweight-charts v5 primitive hitTest expects `{cursorStyle, externalId, zOrder}`, not legacy `cursor`; `engine.js` added `bodyCursor()`, `handleCursor()`, `hoverItem()` and fixed `hitTestPrimitive()`. Live verified cursors: tool crosshair/text, h/v axis resize, diagonal handles, grab/grabbing.
6. User requested the tool above T (brush) use a pencil icon, black default, slightly thinner default but editable thicker.
   - Commit `a1fef3b`: pencil SVG, aria/title/label `Pencil`, brush default color `#0f172a`, width `1`, hint uses label; README updated.
7. User moved Pencil to first dock position, then corrected: cursor should stay first and Pencil second.
   - Commit `2295160` then corrected by commit `c8f1db2`: order `Cursor, Pencil, separator, Trend line, ...`.
8. User requested new pin point tool: click anywhere, show compact price + date/time marker.
   - Commit `cbe536a`: added backend `DrawingTool::PinPoint = 'pin_point'` ([1,1]), tools/painter/engine support, map-pin marker + two-line price/date-time badge, hit test/quick edit/move cursor, validation/tests. Live verified and screenshot.
9. User requested pin settings to toggle price/date/time independently with adaptive box.
   - Commit `5f41efa`: settings `showPrice/showDate/showTime` default true; new `pin` properties section switches; adaptive `pinPointLayout()` (single/two line or marker-only), reset, server bool validation; fixed rapid update race in `persistUpdate` with per-drawing `updateQueues`/`updateVersions` WeakMaps; tests/README.
10. User requested pin info box color, and location around pin (top/right/bottom/left) with default top.
    - Commit `dd023e5`: `labelBg` palette + custom color/readout (auto dark/light contrast via `isLightHex`), `labelPosition` default `top`, all four positions, edge clamping, reset/validation/UI/tests.
11. User requested auto horizontal & vertical lines at the pin point, with separate buttons and independent colors.
    - Commit `94dd220`: settings `showHLine`/`showVLine` default false, `hLineColor`/`vLineColor` default `#64748b`; blade "Auto lines at pin" two rows with toggle + color input + hex readout; workspace listeners/sync; painter draws full-width/height lines behind pin; reset restores; server validates flags/hex; tests/README. Live verified red HR + blue VR crossing at pin, Reset/restore/persistence, cleanup.
12. User requested planning (no dev yet) for multi-provider stocks/market data: crypto/Indian/forex from Binance/Fyers/Exness, live search with provider filters All/Fyers/Binance/Exness. Researched current architecture and proposed phased plan. Used `ask_user`; user decisions:
    - `provider_order = binance_exness_first`
    - `fyers_mode = admin_shared`
    - `search_strategy = hybrid`
    - `fyers_segments = NSE Equity, NSE Indices, NSE F&O, BSE Equity, MCX Commodity, Currency`
    - Saved in `planning_notes` id123 `step-42-plan` status captured.
13. User requested planning for 1-second/tick-based charts for bot trading + AI integration (model picker DeepSeek/Gemini/ChatGPT/Claude/Auto selection), magical prompt box for chart features/pattern-from-image/FVG marking, drawings list latest→previous with edit/delete. Discussed detailed plans and saved `planning_notes` id124 `step-43-plan` captured.
14. User asked whether current drawing concept supports AI-driven markings or needs update. Explained data-coordinate drawings are already AI-friendly; need action/tool layer, batch API + metadata, optional `fvg_zone`/`candle_marker` tools, deterministic scanners, drawings manager, model gateway.
15. Latest user request (current, work not started): "okkk mtlb ki possible h okkk great to sbse phle to overall specially ye sbhi marking chart timeframe wgera se related sab kuch iss trh se update krlo ki hum ai k according chart pe marking ya drawings plot kr paye" → implement foundation for AI plotting/markings. Research done on controllers/routes/services/engine undo-redo/API; implementation not yet made.
</history>

<work_done>
Completed commits (all pushed on `main`; clean working tree before current task):
- `75a22e0` — long/short single-click 1:2 SL/TP placement (`buildPositionAt`)
- `5b0b1c1` — editable Fibonacci levels
- `ceb6d78` → `c14372c` — horizontal/vertical line default grey `#64748b`
- `ba5a6d2` — contextual cursors for drawings/handles
- `a1fef3b` — pencil icon / black thin default (`#0f172a`, width 1)
- `2295160` → `c8f1db2` — dock order Cursor first, Pencil second
- `cbe536a` — pin point tool with price/date-time marker
- `5f41efa` — adaptive price/date/time pin toggles + update queue race fix
- `dd023e5` — pin info box color + top/right/bottom/left position (default top)
- `94dd220` — pin auto HR/VR lines with independent colors/toggles

Current state:
- Latest commit `94dd220`; app working and verified live after each feature.
- Planning notes in session SQLite: latest feature note id122 `step-41`; planning notes id123 (`step-42-plan`, provider decisions), id124 (`step-43-plan`, tick/AI/drawings manager plans), both status `captured`.
- Latest request foundation for AI markings has only been researched; no files changed yet.
- Shared browser active tab id `5553de77-0d0b-4ef1-ae7b-b0d56d9e4af7` at `http://127.0.0.1:8010/trader/chart`; at last check existing user drawings were id182 (brush) and id184 (pin_point). Temporary test drawings get cleaned up by specific ID, never delete user drawings.
- Background services (MT5 bridge PID etc., Vite dev, artisan serve 8010) should stay running; verify before assuming ports.

Latest research findings for implementation:
- Backend routes in `routes/web.php` auth group `/chart/data`: GET instruments, GET candles, GET/POST `/drawings`, PUT/DELETE `/drawings/{drawing}`. No batch endpoints yet.
- `ChartDrawingController`: `store` only accepts `instrument_key,tool,points,settings,timeframe`; `update` accepts `points,settings,timeframe`.
- `ChartDrawing` model fillable `user_id,instrument_key,tool,points,settings,timeframe`; `toPayload()` returns `id,tool,points,settings,timeframe` only (no `created_at`/meta).
- `chart_drawings` migration has `id,user_id,instrument_key(40),tool(32),points json,settings json,timeframe string8 nullable,timestamps`; no metadata columns.
- `DrawingService`: list/create/update/delete; `sanitizeSettings` already validates color/labelBg/labelPosition/hLineColor/vLineColor/width/fill/amount/modes/flags/fontSize/text/fibLevels; `create` checks max per instrument (default 500). No batch methods/meta.
- `resources/js/chart/api.js`: `fetchCandles`, `requestJson`, `fetchDrawings`, `createDrawing`, `updateDrawing`, `deleteDrawing`; no batch calls.
- Engine `createDrawing(tool, points, settings, options={})` creates local temp-id drawing and action `{type:'create',drawing:clone}`; `persistCreate` saves single; `remapId` updates `action.type==='update'` and `action.drawing.id`; `undo/redo/applyAction` currently supports `create`, `delete`, `deleteAll`, `update`; `recreate(action,snapshot)` copies only tool/points/settings/timeframe (no meta); `persistUpdate` serialized queue with versions implemented; `deleteAll` existing snapshots.
- `tools.js` `normalizeDrawing()` currently returns only `id/tool/points/settings/timeframe`; `cloneDrawing()` spreads extra fields if present. Current `DRAWING_TOOLS` has 12 tools incl. `pin_point`, `brush` (label Pencil); no `fvg_zone`/`candle_marker`.
- `DrawingTool` enum currently has 12 cases incl. `PinPoint`; pointRange rules 1/2/3/brush.
- `painter.js`: `minimumPoints`, `TWO_POINT_TOOLS`, painter switch; helpers `pinPointLayout`, `formatPinDate/Time/DateTime`, `hexToRgba`, `pin` paint. Need add new AI tools.
- `workspace.js`: shared chart instance exposed as `root.chartWorkspace` on `[data-chart-workspace]`; existing engine + UI + prop sync; no programmatic AI action/context API yet. Chart context data available from `this.instrument`, `this.timeframe`, `this.candles`, `this.digits`, `this.engine.drawings`, `this.chart.timeScale().getVisibleLogicalRange()`.
</work_done>

<technical_details>
- Environment: Windows PowerShell 5.1; cwd `E:\laragon\www\mijan\app.mijan.live`; git repo actually exists despite environment note; branch `main`; verify `git rev-parse HEAD == origin/main` after push.
- Build/test commands: `php artisan view:clear; npm run build`; `php artisan test --compact; if ($?) { vendor\bin\pint --test }`. Test counts after `94dd220`: 152 tests, ~3323 assertions (earlier values 151/3275 etc.; latest likely 152/3323). Pint/build pass.
- Drawings are data-coordinate anchored `{time: unixSeconds, price: float}`; data stays glued across zoom/timeframe. Persistence optimistic with `/chart/data/drawings` endpoints. Settings per tool; `DrawingService` sanitizes server-side. Max 500 drawings per instrument config.
- Engine custom `DrawingLayer` attached as lightweight-charts series primitive; painter receives `env` with mapper/digits/dark/paneWidth/paneHeight/insetLeft/priceLabel/timeLabel. `paintDrawing` switch handles tools; hit testing uses `projectPoints`; quick edit anchor via `publishQuickEditAnchor`.
- lightweight-charts v5 primitive `hitTest(x,y)` must return `PrimitiveHoveredItem` with `cursorStyle`, `externalId`, `zOrder` (and optional distance/priority). Fixed in `ba5a6d2`; cursor rules: active drawing tool `crosshair`, text tool `text`, horizontal line `ns-resize`, vertical `ew-resize`, 2-point handles diagonal resize (`nwse-resize`/`nesw-resize`), position/brush/pin/text handles `move`, body `grab`/`grabbing`.
- `persistUpdate` race fixed with `this.updateQueues`/`this.updateVersions` WeakMaps; serializes per drawing, stale response ignored by version, final server state latest. Important when rapid toggle changes occur.
- Pin point settings currently: defaults include `showPrice:true, showDate:true, showTime:true, labelBg:'#0f172a', labelPosition:'top', showHLine:false, showVLine:false, hLineColor:'#64748b', vLineColor:'#64748b'`; `pinPointLayout(ctx, point, env, settings)` returns null when all text flags false, otherwise adaptive one/two-line box + chosen side with clamp; paint pins auto lines behind marker. Server validates flags and hex colors.
- Browser live testing quirk: active integrated fresh page viewport at ~650×770 DPR1.25 (but can change); Playwright `page.mouse` coordinates are scaled oddly (~0.3886 factor: requested 300 → clientX 116.58 for 650 viewport). Calibrate with temporary pointermove probe `e.clientX / 300`, divide desired CSS coords by factor for real mouse moves. Locator clicks may be intercepted by canvas/backdrop due scaling; use calibrated mouse or DOM `el.click()`/dispatch events for checkbox tests. `document.visibilityState` visible. `[data-chart-workspace]` root has `root.chartWorkspace` instance.
- ffmpeg installed for Playwright record-video at `%LOCALAPPDATA%\ms-playwright\ffmpeg-1011\ffmpeg-win64.exe`; session files dir has old `fibonacci-levels-demo.*` artifacts; not relevant unless recording again.
- Current repo market-data foundation (for later provider work): `MarketDataProvider` contract (`code`, `fetchCandles`, `fetchQuote`), `MarketDataManager` resolves `config('market.providers.{code}')`, existing `BinanceProvider` (public `data-api.binance.vision`, klines/bookTicker, 1000 candles/request) and `ExnessProvider` (local MT5 bridge `http://127.0.0.1:8765`, symbol_map XAUUSD→XAUUSDm, `/rates`, `/quote`). `DataSource`/`Symbol` DB tables; `ChartDataService::instruments()` lists active DB symbols + accessible datasets; `TimeframeAggregator`; MySQL `MarketCandle`; `LiveRecorder`/`market:collect` polls; current template base timeframe `1m`; timeframe parser supports standard + custom minutes/hours/days/weeks/months/years (no seconds/tick yet). No Fyers adapter yet.
- Locked multi-provider plan (id123): Binance + Exness first then Fyers; Fyers admin shared OAuth data connection (encrypted token server-side, expiry/reconnect); hybrid search local catalog first + provider live fallback; Fyers all segments NSE Equity/Indices/F&O/BSE Equity/MCX Commodity/Currency. Later phases catalog sync (Binance exchangeInfo, Exness bridge symbols), search endpoint with provider filter, on-demand backfill, active symbol live feed, Fyers adapter.
- Locked tick/AI plan (id124): small timeframes seconds/tick later; current canonical `1m` needs per-provider/symbol capable base (1s/tick), dedicated tick store/retention/WebSocket/replay, lightweight-charts UTCTimestamp seconds limitation (sub-second/tick needs custom renderer/mode); AI model gateway with Auto/DeepSeek/Gemini/ChatGPT/Claude, server-side keys, capability routing/fallback; magical prompt box + safe tool/function calling over chart (find_candles patternSpec, find_fvg, create/update/delete/list/focus drawings, change symbol/timeframe); deterministic local scanners; image pattern → vision extracts criteria → local scan; preview/confirm/undo for destructive/bulk actions; drawings manager latest→previous with edit/delete; proposed order after multi-provider Phase1/2: Drawings Manager → AI tool layer/model gateway/prompt UI/FVG/candle scan → 1s timeframe → tick/sub-second infra; AI is analytics/action copilot, bot execution separate later.

Current task implementation plan (not yet coded):
Backend:
- New migration add `source` string(16) default `user`, `group_id` string(64) nullable, `label` string(120) nullable to `chart_drawings` (plus maybe index user+instrument+source).
- `ChartDrawing` fillable/casts/payload include these + `created_at` ISO.
- `DrawingTool` add `FvgZone='fvg_zone'` (2 points) and `CandleMarker='candle_marker'` (1 point).
- `DrawingService`: accept metadata fields in create/update, sanitize `source` in user/ai, `group_id`/`label` lengths; add `createBatch` (max maybe 100, transaction, all validated before insert, total limit check) and `deleteBatch` (owned ids only); validate new settings (`direction` bullish/bearish for fvg, bullish/bearish/neutral for candle marker; optional `label` max ~80, `pattern` max ~60; existing color/fill/width/flags). Add controller/routes POST `/chart/data/drawings/batch`, DELETE `/chart/data/drawings/batch` before dynamic routes. Tests for batch create/delete/meta + new tool validation/page markers.
Frontend:
- `tools.js`: add defs/styles/coords/defaultSettings for `fvg_zone` (2 points; label FVG zone; color default green; fill/direction) and `candle_marker` (1 point; label Pattern; color amber; direction/pattern/label); `normalizeDrawing` preserve meta fields (`source,group_id,label,created_at`); defaults/meta.
- `painter.js`: add `paintFvgZone` (translucent box + border + label pill, respect color/direction/label/fill), `paintCandleMarker` (small marker/arrow + compact text pill, direction), marker label layout/hit helper; add fvg to `TWO_POINT_TOOLS`, switch cases.
- `engine.js`: hit test/quick-edit/cursor for fvg/candle marker; metadata on drawing objects; `listDrawings` serializable; `createDrawingsBatch(items, options)` creates local temp drawings in one undoable `createBatch` action and persists via batch API; `persistCreateBatch` handles id remap/meta; update `remapId`/`applyAction` for `createBatch` undo/redo; `recreate` copies meta; batch delete/update helpers; expose safe AI action methods perhaps via workspace.
- `api.js`: `createDrawingsBatch`, `deleteDrawingsBatch`.
- `workspace.js`: add AI-facing API methods on ChartWorkspace (e.g. `getChartContext()` returning instrument/timeframe/digits/candles/recent slice/visible range/drawings summary; `aiListDrawings()`, `aiCreateDrawings(items, meta)`, `aiUpdateDrawing(id, patch)`, `aiDeleteDrawings(ids)`, `aiFocusDrawing(id)`, maybe safe `aiSetTimeframe`/`aiSetInstrument`); ensure timeframe/instrument methods discovered; no actual LLM gateway yet in this foundation step.
- README + tests; verify live with temporary AI-created FVG/candle markers via engine/workspace action API (batch create, undo/redo, persistence, delete cleanup), preserving user drawings 182/184.
Next steps after foundation: Drawings Manager UI (metadata/latest order), then AI model gateway/prompt box/tool routing/scanners (FVG/candle pattern), then seconds/tick timeframes; multi-provider catalog/search per id123.
</technical_details>

<important_files>
- `resources/js/chart/drawings/engine.js` — central drawing state/painter target/pointer/undo/redo/persistence; currently needs batch create/meta/AI tools support; `createDrawing` ~1874, `applyAction` ~2115, `persistCreate` ~1960, `persistUpdate` ~2022, `recreate` ~2200, `remapId` ~1937.
- `resources/js/chart/drawings/tools.js` — tool registry, defaults, `FIB_LEVELS`, `normalizeDrawing`/`cloneDrawing`, `TOOL_STYLE`, `TOOL_COORDS`; currently 12 tools; add fvg/marker + metadata.
- `resources/js/chart/drawings/painter.js` — custom canvas renderer; pinPointLayout/pin paint ~688-870; switch ~849; add new tools/helpers.
- `resources/js/chart/workspace.js` — ChartWorkspace class; `root.chartWorkspace`; chart setup, engine host callbacks (`initDrawingEngine` ~1327), props panel (~1820+), pin controls, timeframes/instruments; add AI action/context API.
- `resources/js/chart/api.js` — XHR API client; add batch drawing endpoints.
- `resources/views/livewire/common/chart/chart-page.blade.php` — toolbar/dock order (Cursor, Pencil, Pin point, separator, rest), properties popup with pin/fib/color/position/auto-line controls; may add new AI tool markers/properties and Drawings Manager later.
- `app/Enums/DrawingTool.php` — add FvgZone/CandleMarker + pointRange.
- `app/Models/ChartDrawing.php` — add fillable/meta/toPayload created_at.
- `app/Services/Chart/DrawingService.php` — validation/CRUD; add meta/batch/new tool settings.
- `app/Http/Controllers/Chart/ChartDrawingController.php` + `routes/web.php` — add batch routes/controller methods.
- `database/migrations/2026_12_24_000009_create_chart_drawings_table.php` — existing schema; add new migration for metadata columns.
- `tests/Feature/Chart/ChartDrawingApiTest.php` — existing drawing API tests; add batch/meta/new tool tests.
- `tests/Feature/Chart/ChartPageTest.php` — page marker assertions; add new markers if any.
- `README.md` — feature documentation; update for AI foundation/new tools/batch behavior.
- `resources/js/chart/workspace.js` supporting chart services: `resources/js/chart/quote-layer.js`, `resources/js/chart/drawings/mapper.js`, `position.js`, `geometry.js`, `layer.js`.
- Market data planning reference files: `config/market.php`, `app/Services/MarketData/MarketDataManager.php`, `Contracts/MarketDataProvider.php`, `Providers/BinanceProvider.php`, `Providers/ExnessProvider.php`, `app/Services/Chart/ChartDataService.php`, `app/Models/{DataSource,Symbol,MarketCandle}.php`, `database/seeders/MarketDataSeeder.php`, `ExnessSymbolSeeder.php` (read-only research so far).
- Session storage: `c:/Users/Administrator/.copilot/session-state/013ae3b9-af2c-40f7-ab8d-f8e432908964/files/` (screenshots/artifacts); SQLite `planning_notes` latest ids 123/124.
</important_files>

<next_steps>
Immediate next steps for current user go-ahead:
1. Implement backend foundation: migration meta columns, model payload, new `fvg_zone`/`candle_marker` enum + service settings validation, `createBatch`/`deleteBatch` service/controller/routes, tests.
2. Implement frontend foundation: tools defs/meta normalization, painter for FVG zone and candle marker, API client batch helpers, engine batch create/undo/redo/metadata + hit-test/cursor/quick-edit, workspace AI action/context API.
3. Update README; run `php artisan view:clear`, `npm run build`, `php artisan test --compact`, `vendor\bin\pint --test`.
4. Live verify in active shared tab with temporary AI batch drawings (FVG + candle markers): create via workspace/engine API, confirm data coords/render/persistence/undo/redo/delete, screenshot if useful; clean only temporary drawings, preserve user drawings 182/184.
5. Commit + push with trailer; insert next SQLite planning note (likely id125 `step-42`/next) documenting work/commit.
After this foundation, next planned tracks (not now unless user asks): Drawings Manager list UI, AI model gateway/prompt box/tool routing/scanners, 1s/tick timeframes, multi-provider catalog/search + Fyers.
</next_steps>