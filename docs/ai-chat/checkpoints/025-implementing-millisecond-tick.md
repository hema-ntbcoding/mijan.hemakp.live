<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine 3 + lightweight-charts v5 trading platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). User speaks Hinglish and expects full implementation, live verification in shared browser page `9445af48-6cfa-4a96-bbbb-881c6bb48790`, tests/Pint/Vite build, README updates, PWA version bump, commit + push with `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.

Recent arc completed: expanded seconds/minutes presets, full Time/Ticks/Range candle types from raw ticks, quote pill countdown for all modes, expanded tick presets, replay availability + Time handoff. **Current uncommitted task (in progress)**: add milliseconds-accurate replay support for Ticks/Range candles in replay toolbox/API/backend, with seconds+ms input and ms replay cursor display.
</overview>

<history>
1. **Seconds presets expanded + custom unit dropdown** — commit `6872535`, PWA 1.0.55
   - Default seconds presets `1s,2s,3s,4s,5s,10s,12s,15s,20s,30s,45s`; native custom unit select replaced with shared `<x-dropdown>` (Seconds→Years), hidden input + `input` event sync; live verified 7s custom; tests 33 pass.

2. **Minute presets mirror + full timeframe labels** — commit `3779ccf`, PWA 1.0.56
   - Minutes presets `1m,2m,3m,4m,5m,10m,12m,15m,20m,30m,45m`.
   - Added `formatTimeframeLabel` JS + Blade `$tfDisplayLabel`; trigger/popup header show full labels e.g. `1 Minute`, `12 Minutes`, `2 Hours`, `1 Second`; preset chips remain tokens. Live verified 12m/2h/1s.

3. **Time / Ticks / Range candle types** — commit `afe5ec0`, PWA 1.0.57
   - New `MicroCandleService` builds UTC-day-anchored tick bars and range bars from raw `market_ticks`.
   - Config `market.candle_types`: ticks presets/default/min/max, range presets multipliers/auto base factor; later tick presets expanded.
   - API `candle_type=time|ticks|range` + `candle_size`; response includes candle_type/candle_size; lazy before/after + live polling.
   - UI `<x-dropdown>`? No: candle type tabs Time/Ticks/Range + panels in timeframe drawer; Ticks presets, Range instrument-aware auto range presets; trigger/header show `100 Ticks`, `Range 1.000`.
   - Replay guard added: Ticks/Range rejected with message; selecting non-time exits replay; countdown disabled micro (later changed).
   - Live verified XAUUSD ticks/range/auto range/cross-day/lazy history; tests `MicroCandleTest`, full suite 283 pass (also fixed stale `TimeframeTest` which still expected `1s` rejected), Pint, PWA 1.0.57.

4. **Quote pill countdown for Ticks/Range** — commit `da43b33`, PWA 1.0.58
   - `quote-layer.js` general countdown modes: time `mm:ss`, ticks `15 ticks`, range `0.073 left`; progress ring & amber urgency (last 10s / last 10% ticks or range).
   - `workspace.js` `updateCountdown()` branches micro; live verified values/screenshot amber range pill.

5. **Expanded tick presets** — commit `47c68a9`, PWA 1.0.59
   - Ticks presets now `[5,10,25,50,100,250,500,1000,2000]`, min 5, default 100; updated fallback arrays/config/tests/README; live verified 5 ticks → 300 bars.

6. **Replay availability + Time handoff** — commit `6b7bfc4`, PWA 1.0.60
   - New `GET /chart/data/replay/availability`; response `available`, `in_bounds`, min/max, `nearest_before/after`; popup status pill green/amber/rose + `Use nearest` button; Start disabled on invalid/missing; backend service validation in `performReplayStart` also.
   - `replayBounds` now returns `previous` real 1m candle for Latest default.
   - Non-time/seconds replay auto-switch to Time on Start; popup note.
   - Live verified default available, weekend missing + nearest, Use nearest, start replay, Ticks→auto switch; full suite 287 pass / 4894 assertions; Pint; push.

7. **CURRENT TASK (uncommitted, mid-implementation)**: user: "ab to humare pass ticks ki candles h to unki bhi replay ho skta h ... second ya milliseconds ka concept bhi hona chahiye ... replay me tools box me"
   - Goal: support replay for **Ticks and Range** candles with millisecond accuracy in replay toolbox/API/backend, instead of auto-switching them to Time.
   - Backend pieces mostly edited (not yet tested/built). Frontend only partially edited (API client + constructor state/refs + Blade ms input/badge); workspace logic/methods still need major updates.
</history>

<work_done>
**Committed prior work (`6b7bfc4`, PWA 1.0.60):**
- `ChartDataService::replayAvailability`, `replayBounds.previous`, controller route `/chart/data/replay/availability`, route name `chart.data.replay.availability`; `ChartPage` config `replayAvailabilityUrl`.
- Replay popup status/`Use nearest`/type note; `workspace.js` availability methods, `performReplayStart` validation; `fetchReplayAvailability` api; CSS pills; tests `ChartReplayTest` availability/previous, permission test, ChartPageTest source/markup.

**CURRENT UNCOMMITTED EDITS for ms Ticks/Range replay:**
- `config/market.php`: `candle_types.replay_tick_tolerance_ms => 2000`.
- `app/Services/Chart/MicroCandleService.php`:
  - imports `Cache`; added `private array $dayCache = []`.
  - `buildDayBars` finalized bar now includes `open_msc`, `close_msc` plus internal `_start_msc`, `_end_msc`; normal `candles()` output strips only internal keys → micro candles now carry `open_msc`/`close_msc`.
  - Added `replayBounds(Symbol): array{min_ms,max_ms}` from `market_ticks`.
  - Added `replayAvailability(Symbol, int $atMs)`: exact tick + nearest before/after ms + tolerance config → `min_ms,max_ms,in_bounds,available,nearest_before_ms,nearest_after_ms,tolerance_ms`.
  - Added `replayCandles(Symbol, type, size, asOfMs, limit, beforeMs)`: uses `fullDayBars`, includes completed bars `close_msc <= cutoffMs`; `next_time_ms` = first completed bar close > asOfMs; `has_more` via tick before oldest `open_msc`; returns candles/has_more/next_time_ms/candle_size.
  - Added `fullDayBars(...)` with per-request `dayCache` + Laravel `Cache::get/put` (`micro_day_v1:{key}`, TTL 300s) only if bars count <=15000.
- `app/Services/Chart/ChartDataService.php`:
  - `replayBounds(..., string $candleType='time', int|float|string|null $candleSize=null)`: micro branch returns `unit:'ms', min,max,previous,min_ms,max_ms,previous_ms,*_iso`; time branch unchanged plus currently does NOT yet return `candle_type/candle_size` (planned check; need add for cache matching).
  - `replayAvailability(..., candleType, candleSize, ?int $atMs=null)`: micro branch returns `unit:'ms', at_ms, available,in_bounds, min_ms/max_ms, nearest_before_ms/nearest_after_ms, ...`; time branch adds `unit:'s'`.
  - `replayCandles(..., candleType, candleSize, ?int $asOfMs=null, ?int $beforeMs=null)`: micro branch validates symbol/access, calls `micro->replayCandles`, returns payload with `candle_type/candle_size/candles/has_more/replay` metadata (`mode,unit:'ms',as_of,as_of_ms,bucket_start_ms,bucket_end_ms,remaining_seconds:0,partial:false,base_step_seconds:0,timeframe_minutes:0,next_time,next_time_ms`). Time branch unchanged (still rejects seconds timeframe).
- `app/Http/Controllers/Chart/ChartDataController.php`:
  - `replay` validation added `as_of_ms`, `before_ms`, `candle_type`, `candle_size`; passes extras to service.
  - `replayBounds` validation/passes candle_type/size.
  - `replayAvailability` validation/passes `at_ms`, candle_type/size.
- `resources/js/chart/api.js`:
  - `fetchReplay` now accepts/query-sends `asOfMs`, `beforeMs`, `candleType`, `candleSize` (as_of still sent as floor seconds).
  - `fetchReplayBounds(url,instrument,{candleType,candleSize})`.
  - `fetchReplayAvailability(url,instrument,at,{atMs,candleType,candleSize})`.
  - **Check for syntax/duplicate/typo** after edits (node --check later).
- `resources/views/livewire/common/chart/chart-page.blade.php`:
  - Replay widget badge now wraps text in `<span data-chart-replay-badge-label>Replay</span>`.
  - Replay popup datetime block changed to flex with `datetime-local` and `data-chart-replay-ms-wrap` + `data-chart-replay-ms` number input (0-999, value 0), hidden by default; label hint `Time: minute · Ticks/Range: seconds + ms`.
- `resources/css/chart.css`: added `.chart-replay-note.is-info` light/dark style.
- `resources/js/chart/workspace.js`: ONLY partially edited:
  - Constructor replay refs added: `replayMsInput`, `replayMsWrapEl`, `replayBadgeLabelEl`.
  - `replayState` added `mode:'time'`, `cursorMs:null`, `nextTimeMs:null`, `bucketStartMs:null`, `bucketEndMs:null`.
  - **All other workspace logic still old** (see next steps).
- Tests/README/PWA NOT yet updated for current task.

**Existing committed behavior from prior task likely needs modification:**
- `performReplayStart` currently auto-switches Ticks/Range to Time and rejects seconds; must now allow Ticks/Range replay (only auto-switch seconds timeframe to 1m).
- `syncReplayTypeNote` currently says Ticks/Range replay nahi chalta; must change to ms info for micro.
- `replayBounds` time branch needs `candle_type`/`candle_size` maybe for JS cache matching; micro branch should include `candle_type`,`candle_size` too.
</work_done>

**Frontend plan for remaining `workspace.js` work (designed, not yet coded):**
- Helpers:
  - `isMicroReplayMode()` = `this.candleType==='ticks'||this.candleType==='range'`; `isMicroReplayActive()` = `['ticks','range'].includes(this.replayState.mode)`.
  - `formatReplayUtcMs(ms)` → `18 Dec 2026 21:57:03.480 UTC`; `formatReplayUtcMsCompact(ms)` → `18 Dec 21:57:03.480`; `formatReplayClockSecMs(ms)` → `03.480`.
  - `datetimeLocalFromMs(ms)` → `new Date(ms).toISOString().slice(0,19)`; `datetimeLocalFromEpoch(sec, withSeconds=false)` slice 0,19 when micro.
  - `getReplayInputMs()` = `epochFromReplayInput(input.value)*1000 + (micro ? clamp(msInput.value,0,999) : 0)`; null invalid.
  - `setReplayInputFromMs(ms)` sets datetime-local (micro `slice(0,19)`, time `slice(0,16)`) and ms input (micro ms%1000 else 0).
  - `syncReplayInputPrecision()`: show/hide `replayMsWrapEl`; datetime input `step = micro?'1':'60'`; normalize current value (micro append `:00` if length16; time truncate seconds if >16 and zero ms); reset ms to 0 for time.
  - `syncReplayTypeNote()`: for micro note info class (`chart-replay-note is-info`) e.g. `Ticks replay · milliseconds precision — Step next tick bar reveal karta hai.`; seconds still warning auto-switch; call precision sync.
  - `defaultReplayStartValue(bounds)`: if `bounds.unit==='ms'` return `bounds.previous_ms ?? max(min_ms, max_ms-1000)`; else existing `previous ?? max-60` seconds. Keep `defaultReplayStartTime(bounds)` time seconds for AI or adapt AI default path.
- Popup/availability:
  - `openReplayPopup`: call `syncReplayTypeNote()` (includes precision); load bounds then set default via `setReplayInputFromMs`/value; queue check.
  - `loadReplayBounds`: cache must match instrument + mode/candle_type/candle_size; call `fetchReplayBounds(...,{candleType: micro?this.candleType:'time', candleSize: micro?this.candleSize:null})`; populate uses ms formatting/min/max/default when payload.unit==='ms'; replayRangeEl shows ms format.
  - `applyReplayQuick`: use ms bounds when unit ms; `oldest=min_ms`, `1y=max(min_ms,max_ms-365*86400*1000)`, `latest=defaultReplayStartValue`; set via `setReplayInputFromMs`; queue check.
  - `checkReplayAvailability`: compute `pickedMs=getReplayInputMs()`; call `loadReplayAvailability(pickedMs)`; render payload.
  - `loadReplayAvailability(value)`: micro = isMicroReplayMode; call `fetchReplayAvailability(url,instrument, micro?floor(value/1000):floor(value), {atMs: micro?value:null, candleType: micro?this.candleType:'time', candleSize: micro?this.candleSize:null})`.
  - `nearestReplayCandidate(payload)`: use `_ms` fields + `at_ms` when `payload.unit==='ms'`, otherwise seconds fields; returns value in payload unit.
  - `renderReplayAvailability`: branch unit ms formatting; available text `✓ Tick data available · <formatUtcMs(at_ms)>`; missing nearest before/after ms formatting; outside range min_ms/max_ms formatting.
  - `useNearestReplayTime`: candidate in payload unit → `setReplayInputFromMs` if ms else set datetime-local from epoch seconds; hide error, check.
  - `replayMissingDataMessage(payload)`: format nearest with ms helper when unit ms; mention Use nearest.
- Input listeners in `initReplay`: add `replayMsInput` `input`/`change` → hide error, queue check; existing input listeners okay.
- `performReplayStart(picked, {speed=null, autoPlay=false, asMs=null}={})`:
  - `micro = this.isMicroReplayMode()`; `startSec=floor(Number(picked))`; `startMs = asMs != null ? floor(Number(asMs)) : startSec*1000`.
  - bounds check using `bounds.unit==='ms'` values min_ms/max_ms vs startMs, else min/max vs startSec (format range with ms when ms).
  - availability fetch `loadReplayAvailability(micro ? startMs : startSec)`; check in_bounds/available → error colored/format ms.
  - Do NOT auto-switch Ticks/Range to Time anymore. Only if `!micro && this.isSecondsTimeframe()` set timeframe/timeframeToken `'1m'` and switched flag; syncToolbar.
  - set `replayState.mode = micro ? this.candleType : 'time'`; `cursor = micro ? null : startSec+60`; `cursorMs = micro ? startMs : null`; reset `nextTimeMs/bucketStartMs/bucketEndMs`.
  - `loadReplaySnapshot({limit: INITIAL_LIMIT, asOf: micro?floor(startMs/1000):replayState.cursor, asOfMs: micro?startMs:null, initial:true})`.
  - failure restore if switchedForReplay.
- `startReplayFromInput`: compute inputMs/getReplayInputMs; `performReplayStart(floor(inputMs/1000), { asMs: micro?inputMs:null })`.
- `controlReplayForAi`: for micro default start use `defaultReplayStartValue(bounds)` and pass `asMs`; current AI seconds path should convert to ms when micro; adapt carefully.
- `loadReplaySnapshot`:
  - determine micro via `replayState.mode`; args `asOfMs` param; request `fetchReplay` with `asOf`, `asOfMs`, `candleType: micro?replayState.mode:'time'`, `candleSize: micro?this.candleSize:null`, `before`/`beforeMs`.
  - meta handling: micro → `cursorMs=Number(meta.as_of_ms ?? targetAsOfMs)`, `nextTimeMs=meta.next_time_ms ?? null`, `bucketStartMs=meta.bucket_start_ms ?? null`, `bucketEndMs=meta.bucket_end_ms??null`, `mode=meta.mode||replayState.mode`, `cursor=null`, `remainingSeconds=0`, `partial=false`; time → existing fields.
  - `payload.candle_type` maybe ensure candleType stays; don't overwrite `this.candleType` wrongly (current snapshot only sets timeframe).
- `loadOlder` replay branch: for micro pass `asOf:floor(cursorMs/1000)`, `asOfMs:cursorMs`, `before:null`, `beforeMs:Number(this.candles[0].open_msc)`, `candleType:replayState.mode`, `candleSize:this.candleSize`; for time existing.
- `stepReplay`: branch if `isMicroReplayActive()` → new `stepMicroReplay()`:
  - nextCursorMs = `replayState.nextTimeMs`; if invalid/<=0 → atEnd/playing false/stop timer/sync/update/show toast; return.
  - busy true; sync; fetch `fetchReplay` with `limit:2`, `asOf:floor(nextCursorMs/1000)`, `asOfMs:nextCursorMs`, `candleType:replayState.mode`, `candleSize:this.candleSize`.
  - verify active & seq; incoming sorted; check advance via `close_msc` > lastBefore.close_msc (fallback meta.next_time_ms refetch once similar existing); if none mark atEnd (restore previous state) + toast.
  - merge incoming by `open_msc` (fallback `time`) into `this.candles`, sort time, `applySeriesData()`, focusRecent if autoScroll&&!scrolledBack, refresh levels/fvg/blocks, renderLastLegend, engine.onCandlesChanged.
  - update `replayState.cursorMs=Number(meta.as_of_ms ?? nextCursorMs)`, `nextTimeMs=meta.next_time_ms ?? null`, `bucketStartMs`, `bucketEndMs`, `mode`, `atEnd=false`; sync UI/update countdown.
  - finally busy=false, sync, if playing schedule next tick.
- `updateReplayCountdown`:
  - micro branch: if atEnd → `End`; else if nextTimeMs valid → text `next ${formatReplayClockSecMs(nextTimeMs)}` (e.g. `next 03.480`); title `Next <Ticks|Range> bar close · ${formatReplayUtcMs(nextTimeMs)}`; else End.
  - time branch existing.
- `syncReplayUi`:
  - badge label for micro active = `Ticks`/`Range` else `Replay`.
  - step btn aria-label: micro `Step next tick candle`/`Step next range candle` else `Step one minute`.
  - timeEl micro: active && cursorMs>0 ? `${formatReplayUtcMsCompact(cursorMs)}` with title full `${typeLabel} replay · ${formatReplayUtcMs(cursorMs)}`; time existing.
- `exitReplay`: reset `mode='time', cursorMs=null, nextTimeMs=null, bucketStartMs=null, bucketEndMs=null`; selectInstrument reset similar if sets active false.
- `getReplayStateForAi`: include mode/ms cursor/unit, cursor label with ms when mode micro; existing fields remain.
- `selectTimeframe`: if micro replay active and time selected, set timeframe/token then `return this.exitReplay()` (avoid treating null cursor as seconds); if micro replay active maybe escape.
- `replayState.bounds` reset when switching candle type/instrument? `selectCandleType`/`selectInstrument` should clear bounds or loadReplayBounds cache checks mode will reload; selectInstrument sets bounds=null; selectCandleType currently doesn't reset bounds; update loadReplayBounds cache check includes mode/size so safe, and set `this.replayState.bounds=null` when selecting candle type maybe.
- `formatReplayUtc` time bounds availability etc existing; for micro payload use ms helpers.
- CSS maybe widget countdown fits; verify live.

**Backend tests to add/update (none yet for current task):**
- `MicroCandleTest` or `ChartReplayTest` new tests:
  - replay bounds micro unit ms equals tick min/max; availability micro exact/within tolerance/missing nearest ms/outside; replay micro snapshot returns completed bars with `open_msc`/`close_msc`, `replay.unit='ms'`, `next_time_ms`, `as_of_ms`; before_ms pagination; step/cursor next time; range replay too.
  - Ensure `ChartDataService::replayBounds` time branch still tests pass; `ChartPageTest` maybe markup ms input/badge assertions.
- Existing tests `ChartReplayTest` all passed before current edits; verify after.

**Live browser verification plan after build:**
- Reload page (shared browser page id above; avoid running tests concurrently with browser due view cache rename race!).
- Switch to Ticks (e.g. 100), open Replay popup: verify ms input visible, datetime step=1, availability green with ms status/bounds; use nearest/missing maybe; start replay; verify replay active, candleType remains ticks, timeEl shows `18 Dec 21:57:03.xxx`, badge `Ticks`, countdown `next SS.mmm`, step button reveals next bar with cursor ms increasing, lazy older `loadOlder()` 300→600; play/pause/end; exit replay restores ticks chart.
- Range same check quickly (start replay stays range, ms timestamp/step).
- Time replay still shows minute input/no ms and existing behavior; seconds auto-switch to 1m.
- Restore clean Time 1m state at end; PWA bump 1.0.61; README append replay ms feature; full tests/Pint; commit+push.
- Known quirk: PWA version bump auto reload can throw "Execution context destroyed"; wait/retry evaluate. View cache race if browser+tests parallel; run sequential. Shared browser coordinate/zoom quirk: Playwright locator clicks inside drawer sometimes hit backdrop due zoom; DOM `.click()` via evaluate works for event handlers. Do not have browser open/test concurrent with `php artisan view:clear/view:cache`.
- Backend live route: bridge PID 11244, tick collector PID 16060; DB has 29.9M ticks XAUUSD 2026-08-23→2026-12-24; latest 1m candle `2026-12-24 18:44 UTC`; availability for weekend `2026-12-19T12:00` missing with nearest `18 Dec 21:57` / `20 Dec 23:01`; default latest replay start `2026-12-24T18:43`.

**Potential issues/checks in current partial edits:**
- `api.js` last edit for fetchReplayBounds/fetchReplayAvailability syntax must be checked (`node --check`).
- `ChartDataService::replayBounds` micro branch currently response lacks `candle_type`/`candle_size`; add if JS cache matching uses them. Time branch also lacks; add `'candle_type'=>'time','candle_size'=>null`.
- `MicroCandleService::fullDayBars` uses `Cache` in tests (array driver) and cache values contain arrays; normal micro API output now includes `open_msc`/`close_msc`; existing tests probably unaffected.
- `Cache::put` condition count <=15000; range min sizes could exceed and not cache (okay).
- In `MicroCandleService::replayCandles`, `asOfMs` bounds check rejects outside tick range; frontend validates in_bounds first.
- `MicroCandleService::candles()` existing `candles()` output loop unsets only `_start_msc/_end_msc`, leaving open_msc/close_msc; good.
- Time replay `replayCandles` still returns `candle_type:'time', candle_size:null` (already added earlier); verify response.
</important_files>

<important_files>
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\workspace.js` — central chart/replay logic; partial edits only (refs/state); must implement all micro replay logic described in Next Steps. Key areas: constructor ~lines 220-260, initReplay ~3050, replay availability ~3180-3360, openReplayPopup/loadReplayBounds/populate ~3400-3520, performReplayStart ~1200, loadReplaySnapshot ~3580, loadOlder ~2320, stepReplay ~3760, updateReplayCountdown/syncReplayUi ~3920-4010, exitReplay ~4150, getReplayStateForAi ~1140.
- `E:\laragon\www\mijan\app.mijan.live\app\Services\Chart\MicroCandleService.php` — raw-tick tick/range bar builder + new replayBounds/replayAvailability/replayCandles/fullDayBars; cache; open_msc/close_msc added.
- `E:\laragon\www\mijan\app.mijan.live\app\Services\Chart\ChartDataService.php` — candles micro branch; replayBounds/replayAvailability/replayCandles updated for ms micro; add candle_type/size fields maybe.
- `E:\laragon\www\mijan\app.mijan.live\app\Http\Controllers\Chart\ChartDataController.php` — replay endpoints validation/passing added for ms params.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\api.js` — fetchCandles/fetchReplay/fetchReplayBounds/fetchReplayAvailability; updated for ms params.
- `E:\laragon\www\mijan\app.mijan.live\resources\views\livewire\common\chart\chart-page.blade.php` — replay popup ms input, badge label, availability/type note, candle type panels.
- `E:\laragon\www\mijan\app.mijan.live\resources\css\chart.css` — replay availability/note styles incl `is-info`; quote pill; candle type tabs.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\quote-layer.js` — countdown for time/ticks/range (committed prior).
- `E:\laragon\www\mijan\app.mijan.live\config\market.php` — candle_types config incl replay_tick_tolerance_ms 2000, ticks presets 5..2000, range presets.
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\ChartReplayTest.php` — replay tests; add ms replay/availability tests.
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\MicroCandleTest.php` — micro candle tests/config.
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\ChartPageTest.php` — page markup + JS source tests.
- `E:\laragon\www\mijan\app.mijan.live\public\pwa-sw.js` — currently `APP_VERSION='1.0.60'`; bump after current task.
- `E:\laragon\www\mijan\app.mijan.live\README.md` — append new replay ms bullet and update any old statement that Ticks/Range auto-switch to Time.
</important_files>

<next_steps>
1. Finish `resources/js/chart/workspace.js` micro replay implementation per frontend plan above; also update `selectCandleType`/`selectTimeframe`/`exitReplay`/`getReplayStateForAi`/`loadOlder`/`loadReplaySnapshot`/`stepReplay`/`updateReplayCountdown`/`syncReplayUi`/availability methods for ms.
2. Add `candle_type`,`candle_size` fields to `ChartDataService::replayBounds` time/micro responses if needed for JS bounds cache matching; verify `api.js` syntax with `node --check`.
3. Refresh views + `npm run build`; run focused backend tests and add ms replay backend tests (`ChartReplayTest` for micro bounds/availability/replay snapshot/pagination/next_time_ms/range; update ChartPageTest markup source). Fix any failures (remember Dont run tests and browser concurrently; view cache race causes rename access denied).
4. Live verify in shared browser page `9445af48-6cfa-4a96-bbbb-881c6bb48790`: Ticks replay ms input/status/start/step/older/countdown/badge/time display; Range replay; Time replay unchanged; seconds auto-switch; restore clean `1m` Time state (close popups, replay inactive, saved custom null).
5. Bump PWA `1.0.60` → `1.0.61`; update README with ms Ticks/Range replay details and revise older replay note (no longer auto-switch Ticks/Range); run full `php artisan test --compact`, Pint on changed PHP, `git diff --check`; commit + push with trailer.
</next_steps>