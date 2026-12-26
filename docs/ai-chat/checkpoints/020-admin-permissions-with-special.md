<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine.js + lightweight-charts v5 trading platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). The user writes Hinglish and expects polished premium UI/UX, thorough live verification across desktop/mobile, tests/build, and commit+push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` after each change.

Current work is a full-stack admin Permissions feature: rename the Traders “Markets” column to **Permissions**, open a single x-popup with toggle switches for all market types plus special chart features (Levels, FVG, Blocks, Replay), persist per-user `feature_access`, hide/disable restricted features in the chart UI, and enforce feature access on backend APIs. Backend/admin/tests are implemented and targeted tests pass; frontend assets have not been built yet, README/PWA not bumped, live UI/chart verification not done, and nothing for this task is committed yet.

</overview>
<history>
1. **Earlier completed work (from prior context)**
   - Laravel/Livewire/Tailwind chart platform; XAUUSD ~9.6y M1 history backfilled; native higher TF candles; replay with synchronized multi-timeframe partial candles; AI token optimization; indicator features Levels/FVG/Blocks.
   - Prior commits included `58bc160` default Levels/FVG off, `7e53a56` AI tokens, `bb20683` replay + partial MTF, `137da23` draggable/resizable replay widget.

2. **Responsive replay widget fixes**
   - User asked to test all devices especially mobile.
   - Fixed AI mascot overlap on narrow phones (≤480px): default replay dock bottom offset +70px so exit button stays clickable.
   - Moved replay popup Start CTA into sticky footer so short/landscape screens always show it.
   - Verified desktop 1440/1280, tablet 768, mobile 390/360/320, landscape 844; commit `d61086c`, PWA 1.0.23.

3. **Replay widget aspect-ratio resize**
   - User asked resize to maintain same aspect ratio while default stays min fit-content.
   - Implemented proportional resize in `workspace.js`, bottom-docked widgets grow upward, proportional container/restore clamping, min-height override when explicit geometry; default reset still fit-content.
   - Verified default 380×76 (5:1), grow 500×100 → max 560×112 → shrink 380×76, persistence, middle-position top-fixed resize, landscape growth, mobile clamped by screen; commit `2adeaec`, PWA 1.0.24.

4. **Replay Play/Next not advancing fix**
   - Root causes: default/Latest started at last available candle (no next data), 1x Play waited 60s before first step, weekend/market gaps left empty minutes.
   - Added default/Latest start one minute before max; Play immediately steps once then schedules; Step jumps to next available candle via backend `replay.next_time`; end-of-history shows `End`, disables Play/Step, countdown `history end`, toast; 15m partial updates retained.
   - Verified normal Step/Play, default latest 18:43→18:44, end state, 60x continuous, weekend gap 2022-01-07 21:58 → 2022-01-09 23:05; tests 76/981; commit `c0c0b76`, PWA 1.0.25.

5. **Replay speeds + auto focus**
   - User asked Start button to auto-set chart and focus latest candle; speeds `0.25,0.5,0.75,1,1.25,1.5,1.75,2` with `1x = 1 candle/sec`, `2x = 2 candles/sec`.
   - Start now calls `setViewMode('auto')` and focuses recent; speed select options changed; `normalizeReplaySpeed` clamps 0.25–2; tick delay `1000/speed`; countdown scales by speed*60.
   - Verified from Free mode range 0–80 → Auto range 224–304 latest visible; timing per speed; commit `39de454`, PWA 1.0.26.

6. **Blocks default off**
   - User reported Blocks header active by default.
   - Blade/default already off; legacy `localStorage.mijan:chart:blocks` had `enabled:true`.
   - Added one-time storage version migration (`mijan:chart:blocks:version = '2'`) in `loadBlocksSettings` forcing legacy enabled true to false while preserving other settings; future explicit opt-in persists.
   - Verified legacy true→false, zones 89→0, manual on persisted across reload; commit `848075d`, PWA 1.0.27.

7. **Adaptive indicator toolbar**
   - User asked Levels/FVG/Blocks/Replay to move into a separate header row on mobile; on larger devices stay same header if space, otherwise wrap below left-aligned header-like with spacing.
   - Restructured Blade toolbar: primary controls inside `[data-chart-toolbar-scroll]` (`chart-toolbar-main`), prev/next directly after/before, four indicators grouped in `[data-chart-toolbar-indicators]`.
   - CSS flex-wrap with main flex basis 440px, indicators basis 100% ≤640px, wrapped divider/padding; ≤480px main basis `calc(100% - 56px)` to keep arrows and primary controls on same row.
   - JS updateToolbarScroll detects wrapped class and measures primary overflow against actual available width; canvas ResizeObserver also calls it.
   - Verified 1280/768/844 same row, 700 wrapped left, 390/360/320 separate mobile row, arrows work at 320, no overflow; tests 76/983; commit `0991faa`, PWA 1.0.28.

8. **Current task: Permissions column with market + special feature toggles**
   - User asked either new column for special features or reuse market access column renamed **Permissions**, opening x-popup with toggle switches for all markets/types and special features.
   - Implemented backend enum, migration, User helpers, UserService combined permissions update, admin column/popup redesign with toggle switches, chart config `special_features`, frontend hiding/disable, backend endpoint 403 guards, and tests.
   - Ran `php artisan migrate --force` (live MySQL migration succeeded) and targeted tests `TraderManagementTest` + `ChartDataApiTest`: **33 passed / 420 assertions**.
   - Remaining: build frontend assets, view clear, full chart tests/regression, live admin/chart verification, README/PWA bump, commit+push.

</history>
<work_done>
**Committed/pushed earlier this session:**
- `d61086c` mobile replay dock clearance + sticky popup Start CTA
- `2adeaec` aspect-ratio locked replay widget resize
- `c0c0b76` replay Play/Step next candle advancement + end/gap handling
- `39de454` 0.25x–2x candle/sec speeds + auto focus latest on Start
- `848075d` Blocks default OFF legacy migration
- `0991faa` adaptive indicator toolbar

**Current uncommitted work (Permissions feature):**
- **New** `app/Enums/SpecialFeature.php`: enum cases `levels`, `fvg`, `blocks`, `replay`; `label()`, `hint()`, `values()`, `labels()`.
- **New** `database/migrations/2026_12_26_000021_add_feature_access_to_users_table.php`: nullable JSON `feature_access` after `market_access`; migration already run on live DB.
- `app/Models/User.php`: added import `SpecialFeature`, `feature_access` to fillable/casts, `allowedFeatures()` (admin bypass all; null = all; invalid = []; intersect valid keys) and `canAccessFeature(?string)`.
- `app/Services/UserManagement/UserService.php`: added import; `updateMarketAccess` uses `validatedMarketTypes`; new `validatedFeatures`, `updateFeatureAccess`, and atomic `updatePermissions(User, markets, features, actor)` returning `['markets'=>..., 'features'=>...]`; validates invalid keys with ValidationException and Gate update authorization.
- `app/Livewire/Panels/Admin/Traders/Widgets/TradersTableWidget.php`: table column header `'Permissions'`; new `$featureAccessSelection`; `openMarketAccess` now also sets feature selection; alias `openPermissions`; `allowAllFeatures`/`clearAllFeatures`; `saveMarketAccess` now calls `updatePermissions` and reports both market/feature counts; new `featureOptions()` using SpecialFeature; render passes `featureOptions`, `featuresTotal`, `selectedFeatureCount`.
- `resources/views/livewire/panels/admin/traders/_widgets/traders-table-widget.blade.php`:
  - Row column now shows combined permissions chip (`data-trader-permissions`, preserved `data-trader-markets`, `data-market-count`, `data-market-total`; added `data-feature-count`, `data-feature-total`); title preserves `All markets` / `No markets` / `X of 10`; subline `All features` / `No features` / `X/4 features`; calls `openPermissions`; uses shield-check icon; tone green full / rose none / indigo partial.
  - Popup name kept `trader-market-access`; title **Permissions**, badge Access, subtitle markets + features; header pills for markets/features counts; info note; **Market access** section with Select all/Clear and custom toggle switch markup; new **Special chart features** section with Select all/Clear (`allowAllFeatures`/`clearAllFeatures`) and four switch cards (`data-special-feature="levels|fvg|blocks|replay"`, `wire:model.live="featureAccessSelection"`); footer button `Save Permissions`.
  - Toggle markup uses `peer sr-only` input sibling before absolute track span + thumb span so `peer-checked:bg-...` and `peer-checked:translate-x-4` work.
- `app/Services/Chart/ChartDataService.php`: import SpecialFeature; chartConfig adds `'special_features' => $this->allowedSpecialFeatures($user)`; new `allowedSpecialFeatures(?User)` returns user allowedFeatures or all.
- `app/Http/Controllers/Chart/ChartDataController.php`: import SpecialFeature; `ensureFeature(Request, SpecialFeature)` aborts 403 when logged user lacks feature; guards added to `replay`, `replayBounds`, `levels`, `fvg`, `blocks`.
- `resources/js/chart/workspace.js`:
  - Constructor reads `this.specialFeatures` from `config.special_features` (null if absent → all allowed).
  - Added `isFeatureAllowed(feature)` and `applySpecialFeatureAccess()`: hides restricted feature buttons with inline `style.display='none'` (+ aria-hidden), hides entire indicator group inline if no features allowed, rAF updateToolbarScroll; called after `initReplay()`.
  - `initLevels/initFvg/initBlocks` force in-memory enabled false when restricted (without overwriting localStorage); `apply*ToChart`/`refresh*` check `isFeatureAllowed`; open popup methods guard restricted; `initReplay` early-returns and hides button when replay disallowed; `openReplayPopup`, `startReplayFromInput`, `playReplay` guard replay feature.
- `tests/Feature/TraderManagementTest.php`: import SpecialFeature; updated existing market access test to expect `Permissions`, `All features`, `data-trader-permissions`, `data-special-feature`; added `test_admin_can_update_special_feature_access_from_permissions_popup` covering defaults/clear/set/save/invalid rejection/select all/clear all/row `data-feature-count="2"`/`2/4 features`/`No features`/admin bypass; non-admin test now also sets feature selection and verifies both market and feature access unchanged.
- `tests/Feature/Chart/ChartDataApiTest.php`: import SpecialFeature; added `test_feature_access_controls_chart_config_and_special_endpoints` covering config `special_features`, 403 denied endpoints, allowed endpoint success, switching permissions, empty feature list, admin bypass all features.

**Validation so far this task:**
- `php artisan migrate --force` ✅ migration ran (`2026_12_26_000021_add_feature_access_to_users_table`).
- `php artisan view:clear` ✅.
- `php artisan test tests/Feature/TraderManagementTest.php tests/Feature/Chart/ChartDataApiTest.php` → **33 passed / 420 assertions**.
- `npm run build` has NOT been run after this task’s JS/Blade changes.
- Full Chart suite not rerun after this task.
- README not updated for permissions; PWA still `1.0.28` (needs bump likely `1.0.29`).
- Live admin popup and restricted-user chart UI not verified yet.
- Current uncommitted changes not staged/committed.

</work_done>
<technical_details>
- **Stack/env:** Laravel 13 / PHP 8.6, Livewire 4, Tailwind 4, Alpine 3, Vite 8, MySQL `mijan`; test PHPUnit 13. Working dir `E:\laragon\www\mijan\app.mijan.live`. No `public/hot`; build via `npm run build`; clear views after Blade edits (`php artisan view:clear`). Live site `https://app.mijan.live`; admin session logged in on shared browser page **`9445af48-6cfa-4a96-bbbb-881c6bb48790`** (active; URL includes `?toolbarcheck=1`; other page `7ea9e705-8ba1-4f56-8fa2-7235c142c300` not visible).
- **Browser/Playwright quirks:**
  - Integrated browser pane sometimes scales/clamps requested viewport (`setViewportSize`) if pane too small; use heights ≤720 or verify `innerWidth`/`innerHeight` matches. Earlier `vw=335` vs 390 was pane scaling, not app bug.
  - After new PWA build/version, page may auto-reload; `page.goto` can throw “Execution context was destroyed”; wait/retry. Service worker version current committed 1.0.28.
  - Rapid reloads sometimes hit transient local `MissingAppKey` 500 (existing local `.env`/serve quirk; retry works; not linked to changes).
  - Desktop→mobile viewport shrink without reload can leave `sidebarOpen=true` overlay blocking clicks because `x-show` inline display overrides `lg:hidden`; fresh load avoids. Use JS clicks or close overlay in tests when needed.
  - In live tests, synthetic `PointerEvent` dispatch is reliable for drag/resize; actual locator clicks work when viewport exact and no overlay. Avoid `new URL` inside Playwright code runner (URL undefined there).
