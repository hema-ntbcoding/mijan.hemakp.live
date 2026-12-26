<summary>
## 1. Overview

User (Hinglish) is building a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine + lightweight-charts v5 AI-assisted trading chart platform at `E:\laragon\www\mijan\app.mijan.live` (repo `https://github.com/hema-ntbcoding/app.mijan.live`, branch `main`, MySQL `mijan`). Working pattern: plan/discuss first, then implement → build/tests/Pint → live verify → commit + push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` → record progress in session SQLite `planning_notes`.

Most recent pivot: after completing chart drawing/canvas/favorites features and AI marking foundation, user chose Data MVP first, then asked to start with **Fyers** specifically. We guided Fyers non-trading app setup, user confirmed app/env ready, and we implemented the complete Fyers integration foundation (commit `2c49968`). Fyers OAuth connection is not yet established because it requires user's Fyers login/auth code via the new admin page.

## 2. History

1. **AI chart marking foundation** — commit `c86459c`
   - Added metadata `source`/`group_id`/`label`/`created_at`, batch endpoints `POST/DELETE /chart/data/drawings/batch`, new tools `fvg_zone` and `candle_marker`, engine batch/undo/redo, workspace AI action layer (`getChartContext`, `getCandlesForAi`, `createDrawingsForAi`, `updateDrawingForAi`, `deleteDrawingsForAi`, `focusDrawingForAi`, `selectTimeframeForAi`, `selectInstrumentForAi`, `runAiAction`, `window.mijanChart.getWorkspace()`). Verified live batch create/undo/redo/update/delete/reload.

2. **Rectangle settings** — commit `4cbdb96`
   - Added `extendLeft`, `extendRight`, `showPriceLabels` (default false/false/true), rectangle properties section, extended painter/hit-testing and axis labels, reset, validation/tests. Verified live.

3. **Custom text + alignment for HR/VR lines and Pin Point** — commit `465c292`
   - `text` (≤120 chars) + `textAlign` `left|center|right` default `right`; line label pills and pin badge custom text line; properties section `lineText`; server accepts null/empty (Laravel ConvertEmptyStringsToNull quirk handled); tests/README. Live demo video + script saved in session files.

4. **AI built-in tool-first policy** — commit `f02babf`
   - `tools.js` exports `AI_DRAWING_POLICY` (`built-in-first`, fallback `custom_drawing` only when needed) and `aiDrawingToolCatalog()` with all 14 tools + `bestFor` hints. README documents enforcement for future model gateway.

5. **Right-click Canvas settings** — commit `70b49a9`
   - `DrawingEngine.handleContextMenu` always prevents browser menu and calls workspace `openCanvasSettings`.
   - New shared x-popup drawer `chart-canvas-settings` with premium UI: toggles `showTimer`, `showSpread`, `showAsk`, `showBid`; candle color presets Classic/Mint/Ocean/Violet + custom Bullish/Bearish color pickers/readouts; Reset defaults; Done.
   - `workspace.js` persists `canvasSettings` in localStorage `mijan:chart:canvas-settings`; applies colors to candles/wicks/volume; QuoteLayer updated for independent ask/bid lines and adaptive timer/spread card (both/timer-only/spread-only/none; `pillWidth=0` when both off); `applyQuoteVisibility` avoids grey last-price line takeover. Verified live.

6. **Favorites draggable tools box** — commit `25553af`
   - Dock star toggle `data-chart-favorites-toggle`; every tool wrapped in `.chart-tool-slot` with hover/focus star pin; floating draggable box `data-chart-favorites-box` (header drag, count, close, 4-col grid shortcuts, hover star unpin, empty hint); localStorage `mijan:chart:favorites` `{enabled,tools,x,y}`; collapse main dock keeps active tool while favorites enabled. Verified live add/remove/reorder/drag/reload.

7. **Favorites star spacing fix** — commit `e0d91bc`
   - `.chart-dock-scroll` padding `6px 6px 5px`, gap `.25rem`, `overflow-x: hidden`; explicit 28×28 slot; star `top:-4px; right:-4px`. Verified all stars inside scroll bounds, no horizontal overflow.

8. **Planning: mascot Magic Prompt Box + data order**
   - User proposed Magic Prompt Box using project brand logo with mouse-following eyes/expressions ("bula raha ho").
   - Recommendation: Data MVP first, then AI+mascot. `ask_user` selection: `data_mvp`.
   - Recorded plans in SQLite notes id132/id133.
   - Brand bot logo is in `resources/views/components/brand-logo.blade.php` (antenna, ears, visor, two eye circles, mouth line). Mascot plan: SVG eyes/pupils track pointer via rAF, blink/idle/listening/thinking/success/error expressions, antenna glow, reduced-motion support, premium draggable prompt box.

9. **Fyers setup guidance + local vs domain**
   - User shared Fyers API dashboard screenshot: existing "Algo Trading App" Type Trading Status Inactive. Guided to ignore/leave inactive and create **non-trading app** (no static IP, multiple allowed, data APIs available, no orders).
   - User asked whether folder must connect to `app.mijan.live`; answered **no**, local Laragon works: use Fyers default redirect `https://trade.fyers.in/api-login/redirect-uri/index.html`, login, paste auth_code/full redirect URL into local admin panel; backend exchanges server-side. Domain callback optional later.
   - Official docs researched: auth URL `/api/v3/generate-authcode`, exchange POST `/api/v3/validate-authcode` with `grant_type=authorization_code`, `appIdHash=sha256(app_id:secret)`, `code`; Authorization header `{app_id}:{access_token}`; token expires daily **6:30 AM IST**; standard plan rates 5 req/s, 50 req/min, 5000 req/day; history `/data/history` resolutions `1,2,3,5,10,15,20,30,45,60,120,180,240,1D,1W,1M`, max 100 days intraday/request, 366 days daily/weekly/monthly; quotes `/data/quotes` 50 symbols standard; symbol master public URLs (NSE_CM ~11MB, BSE_CM ~14.6MB, NSE_CD ~13.5MB, MCX_COM ~20.5MB, NSE_FO ~96MB).

