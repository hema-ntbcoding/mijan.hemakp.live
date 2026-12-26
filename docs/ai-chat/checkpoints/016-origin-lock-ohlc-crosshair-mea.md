<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine.js + lightweight-charts v5 AI trading chart platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`, live at `https://app.mijan.live` directly from this Windows machine via Apache + Let's Encrypt, MySQL `mijan`). The user writes Hinglish, expects complete polished UI, live verification, tests/build, and commit+push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` after each change.

Latest completed work: MT5-style crosshair measurement (long-press then drag) and several mobile/PWA fixes. **Current task (not yet implemented):** user chose **Option A + OHLC snap ON** for the next crosshair measurement enhancement: long-press locks a visible origin (thumb lifted), then drag/tap anywhere to set endpoint, live readout in a fixed HUD, result pins with Done/×, endpoint handle adjustable, and origin/endpoint magnetically snap to nearest candle Open/High/Low/Close. User then said “continue kro” after an interruption.
</overview>

<history>
1. **Mobile price-axis touch drag fix** (commit `6a20a2d`)
   - Root cause: lightweight-charts price-axis widget treats vertical touch drag as page scroll when `handleScroll.vertTouchDrag` is false; app set it only in Free mode.
   - Set `vertTouchDrag: true` in `buildChart()` and `applyInteractionOptions()` in `resources/js/chart/workspace.js`; mobile drag now scales price/auto→Free, Auto button restores.
2. **Installed-PWA drawing select/move fix** (commit `b07a840`)
   - Root cause: mobile browser/PWA native pan/long-press could cancel pointer drag; touch long-press contextmenu opened Canvas Settings.
   - CSS: `.chart-workspace [data-chart-canvas]` + canvases `touch-action: none`, user-select/callout none.
   - Engine: track `lastPointerType`; `handleContextMenu` ignores touch/drag/draft/pointerDown (desktop right-click still opens canvas settings).
   - Bumped `public/pwa-sw.js` `APP_VERSION` to `1.0.3`.
3. **Icon-only quick actions** (commit `5058111`)
   - Bottom-centre selected-drawing pill now 3 icon-only buttons: Edit settings (sliders), Duplicate (copy), Delete (trash); `data-chart-quick-edit`, `-properties`, `-duplicate`, `-delete`.
   - Engine `duplicateSelected()` / `duplicatePoints()` offsets copy ~18px right/down, copies tool/points/settings/timeframe/label, persists & supports undo/redo.
   - Workspace refs renamed `quickEditBar`, `quickEditPropsBtn`, `quickEditDuplicateBtn`, `quickEditDeleteBtn`; placement handles 94×32 bar.
   - ChartPageTest assertions added.
4. **Header Canvas Settings button** (commit `2e41110`)
   - Added sliders button `data-chart-canvas-settings-toggle` directly left of fullscreen in chart toolbar; workspace `canvasSettingsBtn` click → `openCanvasSettings()`.
   - Updated popup hint to “Header icon or right-click opens canvas settings”.
5. **Refresh button: click vs 3s hard reset** (commit `b33f21f`)
   - `resources/views/components/reload-btn.blade.php` x-data: normal click/tap `window.location.reload()`; 420-line hold logic for 3000ms sets `holding`, progress bar `.reload-hold-fill` (3s CSS keyframe in `app.css`), on timer calls `purgeAndReload()`.
   - Long press clears localStorage/sessionStorage/CacheStorage/SW registrations/non-auth cookies, fetch revalidate, reload; progress bar + blue icon; release before 3s = normal reload; `@contextmenu.prevent`; `data-reload-btn`; aria-label `Refresh — hold 3 seconds for hard reset`.
6. **Server-side user data wipe on 3s hard reset** (commit `4232ed3`)
   - Added `app/Services/Account/UserDataResetService.php`: deletes current user’s `chart_drawings`, `ai_conversations` + `ai_messages`, private owned `chart_datasets` + candles; resets user `settings=null`, `preferred_currency=USD`, `timezone=auto`, `login_redirect=null`; preserves identity, access/market policy, AI quota, session.
   - Added `app/Http/Controllers/Account/HardResetController.php` and route `POST /app/hard-reset` named `app.hard-reset` under `auth` in `routes/web.php`.
   - `purgeAndReload()` first POSTs `/app/hard-reset` with CSRF meta header (`querySelector('meta[name=csrf-token]')` — must avoid double quotes inside x-data HTML attribute), then clears local/caches/cookies; 401 on login page ignored.
   - Added `tests/Feature/Account/UserDataResetTest.php` (guest 401; user isolation, cascades, preference reset).
   - Full suite 224 passed / 4052 assertions.
