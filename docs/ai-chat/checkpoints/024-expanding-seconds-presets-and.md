<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine 3 + lightweight-charts v5 trading platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). User communicates in Hinglish and expects full implementation, live verification in shared browser page `9445af48-6cfa-4a96-bbbb-881c6bb48790`, tests/Pint/Vite build, README update, PWA version bump, commit + push with `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.

Recent arc: fixed replay lazy history + replay widget UI → researched genuine gold data sources → implemented complete raw Exness tick storage + time-based seconds candles (1s base, 6.74M candles imported/rolled up) + chart seconds timeframes → **current uncommitted task**: expand default seconds presets to `1,2,3,4,5,10,12,15,20,30,45` seconds and redesign custom-timeframe unit dropdown using existing `<x-dropdown>`.
</overview>

<history>
1. **Replay lazy older history fix** — commit `9fa59c7`, PWA 1.0.50
   - User: replay initial data came but older history behind it did not load; also check latest/live.
   - Root cause: `loadReplaySnapshot()` left `viewportReady=false`, so `handleVisibleRangeChange`/`maybePrefetchHistory` never triggered `loadOlder()`.
   - Fix in `resources/js/chart/workspace.js`: after replay snapshot rAF set `gapTrackingReady=true`, `viewportReady=true`, `maybePrefetchHistory()`.
   - Live verified replay 1m 300→600→900 candles, cursor preserved, sorted/no error; 15m 300→600. Latest live 1m/15m already worked; latest API 1h/4h older pagination verified. Added regression test `ChartPageTest::test_replay_snapshot_enables_lazy_older_history_loading`.

2. **Replay widget sizing/placement refinements** — commits `b7146d6`, `1c715d5`, `fab589f`; PWA 1.0.51–1.0.53
   - Countdown compact fit-content (`01:00 left` vs old `1m · 01:00 left`), controls spacing/compact box, fit-content height, bottom clearance 90px + safe-area above Mijan mascot and drawing quick-edit pill.
   - Default width 380→280px; controls centered with ~4.9px gaps; then min resize raised from 50% to **75%**: `REPLAY_WIDGET_BASE_WIDTH=280`, `MIN_WIDTH=210`, `MAX_WIDTH=420`; scale 0.5→0.75 floor on standard sizes (CSS `--rw-scale` clamp 0.5..1.5 still).
   - Live verified desktop `280×69.7 → 210×52.6`, mobile 390 viewport `280×69.7` no mascot/quick-edit overlap.

3. **Gold data research / probes**
   - Local Exness XAUUSD archive: 2017-05-01→2026-12-24, 1m 3,403,594 rows, 1h 56,911, 1D 2,961, 1W 503, plus higher TF; 1m quality: origin backfill/all final/0 bad OHLC/0 zero volume, spread stored every bar (~$0.16–0.40 avg, 2020 max $8).
   - Bridge probes: 1D/W available from 2014-01-14/12; 1m reliable only from 2017-05 (pre-May returns 1 placeholder bar/day or 0); ticks only recent ~Aug24→Dec24 2026. Earlier historical 1m only from secondary providers (Dukascopy etc; different feed).
   - Tick probes: `copy_ticks_range(COPY_TICKS_ALL)` ~250k–590k/day; earliest available around Aug24 2026; Aug21 zero.

4. **Raw Exness tick pipeline + seconds timeframe complete** — commits `3c30dd8` + `9ffccb4`, PWA 1.0.54
   - User requested start/import data/setup ticks + seconds candles + chart time-based support from 1s upward; next step ticks/range candle types later. Implemented full time-based pipeline; imported actual data; live-verified chart seconds.
   - **Import complete:** 29,937,129 ticks `2026-08-23 22:01:30 → 2026-12-24 18:44:59 UTC`, 0 errors; `market_ticks` 2.6GB.
   - **Rollup complete:** 6,741,174 1s candles same range; `market_second_candles` 923MB; DB total ~4.55GB.
   - **Parity:** 241/241 sampled minutes, aggregated 1s bid OHLC exactly matched existing Exness 1m candles (0 mismatch). One sample first minute tick bid matched 1m O/H/L/C exactly.
   - Chart verified live: `1s` (300 candles spacing1, secondsVisible true, latest `2026-12-24 18:44:59Z` close `3636.682` matches 1m), `5s`, `30s`, custom `45s`, lazy older 300→600; restored `1m` (`secondsVisible=false`, original candle). Bridge restarted with new `/ticks` endpoint. Persistent live collector started PID 16060 (`market:collect-ticks XAUUSD --interval=1`, log `storage/logs/tick-collector.out.log`, throttled logs); market closed currently so 0 ticks but ready. Existing `market:collect --interval=5` PID 16900 still running. Tests 69 passed/1012 assertions; Pint/build pass.

5. **CURRENT TASK (uncommitted, mid-verification)** — default seconds presets expanded + custom unit dropdown redesign
   - User asked: "use by default wha pe short me 1,2,3,4,5,10,12,15,20,30,45 seconds ye default me rkho ... or ha wo jo dropdown h na custom wale ka usko thoda better kro redesign krke wo simple sa lag rha h apna x-dropdown use krlo or isko update kro".
   - Edits completed (details in Work Done). Build + Blade view cache already refreshed; tests failed only because old test assertions still expected native `<option>`; those test assertions just fixed but tests not yet rerun. Live browser verification not yet done for this task. README not updated, PWA still 1.0.54, no commit yet.
</history>

<work_done>
**Most recent completed/committed work (PWA 1.0.54, commits `3c30dd8`, `9ffccb4`):**
- `database/migrations/2026_12_26_000022_create_market_ticks_table.php` — `market_ticks` PK `(symbol_id,time_msc,seq)`, `bid/ask/last DECIMAL(18,8)`, `volume`, `volume_real`, `flags`.
- `database/migrations/2026_12_26_000023_create_market_second_candles_table.php` — `market_second_candles` PK `(symbol_id,interval_seconds,time)`, bid OHLC decimal, spread open/high/low/close/avg, tick_volume, real_volume, is_final, origin, timestamps.
- `tools/mt5-bridge/bridge.py` — added `api_ticks()` and `/ticks` route using MT5 `copy_ticks_range(..., mt5.COPY_TICKS_ALL)`; returns compact rows `[time_msc,bid,ask,last,volume,flags,volume_real]`; range padded/filter strictly by `time_msc`. Bridge process restarted PID 11244.
- `app/Services/MarketData/Providers/ExnessProvider.php` — `fetchTicks(Symbol,int fromMs,int toMs): array`.
- `app/Services/MarketData/TickStore.php` — dedupe/insertOrIgnore chunks 2000, seq per time_msc, supports `$seqOffsets` for live boundary.
- `app/Services/MarketData/SecondCandleService.php` — chunked ticks→1s rollup; **bid OHLC** (not mid) matching Exness 1m; spread stats; tick_volume = tick count; upsert chunks 1000; `is_final` by bucket end vs now; chunk aligned to interval; `rollup(symbolId,fromMs,toMs,interval=1,origin='ticks',chunkMinutes=60)`.
- `app/Console/Commands/MarketImportTicksCommand.php` — `market:import-ticks {symbol=XAUUSD} --from --to --window=30 --force`; 60min windows used; partial-window detection (`MAX(time_msc)` older than windowEnd−10min => refetch/delete); resume/skip complete; prints daily summaries.
- `app/Console/Commands/MarketRollupSecondsCommand.php` — `market:rollup-seconds {symbol=XAUUSD} --from --to --interval=1 --chunk=60`.
- `app/Console/Commands/MarketCollectTicksCommand.php` — `market:collect-ticks {symbol=XAUUSD} --interval=1 --once --no-rollup`; incremental from last time_msc (caps lookback 10min on outage), same-ms boundary existing count skip + seqOffsets, incremental rollup, throttled log once/60s.
- `app/Support/MarketData/Timeframe.php` — added `durationSeconds` ctor prop, `isSeconds()`, `seconds()`; regex supports `s/S`; seconds parse checks `market.second_timeframes` then custom seconds 1..300; standard tokens get durationSeconds=minutes*60; `fromStandardToken` handles second tokens.
- `config/market.php` — `second_timeframes`, custom_timeframes `min_seconds=1`, `max_seconds=300`.
- `app/Services/Chart/ChartDataService.php` — `timeframeTokens()` merges second+minute config; `customTimeframeConfig` adds `limits.s=300`; `candles()` branches seconds to `secondCandles()`; `secondCandles()` validates symbol/access, queries `market_second_candles interval_seconds=1` (before/after/latest; rawLimit `limit*interval+2*interval+10`, cap 500k), aggregates buckets bid OHLC + volume, `is_final`, has_more/has_more_newer, instrument payload + quote; throws for datasets; replayCandles throws InvalidArgumentException for seconds.
- `app/Services/MarketData/MarketOnDemandService.php` — `refreshLiveForInstrument` returns early for `^\d+s$`.
- `resources/js/chart/timeframe-picker.js` — seconds token regex/units (`UNIT_MINUTES.s=1/60`, `UNIT_SECONDS`), limits `s:300`, preset matching seconds, `canonicalToken` seconds/preset matching, `normalizeTokenUnit` s aliases, `resolveToken` supports s and limits.
- `resources/js/chart/workspace.js` — `isSecondsTimeframe()`, dynamic `secondsVisible` in `syncToolbar`, `timeframeMinutes` supports s (fractional), `timeframeSeconds()`, `timeframeCloseAt` +seconds, `liveDelay` seconds tiers (≤1s 1000ms, ≤5s 1500, ≤15s 2500, else 4000), AI token regex includes s, selecting seconds while replay active calls `exitReplay()`, `performReplayStart` rejects seconds.
- `resources/views/livewire/common/chart/chart-page.blade.php` — Seconds preset group/custom Second unit added (now expanded/changed for current task).
- Tests `SecondCandleTest.php` (3 tests: dedupe+1s rollup bid OHLC/spread/volume, API seconds standard/custom/before + replay 422, import + live collector once via Http::fake), `ChartDataApiTest` expected timeframes merged/config s limit, `ChartPageTest` seconds presets/custom assertions.
- README bullet added with actual counts/storage/parity/live verification; PWA 1.0.54.

**CURRENT UNCOMMITTED changes (default seconds presets + x-dropdown custom unit):**
- `config/market.php`: `second_timeframes` now `1s,2s,3s,4s,5s,10s,12s,15s,20s,30s,45s`.
- `resources/views/livewire/common/chart/chart-page.blade.php`:
  - `$tfPresetGroups['Seconds'] = ['1s','2s','3s','4s','5s','10s','12s','15s','20s','30s','45s']`.
  - Added `$tfCustomUnits = ['s'=>'Seconds','m'=>'Minutes','h'=>'Hours','d'=>'Days','w'=>'Weeks','M'=>'Months','Y'=>'Years']` in top @php.
  - Custom row now: input + `<div class="chart-tf-unit-wrap"><x-dropdown data-chart-tf-unit name="chart-tf-unit" :options="$tfCustomUnits" selected="m" size="sm" class="chart-tf-unit-btn" /></div>` + Set button (native `<select>` removed).
- `resources/css/chart.css`: removed `.chart-tf-select` styles; added `.chart-tf-unit-wrap`, `.chart-tf-unit-btn` compact trigger overrides (desktop height 2rem, dark, focus-visible, svg sizing), mobile override `.chart-tf-unit-btn height:2.45rem font-size:16px !important`; `.chart-tf-input:focus` separate. Coarse-pointer rule at top still includes `[data-chart-tf-unit]` font-size 16 (root div; button overrides).
- `resources/js/chart/timeframe-picker.js`: constructor `unitValue='m'`, `onUnitChange(event)` reads `event.detail` (x-dropdown `$dispatch('input', val)`) or hidden input value; normalizes; clears error; listeners on unitEl `input` + `change`; `applyCustom()` reads hidden input `input[type="hidden"]` value or `unitValue`; destroy removes both listeners. `x-dropdown` hidden input rendered because `name="chart-tf-unit"`; x-dropdown selects dispatch Alpine `input` event and bind hidden input.
- `tests/Feature/Chart/ChartPageTest.php`: asserts all 11 second presets, `name="chart-tf-unit"`, `chart-tf-unit-btn`, assertDontSee native `<option value="s">Second</option>`; changed native `/option M/Y` assertions to `Months`/`Years`.
- Build + `php artisan view:clear; php artisan view:cache` already run after these edits (new Vite app JS hash generated; not recorded here, read manifest or browser). Tests were run before final ChartPageTest assertion fix: 32/33 passed, only failure was old `<option value="M">Month</option>` assertion (rendered page huge in failure output). That assertion was then changed to `Months`/`Years`; **tests/Pint NOT rerun after this last edit**, live browser not yet verified for current task.
- PWA remains **1.0.54**; current task needs bump to **1.0.55** (or next) and README update, then commit/push.
</work_done>

<technical_details>
- Env: Laravel 13/PHP 8.6, Livewire 4, Tailwind 4, Alpine 3, Vite 8, MySQL DB `mijan`, PHPUnit SQLite memory (`MARKET_ON_DEMAND_ENABLED=false` in phpunit.xml). Windows paths; use PowerShell 5.1-compatible syntax.
- PWA version in `public/pwa-sw.js` `APP_VERSION`; bump triggers auto reload (Playwright evaluate can hit execution-context-destroyed; wait/retry).
- After Blade edits: `php artisan view:clear; php artisan view:cache`. After JS/CSS edits: `npm run build` (Vite output; public/build ignored in git).
- Current DB data: ticks 29,937,129 rows 2.6GB; second candles 6,741,174 rows 923MB; DB total 4.55GB; imported range 2026-08-23 22:01:30→2026-12-24 18:44:59 UTC; tick min/max exact. `market_ticks` InnoDB info_schema shows index_mb 0 due clustered PK; total_mb is data length.
- Parity rule: Exness MT5 `copy_rates`/market_candles are **bid OHLC**, so `SecondCandleService` uses bid for OHLC; spread = ask-bid stored separately. Mid was initially used; corrected and rollups regenerated. Parity check 241/241.
- Existing `Timeframe` parser only minute+ before; added `durationSeconds` and `isSeconds()`. `Timeframe::parse('60s')` returns unit s token 60s at backend; frontend picker canonical maps seconds matching a preset like 60s to `1m`; custom seconds limit 300s. Standard second presets now 11 tokens.
- ChartDataService seconds aggregation queries only interval_seconds=1 table; supports any seconds token on the fly; lazy `before` exclusive works; tested 300→600. Seconds replay explicitly rejected 422; selecting seconds while replay active exits replay via `exitReplay()`; starting replay on seconds throws message.
- Bridge `/ticks` timezone quirk: Python `local_naive` converts epoch to local wall time; endpoint pads 1s/2s and filters strictly by ms `time_msc`; returns compact arrays. Bridge currently running PID 11244 after restart.
- Tick import `--window=60` used for full import; import speed ~0.8–1 day/30s; full 29.9M took ~20min; 60min window avg 5–20k ticks; 0 errors; partial-window detection important (earlier small test window caused partial skips).
- Live collector: started detached via `Start-Process php 'artisan','market:collect-ticks','XAUUSD','--interval=1'` PID 16060; log `storage/logs/tick-collector.out.log`/`.err.log`; throttled logging once/60s; market currently closed so returns 0 ticks; next market open it captures automatically. Existing `market:collect --interval=5` PID 16900 still runs. `market:collect-ticks --once` smoke tested successful.
- No sandbox: background import/rollup commands used async attached; after stopping shells use specific PID Stop-Process; avoid killing process by matching command-line string containing own command (earlier killed own PowerShell by matching bridge.py in command line).
- x-dropdown component (`resources/views/components/dropdown.blade.php`): Alpine x-data, options normalized `{value,label}`, optional `wire:model` or `selected` JSON, `name` renders hidden input `<input type="hidden" name=... x-bind:value="value">`, trigger button gets passed `class`, extra attributes (e.g. `data-chart-tf-unit`) go root div; popover teleported to body `z-999999`; option click `selectOption` sets value/open false/search clear and `$dispatch('input', val)`. `data-chart-tf-unit` attr on root; JS reads hidden input value. `selected="m"` should show label "Minutes". Need verify Alpine dropdown opens and event/apply works live.
- Potential current task issues to verify: `x-dropdown` root has class `relative w-full group`; wrapper `.chart-tf-unit-wrap {flex:1;min-width:0}` should constrain; `.chart-tf-unit-btn` override `!important`; x-dropdown trigger includes `focus:ring...` maybe overridden by box-shadow; teleported panel options should display; `name="chart-tf-unit"` hidden input value update timing — JS handles event.detail directly and hidden fallback; `applyCustom()` unit = normalizeUnit(hiddenUnit || unitValue || 'm'); values d/w now lowercase from x-dropdown (old native options used D/W); normalizeUnit handles `d/w` returns same; tokenSuffix yields D/W. `ChartPageTest` assertSee('Months')/`Years` strings exist in HTML JSON.
- ChartPageTest full failure previously printed huge HTML; use compact test and extract PHPUnit JSON if needed.
- Shared browser page `9445af48-6cfa-4a96-bbbb-881c6bb48790` currently at `https://app.mijan.live/admin/chart`, final prior state: 1m, 300 candles, replay inactive, drawings 0, custom saved localStorage null, no errors, viewport 1280x720. Current built assets loaded? Page was last reloaded before current task build; needs reload to pick new JS/CSS/app; PWA still 1.0.54. Custom timeframe dropdown local test should clean saved localStorage `mijan:chart:custom-timeframes` after.
- Current uncommitted git files expected: `README.md` not yet modified for current task (actually README was committed in previous; currently no README change for current task), `config/market.php`, `resources/css/chart.css`, `resources/js/chart/timeframe-picker.js`, `resources/views/livewire/common/chart/chart-page.blade.php`, `tests/Feature/Chart/ChartPageTest.php`; verify via git status. Prior commit `9ffccb4` latest on origin/main.
</technical_details>

