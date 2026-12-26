<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine 3 + lightweight-charts v5 trading platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). User speaks Hinglish, expects full implementation, live verification in shared browser page `9445af48-6cfa-4a96-bbbb-881c6bb48790` (`https://app.mijan.live/admin/chart`), tests/Pint/Vite build, README update, PWA version bump, and commit + push with `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.

Current in-progress task: Long/Short position tool defaults — **Qty `0.01`, Leverage `500`, SL `250 points`, TP `1:2`**. Implementation is mostly written and built, but live verification exposed a decimals mismatch in engine `buildPositionAt()` (uses `priceDecimals()` giving risk `0.00025` instead of `0.25`); needs correction, live long/short verification, cleanup of temp drawing id `967`, full tests, commit/push.
</overview>

<history>
1. **Position tool upgrade committed `5760fcc` (PWA 1.0.67)**
   - Added Qty/Price per qty/Leverage, Position value/Margin, P&L/ROI in properties + pills, dynamic custom R:R shortcuts persisted in localStorage, backend validation for qty/leverage.
   - Live verified long/short, reload, Reset; full tests `299 passed / 5123 assertions`.

2. **User asked full chart/tools audit**
   - Audited indicators (Levels 111 levels, FVG 354, Blocks 103), timeframes/candle types (1m/5m/1s, Ticks 100/75 custom, Range 1.000/1.500 exact 298/298), ms Range/Ticks replay, all 13 dock tools + properties/persistence, lock/duplicate/undo/redo/delete/list, canvas settings, favorites, fullscreen, range measure, instrument search/switch, AI prompt open; zero JS errors. Dashboard stale 500 page reloaded normally.
   - Cleaned all temp drawings/preferences; reported all green.

3. **User asked platform explanation for Mijan**
   - Provided comprehensive Hinglish operator guide: admin panel/traders/AI quota/permissions (markets 10 types, special features levels/fvg/blocks/replay), data sources (Exness MT5 bridge, Fyers daily token expiry 6:30 IST, Binance, datasets, raw ticks), chart tools/indicators/replay/canvas/viewport/AI bot, golden rules, daily checklist.

4. **User asked live bot testing 3–5 tasks**
   - Tested Mijan AI Trader Bot on live chart: (1) set 5m timeframe ✅, (2) Levels indicator ON + 50 active levels reported (107 total incl used) ✅, (3) latest 2 STH + 2 STL plotted via scanner → 4 AI horizontal lines exact prices/labels ✅, (4) long position with qty1 leverage10 entry 3636.682 stop 3618.499 target 3673.049 ✅, (5) replay start 24 Dec 2026 18:30 UTC paused ✅.
   - Cleaned AI drawings 799–803, Levels off, restored 1m, left bot chat history open. Screenshot saved at `c:/Users/Administrator/.copilot/session-state/013ae3b9-af2c-40f7-ab8d-f8e432908964/files/bot-test-5-tasks.png`.

5. **Bug #1 — price axis / price-line drag stealing by rectangle — fixed commit `a326d46` (PWA 1.0.69)**
   - `engine.js`: `handlePointerDown` now returns early when pointer is outside drawing pane (`if (this.paneSize.width > 0 && this.paneSize.height > 0 && !this.isPanePoint(point)) return;`) so price/time scale drags are never intercepted by drawings.
   - `hitTestAt`: thin lines (`horizontal_line`, `vertical_line`, `trend_line`) prioritized over filled shape bodies.
   - Live: horizontal line at 3626 overlapping rectangle dragged to 3627.349 while rectangle unchanged; axis drag changed `autoScale:true→false`, `viewMode:auto→free`, rectangle unchanged. Added regression test `test_drawing_pointer_handling_ignores_price_and_time_axes`.

6. **Bug #2 — PWA fullscreen top toolbar under mobile status bar — fixed commit `42312d8` (PWA 1.0.70)**
   - `chart.css`: fullscreen `:fullscreen` and `.is-expanded` use `100dvh` plus safe-area padding via `--safe-area-*`/`env(safe-area-inset-*)`.
   - Live simulated mobile 390×844 with safe insets `47/20/34/18px`: root padding exact, toolbar `x:18,y:47,right:370`; actual click on instrument opened Search markets popup; `.is-expanded` same; desktop padding 0. Test `test_chart_fullscreen_respects_device_safe_areas`.

7. **Punch-hole camera cutout — fixed commit `91b576f` (PWA 1.0.71)**
   - Android Chrome often reports `env(safe-area-inset-top)=0` in immersive fullscreen.
   - `chart.css`: fullscreen/expanded use `max(var(--safe-area-*), var(--chart-cutout-*))`; touch coarse-pointer fallbacks: portrait top `32px` bottom `16px`; landscape top `8px`, left/right `32px`, bottom `16px`.
   - Live verified CDP touch/mobile: portrait padding `32/0/16/0`, toolbar y32; landscape `8/32/16/32`, toolbar x32..812; real safe inset simulation still respected; desktop 0 padding.

8. **Tool behavior — continuous mode then reverted commit `1e62704` (PWA 1.0.73)**
   - First commit `7680282` made tools stay active for multiple drawings; user said previous behavior was correct and wants single-use auto switch to mouse/cursor.
   - Reverted in `1e62704`: after one drawing/position/brush/text, `engine.tool = CURSOR_TOOL`, `host.setChartInteraction(true)`.
   - Live: rectangle drag, horizontal line click, long position click, brush stroke, text commit each switched to cursor/pressed state; temp drawings cleaned. Test renamed `test_drawing_tool_switches_back_to_cursor_after_single_use`.
   - Full suite at this point: `302 passed / 5141 assertions`.

9. **Current task — Long/Short defaults Qty 0.01, Leverage 500, SL 250 points, TP 1:2 (UNCOMMITTED)**
   - Implemented constants/conversions/default geometry/reset/tests/README/PWA bump/build.
   - Live created temporary `long_position` id `967` and opened properties: settings correct (`qty:0.01, leverage:500, slMode:'points', tpMode:'points'`), panel qty `0.01`, leverage `500`, RR `1 : 2.00`, SL input `0.250`, TP input `0.500` — **WRONG**: expected SL input `250.000` / TP `500.000` and price distances `0.250` / `0.500`. Actual raw points: entry `3634.35727`, stop `3634.35702` (diff `0.00025`), target `3634.35777` (diff `0.0005`). Cause: engine `buildPositionAt` uses `this.priceDecimals()` (apparently returns `6`) instead of chart digits `3`, so `pointsToPriceDistance(250, 6)=0.00025`; workspace uses `this.digits` `3` so it displays `0.00025*1000=0.250`.
   - Need fix engine decimals to actual instrument digits (likely `Number(this.host.getDigits?.() ?? 2)` or equivalent), rebuild, live verify long & short exact default geometry/panel values, cleanup temp id967, full tests, commit/push.
</history>

<work_done>
Currency uncommitted changes for current position-defaults task:
- `resources/js/chart/drawings/position.js`
  - Added constants:
    ```js
    export const DEFAULT_POSITION_QTY = 0.01;
    export const DEFAULT_POSITION_LEVERAGE = 500;
    export const DEFAULT_POSITION_STOP_POINTS = 250;
    export const DEFAULT_POSITION_TARGET_RR = 2;
    ```
    (`DEFAULT_POSITION_AMOUNT = 1000`, `MAX_POSITION_LEVERAGE = 1000` retained; `DEFAULT_POSITION_LEVERAGE` changed from 1 to 500; `normalizePositionSettings` fallback now uses 500.)
  - Added `pointsToPriceDistance(points, digits=0)` = `value / Math.pow(10, Math.max(0, Number(digits)||0))`
  - Added `priceDistanceToPoints(distance, digits=0)` = `value * Math.pow(10, ...)`
  - `distanceFromValue(value, mode, entryPrice, qty, digits = 0)` points branch now `pointsToPriceDistance(v,digits)`
  - `valueFromDistance(distance, mode, entryPrice, qty, digits = 0)` points branch now `priceDistanceToPoints(distance,digits)`
  - Default digits=0 preserves legacy callers behavior when digits omitted.
- `resources/js/chart/drawings/tools.js`
  - Import includes `DEFAULT_POSITION_QTY`, `DEFAULT_POSITION_LEVERAGE`
  - Position default settings now:
    `{ ...base, amount: DEFAULT_POSITION_AMOUNT, qty: DEFAULT_POSITION_QTY, leverage: DEFAULT_POSITION_LEVERAGE, slMode: 'points', tpMode: 'points', showLabels: true, showAxisLabels: true }`
- `resources/js/chart/drawings/engine.js`
  - Import expanded with `DEFAULT_POSITION_LEVERAGE, DEFAULT_POSITION_QTY, DEFAULT_POSITION_STOP_POINTS, DEFAULT_POSITION_TARGET_RR, pointsToPriceDistance`.
  - `buildPositionAt(tool,x,y,anchor)` rewritten to fixed defaults:
    ```js
    const decimals = this.priceDecimals();
    const risk = pointsToPriceDistance(DEFAULT_POSITION_STOP_POINTS, decimals);
    ...
    const stopPrice = Math.max(1e-9, Number((entry.price - dir * risk).toFixed(decimals)));
    const targetPrice = Math.max(1e-9, Number((entry.price + dir * risk * DEFAULT_POSITION_TARGET_RR).toFixed(decimals)));
    ```
    **BUG:** `this.priceDecimals()` returns wrong scale (effectively 6 on XAUUSD where digits=3); must use chart digits.
  - `resetSelectedSettings` position branch now resets `amount=1000`, `qty=DEFAULT_POSITION_QTY`, `leverage=DEFAULT_POSITION_LEVERAGE`, `slMode='points'`, `tpMode='points'`, labels true; removed unused `entryPrice`.
- `resources/js/chart/workspace.js`
  - `syncPositionSection`: `valueFromDistance(m.risk, m.slMode, m.entryPrice, m.qty, this.digits)` and TP equivalent pass `this.digits`.
  - `commitPositionLevel`: `distanceFromValue(input.value, mode, m.entryPrice, m.qty, this.digits)` and display `valueFromDistance(..., metrics.qty, this.digits)`.
- `tests/Feature/Chart/ChartPageTest.php`
  - Updated existing assertion `patch.leverage = 1` → `patch.leverage = DEFAULT_POSITION_LEVERAGE`.
  - Added `test_long_short_position_tool_defaults_are_qty_001_leverage_500_sl_250_points_rr_1_2` checking constants, conversion formulas, tools defaults, engine risk/TARGET_RR/patch reset, workspace digits args. ChartPageTest focused run `22 passed / 440 assertions` (source-level only; doesn't catch engine decimals bug).
- `README.md`
  - Updated Position & risk bullet + Reset bullet to new defaults & points semantics.
  - Added changelog bullet **“Long/Short default trade setup”** describing qty0.01/leverage500/SL250 points/TP1:2 and points = ticks ×10^digits (XAUUSD 250 points=0.250 price). May need minor adjustment after fix if needed.
- `public/pwa-sw.js`
  - `APP_VERSION = '1.0.74'` (uncommitted).
- Built assets: `npm run build` produced `app-Lirqa1JP.js`, CSS `app-CTkQBQ-I.css`; browser reloaded and running this build.
- Live browser current state:
  - XAUUSD, 1m, viewport 1280×720; user drawings ids `902–911` (`trend_line, price_range, trend_line, horizontal_line, price_range, trend_line, horizontal_line, trend_line, price_range, long_position`) must be preserved.
  - Our temporary `long_position` id `967` exists from live test; properties panel currently open for it. Must delete id 967 via engine select/deleteSelected and close props; verify only user drawings remain. Other test drawings previously deleted.

Prior committed work already in repo:
- `5760fcc` position qty/leverage/RR upgrade (PWA 1.0.67)
- `a326d46` axis drag guard + line priority (PWA 1.0.69)
- `42312d8` fullscreen safe areas (PWA 1.0.70)
- `91b576f` punch-hole cutout guards (PWA 1.0.71)
- `7680282` continuous tools (later reverted)
- `1e62704` restore single-use tools auto cursor (PWA 1.0.73)
</work_done>

<technical_details>
- **Position math)** `normalizePositionSettings`: qty explicit setting > 0 else legacy `amount / entryPrice`; leverage valid 1..1000 else `DEFAULT_POSITION_LEVERAGE` (now 500); `positionMetrics` computes positionValue = qty*entry, margin=value/leverage, riskAmount=risk*qty, rewardAmount=reward*qty, riskRoiPct=riskAmount/margin*100, rewardRoiPct=rewardAmount/margin*100, ratio=reward/risk.
- **Points semantics decided)** position `Pts` unit is instrument points/ticks (`price distance × 10^digits`); for XAUUSD 3 digits, 250 points = 0.250 price, 500 points=0.500. `distanceFromValue`/`valueFromDistance` take optional `digits=0` preserving old 4-arg behavior; workspace passes `this.digits` (3 XAUUSD). Desired defaults: long entry E → stop E−0.250, target E+0.500; short → stop E+0.250, target E−0.500; properties SL input `250.000`, TP input `500.000`, RR `1 : 2.00`.
- **Current bug)** `engine.buildPositionAt` uses `this.priceDecimals()` which returned effective 6; need inspect `priceDecimals()` in engine (likely computes max decimals from price values or mapper) and replace with actual chart digits. Host exposes `getDigits`? Check `initDrawingEngine` host around workspace ~3148: likely `getDigits: () => this.digits` (workspace `this.digits = 3`). Use `Number(this.host.getDigits?.() ?? this.priceDecimals())` or direct host digits; ensure rounding uses chart digits.
- Existing stored drawings preserve their saved `qty/leverage/slMode/tpMode`; user drawing 911 has `qty:0.01, leverage:1, percent` and must stay unchanged unless user edits/reset. New drawings default qty .01 leverage500 points modes. AI `createDrawings` merges `defaultSettings`, so AI-created positions omit settings also get new defaults.
- `DrawingService::sanitizeSettings` already validates qty (`>0 ≤1e12`, round8) and leverage (`1..1000`, round4); no backend changes needed for defaults.
- `formatPositionValue(value, mode)` points uses `toFixed(this.digits)`; once risk distance correct, `valueFromDistance(0.25,'points',...,3)=250` displays `250.000`; desired.
- Tests/Pint: `vendor\bin\pint.bat ... --test`; full PHPUnit last full `302 passed / 5141 assertions` at commit `1e62704`; current focused ChartPageTest `22 passed / 440 assertions`.
- **View cache race)** running `php artisan view:clear`/PHPUnit while browser reloads/service worker updates causes `rename(): Access is denied` / HTTP 500 in ChartPageTest; wait 800ms–3s and rerun if first failure; not a code bug.
- **PWA cache)** CSS/JS changes require bumping `public/pwa-sw.js` APP_VERSION before browser reload; if rebuilding again under same version shared browser may keep old cached bundle, bump version or clear SW. Current working version 1.0.74 (already loaded app-Lirqa1JP.js; if further JS edit + build bump to 1.0.75 before reload).
- **Shared browser quirks)** Use `runPlaywrightCode` pageId `9445af48-6cfa-4a96-bbbb-881c6bb48790`; DOM `.click()` or page.mouse works; after prompt minimized/changes viewport returns to 1280×720; actual user actively creates drawings on shared page, so **never delete user drawings**; only delete IDs created in test. Current user drawings 902–911.
- **Tool single-use behavior)** engine `buildPositionAt` / `completeDraft` / text `commitEditor` reset `this.tool = CURSOR_TOOL; this.host.setChartInteraction?.(true)` after creation; do not remove (user explicitly wants one-use auto cursor). `placeToolAtCursor` shortcuts also one-shot.
- **PWA safe areas)** chart.css fullscreen rules now:
  - `.chart-workspace:fullscreen, .chart-workspace.is-expanded` declare `--chart-cutout-*:0px` and `padding-*: max(var(--safe-area-*, env(...)), var(--chart-cutout-*))`.
  - `@media (hover:none) and (pointer:coarse)` → top32 bottom16.
  - `@media (hover:none) and (pointer:coarse) and (orientation:landscape)` → top8 bottom16 left32 right32.
  - `:fullscreen` `width:100vw; height:100vh; height:100dvh`.
- **Chart drawing hit testing)** `engine.handlePointerDown` ignores pointer outside pane (`isPanePoint`); `hitTestAt` prioritizes horizontal/vertical/trend lines before other bodies. `chart-workspace [data-chart-canvas]` has touch-action none.
- **User drawings state)** At last check prior to current task user drawings 902-911; temp id967 created during current live test; ensure cleanup.
</technical_details>

<important_files>
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\drawings\position.js` — position constants/conversions; current uncommitted defaults constants + pointsToPriceDistance/priceDistanceToPoints + distance/value signatures. Must verify fallback/format.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\drawings\engine.js` — `buildPositionAt` currently uses wrong `priceDecimals()` for `pointsToPriceDistance`; fix to chart digits; `resetSelectedSettings` defaults; import constants; pointer/line drag fixes; single-use tool reset.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\drawings\tools.js` — `defaultSettings` position now qty0.01/leverage500/points modes; `TOOL_STYLE`.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\workspace.js` — passes `this.digits` to `valueFromDistance`/`distanceFromValue` in syncPositionSection (~8586–8590) and commitPositionLevel (~8733–8736); also properties handlers, R:R shortcuts, fullscreen logic.
- `E:\laragon\www\mijan\app.mijan.live\resources\css\chart.css` — fullscreen safe areas + punch-hole fallback media rules (committed); no current uncommitted change likely none.
- `E:\laragon\www\mijan\app.mijan.live\resources\views\livewire\common\chart\chart-page.blade.php` — position panel markup; range settings; toolbar.
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\ChartPageTest.php` — current new defaults test + single-use/axis/safe-area tests; update if architecture changes; focused 22 passed.
- `E:\laragon\www\mijan\app.mijan.live\public\pwa-sw.js` — `APP_VERSION` currently uncommitted `1.0.74`; bump if rebuilding again.
- `E:\laragon\www\mijan\app.mijan.live\README.md` — updated position defaults/changelog + previous fixes; adjust if needed.
- `E:\laragon\www\mijan\app.mijan.live\app\Services\Chart\DrawingService.php` — sanitize qty/leverage already done; no current change.
</important_files>