7. **MT5-style live crosshair measure** (commit `592aec7`)
   - Engine quick measure: pointerdown empty pane in cursor mode starts `pendingMeasure`; vertical-ish drag activated ephemeral `measureDrag`; paint uses `price_range` with origin/current dashed crosshair guides + box + diagonal; release clears, no saved drawing; horizontal drag pans.
   - `paintPriceRange` enhanced: draft crosshair guides (origin strong tone, current neutral), origin/current markers, two-line chip with points/% + price/bars/duration; points = `round(abs(diff) / 10^-digits)`; `formatGroupedNumber`; `drawMeasureChip`.
   - Added workspace `isAutoMode` host callback initially; README updated.
8. **Free-mode quick measure + angle fix** (commit `f08bbff`)
   - User reported mobile installed PWA quick measure not working. Found quick measure gated to Auto mode; installed PWA had persisted Free mode. Removed `isAutoMode` gate, widened direction ratio to `dy >= dx*0.65`, bumped SW `1.0.4`.
   - Verified Free mode after price-axis drag/reload.
9. **Cross-device testing** (no code changes)
   - Tested 360×740, 390×844, 430×932, 844×390 landscape, tablet 820×1180 & 1180×820 touch, desktop 1280×800 & 1920×1080 mouse: quick measure + price_range tool all passed; desktop 1280 tool failure was only mid-drag `page.screenshot()` viewport-reset artifact; retest without screenshot passed.
10. **Long-press requirement** (commit `41b9a03`)
    - User complained automatic vertical quick measure created boxes accidentally and disturbed OHLC; asked for solution first.
    - Offered options; user chose Option 3 (long press then drag).
    - Engine constant `MEASURE_HOLD_MS = 420`; `pendingMeasure` stores `{pointerId,startX,startY,origin}`; `beginPendingMeasure` attaches window pointermove/up/cancel and starts hold timer; timer turns pending into `measureDrag` at origin and disables chart interaction; moving ≥8px before hold clears pending → normal pan; after activation any drag direction updates `current`; release clears overlay/restores interaction.
    - `clearMeasureHoldTimer()`, `clearPendingMeasure()`, `cancelMeasure()`, ESC/destroy/tool/timeframe resets; workspace Free tooltip restored to vertical chart price pan; README updated; SW bumped to `1.0.5` and built `app-Csw35sDt.js`.
    - Verified live: immediate vertical drag no measure; 250ms hold no measure; 520ms hold measures vertical & horizontal in Auto and Free; Free quick drag pan/no box; price_range tool works; desktop mouse quick no measure, long hold measures. Tests 224 passed/4052.
11. **Current request — crosshair origin visibility + OHLC snap**
    - User: origin sits under thumb while dragging, can’t tell where measurement starts; wants measuring candle Close→Low easy; asked to first propose approach and only build after final confirmation.
    - Proposed Option A (origin lock + endpoint drag + fixed HUD + optional OHLC snap), Option B loupe, Option C finger offset. Recommended Option A + OHLC snap ON.
    - `ask_user` response selected **`option_a_origin_lock_snap_on`**; user then said **“continue kro”** after interruption. No code edits made yet for this option.
</history>

<work_done>
Completed & committed:
- `6a20a2d` mobile price-axis touch drag.
- `b07a840` mobile drawing select/move touch fix + SW 1.0.3.
- `5058111` 3-icon drawing quick actions (edit/duplicate/delete).
- `2e41110` header Canvas Settings icon left of fullscreen.
- `b33f21f` refresh click = normal reload; 3s hold = hard reset with progress.
- `4232ed3` authenticated `/app/hard-reset` server-side wipe for current user.
- `592aec7` MT5-style quick crosshair measure + enhanced price_range painter/chip.
- `f08bbff` free-mode + finger-angle quick measure fix + SW 1.0.4.
- `41b9a03` long-press-before-quick-measure + SW 1.0.5 (current HEAD, working tree clean before Option A work).

