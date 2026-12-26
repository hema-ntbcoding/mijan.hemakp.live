<summary>
## 1. Overview

Mijan is a Laravel 13 + Livewire 4 + Tailwind CSS 4 + Alpine.js + lightweight-charts v5 AI-assisted trading chart platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`, MySQL `mijan`). The user speaks Hinglish, expects complete premium UI/UX, real live verification on the shared browser, tests/build, and commit + push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` after each step.

This session completed: market type access per trader, instrument picker full loading state, admin AI Prompt History page + search-aware stats, token-usage analysis/advice, database cleanup (all traders + prompt history), production deployment of `https://app.mijan.live` directly from this Windows machine (Hostinger DNS A record pointed here, Let's Encrypt SSL, Apache vhost, production `.env`), fix for Vite-hot mixed-content (CSS missing / "not secure" on other devices), automatic PWA install popup + "Not now" reappearance fix, and login page hard-refresh button.

**Currently in progress:** user reports on mobile, chart's "price wali line" cannot be grabbed and dragged up/down; only code exploration has been done for this bug — no edits yet. Need inspect `workspace.js`, `engine.js`, lightweight-charts touch handling and reproduce in mobile Playwright against `https://app.mijan.live`.

---

## 2. History

1. **Per-user market type access** (committed `d53c52e`)
   - Migration `2026_12_25_000020_add_market_access_to_users_table.php` adds nullable JSON `users.market_access` (`null` = all allowed, `[]` = none).
   - `MarketType` got `label()`, `values()`, `labels()`; `User::allowedMarketTypes()` (admin bypass, sanitises stored values), `canAccessMarketType()`.
   - `UserService::updateMarketAccess()` policy-checked + strict enum validation.
   - `ChartDataService`: filters `instruments`, `chartConfig` (also `market_types` key), `resolveDefaultSymbol($allowedTypes)`, `searchInstruments` (SQL `whereIn` allowed types, facets/type chips/counts scoped, disallowed requested type returns full empty payload), `accessibleDatasets` (empty unless `synthetic` allowed), `candles` rejects disallowed symbols/datasets, `canAccessInstrument()`; `ChartDataController::live()` pre-checks access before provider refresh.
   - `TradersTableWidget`: new **Markets** column (summary chip) + `trader-market-access` x-popup drawer with 10 checkbox cards, `Select all` / `Clear`, `Save Access`, `data-trader-markets`, `data-market-count`.
   - `instrument-picker.js`: `allowedTypes` passed from `config.market_types`, localStorage recents filtered.
   - Tests in `InstrumentSearchTest`, `ChartDataApiTest`, `TraderManagementTest`; README section. Live verified Rahul forex-only etc.

2. **Instrument picker full loading state** (committed `2914e41`)
   - `chart-page.blade.php`: picker now has `data-chart-instrument-meta-row`, `data-chart-instrument-sources-row`, `data-chart-instrument-types-row`; full skeleton inside `[data-chart-instrument-loading]` with spinner, `Loading markets…`, 2 filter skeleton rows (label + 4 chips each), 4 row skeletons.
   - `instrument-picker.js`: tracks `metaRowEl`, `sourcesRowEl`, `typesRowEl`; `render()` when `loading && results.length===0` hides meta/sources/types/list and shows full loading; `runSearch(reset)` clears facets/types; `openPanel()` sets `loading=true`; `renderChips()` toggles source row; adds `data-instrument-loading`.
   - CSS `.chart-instrument-loading__*` shimmer/spinner, dark + reduced-motion.
   - `ChartPageTest` markup assertions. Live verified desktop 1280 and mobile 390 with delayed route.

3. **Admin AI Prompt History page** (committed `235806f`)
   - New `app/Services/Ai/AiPromptHistoryService.php`: paginates `role=user` messages, pairs with final non-empty assistant text before next user message (skips tool-call assistant steps/tool results), extracts trader info, tools counts (`tool_calls` or fallback `tool` names), model, total_tokens, attachments_count, `has_response`.
   - New `app/Livewire/Panels/Admin/Prompts/AiPromptsPage.php` (`#[Url(as:'q')] public string $search`, debounced live search, sanitisation, `clearSearch`, `WithPagination`).
   - New `resources/views/livewire/panels/admin/prompts/ai-prompts-page.blade.php`: violet hero, 3 stat cards, prompt/response cards, tools badges, expand toggle, pagination, empty state, responsive; `data-ai-prompt-*` attributes.
   - Admin sidebar `_sidebarMenu.blade.php`: new **AI Prompts** item (`route_suffix` `ai-prompts`, icon `chat`, coral accent, case for `chat`); `routes/admin.php` route `admin.ai-prompts`.
   - Tests `tests/Feature/Ai/AiPromptHistoryTest.php` + `RoleAccessTest` additions.
   - Live verified with real 22 admin prompts; later test conversation cleaned.

4. **Search-aware stats on AI Prompts** (committed `5855908`)
   - `AiPromptHistoryService::filteredQuery($search)` shared by `paginate()` and `stats($search)`; stats total/unique_users/today/last_prompt_at scoped to search; `AiPromptsPage` passes `$this->search`; Blade hints change to `Matching current search`, `Unique accounts in matches`, `No matching prompts` when search active.
   - Test added `test_stats_follow_search_and_today_counts_only_matching_prompts`; full suite 222 tests / 4011 assertions.

5. **Token usage analysis (advice only, no code changes)**
   - Explained bot sends structured context + 140-candle OHLCV array, not automatic screenshots; images only if user attaches.
   - Real DB stats: 41 assistant calls, 525,541 prompt tokens vs 6,281 completion; ~12.8k input/call, cached ~1,792. Biggest issues: history limit bug (`history_messages=16` but query limit `max(60, 16*3)=60`), old tool-call/tool results replay, 140 candles CSV with redundant `time_utc`, 40 drawings × 420 chars snapshot, huge tool results (20-line `create_drawings` result 4.7k chars), tool definitions ~10.3k chars (~2.6k tokens) + system guide 4.8k chars (~1.2k tokens) every call, thinking reasoning_content replay.
   - Suggested Priority 1–4 (history trim, compact candles, slim tools/guide, compact tool results), hybrid local fast paths for deterministic commands. No implementation yet.

6. **Fresh start cleanup** (no commit)
   - Force-deleted all 4 traders (Rahul, John, Jane, Vikram), preserved admin id1; deleted all AI conversations/messages (4 / 82). Market data (145,338 symbols), 2 datasets, `ai_settings` preserved.
   - Later user themselves created trader **Amit** (`@amit`, id6, market access Metal only, bot Off) — **do not delete**.
   - Admin credentials told to user: `admin@mijan.live` (or username `admin`) / `password`; advised to change.

7. **Production deployment decision / guide** (committed `d086c1d` docs + `.env.hostinger.example`)
   - Hostinger Business shared was originally discussed; guide `docs/DEPLOY_HOSTINGER_SHARED.md` + `.env.hostinger.example` + README section; deploy package built at `E:\laragon\www\mijan\deploy-ready\mijan-app.zip` (16 MB) and `mijan-production-sql.zip` (8.6 MB) — not uploaded because user opted to point domain to local machine.
   - User asked to point `app.mijan.live` here (keeps local Exness MT5 bridge, changes go straight live, private few users). Checked: machine has public IP `138.252.201.146`; Apache already listening on 80/443 with firewall allow rules; user updated Hostinger DNS A record `app` to `138.252.201.146` and removed AAAA (verified via system, 8.8.8.8, 1.1.1.1).
   - `C:\Tools\win-acme\wacs.exe` v2.4.1.2444 installed; old renewal for `app-dev.mijan.live` existed. Fixed broken reload scripts (`C:\laragon\...` → `E:\laragon\...` paths) in `C:\Tools\win-acme\reload-apache.cmd` and `renew-and-reload.cmd`; existing scheduled task `win-acme renew (acme-v02.api.letsencrypt.org)` auto-renews.
   - Issued cert via:
     `wacs.exe --accepttos --baseuri "https://acme-v02.api.letsencrypt.org/" --target manual --host app.mijan.live --validation filesystem --webroot "E:\laragon\www\mijan\app.mijan.live\public" --store pemfiles --pemfilespath "E:\laragon\etc\ssl\app" --installation none --notaskscheduler`
     (validation plugin name is `filesystem`, not `webroot`).
   - Cert files in `E:\laragon\etc\ssl\app\app.mijan.live-{crt,key,chain-only}.pem`; chain = leaf → YR1 → Root YR → ISRG Root X1; valid 25 Dec 2026 → 25 Mar 2027; OpenSSL/Node/Python/Windows verify OK.
   - Apache vhosts:
     - `E:\laragon\etc\apache2\sites-enabled\app.mijan.live.conf` (port 80: serves app + `/.well-known/acme-challenge`, 301 redirect to https other paths, X-Robots noindex, HSTS `max-age=31536000`, X-Content-Type-Options nosniff, Referrer-Policy).
     - `E:\laragon\etc\apache2\sites-enabled\app.mijan.live-ssl.conf` (port 443, DocumentRoot `E:/laragon/www/mijan/app.mijan.live/public`, SSL cert paths, same headers).
     - Hardened `E:\laragon\etc\apache2\sites-enabled\00-default.conf` default vhost to `Options -Indexes`, `AllowOverride None`, `Require all denied` (public IP root now 403; previously exposed directory listing of all Laragon projects).
   - Local `.env` switched to production: `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=https://app.mijan.live`, `LOG_LEVEL=warning`, `SESSION_SECURE_COOKIE=true`; backup at `.env.backup`; `php artisan optimize:clear`; config cache intentionally left uncached so future local changes publish instantly (and phpunit env overrides work).
   - Live verified via Playwright https://app.mijan.live: admin login, dashboard, traders (Amit exists), AI prompts empty, chart XAUUSD 1m with Exness bridge (`127.0.0.1:8765`) candles/7 canvases, real Trader Bot SSE `hello` → 200 `text/event-stream` reply; AI Prompts showed row + 10,438 tokens; test conversation later deleted. Full suite 222 passed.

8. **CSS missing / "connection is not secure" on other devices** (committed `0a59f76` PWA SW bump)
   - Root cause: `npm run dev` Vite dev server was running (PIDs 7116/18168) and `public/hot` contained `http://[::1]:5173`; Blade loaded CSS/JS from that localhost URL on HTTPS page → mixed content, blocked CSS, browsers marked "not secure" on other devices.
   - Stopped Vite processes with explicit PIDs (tool blocks name-based `Stop-Process`), deleted `public/hot`; HTML now references `https://app.mijan.live/build/assets/app-*.css/js`; verified CSS 200 `text/css` 241 KB, JS 200.
   - Added HSTS + nosniff + Referrer-Policy to both Apache vhosts; reloaded Apache using explicit PIDs.
   - Bumped `public/pwa-sw.js` `APP_VERSION` `1.0.1 → 1.0.2` to force old cache cleanup; verified fresh mobile context `isSecureContext=true`, no mixed requests, only `mijan-pwa-cache-v1.0.2`.
   - External Android logs showed after fix it fetched login + CSS/JS 200.
   - Rule: never run `npm run dev` for production; after JS/CSS changes run `npm run build`; ensure `public/hot` absent.

9. **Automatic PWA install popup + dismissal behavior + login hard-refresh button**
   - Initial auto install popup implementation committed `e2b6c85`:
     - `resources/js/pwa/pwa-engine.js`: added `showInstallPrompt`, `promptTimer`, `clearPromptTimer()`, `scheduleInstallPrompt()`; `setPrompt()` schedules popup after 1500ms for Chromium (non-iOS) when `beforeinstallprompt` available; `triggerInstall()` calls native prompt, handles `userChoice`, accepts sets `isInstalled`; `dismissPrompt()` hides; iOS guide unchanged; `appinstalled` hides popup/timer.
     - `resources/views/components/pwa/install-prompt.blade.php`: added bottom-centered premium install card `[data-pwa-install-popup]` with app icon, title `Install Mijan App`, badge `APP`, subtitle "Home screen se ek tap me kholo — fast, full-screen aur app jaisa experience.", feature chips `1-tap launch`, `Full screen`, `Home screen icon`, buttons `[data-pwa-install-accept]` "Install App", `[data-pwa-install-dismiss]` "Not now", close X.
   - User then reported after clicking `Not now`, popup never came again (1-day localStorage cooldown) and asked for a refresh icon near theme on login page. Committed `c6f4f7d`:
     - Removed `dismissCooldownDays`, removed localStorage persistence; `canAutoPrompt()` returns `DeviceDetector.isPlatformAllowed()`; `init()` removes legacy `pwa_prompt_dismissed` key; `dismissPrompt()` only hides current page view; next visit/reload with a new `beforeinstallprompt` shows popup again after 1.5s.
     - `resources/views/livewire/auth/login-page.blade.php`: top-right controls wrapper now flex with `<x-reload-btn size="xs" />` + `<x-theme-toggle size="sm" />`; mobile logo row `pr-12 → pr-20`.
     - Built assets `app-Dkv9xuvv.js`, `app-BjoF7nay.css` (then final build gave `app-BjoF7nay.css`/`app-Dkv9xuvv.js`; note after latest build in step 9 CSS hash `app-BjoF7nay.css`, JS `app-Dkv9xuvv.js`).
     - Live verified: popup visible → Not now hides (flag false, no localStorage key after 1s) → reload + event → visible again; mobile card `x=16,w=358,h=187` at 390px, no overflow, reload x=294 / theme x=332; reload button clears storage & reloads; 222 tests pass.
     - `x-reload-btn` (`resources/views/components/reload-btn.blade.php`) clears localStorage/sessionStorage/CacheStorage, unregisters SW, clears non-session cookies, fetches fresh page then reload.

10. **Current active bug — mobile chart price line drag (exploration only, no edits)**
    - User: "ye chart me jo price wali line aati h usko mobile me pakad k upr niche khich nhi pa rha hu usko dekho kya issue h".
    - Interpreted as dragging the right price scale / price axis vertically on touch (or a horizontal price line drawing; likely price scale/line). Inspected code so far:
      - `resources/js/chart/workspace.js` `buildChart()` ~line 357:
        `rightPriceScale: { borderColor: p.border, autoScale: !this.freeScale, scaleMargins: { top: 0.08, bottom: this.volumeVisible ? 0.26 : 0.08 } }`
        `handleScroll: { mouseWheel: true, pressedMouseMove: true, horzTouchDrag: true, vertTouchDrag: this.freeScale }`
        `handleScale: { axisPressedMouseMove: { time: true, price: true }, mouseWheel: true, pinch: true }`
      - `get autoScroll()` = `viewMode === 'auto'`; `get freeScale()` = `viewMode === 'free'`; default mode auto (localStorage key `VIEW_MODE_STORAGE_KEY`).
      - `applyInteractionOptions()` ~line 2632 re-applies same `handleScroll` / `handleScale` (`vertTouchDrag: this.freeScale`).
      - `setChartInteraction(enabled)` ~2393 disables `handleScroll` scroll/pressedMouseMove/horzTouchDrag/vertTouchDrag and `handleScale.axisPressedMouseMove` when disabled (drawing tools likely disable panning).
      - `watchManualPriceScale()` ~2432: if in auto mode and `chart.priceScale('right').options().autoScale === false`, switches to free mode (comments say grabbing/pinching price scale flips autoScale off); 100ms `modeWatchTimer`.
      - `setViewMode(mode)` ~2457 applies `autoScale: next==='auto'`, `applyInteractionOptions()`.
      - `bindEvents()` ~752: `canvasEl.pointerdown` passive cancelViewAnimation; `canvasEl.pointerup`/`touchend`/`wheel` call `onViewportInteractionEnd` (watchManualPriceScale + schedulePersistViewport); `wheel` passive.
      - `resources/js/chart/drawings/engine.js` ~218 attaches capture listeners on `host.canvasEl`: `pointerdown`, `pointermove`, `pointerup`, `pointercancel` (true), `pointerleave`, `dblclick`, `contextmenu` (true); `handlePointerDown` body not yet inspected (may intercept price scale touches / preventDefault / setChartInteraction(false)).
      - `resources/css/chart.css`: `touch-action: pan-y` at line 345 for `.chart-dock-scroll`; `touch-action: none` at line 2502 for `.chart-favorites-head`; other chart canvas touch rules not yet reviewed.
      - `node_modules/lightweight-charts/dist/lightweight-charts.development.mjs` has touch implementation around lines 8090–8426; `_private__touchMoveHandler` ~8229 determines `isVertDrag = yOffset >= correctedXOffset && !options._internal_treatVertTouchDragAsPageScroll()`; touch events bound on root; need inspect how price axis touch is handled (`axisPressedMouseMove` likely mouse only) and whether `vertTouchDrag: this.freeScale` (false in auto) blocks vertical touch drag. Library source also around lines 6572–6577 checks handleScroll flags.
    - No files edited for this bug yet; working tree clean at commit `c6f4f7d`.

---

## 3. Work Done

### Completed & committed
- `d53c52e` Per-trader market type access controls.
- `2914e41` Instrument picker full loading state.
- `235806f` Admin AI prompt history page + live search.
- `5855908` Search-aware prompt history stats.
- `d086c1d` Hostinger Business shared deployment guide + `.env.hostinger.example`.
- `0a59f76` PWA service worker cache version bump (`1.0.2`).
- `e2b6c85` Automatic PWA install popup for Android/desktop.
- `c6f4f7d` Install popup reappears next visit + login hard refresh button.

### Completed but not in git (server/env setup)
- Apache vhosts `E:\laragon\etc\apache2\sites-enabled\app.mijan.live.conf` and `app.mijan.live-ssl.conf`; hardened `00-default.conf`.
- Let's Encrypt cert in `E:\laragon\etc\ssl\app`; win-acme renewal registered; reload scripts fixed to E:\laragon paths.
- Local `.env` production values; `.env.backup`; Laravel caches cleared (`optimize:clear`), config left uncached.
- Stopped Vite dev server and removed `public/hot`; production `public/build` contains latest build assets (`app-Dkv9xuvv.js` + `app-BjoF7nay.css` at last build; verify current manifest names).
- `deploy-ready` zips built earlier (`E:\laragon\www\mijan\deploy-ready\mijan-app.zip`, `mijan-production-sql.zip`) not deployed; Hostinger DNS now points here instead.

### Current state
- `https://app.mijan.live` live via local Apache + Let's Encrypt, serving current workspace directly. HTTP→HTTPS 301, HSTS.
- DB: admin id1, trader Amit id6 (user-created; leave), 0 AI conversations, 0 drawings; Exness bridge pid ~4076 on `127.0.0.1:8765`; `market:collect --interval=5` pid ~16900 running; MySQL service automatic; Apache restarted manually via specific PIDs (last PID changed after restarts).
- Shared browser page id is now `41b0b525-90c6-4a55-9d78-7d7865fb2c3d` (old `5553de77-...` no longer found). It is logged in as admin on `https://app.mijan.live/admin/ai-prompts?q=hello`. New pages can be opened with `openBrowserPage`; Playwright can create fresh contexts via `page.context().browser()`.
- Full tests last passed 222 / 4011 assertions; Pint passed earlier for touched PHP; JS build succeeds with only chunk-size warning.
- Current active bug: mobile price line vertical drag not working — no changes made yet.

---

## 4. Technical Details

### Environment / live server
- Windows PowerShell 5.1; paths Windows-style. Use here-strings piped to `php artisan tinker`; avoid `foreach` with `$pid` variable (reserved). `php artisan tinker <file>` works for complex PHP when inline `tinker` parse fails.
- PHP 8.6 local (`E:\laragon\bin\php\php-8.6.0-Win32-vs18-x64`), Laravel 13.49, Livewire 4, MySQL 8.4.3 (`E:\laragon\bin\mysql\mysql-8.4.3-winx64\bin\mysqldump.exe`).
- Apache Laragon: `E:\laragon\bin\apache\httpd-2.4.71-261112-Win64-VS18\bin\httpd.exe -d E:/laragon/bin/apache/httpd-2.4.71-261112-Win64-VS18`, mod_php 8.6, SSL conf `E:\laragon\etc\apache2\httpd-ssl.conf` (TLS 1.2/1.3). Restart: get `httpd.exe` PIDs via `Get-CimInstance Win32_Process`, `Stop-Process -Id <pid> -Force` then `Start-Process ... -WindowStyle Hidden`; tool **rejects name-based Stop-Process**. `cmd /c C:\Tools\win-acme\reload-apache.cmd` also works after path fix (kills all httpd & restarts).
- Public IP `138.252.201.146` (Ethernet0, static), gateway `138.252.201.1`; DNS A `app.mijan.live` → this IP (TTL 300), no AAAA. Hostinger DNS zone at `cosmos/nova.dns-parking.com`; user manages hPanel DNS. Root domain `mijan.live` still Hostinger.
- Old `app-dev.mijan.live` vhost exists pointing to nonexistent `C:/Users/Administrator/Downloads/Files and Folders/coding/app.mijan.live/public` (Apache syntax warning; ignore; do not break).
- Ports: 80/443 Apache; 8000 other Laravel project; 8010 `artisan serve` for this app (old; bound 127.0.0.1; with production env now redirects to https); 8765 Exness bridge; 3306 MySQL bound 127.0.0.1; 3389 RDP open public.
- Apache access log `E:\laragon\tmp\app-access.log`, error log `E:\laragon\tmp\app-error.log`.
- `.env` production: `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=https://app.mijan.live`, `LOG_LEVEL=warning`, `SESSION_SECURE_COOKIE=true`; `AppServiceProvider` forces HTTPS scheme when `APP_ENV=production`; `phpunit.xml` overrides env to testing/sqlite so `php artisan test` still passes with production `.env` as long as config is **not** cached (`config:cache` would break tests because phpunit env overrides won't apply). Leave `config` uncached; use `optimize:clear`/`view:clear` after changes as needed. `npm run build` needed after JS/CSS changes; never run `npm run dev` (creates `public/hot` with localhost Vite URL breaking external devices with mixed content/SSL warnings). After JS build verify `public/hot` absent.
- PWA service worker `public/pwa-sw.js`: `APP_VERSION='1.0.2'`, cache prefix `mijan-pwa-cache`, navigation network-first, static assets stale-while-revalidate, bypasses Livewire/manifest/API.
- PWA install: `beforeinstallprompt` captured globally in `resources/js/pwa/pwa-engine.js` before Alpine; store `pwa` registered before `Alpine.start()`; `install-prompt.blade.php` included in `layouts/engine.blade.php` and `layouts/auth.blade.php`; theme toggle & reload button on login card top-right.
- Admin URL routes: `/admin/dashboard`, `/admin/chart`, `/admin/traders`, `/admin/ai-prompts`, `/admin/integrations/ai`, `/admin/integrations/fyers`; auth routes `/auth/login` (fields `#identity`, `#password`, submit `button[type="submit"]`). Admin creds `admin@mijan.live` / `password` (username `admin` also works); advised user to change.
- Browser/Playwright quirks:
  - `runPlaywrightCode` has global `page`, no global `browser`; use `const browser = page.context().browser(); const ctx = await browser.newContext({viewport..., isMobile:true, hasTouch:true...});`.
  - Shared page id changes when reopened; current `41b0b525-90c6-4a55-9d78-7d7865fb2c3d`. Old `5553de77-...` gone.
  - `page.screenshot()` resets viewport/layout to pane width (~1024) causing screenshot layout mismatch; mobile screenshots may show desktop layout if captured via screenshot after evaluate — layout metrics from `evaluate` are reliable; use `setViewportSize`/isMobile contexts for checks.
  - Page `page.evaluate` after login submit can fail "Execution context destroyed because of navigation" — wait `waitForLoadState('domcontentloaded')`/sleep before evaluate.
  - Synthetic `beforeinstallprompt`: `const ev = new Event('beforeinstallprompt', {cancelable:true}); ev.prompt=()=>{...}; Object.defineProperty(ev,'userChoice',{value:Promise.resolve({outcome:'accepted'})}); window.dispatchEvent(ev);` store schedules popup after 1.5s. x-show leave transition ~200ms; wait >500ms when checking hidden.
  - Apache/Node/Python/Windows/OpenSSL all validate cert; Node/Python TLS fetch 200. Users may need hard refresh after old Vite-hot state; login page & panel header now have hard refresh button.
  - Refresh button component `resources/views/components/reload-btn.blade.php` clears `localStorage`, `sessionStorage`, Cache Storage, unregisters SW, clears non-session cookies, revalidates document, reloads after 450ms.
  - User asked testing to happen directly on `https://app.mijan.live` going forward so production errors surface; use the live domain for manual/Playwright checks and check `storage/logs/laravel.log` for errors. `LOG_CHANNEL` remains local single `laravel.log` (currently 600KB old entries with only production.WARNING auth-login:success recent; no recent timestamped errors at check).

### Current bug exploration notes
- `workspace.js` config and methods as listed in History item 10; `setChartInteraction(false)` may be called by drawing engine when tool active; default cursor tool may or may not disable interaction. Need inspect `handlePointerDown` in `resources/js/chart/drawings/engine.js` (capture listener) to see if it stops touch events on price scale / sets interaction off.
- lightweight-charts `handleScroll` has `vertTouchDrag: this.freeScale` (false in auto default); `handleScale.axisPressedMouseMove.price: true`. Likely mobile vertical drag on price scale/price line fails because vertical touch drag disabled unless free mode OR library price axis drag on touch is governed differently. Possible fixes to evaluate:
  - enable `vertTouchDrag: true` always (or when interaction enabled) so touch vertical drag works; ensure `watchManualPriceScale` switches auto→free; ensure not breaking page scroll (chart in fixed panel so okay); maybe set `handleScale.axisPressedMouseMove.price` plus touch support; inspect library touch handler hit testing for price axis.
  - if issue is dragging a drawn horizontal price line: inspect engine pointer handling / hit testing and touch-action CSS; ensure drawing host doesn't block price scale; test via Playwright touch events.
- CSS relevant selectors: `.chart-workspace`, `[data-chart-canvas]`, `[data-chart-workspace]`, `.chart-favorites-head` etc. `touch-action: none` only found on favorites head; examine chart canvas/host CSS and chart page markup for overlays capturing touches (view controls, draw dock, quote layer, timezone chip, drawing tools).

### Testing / commands
- `php artisan test` (full suite 222 tests / 4011 assertions; ~14–28s).
- `vendor\bin\pint --test <files>`.
- `npm run build` (Vite, ~0.9s; outputs hashed assets in `public/build/assets`; `public/build` gitignored but served live).
- `php artisan view:clear` after Blade edits; `php artisan optimize:clear` after config/env changes.
- Live checks via `runPlaywrightCode` on `https://app.mijan.live`, `curl.exe -sI`, `Resolve-DnsName`.
- Cleanup any test-created admin conversation/drawings after live tests (AiConversation delete cascades messages; keep user Amit untouched).

---

## 5. Important Files

- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\workspace.js` — main chart workspace (buildChart config ~340–440, bindEvents ~740–800, viewport persistence ~2500–2640, `watchManualPriceScale` ~2432, `setViewMode` ~2457, `setChartInteraction` ~2393, `applyInteractionOptions` ~2632, `get autoScroll/freeScale` ~330). Central for mobile price-line drag bug.
- `resources/js/chart/drawings/engine.js` — drawing engine pointer listeners lines ~200–270 (`pointerdown/move/up/cancel` capture on `host.canvasEl` true); inspect `handlePointerDown` / drag handlers next.
- `resources/css/chart.css` — chart styles; line 345 `touch-action: pan-y` (dock scroll), line 2502 `touch-action: none` (favorites head); scan for touch/pointer and canvas overlays.
- `node_modules/lightweight-charts/dist/lightweight-charts.development.mjs` — library touch/axis implementation (~6572 handle flags, ~8090–8426 touch handlers); inspect to confirm price-axis drag touch support.
- `resources/js/pwa/pwa-engine.js` — PWA store/install logic: capture `beforeinstallprompt`, `scheduleInstallPrompt`, `dismissPrompt` (no localStorage now), `triggerInstall`, SW registration/update; `APP_VERSION` in `public/pwa-sw.js` 1.0.2.
- `resources/views/components/pwa/install-prompt.blade.php` — auto install popup `[data-pwa-install-popup]`, accept/dismiss, plus existing iOS guide/update pill.
- `resources/views/livewire/auth/login-page.blade.php` — login page; top-right wrapper now `<x-reload-btn size="xs" />` + `<x-theme-toggle size="sm" />`, logo row `pr-20`.
- `resources/views/components/reload-btn.blade.php` — hard refresh/clear cache component; used header & login.
- `resources/views/layouts/auth.blade.php`, `resources/views/layouts/engine.blade.php` — include `<x-pwa.install-prompt />`; engine loads `@vite`.
- `resources/views/livewire/common/chart/chart-page.blade.php` — chart workspace markup, picker popup/loading skeleton, drawings list popup, toolbar, ai prompt include.
- `resources/views/livewire/common/chart/partials/ai-prompt.blade.php` — AI UI selectors `[data-ai-layer]`, `[data-ai-mascot]`, `[data-ai-prompt]`, `[data-ai-input]`, `[data-ai-send]`, `[data-ai-messages]`, suggestions, etc.
- `resources/js/chart/magic-prompt.js` — Trader Bot client SSE/tool loop; `AI_CONTEXT_CANDLES = 140`.
- `app/Services/Ai/AiChatService.php` — prompt/snapshot/tool history builder; `historyLimit` bug lines ~126; `formatContext` ~590; `formatCandles` ~657; system prompt ~525; token optimization pending.
- `app/Services/Ai/AiToolCatalog.php` — 8 tool definitions (~10.3k chars) + `systemGuide()` (~4.8k chars).
- `app/Services/Ai/AiPromptHistoryService.php` — admin prompt history pairing + filtered stats.
- `app/Livewire/Panels/Admin/Prompts/AiPromptsPage.php` + `resources/views/livewire/panels/admin/prompts/ai-prompts-page.blade.php` — AI Prompts admin page.
- `resources/views/layouts/panels/admin/_sidebarMenu.blade.php` — admin menu incl. Traders, AI Prompts, AI Settings.
- `app/Services/Chart/ChartDataService.php` — market access filtering for chart/search/candles/datasets.
- `resources/js/chart/instrument-picker.js` — picker loading/type/recent logic.
- `app/Models/User.php`, `app/Enums/MarketType.php`, `app/Services/UserManagement/UserService.php` — market access & AI bot fields.
- Apache configs outside repo: `E:\laragon\etc\apache2\sites-enabled\app.mijan.live.conf`, `app.mijan.live-ssl.conf`, `00-default.conf`; cert `E:\laragon\etc\ssl\app\*`; win-acme scripts `C:\Tools\win-acme\reload-apache.cmd`, `renew-and-reload.cmd`.
- Session artifacts folder `C:\Users\Administrator\.copilot\session-state\013ae3b9-af2c-40f7-ab8d-f8e432908964\files\` contains screenshots incl. `pwa-install-popup-desktop.png`, `pwa-install-popup-mobile-v3.png`, `prod-admin-chart.png`, etc. (some earlier screenshots with `-v2` captured wrong layout due screenshot viewport reset; ignore for visual layout).
- Deployment docs: `docs/DEPLOY_HOSTINGER_SHARED.md`, `.env.hostinger.example`, `README.md`; zips in `E:\laragon\www\mijan\deploy-ready`.

---

## 6. Next Steps

1. **Finish diagnosing mobile price-line vertical drag bug**:
   - Inspect remainder of `engine.js` `handlePointerDown`/drag handlers and workspace `applyInteractionOptions`/`setChartInteraction` to see if capture listeners block price scale touches or disable axis interaction when cursor/drawing active.
   - Inspect `workspace.js` chart options: `handleScroll.vertTouchDrag: this.freeScale` (false in default auto), `handleScale.axisPressedMouseMove.price: true`; inspect lightweight-charts touch handler/hit-testing to confirm whether price axis/price line drag on touch needs `vertTouchDrag: true`, axis touch support, or custom touch gesture.
   - Reproduce in Playwright mobile context on `https://app.mijan.live/admin/chart` using touch/pointer simulation at price scale coordinates (right edge) or on horizontal price line; observe chart price range/autoScale changes, mode switch Auto↔Free, view mode localStorage, any errors. Possibly test `chart.priceScale('right').options().autoScale` after touch drag.
   - Implement minimal fix in `workspace.js`/`engine.js`/`chart.css`; ensure desktop behavior preserved, auto/free modes sensible, page not blocked; build `npm run build`; live verify on https://app.mijan.live desktop + mobile; run tests; commit+push.
2. **Potential backlog (not active)**:
   - AI token optimization implementation (history trim bug, compact candles/drawings/tool results/tool schemas, caching-friendly prompt layout) as analyzed.
   - Server persistence: Apache is manually started (parent laragon.exe before; now Start-Process), Exness bridge + `market:collect` processes need manual/auto-start after reboot; could create scheduled tasks.
   - Optional security: RDP port 3389 public open; admin default password change reminder.
3. After any code change: run `npm run build` for JS/CSS, ensure `public/hot` absent, `php artisan view:clear` if Blade changed, test live at https://app.mijan.live, run `php artisan test`, commit+push with trailer.

---

## 7. Checkpoint Title

Live deployment, PWA install popup, mobile price-axis drag investigation
</summary>