- **Replay details (current committed):**
  - API `GET /chart/data/replay` / `replay/bounds`; response meta now includes `next_time` (computed only limit≤2: first 1m candle time ≥ `as_of`) used by Step to jump gaps; frontend awaits `next_time`, jumps `next_time+60`, detects advance via new candle or changed OHLCV; at end sets `atEnd`.
  - Default/Latest start = `max - 60`; `defaultReplayStartTime(bounds)` helper; Play steps immediately then schedule `max(100, round(1000/speed))`; speed normalized 0.25–2.
  - Countdown effective cursor advances `elapsed * speed * 60`.
  - `atEnd`: Play label End disabled, Step disabled, countdown `timeframe · history end`, toast `Replay history end — aage candle available nahi hai.`, cursor restored to previous valid state.
- **Blocks storage migration:** `BLOCKS_STORAGE_VERSION_KEY='mijan:chart:blocks:version'`, version `'2'`; `loadBlocksSettings` once resets legacy `enabled:true` to false and saves; explicit opt-in persists.
- **Toolbar adaptive layout:** `[data-chart-toolbar]` flex-wrap; children order prev, `[data-chart-toolbar-scroll]` (class `chart-toolbar-main`), next, `[data-chart-toolbar-indicators]`. CSS: main `flex:1 1 440px`; indicators `flex:0 0 auto`, width/basis100% ≤640px; wrapped class adds top divider/padding; ≤480px main basis `calc(100% - 56px)`; JS computes wrapped from indicator vs scroll top, available width = bar inner minus indicator width when same row, toggles arrows, ignores current arrow visibility for overflow decision.
- **Permissions model/storage:**
  - `feature_access` nullable JSON: `null` = unrestricted/all four (legacy/new default), `[]` = none, array limits; admin always bypasses all both market and feature restrictions.
  - Special feature keys: `levels`, `fvg`, `blocks`, `replay`.
  - Chart config key `special_features`; JS treats absent config as unrestricted.
  - Endpoint guards return **403** (`abort(403, "X feature is not enabled for this account.")`); market access restrictions remain 422 via ValidationException.
  - Admin widget keeps internal method/popup names `openMarketAccess` / `trader-market-access` / `saveMarketAccess` for compatibility; new alias `openPermissions`; existing tests calling old names pass.
  - `wire:model.live` toggles inside labels; switch input `peer sr-only`, siblings track/thumb use `peer-checked` utilities; Tailwind build needed before live visual check.