Current repo state at HEAD `41b9a03`:
- `resources/js/chart/drawings/engine.js` has long-press quick measure implementation (pendingMeasure/measureDrag/measureHoldTimer, MEASURE_HOLD_MS 420).
- `resources/js/chart/drawings/painter.js` has enhanced `paintPriceRange(ctx, drawing, points, env, state)` with draft crosshair guides, markers, 2-line chip (`primary` points/% and `secondary` price/bars/duration). No `hideChip` support yet.
- `resources/js/chart/workspace.js` Free tooltip says `Free mode — price scale manual, chart ko upar/niche drag karo · click for Auto`; no measure HUD DOM/refs/handler yet.
- `resources/views/livewire/common/chart/chart-page.blade.php` has header canvas settings button, quick actions pill, but **no measure HUD element yet**.
- `public/pwa-sw.js` `APP_VERSION = '1.0.5'`.
- Built live assets latest: `public/build/assets/app-Csw35sDt.js`, `app-frB9uV2Q.css`, `public/hot` absent.
- All tests pass; temporary QA users cleaned (`pwaqa` id17, `holdqa` id18 removed; no temp users; admin/user data untouched except admin had 0 own drawings at last check).

In progress/not started:
- **Option A + OHLC snap ON** implementation for measurement origin visibility and precise candle Close→Low measuring.
</work_done>

<technical_details>
**Environment / live server**
- Windows PowerShell 5.1; paths backslash. `php artisan tinker` with here-string works; tinker `--execute` inline can avoid PowerShell quoting issues.
- Laravel 13.49, Livewire 4, PHP 8.6, MySQL 8.4; PHPUnit sqlite `:memory:` per `phpunit.xml`; full suite currently 224 tests / 4052 assertions (~13–35s).
- Apache vhosts serve workspace directly at `https://app.mijan.live`; never run `npm run dev` (creates `public/hot` with localhost Vite → mixed-content/SSL errors). After JS/CSS changes run `npm run build`, verify `public/hot` absent; after Blade changes `php artisan view:clear`.
- Do not run `view:clear` concurrently with `php artisan test` (caused `rename(): Access is denied` 500 race); run sequentially.
- Apache access log `E:\laragon\tmp\app-access.log`, error log `E:\laragon\tmp\app-error.log`; user Android IP `89.148.9.31` UA `Chrome/159.0.0.0 Mobile`; installed PWA currently loaded `app-o_RWUI72.js` at earlier test but SW eventually must refresh to latest (`app-Csw35sDt.js`).
- PWA SW: cache `mijan-pwa-cache-v{APP_VERSION}`, static assets stale-while-revalidate, navigation network-first; bump `APP_VERSION` when changing bundle (currently `1.0.5`, next bump likely `1.0.6`). Installed app shows “New Update Ready → Reload App” pill; user must tap it/close-reopen.

**Auth / data quirks**
- Admin `admin@mijan.live` / `password` (username `admin`); other active users id 6..10; user actively testing admin chart. Avoid modifying user data; use temporary QA trader via tinker and delete after (`chart_drawings`, `ai_conversations`, `User::withTrashed()->find(id)?->forceDelete()`).
- Hard reset endpoint resets current user’s data only; preserves account identity/access/AI quota/session.
- Login page reload button x-data has strict HTML attribute double-quote constraint: inside `x-data="..."`, JS strings must use single quotes; CSS selector must be `document.querySelector('meta[name=csrf-token]')` (not double-quoted attr value).

