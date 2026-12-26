## 1. Overview

User (Hinglish) is building **Mijan** — a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine + lightweight-charts v5 AI-assisted trading chart platform at `E:\laragon\www\mijan\app.mijan.live` (repo `https://github.com/hema-ntbcoding/app.mijan.live`, branch `main`, MySQL `mijan`, local app `http://127.0.0.1:8010`, Vite dev server on 5173 with `public/hot` present).

Working style: plan/discuss briefly, implement, run Pint + PHPUnit + build, verify live in shared integrated browser (`pageId 5553de77-0d0b-4ef1-ae7b-b0d56d9e4af7`, trader Rahul `USR-R9ZZ3I9`, user id 2; admin `admin@mijan.live` id 1 mostly in incognito), commit + push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`, record progress in session SQLite `planning_notes` (latest id 141).

Recent phase completed: full Fyers data pipeline, all symbol segments sync, scalable search, options/market-type filters, deep history/lazy scroll. **Current pending request:** implement viewport trimming (keep ~3k–5k candles in memory), next-page prefetch, and subtle non-blocking older-history loader for best smooth UX. Only inspection done so far for this feature — no code edits yet.

## 2. History (chronological)

1. **Compiled view 500 error fix** — `storage/framework/views/b332...blade.php` missing after cache clear; fixed with `php artisan view:clear; php artisan optimize:clear`; page reload OK.
2. **Fyers connection guidance** — DB showed 0 connections/0 Fyers symbols; user had run `market:fyers:sync-symbols --segments=NSE_CM` successfully (10,339 symbols) then `market:backfill` / `market:collect` failed because Fyers not connected. Guided user to admin page `/admin/integrations/fyers`; generated login link via tinker and opened Fyers login in shared browser; user connected from incognito admin side.
3. **Fyers live verification + closed-market fallback** — connection true, token expiry daily 6:30 IST; `market:backfill "NSE:SBIN-EQ" --timeframe=1m` wrote 1,155 candles; `market:collect --once` quote OK. Chart blank because recent 300-min window empty on closed market → added fallback to latest stored candle in `ChartDataService::candles` (commit `e30fc2a`), test added.
4. **Premium instrument search redesign** — commit `5eb2d50`; wider drawer, Search markets header, provider chips/counts, ranking, highlights, recent localStorage, badges/monograms, Show more, Ctrl/Cmd+K and `/`, Enter selects top result, empty state, dark mode; fixed workspace `source` mapping.
5. **On-demand Fyers backfill + live poll** — commit `37084e9`; `MarketOnDemandService`, `GET /chart/data/live`, 7-day initial 1m backfill, throttled live poll, config `market.on_demand.*`, phpunit env `MARKET_ON_DEMAND_ENABLED=false`; fixed switching from Free mode blank chart by resetting to Auto and validating saved manual price range overlaps candles.
6. **Remaining Fyers segments sync** — synced BSE_CM 13,146, NSE_CD 12,127, MCX_COM 18,723, NSE_FO 90,994 (after fixing sort_order overflow and memory; see Work Done). Total 145,338 symbols. Discovered 145k catalog OOM in `ChartDataService::instruments()` and 3.8s search → built lightweight `chartConfig`, server-side `/chart/data/search`, bounded legacy instruments, dropped redundant index, PHP ranking etc. Commit `1cc758e`.
7. **Options charts tested** — Fyers options work: NIFTY25200CE, NIFTY25000PE, BANKNIFTY69400CE, RELIANCE1500CE; UI option chart verified.
8. **Market-type filters added** — commit `8fc001b`; enum `MarketType::Options='options'`, Fyers sync classifies CE/PE, migration reclassified existing rows (options 120,815; equity 23,285; futures 669; index 200; currency 185; commodity 175; forex 3; crypto 4; metal 2); search `type` param; picker Type chip row.
9. **Provider charts demo** — created second public dataset `BTC Momentum Demo 2026` (`BTCDEMO`, id 2, trend_up, 720 candles); opened 2 charts each from Fyers/Binance/Exness/Datasets, captured screenshots + contact sheet in session files, verified legends; left `BTCDEMO` open.
10. **User requested deep history (only 1 day data visible)** — implemented TradingView-style deep history + lazy scroll; commit `25c9065`; verified RELIANCE 1m scroll 300→600; 1h/15m 300 bars; 1D 300→496→796 oldest Oct2023; 1W 261 bars back to Dec2021; daily live endpoint works.
11. **Latest user request:** asked short explanation of how scrolling/history works, hang risk, can they keep scrolling 1m; wants fastest smoothest UI/UX. We explained lazy loading + caveat: browser keeps all loaded candles; if user scrolls a full year 1m (~80–90k) memory grows; proposed viewport trimming + prefetch + subtle loader. User said **“okk great krdo add mrko bestest experience chahiye”**. We began inspecting `workspace.js` constants/loadOlder/setLoading and blade loading element; no code changes yet for this feature.

## 3. Work Done

### Latest commit `25c9065` — deep history + lazy Fyers loading (all committed & pushed)

**Modified:**
- `app/Services/MarketData/FyersProvider.php`
  - `fetchCandles`: `usleep(260000)` between internal chunks to stay under Standard plan 5 req/s.
  - `request()`: retry loop (2 retries, 450ms sleep) when payload message contains `rate limit` / `requests/second` / `requests per second`.
- `app/Services/MarketData/LiveRecorder.php`
  - `poll()` lookback now `max(config poll_lookback_minutes, Timeframe::parse($timeframe)->minutes * 2)` so native daily/weekly running candles included; import `App\Support\MarketData\Timeframe`.
- `app/Services/MarketData/TimeframeAggregator.php`
  - Added public `native(Symbol,$timeframe,$from,$to)` returning stored provider-native candles under `$tf->token` as `CandleData`.
- `app/Services/MarketData/MarketOnDemandService.php` (major expansion)
  - `usesNativeTimeframe(Symbol,$timeframe)` true for enabled Fyers + config `native_timeframes ['1D','1W']`.
  - `ensureHistory(Symbol,$timeframe='1m',$limit=300)` timeframe-aware. Initial 1m lookback `initialLookbackDays()` = `ceil(minutes*(limit+40)/375 * 1.65)` clamped `[lookback_days=7, max_base_lookback_days=365]` (1m→7d, 1h→~87d, 4h→365d cap). Calls `ensureBaseHistory` for aggregated frames; `ensureNativeHistory` for 1D/1W.
  - `ensureBaseHistory`: backfills from now-lookback to local oldest when missing/insufficient (buffer 2d), catchUp if stale with cache `market:on-demand:catchup:{id}`, poll quote/running via cache `market:on-demand:poll:{id}:{base}` cooldown 60s.
  - `ensureOlderHistory(Symbol,$timeframe,$before)`: if local base 1m exists before `$before`, returns (aggregation serves local); else fetches chunk (30d config `older_chunk_days`, 1h+ 90d `older_chunk_days_intraday`, clamped to floor now-365d), cache `market:on-demand:older:{id}:{timestamp}`, BackfillService start 1m. Native delegates to `ensureNativeHistoryBefore`.
  - `ensureNativeHistory`: 1D initial 2 years (`native_initial_years`), 1W initial 5 years (`native_max_years`); backfills native timeframe to oldest/now, then poll native timeframe.
  - `ensureNativeHistoryBefore`: checks no local native rows before `$before`, fetches previous 2y (1W:5y) chunk clamped floor now-5y, cache native-older; BackfillService native timeframe.
  - `canFetchOlder(Symbol,$timeframe,$oldest)`: true if oldest > floor+1day (floor now-365d base, now-5y native).
  - `refreshLive(Symbol,$timeframe=null)`: uses native timeframe if applicable else base 1m; throttle key includes timeframe (`market:on-demand-live:{id}:{tf}`); `refreshLiveForInstrument($instrumentKey,$timeframe=null)`.
- `app/Services/Chart/ChartDataService.php`
  - Symbol branch: `$native = onDemand->usesNativeTimeframe($symbol,$tf->token)`; `ensureHistory($symbol,$tf->token,$limit)` on initial; `ensureOlderHistory($symbol,$tf->token,$beforeUtc)` on before; query `aggregator->native` vs `aggregate`; fallback latest stored candle on empty initial (source timeframe native token vs `1m`).
  - Extra before-gap fallback: if `$all->isEmpty() && $beforeUtc`, anchor to latest stored candle `<= $to` and requery (handles overnight/weekend gap; e.g. before=session open returned empty otherwise).
  - Added `symbolWindowBuckets(Timeframe,$limit)`: `m/h => (limit+2)*6`, `d/w => (limit+2)*2`, else `limit+2` (calendar padding so ~300 trading bars load; 1m/5m/15m/1h verified 300).
  - `hasMore`: local `$all->count() > $limit`, else if symbol + window non-empty + `onDemand->enabledFor` use `canFetchOlder($symbol,$tf->token,$window->first()->time)` so lazy scroll can continue into provider history.
- `app/Http/Controllers/Chart/ChartDataController.php`: live endpoint passes timeframe `refreshLiveForInstrument($instrument,$data['timeframe'])`.
- `config/market.php`: added under `on_demand`:
  - `max_base_lookback_days` env `MARKET_ON_DEMAND_MAX_BASE_DAYS` 365
  - `older_chunk_days` env 30
  - `older_chunk_days_intraday` env 90
  - `native_timeframes` `['1D','1W']`
  - `native_initial_years` env 2
  - `native_max_years` env 5
- `tests/Feature/Chart/OnDemandMarketDataTest.php`: updated existing Fyers tests `has_more` now true; added `test_daily_chart_backfills_deep_native_history` (1D native rows, no 1m rows, resolution `1D`), `test_lazy_older_history_backfills_previous_chunk_from_provider` (1m before triggers provider chunk, returns older candle), `test_lazy_daily_history_fetches_older_provider_years` (1D before triggers native older provider fetch). 6 tests pass.
- `README.md`: expanded Fyers on-demand bullet with lookback values, added **Deep history / lazy scroll** bullet describing lazy chunks, native 1D/1W, gap anchor, 6x window, rate-limit delay/retry, tests.

**Verification (live, local MySQL):**
- RELIANCE id 2356:
  - 1m UI: initial 300 (Dec24 05:10–10:09) → `loadOlder()` → 600 (oldest Dec23 06:35), hasMore true.
  - 1h: 300 candles (Oct27–Dec24) after 87d 1m backfill (DB 22,710 1m rows from Sep28).
  - 15m: 300 candles (Dec9–Dec24).
  - 1D: initial 300 (Oct2025–Dec2026) → `loadOlder()` 496 (oldest Dec2024) → `loadOlder()` 796 (oldest Oct2023, provider lazy fetch ~1.6s); DB native 1D rows.
  - 1W: 261 candles (Dec2021–Dec2026, ~5 years), hasMore true.
  - `GET /chart/data/live?instrument=symbol:2356&timeframe=1D&limit=2`: 200, 2 candles, last `is_final:false`, quote OK ~463ms.
- API direct before-gap test: 1m `before=2026-12-18T03:45:00Z` returned 300 candles Dec17 05:10–10:09, hasMore true (~216ms).
- Full checks: **178 tests, 3547 assertions pass**, Pint pass; no build needed (backend-only changes).
- Planning note id141 inserted.

### Earlier commits / completed state (all pushed)
- `2c49968` Fyers integration foundation (migrations `000011` market_connections, `000012` provider_symbol; admin page `/admin/integrations/fyers`; callback route `/integrations/fyers/callback`; FyersProvider; symbol sync; tests).
- `e30fc2a` closed-market fallback in `ChartDataService::candles` + test.
- `5eb2d50` premium instrument search UX (picker, CSS, blade, workspace `source` mapping).
- `37084e9` on-demand Fyers backfill + live endpoint, `MarketOnDemandService`, config `on_demand`, phpunit env disable, Free-mode stale price range fixes.
- `1cc758e` all-segment sync fixes + scalable search:
  - All Fyers segments synced: NSE_CM 10,339; BSE_CM 13,146; NSE_CD 12,127; MCX_COM 18,723; NSE_FO 90,994 → total Fyers 145,329 + 9 base = 145,338.
  - `symbols.sort_order` widened to unsigned INTEGER migration `2026_12_25_000013_expand_sort_order_on_symbols_table.php`; sync command memory **1024M**.
  - Migration `2026_12_25_000014_drop_redundant_symbols_is_active_index.php` dropped `symbols_is_active_index` (improved search 1s→~0.14s scan).
  - `ChartDataService::instruments()` bounded 500; new `chartConfig()` (12 initial by id + default, max 50 datasets; 38ms, 2.4KB). `resolveDefaultSymbol()` prefers `config market.default_symbol` (XAUUSD).
  - New `searchInstruments($query='',$source=null,$limit=60,$offset=0,$user=null,$type=null)`: SQL token matching on code/name/provider, source x market_type grouped matrix for provider/type facets + totals, PHP ranking for matches ≤ `rank_limit` 2000 (SBIN→NSE:SBIN-EQ, NIFTY→NSE:NIFTY50-INDEX), SQL light rank for broad ≤ `sql_rank_limit` 20000 (index/NSE/length), primary-key order beyond; dataset matching; returns items/total/total_instruments/limit/offset/next_offset/has_more/facets/types.
  - Route `GET /chart/data/search` name `chart.data.search`; controller `search()`; ChartPage config `searchUrl`.
  - Picker fully remote async (debounce 140ms, AbortController, skeleton, provider/type chips, recent objects in localStorage, show more, error/empty) `resources/js/chart/instrument-picker.js`; workspace `initInstrumentPicker` passes `searchUrl`, maps `market_type`/source/digits; `selectInstrument()` accepts regex `^(symbol|dataset):\d+$`; `instrumentMeta` stored from payload; `getChartContext` uses it.
  - Blade added `data-chart-instrument-loading`, `data-chart-instrument-types` in `.chart-instrument-filter` rows labeled MARKET/TYPE, skeleton CSS, type chips blue active.
  - `InstrumentSearchTest` (search ranking/facets/provider filter/type filter/lightweight config).
- `8fc001b` options + type filters:
  - `MarketType::Options = 'options'`, `FyersSymbolSyncService::marketType()` classifies CE/PE in derivative segments (`_FO`, `_CD`, `MCX_COM`, `BSE_FO`, `BSE_CD`) as options.
  - Migration `2026_12_25_000015_classify_option_symbols_in_market_type.php` updated existing rows.
  - Search matrix facets respect type/source; provider zero chips hidden unless active; picker keeps type across provider changes except custom source reset.
- Provider demo: created dataset id2 public "BTC Momentum Demo 2026" (`BTCDEMO`, trend_up, 720 candles, seed 11, start 2026-12-20, start_price 42000, spread 12) via `DatasetService::createAndGenerate(..., null)`. Existing dataset id1 "XAU Crash Drill 1995" label `XAUUSD*` private user_id null accessible.
- Session artifacts provider demo at `C:/Users/Administrator/.copilot/session-state/013ae3b9-af2c-40f7-ab8d-f8e432908964/files/provider-demo/` (`fyers-1-reliance.png`, `fyers-2-nifty-ce.png`, `binance-1-btc.png`, `binance-2-eth.png`, `exness-1-xau.png`, `exness-2-eur.png`, `dataset-1-crash.png`, `dataset-2-momentum.png`, `contact-sheet.png` registered as artifact). Previous session files also include line-pin demos etc.

### Current state / pending UI smoothness feature (NOT implemented yet)
Latest user approved adding **best smooth UX**:
- **Viewport trimming**: keep only ~3,000–5,000 candles around viewport in memory, drop far-away bars, preserve logical range/scroll position and drawings; re-fetch trimmed region from local DB via existing `before` endpoint when scrolling back (cache is fast). Need careful handling of live polling merge, drawings engine (`engine.onCandlesChanged()`), `hasMore`, loadOlder shift math, viewport persistence, quote layer, `applySeriesData` (currently calls `candleSeries.setData(this.candles.map(toCandlePoint))` and `volumeSeries.setData(volumeData())`).
- **Prefetch**: start fetching next older page before user reaches left edge (e.g., increase lazy trigger threshold / prefetch when visible range from < threshold like 60–120 bars); avoid duplicate/in-flight requests; probably keep a small cache/queue of prefetched older page; update loadOlder to consume prefetched or fetch.
- **Subtle non-blocking loader**: current `loadOlder()` calls `this.setLoading(true)` → global overlay `loadingEl` (`data-chart-loading` with `bg-white/50 backdrop-blur-[1px]`); need replace for load-older with small inline/edge/status spinner (not full-screen blur) while keeping full loading overlay for initial instrument/timeframe load. Could add data attr/class e.g. `data-chart-history-loading` near chart bottom/left or top; ensure no flicker; skeleton/edge pill `Loading older candles…`; `setLoading` only initial.
- Current constants inspected: `INITIAL_LIMIT=300`, `HISTORY_LIMIT=300`, `LAZY_LOAD_THRESHOLD=20`; `handleVisibleRangeChange(range)` calls `loadOlder()` if `range.from < LAZY_LOAD_THRESHOLD`; `loadOlder()` lines ~1109–1160; `setLoading()` ~760; `applySeriesData()` ~? (uses setData); `live merge` preserves `this.candles`; `loadOlder` filters `older` `< this.candles[0].time`, prepends, shifts visible range by `older.length`, `hasMore=payload.has_more`, `engine?.onCandlesChanged()`.
- Blade loading overlay at `resources/views/livewire/common/chart/chart-page.blade.php:207`: `<div data-chart-loading class="pointer-events-none absolute inset-0 z-10 hidden items-center justify-center bg-white/50 backdrop-blur-[1px] dark:bg-slate-900/50">…`.
- Need build after JS/CSS/blade edits, run Pint/tests, live verify, commit/push, planning note.

## 4. Technical Details

- **Environment:** Windows PowerShell 5.1; `E:\laragon\www\mijan\app.mijan.live`; Git repo on main; MySQL `mijan`; PHP 8.6/Laravel 13.49; `public/hot` exists so Vite dev server serves live assets in browser; still run `npm run build` for final production check. Reloading shared page can take ~10s in tool but server fetch `/trader/chart` ~242ms/285KB.
- **Validation:** `vendor\bin\pint --test` then `php artisan test --compact`; `npm run build` when JS/CSS/blade changes; `php artisan view:clear` after blade changes (avoid request during clear).
- **Browser quirks:** `clickElement`/Playwright `.click()` often intercepted by x-popup backdrop; use `page.evaluate(() => el.click())` for chips/buttons. `page.locator('[data-chart-instrument-search]').fill(...)` works. `runPlaywrightCode` returns huge snapshot sometimes; return small object or parse temp preview. `page.waitForFunction` for search should check first option/code and count not including Searching/Loading, because old count can satisfy loose checks. Popup open check: trigger `aria-expanded === 'true'`.
- **Chart instrument picker DOM:** `[data-chart-instrument-trigger]`, `[data-chart-instrument-search]`, `[data-chart-instrument-count]`, `[data-chart-instrument-chips]` provider buttons `[data-instrument-source]`, `[data-chart-instrument-types]` type buttons `[data-instrument-type]`, options `[data-instrument-key]` with `.instrument-option__code`, recent stored object array localStorage `mijan:chart:recent-instruments` key; view mode localStorage `mijan:chart:view-mode`; viewport `mijan:chart:viewport`.
- **Workspace API:** `window.mijanChart.getWorkspace()` returns actual `ChartWorkspace` instance; can call `loadOlder()`, `selectTimeframe('1D')`, inspect `.candles`, `.hasMore`, `.timeframe`, `.loadingOlder`.
- **Fyers provider limits/depth:** resolutions configured `1m,3m,5m,15m,30m,1h,2h,4h,1D,1W`; `FyersProvider::RESOLUTIONS`. History depth observed: 1m works back to at least Dec 2025 (~1 year; Sep 2025 returned "Invalid input"); daily/weekly work back to at least Jan 2022 (~5 years; 2020/2021-06 invalid). Standard plan 5 req/s; provider retries rate-limit error and sleeps 260ms between chunks. Fyers 1m daily session ~375–385 candles (03:45–10:09 UTC); post-close flat zero-volume candles may appear.
- **Fyers token:** encrypted in `market_connections`; expires daily 6:30 AM IST; current token expiry was `2026-12-25T01:00:00Z`; user must reconnect daily unless auto-refresh added later.
- **On-demand config:** `MARKET_ON_DEMAND_ENABLED=false` in `phpunit.xml`; tests enable via `config()->set('market.on_demand.enabled', true)`; local `.env` unset → true; sources default `fyers`. `MarketOnDemandService` never throws to chart; logs warnings (`market:on-demand ...`). Cache store local `database` table; tests `array`.
- **Closed market / gaps:** ChartDataService numeric window fallback both initial and `before` anchors to latest stored candle when window empty; `symbolWindowBuckets` expands m/h x6 and d/w x2. Without expansion NSE 1h/15m initial returned only 72/234 bars; after x6 1h/15m/1m all 300, 1D 300.
- **Native daily/weekly:** stored in `market_candles` under timeframe `1D`/`1W` (unique symbol+timeframe+time exists); `TimeframeAggregator::native()` reads them; `LiveRecorder::poll` with native timeframe lookback >=2 buckets and passes timeframe; controller live passes timeframe. Daily row timestamps at 00:00 UTC; current day candle `is_final:false`.
- **Search performance:** initial 145k catalog OOM in instruments(); `searchInstruments` uses joined symbols/data_sources, grouped matrix one scan; SBIN ~280–440ms, NIFTY broad ~800–1000ms (server tinker ~0.8s; browser fetch ~1s); dropping `symbols_is_active_index` was critical (1s→0.14s scan). `chartsConfig` must not return all symbols.
- **Migrations applied locally:** `2026_12_25_000013` sort_order unsignedInteger; `000014` drop is_active index; `000015` classify options.
- **Session planning_notes:** id135 Fyers live verified; 136 search UX; 137 on-demand; 138 full sync/search scale; 139 type filters; 140 data status/roadmap; 141 deep history.
- **Existing drawings:** user drawing id=195 rectangle symbol:1 must be preserved; avoid deleting drawings.
- **Screenshot/contact sheet:** PowerShell System.Drawing works to compose PNGs; Browser channel `screenshotPage` returns image; `page.screenshot({path})` works.

## 5. Important Files

- `resources/js/chart/workspace.js` — core chart workspace; latest inspected for pending trimming/prefetch/loader. Contains constants lines 19–21, `setLoading()` ~760, `loadInitial()` ~836, `loadOlder()` ~1109–1160, `handleVisibleRangeChange()` ~2071, `applySeriesData()` (setData candle/volume), live poll/merge, view mode/price scale fixes, instrument picker init, AI API. No pending-feature edits yet.
- `resources/js/chart/instrument-picker.js` — fully remote async picker (searchUrl, provider/type chips, recent objects, skeleton, pagination). ~900 lines.
- `resources/views/livewire/common/chart/chart-page.blade.php` — chart markup; instrument picker popup with search/chips/types/loading skeleton/list/more/empty; global `data-chart-loading` overlay at line ~207; `data-chart-config` embedded JSON.
- `resources/css/chart.css` — picker/search/filter/type chip/skeleton styles; chart workspace styles. Pending loader UI CSS likely here.
- `app/Services/Chart/ChartDataService.php` — `instruments()` bounded, `chartConfig()`, `resolveDefaultSymbol()`, `searchInstruments()` with matrix facets + ranking, `rankSymbolPayloads()`, `candles()` with on-demand/native/lazy before gap fallback/expanded buckets/canFetchOlder, `instrumentPayload` includes `market_type`.
- `app/Services/MarketData/MarketOnDemandService.php` — on-demand/deep history orchestration; full methods listed above; config keys; cache keys; no changes needed for pending trimming unless prefetch uses same endpoint.
- `app/Services/MarketData/LiveRecorder.php` — poll lookback scales with timeframe; writes candles/quotes.
- `app/Services/MarketData/TimeframeAggregator.php` — `aggregate`, `aggregateDataset`, added `native`.
- `app/Services/MarketData/Providers/FyersProvider.php` — Fyers candles/quotes, rate-limit retry/delay.
- `app/Http/Controllers/Chart/ChartDataController.php` — `instruments`, `search`, `candles`, `live` (passes timeframe to refreshLiveForInstrument).
- `app/Livewire/Common/Chart/ChartPage.php` — `chartConfig()` + URLs `dataUrl`, `liveUrl`, `searchUrl`, `drawingsUrl`.
- `config/market.php` — providers, timeframes, on_demand config deep knobs.
- `routes/web.php` — `/chart/data/instruments`, `/search`, `/candles`, `/live` under auth prefix.
- `app/Services/MarketData/FyersSymbolSyncService.php`, `app/Console/Commands/MarketFyersSyncSymbolsCommand.php` — sync 145k symbols, options classification, memory 1024M.
- `app/Enums/MarketType.php` — added `Options = 'options'`.
- `database/migrations/2026_12_25_000013_expand_sort_order_on_symbols_table.php`, `000014_drop_redundant_symbols_is_active_index.php`, `000015_classify_option_symbols_in_market_type.php`.
- `tests/Feature/Chart/OnDemandMarketDataTest.php` — 6 tests include daily native backfill, 1m lazy older provider chunk, 1D lazy older provider years.
- `tests/Feature/Chart/InstrumentSearchTest.php` — 6 tests search ranking/facets/provider pagination/type filter/lightweight config.
- `tests/Feature/Chart/FyersIntegrationTest.php` — 8 tests incl symbol sync option classification.
- `resources/js/chart/api.js` — `fetchCandles`, CSRF helpers; uses `/chart/data/candles?instrument&timeframe&limit&before`.
- `README.md` — Fyers integration, on-demand, deep history bullets updated.
- `phpunit.xml` — `MARKET_ON_DEMAND_ENABLED=false`.
- Session artifacts provider demo `.../files/provider-demo/contact-sheet.png` + 8 screenshots.
- Session planning SQLite `planning_notes` latest id141.

## 6. Next Steps

**Immediate task: implement smooth history UX (user approved “krdo add mrko bestest experience chahiye”):**
1. Read `workspace.js` around `applySeriesData()`, `loadInitial`, `loadOlder`, `handleVisibleRangeChange`, live merge, viewport persistence, drawing engine hook (`engine.onCandlesChanged`), and blade `data-chart-loading` overlay + CSS.
2. Implement **viewport trimming**:
   - Maintain e.g. `MAX_LOADED_CANDLES = 4000` (or 3000–5000) centered around current visible logical range; when total loaded exceeds cap after `loadOlder`, drop farthest bars on the opposite side(s) while preserving visible range (recompute logical range offset; prevent dropping currently visible candles; keep right/latest candles if following; update `this.candles`, `this.hasMore` appropriately—if trimming oldest, `hasMore` must remain true so user can scroll back and re-fetch; consider track `trimmedOlderAvailable`/`hasMore=true` when older dropped; if trimming newest unlikely but handle).
   - Ensure `applySeriesData` after trim preserves range; drawings engine uses time coordinates so should remain; quote layer/live merge uses last candle; `loadOlder` prepend shift accounts for trim; avoid trimming during initial load/live poll; reset trim state on instrument/timeframe change.
   - Since local DB has full history, scrolling back into trimmed area should re-fetch via before endpoint quickly; ensure `hasMore` not incorrectly false after trimming; if backend `has_more` says true keep it.
   - Consider `loadOlder` when `candles[0]` after trimming: requesting before oldest trimmed time hits DB and gets page; if DB has been cleared? on-demand service can fetch provider; fine.
3. Implement **prefetch**:
   - Increase/prefetch threshold; when visible range approaches left (e.g. `range.from < PREFETCH_THRESHOLD` like 80–120 bars), trigger background `loadOlder` silently; avoid multiple concurrent (`loadingOlder`/`prefetching` flag) and stale seq.
   - Could reuse `loadOlder({ silent = true, prefetch = false })`; don't show global loading; when loading older page silently prefetch, store result and apply only when needed? Simpler: prefetch into a queue `this.prefetchedOlder` and prepend when threshold reached; or call loadOlder early (prepend before user reaches edge) while preserving visible range; if user is scrolling, prepend shifts range so appears seamless. Guard `hasMore`, `seq`, instrument/timeframe.
   - Ensure live polling `requestSeq` same; prefetch abort on instrument/timeframe change via AbortController or seq check.
4. Implement **subtle non-blocking history loader**:
   - Keep full-screen `setLoading(true)` only for initial load/timeframe/instrument.
   - In `loadOlder`, don't call global `setLoading(true)`; instead show small chart-edge/pill spinner e.g. add markup in blade `data-chart-history-loading` (near chart canvas, e.g. bottom-left or top-center subtle pill “Loading older candles…”) and CSS; hide when done; optional progress/edge fade. Could create element in blade and ref in workspace (`this.historyLoadingEl`), or reuse loadingEl with extra class; better separate.
   - On prefetch/silent load, perhaps keep loader hidden or show tiny unobtrusive indicator.
5. Run `npm run build`, view clear if blade changed, Pint/full tests; live verify:
   - Open RELIANCE 1m, confirm initial 300 fast; scroll/loadOlder repeatedly (programmatically or wheel) → loaded candles never exceed cap (e.g. ≤~4000), visible position stays stable, no full-screen blur on loadOlder, history loading pill appears only briefly, scrolling back past trimmed edge re-fetches from DB and continues; 1D lazy still works; live poll still updates latest candle; drawings still align.
   - Check memory/performance via `ws.candles.length` after many loadOlder calls; ensure smooth.
6. Update README (smooth scroll/trimming/prefetch/loader), commit + push with trailer, planning note id142.

**After that (deferred roadmap):** Fyers token auto-refresh/reconnect, background collector/scheduler + rate-limited queue for watchlists/scanners, scheduled symbol sync + expired contract deactivation, option metadata (expiry/strike/underlying), tick/websocket charts; then AI mascot + Magic Prompt Box track (brand bot from `resources/views/components/brand-logo.blade.php`, cursor-following eyes/expressions, draggable premium prompt box, model gateway DeepSeek/Gemini/ChatGPT/Claude, tool-first AI drawing router). User wants prompt/mascot built properly after data smoothness.

## 7. Checkpoint Title

Deep history done; smooth scroll pending