10. **User confirmed Fyers app/env done** — `.env` keys checked: `FYERS_CLIENT_ID=SET`, `FYERS_SECRET_KEY=SET`, `FYERS_REDIRECT_URI=https://trade.fyers.in/api-login/redirect-uri/index.html`.

11. **Fyers integration foundation implemented** — commit `2c49968`
    - See Work Done below. Tests passed; local DB migrated. Not yet connected/authenticated.

## 3. Work Done

### Most recent commit `2c49968` — "Add Fyers data integration with admin OAuth connection"

**Created:**
- `database/migrations/2026_12_24_000011_create_market_connections_table.php` — columns provider unique, encrypted access_token/refresh_token text, token_expires_at, connected_at, last_error, meta JSON.
- `database/migrations/2026_12_24_000012_add_provider_symbol_to_symbols_table.php` — nullable `provider_symbol` string(80) + index.
- `app/Models/MarketConnection.php` — fillable + casts `access_token`/`refresh_token` encrypted, token_expires_at/connected_at datetime, meta array.
- `app/Services/MarketData/FyersConnectionService.php`
  - provider `fyers`, config from `market.providers.fyers`, `configured()`, `connection()`, `accessToken()` (throws ProviderNotConfiguredException if missing/expired).
  - `authUrl(): {url,state}` uses cache key `fyers:oauth:state:{sha256(state)}` 30 min.
  - `connectWithAuthCode(string $input, ?string $state=null)` extracts raw auth_code or full redirect URL query/fragment (`auth_code`/`code`), verifies state if supplied/parsed, POST validate-authcode, stores encrypted token/refresh_token + expiry next 6:30 AM IST (`Asia/Kolkata` → UTC), clears last_error, meta.
  - `disconnect()`, `recordError()`, `status()` (configured/client_id masked/redirect_uri/connected/expired/expires_at/connected_at/last_error), `nextExpiry()`.