**Renderer / chart internals**
- Coordinate system: engine `localPoint(event)` = clientX/Y minus `canvasEl` rect (canvasEl includes price/time axes); `engine.paneSize` is paint target width/height excluding right price axis & time axis. Quick measure restricted to `isPanePoint(point)` (`0..paneSize.width`, `0..0..paneSize.height`) so price/time axis drags are not intercepted.
- `mapper.priceToY`/`timeToX` return pane-local coordinates (add `canvasEl` rect top/left for client coords). `mapper.timeToLogical`, `xToLogical`, `logicalToTime` exist; `projectPoints(points, mapper)`.
- `engine.paneSize`, `engine.mapper`, `engine.candles` via `host.getCandles` (`workspace.candles` candle objects have `{time, open, high, low, close,...}`), `workspace.digits`, `workspace.chart`, `workspace.candleSeries`, `workspace.engine` accessible via `window.mijanChart.getWorkspace()`.
- `paintDrawing(ctx, drawing, env, state)`; `price_range` calls `paintPriceRange(ctx, drawing, points, env, state)`; `state.draft` draws crosshair guides; chip placement uses `top - chipHeight - 6` etc. `formatDuration` exported from painter; `hexToRgba`, `roundRectPath`, `clamp`, `FONT_STACK` local.
- Engine `redraw()` calls `this.layer.redraw()` → chart primitive repaint. `emit()` triggers workspace callbacks/toolbar.
- Engine quick measure current state after 41b9a03 (needs refactor for Option A):
  - fields `pendingMeasure`, `measureDrag`, `measureHoldTimer`; `MEASURE_HOLD_MS=420`.
  - `beginPendingMeasure(event, point)` on cursor empty pane pointerdown: stores pointerId/startX/startY/origin raw data; adds window pointermove/up/cancel capture; starts timer; timer creates `measureDrag={pointerId,origin:raw,current:origin}`, `host.setChartInteraction(false)`, redraw.
  - `handleMeasureMove`: pending movement ≥8px cancels pending (normal pan); active updates current any direction via raw `toData`; `handleMeasureEnd` clears pending/restores; `clearPendingMeasure`; `cancelMeasure`; `handleEscape` cancels; reset/timeframe/tool/destroy cancel.
  - workspace host in `initDrawingEngine()` currently has `isDark`, `getTimeframe`, etc (no `isAutoMode` after f08bbff removed; no `onMeasureChange` yet).
- Chart CSS touch rules: `.chart-workspace [data-chart-canvas], .chart-workspace [data-chart-canvas] canvas { touch-action:none; -webkit-user-select:none; user-select:none; -webkit-touch-callout:none; }`.
- Lightweight-charts v5 price-axis touch drag requires `handleScroll.vertTouchDrag:true`; engine drags disable chart interaction via `host.setChartInteraction(false)` (sets handleScroll false and axisPressedMouseMove false), restore via `applyInteractionOptions()`.
- `setChartInteraction(enabled)` restores `vertTouchDrag:true` etc; `autoScroll` getter viewMode === 'auto'; `freeScale` getter viewMode === 'free'.

**Playwright / testing quirks**
- Shared integrated browser page id: `41b0b525-90c6-4a55-9d78-7d7865fb2c3d`. `runPlaywrightCode` has global `page`, no global `browser`; get via `page.context().browser()`. Create fresh contexts with `browser.newContext({viewport,isMobile,hasTouch,deviceScaleFactor})`.
- CDP `Input.dispatchTouchEvent` gives precise touchStart/Move/End timing; Playwright `page.mouse.move` high-level overhead can exceed 420ms hold timers, so for desktop hold tests use CDP `Input.dispatchMouseEvent` (`mouseMoved` buttons:0, `mousePressed` button:left buttons:1, `mouseMoved` buttons:1, `mouseReleased`).
- `page.screenshot()` in integrated browser can reset layout/viewport, corrupt mobile screenshots or break active mouse drag (desktop 1280 mid-drag screenshot caused tool pointerup miss; retest without screenshot passed). Use screenshots after drag completed when possible; metrics from `page.evaluate` are reliable.
- Login helper: goto `https://app.mijan.live/auth/login`, fill `#identity`, `#password`, click `button[type="submit"]`, wait ~1.7s, goto `/trader/chart` or `/admin/chart`, wait ~3s.
- Tool button click via Playwright locator on mobile sometimes times out; use `page.evaluate(() => document.querySelector('[data-chart-tool="price_range"]').click())` to arm tool for tests.
- Shared page snapshot at end of runPlaywrightCode shows DOM of the shared browser page, not fresh test context; ignore.
- `ask_user` tool requires structured `{message, requestedSchema}`; user responds with selected option label.