<important_files>
- `E:\laragon\www\mijan\app.mijan.live\resources\views\livewire\common\chart\chart-page.blade.php` — Seconds presets + custom unit x-dropdown; lines around `$tfPresetGroups`/`$tfCustomUnits` top and timeframe popup custom row ~1535–1560. Blade changes require view cache clear.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\timeframe-picker.js` — seconds token/unit/custom handling and x-dropdown unit event/hidden input reading; lines ~90–175, `canonicalToken`, `normalizeTokenUnit`, `resolveToken`, `applyCustom`, `destroy`.
- `E:\laragon\www\mijan\app.mijan.live\resources\css\chart.css` — `.chart-tf-unit-wrap`, `.chart-tf-unit-btn` overrides (desktop/dark/mobile), removed old `.chart-tf-select`; timeframe grid/presets ~1844–2100.
- `E:\laragon\www\mijan\app.mijan.live\resources\views\components\dropdown.blade.php` — existing x-dropdown component reused; understand hidden input/event/teleport.
- `E:\laragon\www\mijan\app.mijan.live\config\market.php` — `second_timeframes` current 11 tokens; custom seconds limits; timeframes minute list.
- `E:\laragon\www\mijan\app.mijan.live\app\Support\MarketData\Timeframe.php` — seconds parsing/custom limits.
- `E:\laragon\www\mijan\app.mijan.live\app\Services\Chart\ChartDataService.php` — seconds API aggregation branch.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\workspace.js` — chart seconds behavior/secondsVisible/lazy load/live delay/replay guards.
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\ChartPageTest.php` — current task presets/x-dropdown markup assertions (last edited, not rerun).
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\ChartDataApiTest.php` — expects merged timeframes list and custom limits `s=300`.
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\SecondCandleTest.php` — tick/seconds pipeline tests (3 passed /54 before current task; config presets change shouldn't break).
- `E:\laragon\www\mijan\app.mijan.live\tools\mt5-bridge\bridge.py` — `/ticks` endpoint; bridge PID 11244 running.
- `E:\laragon\www\mijan\app.mijan.live\app\Console\Commands\MarketImportTicksCommand.php`, `MarketRollupSecondsCommand.php`, `MarketCollectTicksCommand.php` — tick commands; collector PID 16060 running.
- `E:\laragon\www\mijan\app.mijan.live\app\Services\MarketData\TickStore.php`, `SecondCandleService.php` — storage/rollup.
- `E:\laragon\www\mijan\app.mijan.live\public\pwa-sw.js` — currently `APP_VERSION = '1.0.54'`; bump needed for current task.
- `E:\laragon\www\mijan\app.mijan.live\README.md` — latest committed bullet describes tick/seconds feature/PWA1.0.54; update for expanded presets/x-dropdown current task.

</important_files>

<next_steps>
1. **Rerun tests/Pint** after last ChartPageTest assertion fix: `php artisan test tests/Feature/Chart/ChartPageTest.php tests/Feature/Chart/ChartDataApiTest.php tests/Feature/Chart/SecondCandleTest.php --compact`; `vendor\bin\pint --test tests\Feature\Chart\ChartPageTest.php config\market.php` (or changed files). Expect pass; if ChartPageTest fails inspect compact result, avoid huge failure output.
2. **Live verify current task** in shared browser page:
   - Reload page (`page.reload({waitUntil:'networkidle'})` with retry due navigation) to load latest built JS/CSS; verify presets list exactly `['1s','2s','3s','4s','5s','10s','12s','15s','20s','30s','45s']` and old native select absent.
   - Open timeframe popup; verify custom row shows x-dropdown trigger label "Minutes"; click trigger, confirm teleported popover opens with Seconds/Minutes/Hours/Days/Weeks/Months/Years; click "Seconds"; enter amount `7`; click Set; verify timeframe switches to `7s`, chart loads 300 candles spacing 7, secondsVisible true, no errors; maybe also test click preset `2s`/`45s`; ensure x-dropdown panel z-index/selection works inside popup/drawer on desktop/mobile maybe test desktop enough; restore `1m`, remove saved custom localStorage, reload final clean state.
   - Check browser console/network errors; chart remains clean (1m, 300 candles, replay off, drawings 0, custom saved null).
3. **Bump PWA** `1.0.54` → `1.0.55` in `public/pwa-sw.js`.
4. **Update README** latest bullet to mention default Seconds presets list `1s,2s,3s,4s,5s,10s,12s,15s,20s,30s,45s` and custom unit dropdown redesigned with `x-dropdown` (options Seconds/Minutes/Hours/Days/Weeks/Months/Years), event/hidden input sync, live verification; PWA 1.0.55.
5. **Commit + push** all current task files with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`. Latest remote commit currently `9ffccb4`.
6. Optionally note background processes still running: bridge PID 11244, live tick collector PID 16060, market:collect PID 16900. Do not stop unless needed; market closed currently so collector idle until open.
7. Future user-planned next step (not current): candle type selector `Time | Ticks | Range` in chart UI/timeframe picker; tick bars N ticks per bar and range bars with auto-adjusting range based on symbol digits/price; backend `candle_type` support; keep time-based current work complete first.
</next_steps>