- `app/Services/MarketData/Providers/FyersProvider.php` — implements `MarketDataProvider`; resolutions map `1m→1,3m→3,5m→5,15m→15,30m→30,1h→60,2h→120,4h→240,1D→1D,1W→1W`; `fetchCandles` calls `/data/history` with 90-day intraday/360-day daily chunking, parses candles `[epoch,o,h,l,c,v]`, isFinal based on bucket end, dedupe/sort/filter; `fetchQuote` `/data/quotes` parses `d[0].v`, bid/ask fallback ltp/time `tt`; Authorization header `client_id:access_token`; errors recorded via connection service. Constructor `array $config = [], ?FyersConnectionService $connections = null`.
- `app/Services/MarketData/FyersSymbolSyncService.php` — ensures DataSource `fyers` (Broker); downloads configured symbol master JSONs via Http timeout 180; filters `tradeStatus===1`; maps market type (Index if `-INDEX`, `_FO`→Futures, MCX_COM→Commodity, NSE_CD→Currency, else Equity); tickSize → digits/point; minLotSize → contract_size; currencyCode → quote_currency; upsert chunks 500 using `Symbol::query()->upsert`; code truncation fallback with crc32 if ticker >32; returns per-segment count/skipped/error.
- `app/Console/Commands/MarketFyersSyncSymbolsCommand.php` — `market:fyers:sync-symbols {--segments=NSE_CM} {--limit=0}`, sets memory_limit 512M, progress output.
- `app/Livewire/Panels/Admin/Integrations/FyersPage.php` — admin page with `authCode`, `loginUrl`, `feedback`, `error`, `segments` default `NSE_CM`, `limit`, `syncSummary`; methods `generateLogin`, `connect`, `disconnect`, `syncSymbols`; render passes `FyersConnectionService::status()`.
- `resources/views/livewire/panels/admin/integrations/fyers-page.blade.php` — premium admin UI: connection status card (connected/expired/not connected, credentials configured, masked App ID, redirect URI, expiry, connected at, last_error, Disconnect), step 1 Generate login link + Open button + auth code/redirect URL textarea + Connect Fyers, step 2 segments/limit + Sync symbols, step 3 CLI guidance (`market:backfill`, `market:collect`, sync commands). Shows session flash `fyers_feedback`/`fyers_error`.
- `app/Http/Controllers/Chart/FyersCallbackController.php` — GET `/integrations/fyers/callback` admin-auth; reads `auth_code`/`code` + `state`, calls connectWithAuthCode, redirects `admin.integrations.fyers` with flash success/error.
- `tests/Feature/Chart/FyersIntegrationTest.php` — 7 tests, Http::fake:
  - admin page admin-only (guest redirect; trader redirect due role middleware; admin 200 sees page),
  - auth URL + auth code exchange + encrypted token/status/validate payload/appIdHash,
  - invalid auth response error,
  - provider candles + quote + Authorization header + query params,
  - BackfillService writes Fyers candles to `market_candles`,
  - symbol master sync imports active equity/index, skips inactive, creates data source,
  - callback route state validation + success/error redirect.
  - Result: 7 passed, 39 assertions.

**Modified:**
- `app/Enums/MarketType.php` — added `Equity='equity'`, `Futures='futures'`, `Commodity='commodity'`, `Currency='currency'`.
- `app/Models/Symbol.php` — added `provider_symbol` fillable.
- `app/Services/MarketData/Providers/ExnessProvider.php` — `brokerSymbol()` now prefers non-empty `$symbol->provider_symbol` before symbol_map/code.
- `config/market.php` — imported `FyersProvider`; added `providers.fyers` with `base_url` env `FYERS_API_BASE_URL` default `https://api-t1.fyers.in`, `client_id` env `FYERS_CLIENT_ID`, `secret_key` env `FYERS_SECRET_KEY`, `redirect_uri` env `FYERS_REDIRECT_URI` default Fyers default redirect, timeout/retries, segments map NSE_CM/NSE_FO/NSE_CD/BSE_CM/MCX_COM → public.fyers.in URLs.
- `routes/admin.php` — admin route `/admin/integrations/fyers` name `admin.integrations.fyers`; separate admin-auth route `/integrations/fyers/callback` name `integrations.fyers.callback`.
- `resources/views/livewire/panels/admin/dashboard/dashboard-page.blade.php` — added `Fyers Integration` hero action link.
- `README.md` — new "Fyers integration (data-only, API v3)" section documenting admin connection, local/no-domain flow, provider, symbol sync, CLI, tests.