**Option A design agreed (not implemented yet)**
- Long-press ~0.4s on empty chart origin (e.g. candle Close): snap origin to nearest candle OHLC; lock origin with dashed crosshair/marker/label; release finger; origin visible.
- Then touch/drag/tap anywhere on pane → endpoint moves, live measure from locked origin; fixed HUD at top (not under thumb) shows `%`, `points`, price diff, bars, duration, plus origin→endpoint snap labels; release with endpoint pins result, both markers visible; chart interaction restored so pan/zoom works; endpoint marker draggable to fine-tune; Done/× button + ESC closes; long-press new empty spot replaces origin.
- If user keeps holding after timer and drags immediately: endpoint moves and release pins if moved; release without movement leaves origin locked waiting for endpoint.
- If moving ≥8px before hold completes → cancel pending, normal pan (preserve OHLC/no accidental boxes).
- OHLC snap ON: find nearest candle by mapper logical `Math.round(xToLogical(x))`; verify `|x - candleX| <= radiusX` (touch ~30–34px, mouse ~18–20px); evaluate O/H/L/C priceToY; choose nearest within radiusY (touch ~24–26px, mouse ~14px); if hit return `{time: candle.time, price, snap: 'Open'|'High'|'Low'|'Close'}`; else return raw data point with `snap:null`. Store `origin`/`current` with optional `snap` string.
- Fixed HUD DOM to add in `chart-page.blade.php` inside chart canvas relative wrapper (sibling after `[data-chart-canvas]`, before quick edit/AI prompt):
  - `[data-chart-measure-hud]` hidden by default, absolute top-2 left-1/2 -translate-x-1/2 z-40, `pointer-events-none` wrapper with compact white/dark pill `pointer-events-auto`/close button.
  - spans `[data-chart-measure-pct]`, `[data-chart-measure-points]`, `[data-chart-measure-diff]`, `[data-chart-measure-bars]`, `[data-chart-measure-duration]`, `[data-chart-measure-levels]`; close button `[data-chart-measure-close]` with aria-label.
  - Phase `origin` shows “Origin locked” + “Drag or tap chart to measure” + `Origin: Close 3641.03`; active/pinned shows two/three lines: `-0.21% · -7,563 pts`, `-7.563 · 5 bars · 5m 1s`, `Close 3641.03 → Low 3638.20`; green if diff>=0 else rose.
- Workspace refs in constructor + bind `measureCloseBtn` → `engine.cancelMeasure()`; `updateMeasureHud(state)`; host callback `onMeasureChange: (state) => this.updateMeasureHud(state)`; import `formatDuration` alongside `drawingColor` from painter; mark measure DOM hidden/flex.
- Engine `publishMeasureState()` sends `{phase:'origin'|'dragging'|'pinned', origin, current, diff, pct, points, bars, seconds/duration, digits, direction}`; call on origin lock, endpoint update, pin, waiting, cancel/clear; `cancelMeasure()` publishes null and restores interaction; `paint` measure overlay uses `paintDrawing(..., { draft:true, hideChip:true })`; modify `paintPriceRange` to skip `drawMeasureChip` when `state.hideChip`.
- State machine suggested:
  - `measureDrag = { origin, current, pointerId:number|null, pointerType, startX, startY, dragging:boolean, hasEndpoint:boolean, pinned:boolean }`.
  - `beginPendingMeasure`: allow when pinned (new origin replaces); block if pending/drag/!pane; timer callback if pending & (!measureDrag || measureDrag.pinned) creates origin-locked measure with snapped origin, current=origin, `dragging:true`, `hasEndpoint:false`, `startX/Y` from pending, setChartInteraction(false), publish/redraw.
  - `handleMeasureMove`: pending moved ≥8 → clear pending; active dragging pointer updates current via `snapMeasurePoint(point, pointerType)`; mark hasEndpoint when moved ≥6px or data differs; publish/redraw.
  - `handleMeasureEnd`: pending → clear; active dragging → `dragging=false, pointerId=null`; if hasEndpoint → `pinned=true`, `setChartInteraction(true)`, detach window drag, publish/redraw; else stay origin-locked waiting (interaction stays false, window listeners stay to catch next pointer).
  - `handlePointerDown` cursor mode: if measureDrag exists and not pinned → intercept pointerdown in pane, start endpoint drag via `beginMeasureEndpointDrag(event, snapMeasurePoint(...))` (preventDefault/stopPropagation, pointerId/type, dragging true, pinned false, current snap, hasEndpoint if differs, setChartInteraction(false), attach window listeners, publish/redraw). If pinned and `isMeasureEndpointHit(point,event)` (project current; touch tolerance ~26px, mouse ~14px) → start endpoint drag; otherwise normal cursor flow (pan / long-press new origin via pending).
  - `clearPendingMeasure`: clear timer, pending null, detach window listeners if `!this.drag && !this.measureDrag?.dragging` (avoid leaking while pinned exists).
  - `cancelMeasure`: clear timer/pending/measure, detach; if had measure setChartInteraction(true), publish null, redraw.
  - `beginPendingMeasure` with pinned existing attaches window listeners; timer replaces pinned measure.
  - `snapMeasurePoint(x,y,pointerType)` as above; also helper `sameMeasurePoint`.