- **Feature hiding in chart JS:** use inline `style.display='none'` rather than `.hidden` class because `chart.css` `.chart-toolbar-indicators { display:flex }` loads after Tailwind utilities and could override `.hidden`; when feature restricted, force in-memory state disabled (do not erase localStorage so preference returns when access restored); refresh/apply methods check `isFeatureAllowed`; hidden group triggers updateToolbarScroll.
- **Git/trailer:** commit trailer required `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`; push origin main.
- **Earlier live screenshots in session folder:** `C:\Users\Administrator\.copilot\session-state\013ae3b9-af2c-40f7-ab8d-f8e432908964\...` (replay/responsive/toolbar screenshots). Temp backfill scripts in `files/`.

</technical_details>
<important_files>
- `app/Enums/SpecialFeature.php` — new special feature enum keys/labels/hints/values.
- `database/migrations/2026_12_26_000021_add_feature_access_to_users_table.php` — new nullable `users.feature_access` JSON column (already migrated live).
- `app/Models/User.php` — `feature_access` fillable/cast; `allowedFeatures()`, `canAccessFeature()`; existing `allowedMarketTypes()`, `canAccessMarketType()`, admin bypass.
- `app/Services/UserManagement/UserService.php` — validated market/feature helpers, `updateMarketAccess`, `updateFeatureAccess`, atomic `updatePermissions`.
- `app/Livewire/Panels/Admin/Traders/Widgets/TradersTableWidget.php` — Permissions column/logic, feature selection state/actions/options/render vars, combined save toast.
- `resources/views/livewire/panels/admin/traders/_widgets/traders-table-widget.blade.php` — Permissions chip + popup with market and special-feature toggle switches; internal popup name still `trader-market-access`.
- `app/Services/Chart/ChartDataService.php` — `chartConfig()` adds `special_features`; `allowedSpecialFeatures()`.
- `app/Http/Controllers/Chart/ChartDataController.php` — `ensureFeature()` 403 guard on `replay`, `replayBounds`, `levels`, `fvg`, `blocks`.
- `resources/js/chart/workspace.js` — reads `special_features`, hides buttons/group, disables feature state/compute/open/replay when restricted; also contains all prior replay/toolbar logic.
- `tests/Feature/TraderManagementTest.php` — updated market access assertions + new special features test + non-admin denial test.
- `tests/Feature/Chart/ChartDataApiTest.php` — new feature config/endpoint gating/admin bypass test.
- `resources/css/chart.css` — mobile replay dock, aspect resize, toolbar adaptive styles (`chart-toolbar-main`, `chart-toolbar-indicators`, wrapped divider, media queries).
- `resources/views/livewire/common/chart/chart-page.blade.php` — adaptive toolbar grouping, replay speed options 0.25–2, replay widget/popup markup.
- `public/pwa-sw.js` — current version `1.0.28`; bump after this task.
- `README.md` — replay/toolbar/market-access docs; needs permissions/feature-access update.
- `tests/Feature/Chart/ChartPageTest.php` — asserts toolbar hooks incl. `data-chart-toolbar-indicators`, `chart-toolbar-main`.
- `tests/Feature/Chart/ChartReplayTest.php` — 5 tests incl. replay `next_time` gap/end metadata.