**Verification:**
- `php artisan migrate --force` applied migrations `2026_12_24_000011` and `000012` locally.
- `php artisan test --compact` → **164 passed, 3451 assertions**; `vendor\bin\pint --test` passed; `npm run build` passed.
- Committed & pushed: `2c49968` (`main == origin/main`).
- SQLite planning note id134 `step-51-fyers-integration-foundation` inserted.
- **Not yet done:** actual Fyers OAuth connection, symbol sync, backfill, live quote/candle verification with real Fyers data (requires user's auth code login).

### Earlier completed commits/state
- `c86459c` AI marking foundation
- `4cbdb96` rectangle extend/price labels
- `465c292` HR/VR/pin custom text + alignment
- `f02babf` AI tool-first policy/catalog
- `70b49a9` right-click canvas settings
- `25553af` draggable favorites tools box
- `e0d91bc` favorites star spacing fix
- Demo artifacts in session files: `line-pin-custom-text-demo.webm` and `line-pin-custom-text-demo.js`.
- Canvas settings/favorites demo state was reset to defaults after testing.
- User drawing `id=195` rectangle (`symbol:1`) exists and must be preserved; browser user is trader Rahul (USR-R9ZZ3I9), likely user id 2; admin user id 1 (`admin@mijan.live`, seeded password `password`).

## 4. Technical Details

- Windows PowerShell 5.1, cwd `E:\laragon\www\mijan\app.mijan.live`; repo actually git despite env note. Verify `git rev-parse HEAD == origin/main` after push.
- Standard validation commands: `php artisan view:clear; npm run build; php artisan test --compact; if ($?) { vendor\bin\pint --test }`. Pint sometimes fixes `ChartPageTest` chaining indentation; run `vendor\bin\pint tests\Feature\Chart\ChartPageTest.php`.
- App served at `http://127.0.0.1:8010`; Vite dev server on `http://[::1]:5173` also used in shared integrated browser (HMR while editing can create transient `is not a function` errors; fresh reload settles). Shared active page id `5553de77-0d0b-4ef1-ae7b-b0d56d9e4af7` at `http://127.0.0.1:8010/trader/chart`.
- Browser page viewport ~650×770; Playwright mouse coordinate scaling quirks; use `page.evaluate` DOM `.click()` / dispatch events for reliable interactions; for screenshots use `screenshotPage`. `page.screencast` available for video recording; skill instructions already loaded/followed.
- Fyers `.env` keys are set securely; never print `FYERS_SECRET_KEY` or access tokens in chat/logs. Redirect URI confirmed Fyers default `https://trade.fyers.in/api-login/redirect-uri/index.html`.
- Fyers auth:
  - Login URL: `https://api-t1.fyers.in/api/v3/generate-authcode?client_id=...&redirect_uri=...&response_type=code&state=...`
  - Exchange: `POST https://api-t1.fyers.in/api/v3/validate-authcode` JSON `{grant_type:"authorization_code", appIdHash:sha256(client_id:secret_key), code}` → `access_token` + `refresh_token`.
  - Requests header `Authorization: {client_id}:{access_token}`.
  - Token expires daily 6:30 AM IST; reconnect needed daily.
  - Raw auth code without state is accepted for local manual flow; full redirect URL with state is verified against cache. Admin page `Generate Fyers login link` caches state 30 min.
- Laravel `ConvertEmptyStringsToNull` converts empty request strings to null; optional custom text settings normalize null → `''`.
- Fyers NSE_FO symbol master is ~96MB; sync command defaults `NSE_CM` only; adding `NSE_FO` should use optional limit/careful memory (command sets memory_limit 512M). Public symbol master JSON is object keyed by ticker → object; NSE_CM sample tickers like `NSE:SBIN-EQ`, `NSE:NIFTY50-INDEX`; tradeStatus 1 active.
- Fyers `provider_symbol` stores full Fyers ticker (`NSE:SBIN-EQ`); local symbol `code` is same ticker when ≤32 chars (or hash-suffixed fallback). Existing `ChartDataService::instruments()` lists active DB symbols so synced Fyers symbols become available in existing picker; search/provider-filter API/picker upgrade still pending.
- Existing `BackfillService`, `CandleStore`, `TimeframeAggregator`, `LiveRecorder`, `market:backfill`, `market:collect` work with any provider via `MarketDataManager`; `market:backfill "NSE:SBIN-EQ" --timeframe=1m --from=... --to=...`; `market:collect "NSE:SBIN-EQ" --once`.
- Admin role middleware redirects unauthorized traders rather than 403 (test adjusted accordingly).
- Planning notes SQLite `planning_notes` latest id134. Next ids 135+.

## 5. Important Files

- `app/Services/MarketData/FyersConnectionService.php` — OAuth state/login URL, auth-code exchange, encrypted token storage/status/expiry (6:30 AM IST), local paste flow + callback support.
- `app/Services/MarketData/Providers/FyersProvider.php` — Fyers candles/quotes API implementation; used by BackfillService/LiveRecorder.
- `app/Services/MarketData/FyersSymbolSyncService.php` — public Fyers symbol master sync → local `symbols` catalog; segment/limit handling.
- `app/Console/Commands/MarketFyersSyncSymbolsCommand.php` — `php artisan market:fyers:sync-symbols --segments=NSE_CM --limit=0`.
- `app/Livewire/Panels/Admin/Integrations/FyersPage.php` + `resources/views/livewire/panels/admin/integrations/fyers-page.blade.php` — admin UI at `/admin/integrations/fyers` for login link, auth code paste, connect/disconnect, sync symbols.
- `app/Http/Controllers/Chart/FyersCallbackController.php` + `routes/admin.php` — automatic callback route `/integrations/fyers/callback` + admin page route.
- `app/Models/MarketConnection.php`, migrations `2026_12_24_000011_create_market_connections_table.php`, `2026_12_24_000012_add_provider_symbol_to_symbols_table.php`, `app/Models/Symbol.php`, `app/Enums/MarketType.php` — Fyers connection/encrypted token + symbol metadata support.
- `config/market.php` — `providers.fyers` env config + segment URLs.
- `tests/Feature/Chart/FyersIntegrationTest.php` — 7 Fyers tests (Http::fake).
- Existing market services: `app/Services/Chart/ChartDataService.php`, `app/Services/MarketData/{MarketDataManager,BackfillService,LiveRecorder,CandleStore,TimeframeAggregator}.php`, `app/Http/Controllers/Chart/ChartDataController.php`, `app/Models/{Symbol,DataSource,ChartDrawing}.php`, `app/Services/Chart/DrawingService.php`.
- Chart frontend: `resources/js/chart/workspace.js` (canvas settings, favorites, AI action API, quote sync), `resources/js/chart/quote-layer.js` (ask/bid/timer/spread rendering), `resources/js/chart/drawings/{engine,tools,painter}.js`, `resources/js/chart/{index,api}.js`, `resources/views/livewire/common/chart/chart-page.blade.php`, `resources/css/chart.css`.
- Brand mascot asset for future AI prompt box: `resources/views/components/brand-logo.blade.php` (bot logo with antenna/ears/visor/eyes/mouth).
- `.env` — Fyers keys are set; never print secret values.
- Session SQLite `planning_notes` — latest id134; older important notes id123 (multi-provider plan), id124 (tick/AI plan), id128 (AI built-in-first), id132/133 (mascot/data MVP plan), id134 (Fyers foundation).

## 6. Next Steps

Immediate (current turn): guide user to complete Fyers connection and get real data:
1. Tell user to open admin page `http://127.0.0.1:8010/admin/integrations/fyers` (login as admin; seeded `admin@mijan.live` / `password` if unchanged; current shared chart browser is trader Rahul).
2. Click **Generate Fyers login link** → **Open** → sign in with Fyers account (browser where Fyers is already logged in) → after redirect to Fyers default redirect page copy `auth_code` or full URL → paste into textarea → **Connect Fyers**. Alternatively they can generate login URL from page; state valid 30 min.
3. Once connected, click **Sync symbols** (default `NSE_CM`) or run `php artisan market:fyers:sync-symbols --segments=NSE_CM`. Then backfill/live test e.g.:
   - `php artisan market:backfill "NSE:SBIN-EQ" --timeframe=1m --from="2026-12-22 00:00" --to="2026-12-25 00:00"` (adjust dates/times; default lookback 3 days if `--from` omitted)
   - `php artisan market:collect "NSE:SBIN-EQ" --once`
   - Verify `market_candles`, `market_quotes`, `symbols` rows and chart load; user can tell us “connected” so we can run/verify live in browser.
4. After Fyers basics verified: remaining Data MVP work planned: provider hybrid search API + picker filter chips **All/Binance/Exness/Fyers**, on-demand symbol resolve/backfill/live sync for searched symbols, broader Fyers segments (BSE/MCX/Currency/F&O careful with 96MB file), then AI+mascot track (brand-bot cursor-following mascot, Magic Prompt Box, model gateway, tool-first action router, scanners, Drawings Manager). Fyers callback production route already ready for domain later; local flow currently uses default redirect + paste auth code.

## 7. Checkpoint Title

Fyers integration foundation
</summary>