- Paint overlay in `paint()` if `measureDrag`: draw `price_range` with origin/current (even when same origin to show locked crosshair/marker), `{draft:true, hideChip:true}`.
- Tests to run after implementing: long-press origin lock on a candle near Close (snap label Close), release → HUD origin-locked & origin visible; drag/tap near Low → snap Low, live HUD values exact using candle high/low/close; release → pinned overlay/HUD persists, interaction restored; endpoint handle drag adjusts; HUD close clears; normal quick drag pans/no measure; price_range tool works; Free mode works; desktop mouse CDP hold works; console errors none; screenshots of pinned state; cleanup temp QA user/datasets/drawings; `npm run build`, `php artisan view:clear`, `php artisan test`, Pint, commit/push, bump SW `1.0.6`.
</technical_details>

<important_files>
- `resources/js/chart/drawings/engine.js`
  - Central drawing engine + current long-press quick measure implementation; must refactor measurement state for Option A/OHLC snap/HUD callbacks.
  - Key sections: constructor fields around line 70–95; `paint()` around 465–535; `resetForInstrument`/`onTimeframeChange`/`destroy` ~155–200; bind window handlers ~217; `setTool`/`cancelCurrentGesture` ~895–930; `handleContextMenu` ~1560; `handleEscape` ~1800; `isPanePoint`/`beginPendingMeasure`/`handleMeasureMove`/`handleMeasureEnd`/`clearMeasureHoldTimer`/`clearPendingMeasure`/`cancelMeasure` ~1260–1415.
- `resources/js/chart/drawings/painter.js`
  - `paintPriceRange` ~257–405 now includes crosshair guides/markers + `drawMeasureChip`; add `if (!state.hideChip)` around chip drawing; `formatDuration`, `hexToRgba`, `roundRectPath`, `clamp` available.
  - `paintDrawing` switch `price_range` calls `paintPriceRange(ctx, drawing, points, env, state)`.
- `resources/js/chart/workspace.js`
  - Constructor refs around 120–200; `initDrawingEngine` host callbacks around 1825–1855; `bindEvents` around 740; `initCanvasSettings`/`openCanvasSettings` ~3220–3290; quick edit methods ~3630–3720; Free mode tooltip in `syncViewControls` ~2420.
  - Needs HUD refs, close handler, `updateMeasureHud()`, `onMeasureChange` host callback, import `formatDuration`.
- `resources/views/livewire/common/chart/chart-page.blade.php`
  - Header toolbar canvas settings button line ~71; quick edit actions ~235; canvas settings popup ~583; chart canvas container `[data-chart-canvas]` line 92; add fixed measure HUD inside relative wrapper near quick edit/AI prompt.
- `public/pwa-sw.js`
  - `APP_VERSION = '1.0.5'`; bump to `1.0.6` after new JS/CSS build.
- `README.md`
  - Chart features documentation; quick measure bullet currently says long-press ~0.4s then drag any direction; update to Option A origin-lock + HUD + OHLC snap after implementation.
- `tests/Feature/Chart/ChartPageTest.php`
  - Markup assertions for quick edit buttons, header canvas settings button, reload button; add HUD markup assertions after adding Blade DOM.
- `resources/views/components/reload-btn.blade.php`, `resources/css/app.css`, `routes/web.php`, `app/Services/Account/UserDataResetService.php`, `app/Http/Controllers/Account/HardResetController.php`, `tests/Feature/Account/UserDataResetTest.php`
  - Completed prior tasks; don’t regress.
- Live built assets: `public/build/assets/app-Csw35sDt.js` + `app-frB9uV2Q.css`; `public/build/manifest.json`.