<next_steps>
1. Inspect `priceDecimals()` and host `getDigits` in `engine.js`/workspace (`initDrawingEngine` host). Fix `buildPositionAt` to use actual chart digits (e.g. `const decimals = Number(this.host.getDigits?.() ?? 2);`) so XAUUSD 3-digit `pointsToPriceDistance(250,3)=0.25` and prices round to 3 decimals; verify target/stop diff exactly 0.25/0.5.
2. Check `formatPositionValue`/panel after fix: expected qty `0.01`, leverage `500`, SL input `250.000`, TP input `500.000`, RR `1 : 2.00`, position value/margin live; check `pointsToPriceDistance` and `valueFromDistance` roundtrip.
3. Node check/build; bump PWA to `1.0.75` if JS changed; reload shared page; delete stale temp drawing id967 if still exists (close props), preserving user drawings 902–911; test both long and short creation via toolbar click:
   - long entry E: stop E−0.250, target E+0.500; short entry E: stop E+0.250, target E−0.500; settings qty .01 leverage500 slMode/tpMode points; panel values 0.01/500/250.000/500.000/RR 1:2.
   - cleanup temp drawings; confirm API/local only user drawings remain; restore cursor/no selected.
4. Update tests if needed (current source test already passes); run `php artisan view:clear`, wait, full `php artisan test --compact` (expect ~303 tests? current total was 302 + new test = 303? Focused passed 22; full count likely 303); run Pint/diff check if touched PHP.
5. Commit + push with trailer; final Hinglish report: defaults implemented, points semantics, live values, PWA version, tests, preserves old drawings.
</next_steps>