</important_files>
<next_steps>
1. Build assets: `if (Test-Path public\hot) { Remove-Item public\hot -Force }; npm run build; if ($?) { php artisan view:clear }` — required for new Blade Tailwind toggle classes and JS feature gating.
2. Run targeted/full chart tests: at least `php artisan test tests/Feature/Chart` (expect ~77 tests), plus TraderManagementTest if changes; ensure 0 failures.
3. Update README:
   - Market access docs lines ~213-214: column now **Permissions**, popup controls both market types and special features, feature_access semantics (null=all, []=none, array limits, admin bypass), backend 403 guards, chart UI hides restricted buttons/zones/replay, feature toggles; note existing tests updated.
   - Bump `public/pwa-sw.js` APP_VERSION from `1.0.28` to `1.0.29`.
4. Live verify admin + restricted chart:
   - Load Traders page on shared browser (admin logged in), verify column header **Permissions**, row chip shows markets + features (`All features` default for existing users due `feature_access=null`), click opens popup titled Permissions with market and four special-feature toggle switches; screenshot.
   - Create a temporary trader via tinker/factory (e.g., unique email/name `Permission QA`, role trader) or use a disposable trader; search/open Permissions, toggle e.g. Forex only + Levels/Replay ON, FVG/Blocks OFF; Save; verify toast, row shows e.g. `1 of 10` + `2/4 features`, DB `market_access`/`feature_access`.
   - Login/impersonate temp trader (admin impersonate link/route; check route name `impersonate.start`) and open chart:
     - `chartConfig.special_features` = `['levels','replay']`.
     - Header indicator row shows Levels + Replay only; FVG/Blocks hidden; indicator group hidden completely if none allowed; layout/updateToolbarScroll remains clean.
     - Even if localStorage had fvg/blocks enabled, no FVG/blocks zones drawn/requests; replay opens/plays; `/chart/data/fvg` and `/blocks` return 403; `/chart/data/replay` and `/levels` work.
     - Test trader with no features: all four hidden/indicator row hidden; APIs 403.
     - Admin bypass remains all features even `feature_access=[]`.
   - Cleanup temporary trader and stop impersonation/leave shared page live chart.
5. Commit + push uncommitted files with trailer:
   - `README.md`, `public/pwa-sw.js`, `app/Enums/SpecialFeature.php`, migration, `User.php`, `UserService.php`, `ChartDataService.php`, `ChartDataController.php`, `TradersTableWidget.php`, admin blade, `workspace.js`, tests.
   - Suggested message: `Add admin permissions popup with special feature access` + trailer.
6. Final concise Hinglish report: what changed, live matrix/results, tests/build/PWA version, commit hash, screenshot links.
</next_steps>