**Environment / live server**
- Windows PowerShell 5.1; paths backslash. `php artisan tinker` with here-string works; tinker `--execute` inline can avoid PowerShell quoting issues.
- Laravel 13.49, Livewire 4, PHP 8.6, MySQL 8.4; PHPUnit sqlite `:memory:` per `phpunit.xml`; full suite currently 224 tests / 4052 assertions (~13–35s).
- Apache vhosts serve workspace directly at `https://app.mijan.live`; never run `npm run dev` (creates `public/hot` with localhost Vite → mixed-content/SSL errors). After JS/CSS changes run `npm run build`, verify `public/hot` absent; after Blade changes `php artisan view:clear`.
- Do not run `view:clear` concurrently with `php artisan test` (caused `rename(): Access is denied` 500 race); run sequentially.
- Apache access log `E:\laragon\tmp\app-access.log`, error log `E:\laragon\tmp\app-error.log`; user Android IP `89.148.9.31` UA `Chrome/159.0.0.0 Mobile`; installed PWA currently loaded `app-o_RWUI72.js` at earlier test but SW eventually must refresh to latest (`app-Csw35sDt.js`).
- PWA SW: cache `mijan-pwa-cache-v{APP_VERSION}`, static assets stale-while-revalidate, navigation network-first; bump `APP_VERSION` when changing bundle (currently `1.0.5`, next bump likely `1.0.6`). Installed app shows “New Update Ready → Reload App” pill; user must tap it/close-reopen.

**Auth / data quirks**
- Admin `admin@mijan.live` / `password` (username `admin`); other active users id 6..10; user actively testing admin chart. Avoid modifying user data; use temporary QA trader via tinker and delete after (`chart_drawings`, `ai_conversations`, `User::withTrashed()->find(id)?->forceDelete()`).
- Hard reset endpoint resets current user’s data only; preserves account identity/access/AI quota/session.
- Login page reload button x-data has strict HTML attribute double-quote constraint: inside `x-data="..."`, JS strings must use single quotes; CSS selector must be `document.querySelector('meta[name=csrf-token]')` (not double-quoted attr value).

**Renderer / chart internals**
- Coordinate system: engine `localPoint(event)` = clientX/Y minus `canvasEl` rect (canvasEl includes price/time axes); `engine.paneSize` is paint target width/height excluding right price axis & time axis. Quick measure restricted to `isPanePoint(point)` (`0..paneSize.width`, `0..0..paneSize.height`) so price/time axis drags are not intercepted.
- `mapper.priceToY`/`timeToX` return pane-local coordinates (add `canvasEl` rect top/left for client coords). `mapper.timeToLogical`, `xToLogical`, `logicalToTime` exist; `projectPoints(points, mapper)`.
- `engine.paneSize`, `engine.mapper`, `engine.candles` via `host.getCandles` (`workspace.candles` candle objects have `{time, open, high, low, close,...}`), `workspace.digits`, `workspace.chart`, `workspace.candleSeries`, `workspace.engine` accessible via `window.mijanChart.getWorkspace()`.
- `paintDrawing(ctx, drawing, env, state)`; `price_range` calls `paintPriceRange(ctx, drawing, points, env, state)`; `state.draft` draws crosshair guides; chip placement uses `top - chipHeight - 6` etc. `formatDuration` exported from painter; `hexToRgba`, `roundRectPath`, `clamp`, `FONT_STACK` local.
- Engine `redraw()` calls `this.layer.redraw()` → chart primitive repaint. `emit()` triggers workspace callbacks/toolbar.
- Engine quick measure current state after 41b9a03 (needs refactor for Option A):
  - fields `pendingMeasure`, `measureDrag`, `measureHoldTimer`; `MEASURE_HOLD_MS=420`.
  - `beginPendingMeasure(event, point)` on cursor empty pane pointerdown: stores pointerId/startX/startY/origin raw data; adds window pointermove/up/cancel capture; starts timer; timer creates `measureDrag={pointerId,origin:raw,current:origin}`, `host.setChartInteraction(false)`, redraw.
  - `handleMeasureMove`: pending movement ≥8px cancels pending (normal pan); active updates current any direction via raw `toData`; `handleMeasureEnd` clears pending/restores; `clearPendingMeasure`; `cancelMeasure`; `handleEscape` cancels; reset/timeframe/tool/destroy cancel.
  - workspace host in `initDrawingEngine()` currently has `isDark`, `getTimeframe`, etc (no `isAutoMode` after f08bbff removed; no `onMeasureChange` yet).
- Chart CSS touch rules: `.chart-workspace [data-chart-canvas], .chart-workspace [data-chart-canvas] canvas { touch-action:none; -webkit-user-select:none; user-select:none; -webkit-touch-callout:none; }`.
- Lightweight-charts v5 price-axis touch drag requires `handleScroll.vertTouchDrag:true`; engine drags disable chart interaction via `host.setChartInteraction(false)` (sets handleScroll false and axisPressedMouseMove false), restore via `applyInteractionOptions()`.
- `setChartInteraction(enabled)` restores `vertTouchDrag:true` etc; `autoScroll` getter viewMode === 'auto'; `freeScale` getter viewMode === 'free'.

**Playwright / testing quirks**
- Shared integrated browser page id: `41b0b525-90c6-4a55-9d78-7d7865fb2c3d`. `runPlaywrightCode` has global `page`, no global `browser`; get via `page.context().browser()`. Create fresh contexts with `browser.newContext({viewport,isMobile,hasTouch,deviceScaleFactor})`.
- CDP `Input.dispatchTouchEvent` gives precise touchStart/Move/End timing; Playwright `page.mouse.move` high-level overhead can exceed 420ms hold timers, so for desktop hold tests use CDP `Input.dispatchMouseEvent` (`mouseMoved` buttons:0, `mousePressed` button:left buttons:1, `mouseMoved` buttons:1, `mouseReleased`).
- `page.screenshot()` in integrated browser can reset layout/viewport, corrupt mobile screenshots or break active mouse drag (desktop 1280 mid-drag screenshot caused tool pointerup miss; retest without screenshot passed). Use screenshots after drag completed when possible; metrics from `page.evaluate` are reliable.
- Login helper: goto `https://app.mijan.live/auth/login`, fill `#identity`, `#password`, click `button[type="submit"]`, wait ~1.7s, goto `/trader/chart` or `/admin/chart`, wait ~3s.
- Tool button click via Playwright locator on mobile sometimes times out; use `page.evaluate(() => document.querySelector('[data-chart-tool="price_range"]').click())` to arm tool for tests.
- Shared page snapshot at end of runPlaywrightCode shows DOM of the shared browser page, not fresh test context; ignore.
- `ask_user` tool requires structured `{message, requestedSchema}`; user responds with selected option label.
</important_files>

<next_steps>
Remaining work (current task): implement user-selected **Option A + OHLC snap ON** for crosshair measurement.

Immediate next steps:
1. Refactor `engine.js` measurement state machine as detailed in Technical Details:
   - Add `snapMeasurePoint(x, y, pointerType)`, `sameMeasurePoint`, `beginMeasureEndpointDrag`, `isMeasureEndpointHit`, `publishMeasureState`; extend `measureDrag` fields; timer origin-lock uses snapped origin; pending movement before hold still cancels; allow long-press new origin while pinned; pinned endpoint handle drag; release pins vs stays origin-waiting; cancel publishes null/restores interaction; clear pending detaches listeners if no active drag (`!this.drag && !this.measureDrag?.dragging`).
   - In `paint()`, draw measure overlay with `{draft:true, hideChip:true}`; modify `paintPriceRange` to skip chip when `hideChip`.
2. Add fixed HUD DOM in `chart-page.blade.php` (`[data-chart-measure-hud]` + pct/points/diff/bars/duration/levels/close), refs + `measureCloseBtn` binding + `updateMeasureHud(state)` + host `onMeasureChange` in `workspace.js`; import `formatDuration`.
3. Update README measurement bullet to Option A behavior and OHLC snap; bump `public/pwa-sw.js` `APP_VERSION` to `1.0.6`.
4. Build `npm run build`; verify `public/hot` absent; `php artisan view:clear`.
5. Live test with temporary QA trader (create via tinker, clean after):
   - Mobile touch: long-press near a candle Close → snap label Close, origin marker/HUD “Origin locked” visible after lifting finger; drag/tap near its Low → snap Low, live HUD points/%/diff/bars/duration, release pins overlay/HUD, chart interaction restored; endpoint handle drag adjusts; HUD close/× clears; normal quick drag pans no box; price_range tool still works; Free mode works; desktop mouse hold+drag works (use CDP mouse events for timing); screenshots of pinned state; no console errors.
   - Verify exact snap values equal candle OHLC (e.g., origin.price === candle.close, current.price === candle.low, origin.time/current.time === candle.time).
6. Run full `php artisan test`, Pint on touched PHP if any, commit and push with trailer, clean temp QA user/datasets/drawings, verify working tree clean.
</next_steps>