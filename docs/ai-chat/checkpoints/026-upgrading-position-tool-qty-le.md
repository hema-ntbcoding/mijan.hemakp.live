<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine 3 + lightweight-charts v5 trading platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). User speaks Hinglish and expects complete implementation, live verification in shared browser page `9445af48-6cfa-4a96-bbbb-881c6bb48790` (`https://app.mijan.live/admin/chart`), tests/Pint/Vite build, README update, PWA version bump, and commit + push with `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.

Current in-progress task: upgrade **Long/Short position tools** with editable Qty, Price per qty, Leverage, calculations (position value, margin, P&L/ROI), and customizable R:R shortcuts (defaults + user-added, one-click TP set).
</overview>

<history>
1. **Committed prior work in this session**
   - `753e02e` — millisecond-accurate Ticks/Range replay (PWA 1.0.61): backend micro replay bounds/availability/snapshots with `open_msc/close_msc`, `as_of_ms`, `before_ms`, `next_time_ms`; popup seconds+ms input, ms availability/Use nearest, replay widget ms cursor/countdown/badge/lazy older history.
   - `06700d1` — custom Tick/Range candle sizes (PWA 1.0.62): custom ticks 5–5000 + custom range size symbol-aware 0.25x–50x base, saved chips in localStorage (`mijan:chart:custom-ticks`, `mijan:chart:custom-range-sizes`).
   - `8e28007` — fixed Range candle high-low exact (PWA 1.0.63): `MicroCandleService::buildDayRangeBars()` continuous-path boundary splitting; all closed bars high-low exactly range size; live verified 299/299 exact for 0.500/1.000/1.500; cache key `micro_day_v3`.
   - `2da574b` — drawing labels anchored to drawings, removed pane-edge clamping in `painter.js` for price range chip, line text, Fib, pin, FVG, candle marker, position pills (PWA 1.0.64). Live verified user price-range drawing id 765.
   - `fe8a39b` — Price range / Range tool full settings customization (PWA 1.0.65):
     - Settings: `color`, `width 1–4`, `fill`, `autoColor`, `showDiagonal`, `showLabel`, `showPercent`, `showPoints`, `showPriceDiff`, `showBars`, `showDuration`, `labelPosition` top/inside/bottom, `label` custom heading.
     - `TOOL_STYLE.price_range = { color: true, width: true, fill: true, range: true }`; defaultSettings + engine reset; painter dynamic measure chip (title/primary/secondary), `measureChipLayout`; backend `DrawingService::sanitizeSettings` validates new flags/position/label.
     - Properties Blade section `data-chart-prop-section="range"`; workspace `syncRangeSection`, handlers, color selection auto-disables autoColor for price_range.
     - Live verified unlock existing drawing 765, custom purple width3 inside label “Swing range”, persisted after reload, Reset restored defaults, re-locked; tests 297 passed / 5067 assertions.

2. **Current task — Long/Short position tool upgrade (uncommitted, partially implemented)**
   User request: “long, short wala tool ... usme qty, and price per qty and kitna leverage use krna h ... accordingly calculation dikhe ... uski customization bhi kr paye ... shortcuts chahiye jaise 1:1, 1:2, 1:3 aise apni mrji se add kr paye or by default bhi ho taki single click se tp set ho paye bina kisi issue k”.
   - Already edited `position.js`, `tools.js`, `engine.js`, `painter.js`, Blade position section, CSS, and started `workspace.js`.
   - `workspace.js` currently ONLY imports/constants/constructor `this.rrShortcuts = this.loadPositionRrShortcuts();`; methods not yet implemented and `propEls`/handlers/syncSection still old (amount/rrBtns), so app currently broken until finished.
</history>

<work_done>
**Committed baseline:** `fe8a39b` (PWA 1.0.65), full suite 297 passed / 5067 assertions, browser state Range 1.000, drawing id 765 locked=true with default new price_range settings, props closed.

**Uncommitted position-tool edits already applied:**
- `resources/js/chart/drawings/position.js`
  - Added `DEFAULT_POSITION_LEVERAGE = 1`, `MAX_POSITION_LEVERAGE = 1000`.
  - `normalizePositionSettings(settings = {}, entryPrice = null)`: returns `amount` (legacy default 1000), `qty` (explicit settings.qty > 0 else legacy `amount/entryPrice`), `leverage` (valid 1..1000 default 1), `slMode`, `tpMode`.
  - `positionMetrics`: now computes `qty`, `leverage`, `positionValue = qty * entryPrice`, `margin = positionValue / leverage`, `riskAmount = risk * qty`, `rewardAmount = reward * qty`, `riskRoiPct = riskAmount / margin * 100`, `rewardRoiPct = rewardAmount / margin * 100`, `marginRiskPct`; legacy amount fallback remains equivalent for old drawings.
  - `distanceFromValue` / `valueFromDistance` 4th parameter is now `qty` (amount mode: `value / qty`, `distance * qty`; equivalent to legacy `amount/entryPrice`).
  - Added `formatLeverage(leverage)` → `"1x"`, `"12.5x"`.
- `resources/js/chart/drawings/tools.js`: defaultSettings for position tools now includes `leverage: 1` (still `amount: DEFAULT_POSITION_AMOUNT`, `showLabels`, `showAxisLabels`).
- `resources/js/chart/drawings/engine.js`: `resetSelectedSettings()` position branch now sets `patch.amount = DEFAULT_POSITION_AMOUNT`, `patch.qty` computed from default amount / entry price (rounded 8), `patch.leverage = 1`, plus existing modes/labels resets.
- `resources/js/chart/drawings/painter.js`
  - Imports `formatLeverage`.
  - `paintPosition` target/stop pill tiers now show:
    - Target tier0: `Target: …`, `P&L: +… · ROI: +…%`, `Value: … · Margin: …`; tier1 `Target + P&L`; tier2 rewardCore.
    - Stop tier0: `Stop: …`, `P&L: … · ROI: -…%`, `Qty: … · Leverage: …`; tier1 `Stop + P&L`; tier2 riskCore.
    - Info pill uses `m.qty` for open P&L and lines: tier0 `Open P&L…, Qty…` / `R:R … · …x · Margin: …`; tier1 existing R:R; tier2 compact.
  - `positionPillLineTier` chooses richest tier fitting box width.
- `resources/views/livewire/common/chart/chart-page.blade.php`
  - Position section replaced old `Entry amount` input + fixed 1:1..1:4 R:R grid with:
    - Qty input `[data-chart-prop-qty]` aria-label “Quantity”
    - Price per qty input `[data-chart-prop-price-per-qty]` aria-label “Price per quantity”
    - Leverage input `[data-chart-prop-leverage]` min1 max1000 step1 + `x`
    - Computed readouts `[data-chart-prop-position-value]`, `[data-chart-prop-margin-value]`
    - R:R shortcuts container `[data-chart-prop-rr-list]`, add input `[data-chart-prop-rr-input]`, Add button `[data-chart-prop-rr-add]`, error `[data-chart-prop-rr-error]`, hint text; kept `[data-chart-prop-rr-value]`.
    - SL/TP mode buttons/value/hints unchanged.
- `resources/css/chart.css`: added `.chart-prop-rr-wrap` and `.chart-prop-rr-remove` styles (light/dark) for dynamic shortcut buttons + × remove.
- `resources/js/chart/workspace.js`
  - Import updated to include `formatLeverage`, `formatPositionRatio` (still imports distanceFromValue/formatMoney/normalizePositionSettings/positionMetrics/stopPriceFor/targetPriceFor/valueFromDistance).
  - Added constants `POSITION_RR_STORAGE_KEY = 'mijan:chart:position-rr-shortcuts'`, `DEFAULT_POSITION_RR_SHORTCUTS = [1,2,3,4]`, `MAX_POSITION_RR_SHORTCUTS = 12`.
  - Constructor added `this.rrShortcuts = this.loadPositionRrShortcuts();` before `this.onPopupClosed`.
  - **NOT YET DONE**: `loadPositionRrShortcuts`, `persistPositionRrShortcuts`, propEls new refs, new handlers, sync/commit methods, applyPositionRR fixes; existing old `amountEl`/`rrBtns` code still present and will be null/empty.

**Not yet edited for current task:** `app/Services/Chart/DrawingService.php` (backend sanitize qty/leverage), tests, README, PWA version (still 1.0.65), build.
</work_done>

<technical_details>
- Workspace properties code around `initDrawingProperties` (~line 7554), `syncPropsPanel` (~7940), `syncPositionSection` (~8350), `commitPositionLevel`/`applyPositionRR` (~8420), `openDrawingProperties` (~7903). Engine `emit()` calls host `syncDrawingToolbar`, which calls `syncPropsPanel()` when `propsOpen`; so `applySelectedSettings` updates panel automatically. `applySelectedPoint(index,{price/time})` persists and emits; returns boolean false invalid/locked.
- Existing engine `applySelectedSettings(patch,{preview})` generic merges settings, redraws, records undo, persists.
- Backend `DrawingService::sanitizeSettings()` whitelist: `color`, `labelBg`, `labelPosition` (currently top/right/bottom/left or top/inside/bottom for PriceRange), colors, `width 1–4`, `fill`, `amount` (numeric >0 <=1e12 rounded 8), `slMode`/`tpMode` points/percent/amount, bool flags list (includes showLabels, showAxisLabels, showPrice, showDate, showTime, showHLine, showVLine, extendLeft, extendRight, showPriceLabels, autoColor, showDiagonal, showLabel, showPercent, showPoints, showPriceDiff, showBars, showDuration, locked), text for line/pin, label/pattern for fvg/candle, label for price_range max80, fontSize 10..32, fibLevels, text notes. Unknown settings keys are dropped (not errored); therefore new `qty` and `leverage` MUST be added to sanitizeSettings or reload loses them.
- `distanceFromValue`/`valueFromDistance` now take qty 4th arg; update workspace calls from `m.amount` to `m.qty` otherwise amount-mode SL/TP conversions would be wrong when explicit qty set.
- Legacy compatibility: existing position drawings have `amount` and no `qty`/`leverage`; normalize derives qty = amount/entryPrice, leverage=1, preserving old P&L/labels numerically. New UI edits qty explicitly; `amount` setting remains stored legacy but ignored once `qty` present. Existing API test `test_position_size_and_risk_reward_settings_are_validated` asserts `amount` setting values and must keep passing.
- Existing workspace `commitPositionLevel` uses `distanceFromValue(input.value, mode, m.entryPrice, m.amount)` and `valueFromDistance(..., m.entryPrice, m.amount)`; update both to `m.qty`.
- Existing workspace `formatPositionValue(value, mode)` returns points `toFixed(this.digits)` else `toFixed(2)`; keep for SL/TP inputs.
- Position tool capability currently `TOOL_STYLE.long_position/short_position = { position: true, labels: true }`; color/width/fill not exposed; user “customization” covered by editable qty/price/leverage + R:R shortcut add/remove + existing labels toggles.
- Shortcuts planned: localStorage global list default `[1,2,3,4]`; add input accepts numeric ratio e.g. `1.5`, `5`; validate finite >0 <=1000, dedupe tolerance, max 12; remove via ×; buttons render `1:${formatPositionRatio(ratio)}` and show active when `m.risk>0 && Math.abs(m.ratio - ratio) < 0.005`; click calls `applyPositionRR(ratio)`.
- `applyPositionRR` existing logic: if risk<=0, sets fallback stop at entry ±1% (`risk=entryPrice*0.01`, applySelectedPoint(2)), then sets target price `targetPriceFor(tool, entryPrice, risk*ratio)` via applySelectedPoint(1); should call `syncPropsPanel()` after success/failure to refresh button active/readouts. Need guard ratio finite >0. Single click must update TP and all P&L/ROI/readouts.
- Current browser page state at end of previous task: `Range 1.000`, user drawing id765 `price_range` locked true, settings defaults `{fill:true,color:'#64748b',label:'',width:1,locked:true,showBars:true,autoColor:true,showLabel:true,showPoints:true,showPercent:true,showDiagonal:true,showDuration:true,labelPosition:'top',showPriceDiff:true}`, popups closed; PWA 1.0.65. Do not modify/remove user drawing unnecessarily.
- Shared browser quirks: CSS/JS changes require bumping `public/pwa-sw.js` APP_VERSION before reload to bust service worker cache; SW reload can race `php artisan view:clear`/PHPUnit causing `rename(): Access is denied` on compiled views. Run live browser and full tests sequentially, clear views before tests, retry full tests if race occurs. Playwright evaluate `.click()` works around coordinate/zoom quirks; `page.screenshot` path in session files.
- Live DB XAUUSD `symbol:1`, 29.9M ticks; chart config digits for XAU 3; latest range 1m etc. Existing `range` candle cache key `micro_day_v3`; do not revert range high-low algorithm or pane-clamp removal.

**Planned workspace implementation for position task (detailed):**
- In `propEls` replace/add:
  - `qtyEl: popupEl?.querySelector('[data-chart-prop-qty]')`
  - `pricePerQtyEl: popupEl?.querySelector('[data-chart-prop-price-per-qty]')`
  - `leverageEl: popupEl?.querySelector('[data-chart-prop-leverage]')`
  - `positionValueEl: ...('[data-chart-prop-position-value]')`
  - `marginValueEl: ...('[data-chart-prop-margin-value]')`
  - `rrListEl`, `rrInputEl`, `rrAddBtn`, `rrErrorEl`; keep `rrValueEl`; remove reliance on `amountEl`/`rrBtns` (can leave amountEl null). Keep sl/tp refs.
- Add methods:
  - `loadPositionRrShortcuts()`: parse localStorage JSON array, map Number, filter finite >0 <=1000, round maybe 4 decimals, dedupe near 1e-9, max 12; if empty return `[...DEFAULT_POSITION_RR_SHORTCUTS]`; catch -> defaults.
  - `persistPositionRrShortcuts()`: localStorage.setItem, catch ignore.
  - `setRrError(message)`, `renderRrShortcuts()` build wrappers `.chart-prop-rr-wrap` with main `<button type="button" class="chart-prop-rr" data-chart-prop-rr="ratio">1:ratio</button>` (aria-pressed update after build or based on selected metrics) + `<button type="button" class="chart-prop-rr-remove" data-chart-prop-rr-remove="ratio">×</button>`. Use `formatPositionRatio`.
  - `addRrShortcutFromInput()`: parse raw with comma->dot; validate finite >0 <=1000; duplicate error; max 12 error; push sort numeric; persist; clear input/error; render; focus.
  - `removeRrShortcut(ratio)`: filter, persist, render.
  - `commitPositionQty(input)`: use `positionMetrics` current to revert; raw nonempty finite >0 <=1e12 else revert; apply `{ qty: Math.round(value*1e8)/1e8 }`; `syncPropsPanel`.
  - `commitPositionEntryPrice(input)`: numeric >0 <=1e9 and `engine.applySelectedPoint(0,{price})`, else revert `m.entryPrice.toFixed(this.digits)`.
  - `commitPositionLeverage(input)`: numeric >=1 <=1000 else revert; apply `{ leverage: Math.round(value*100)/100 }` (or 4 decimals).
  - Input value formatting helpers for qty (up to 8 decimals trimmed no commas) and price per qty.
- In init handlers:
  - Remove old `els.amountEl` listener block and old `els.rrBtns.forEach` binding (blade no longer has static buttons).
  - Add `qtyEl change`, `pricePerQtyEl change`, `leverageEl change`.
  - `rrListEl click` delegate: `[data-chart-prop-rr-remove]` stop/remove; `[data-chart-prop-rr]` call `applyPositionRR(Number(dataset.chartPropRr))`.
  - `rrAddBtn click` add; `rrInputEl keydown Enter` prevent/add; `rrInputEl input` clear error.
- `syncPositionSection(drawing)` update:
  - m=positionMetrics; set qtyEl.value formatted m.qty if not active; pricePerQtyEl.value if not active `m.entryPrice.toFixed(this.digits)`; leverageEl.value if not active trimmed m.leverage.
  - readouts positionValueEl = formatMoney(m.positionValue); marginValueEl = formatMoney(m.margin).
  - Render shortcuts then set `aria-pressed` active boolean based on ratio vs m.ratio (or have renderRrShortcuts accept current ratio).
  - rrValueEl = risk>0 ? `1 : ${m.ratio.toFixed(2)}` : '—'.
  - sl/tp values: `valueFromDistance(m.risk, m.slMode, m.entryPrice, m.qty)` and reward analog.
  - hints can include risk/reward money and ROI; existing hints `SL @ price · riskPct% · riskAmount` update to use m.qty via metrics; consider `P&L -… · ROI …%`.
- `commitPositionLevel`: switch `valueFromDistance`/`distanceFromValue` calls to m.qty (and metrics.qty).
- `applyPositionRR(ratio)` guard selected position, finite ratio >0; if risk<=0 set stop fallback 1% and apply; then target price; applySelectedPoint; call syncPropsPanel; ensure reset/shortcut clicks work with locked check.
- Backend `DrawingService`:
  - Add `qty` numeric >0 <=1e12 round8; `leverage` numeric >=1 <=1000 round4; keep amount validation.
  - Maybe expose in AI tool settings? AI tool catalog just style keys; no change needed.
- Tests:
  - `ChartDrawingApiTest`: qty/leverage persist/validate (bad qty 0/-1/'abc'/too big, leverage 0.5/1001/'abc'); ensure legacy amount tests still pass.
  - `ChartPageTest`: markup contains data-chart-prop-qty, price-per-qty, leverage, position-value, margin-value, rr-list/input/add/error; source contains `loadPositionRrShortcuts`, `renderRrShortcuts`, `applyPositionRR`, `rrShortcuts`, `m.qty` conversions.
  - Full suite currently baseline 297; after additions expect ~300.
- Live verify later:
  - Bump PWA to `1.0.66`, `npm run build`, reload page; ensure Range 1.000 and drawing 765 untouched/locked.
  - Open/select a long or short position drawing (create temporary one via drawing tool / engine API if needed; delete after) → properties panel shows Qty, Price per qty, Leverage, Position value, Margin, shortcuts 1:1..1:4; test e.g. qty 2.5, leverage 10, entry price 3630 => position value 9075, margin 907.50; change qty/leverage live update readouts & labels; add custom shortcut e.g. 1.5 or 5, verify chip and localStorage; click custom shortcut → TP price = entry ± risk*ratio exactly and P&L/ROI update; remove shortcut; reload verify custom shortcuts persisted and drawing qty/leverage persisted; reset restores defaults; clean temp drawing and shortcuts test data, restore clean browser state.
- README bullet for position tool qty/leverage/calculations + custom R:R shortcuts; PWA bump 1.0.66; commit + push with trailer.
</technical_details>

<important_files>
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\drawings\position.js` — position math; already rewritten for qty/leverage/margin/ROI and `formatLeverage`; update any remaining consumers.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\workspace.js` — properties UI wiring; partially edited only imports/constants/constructor rrShortcuts; must implement shortcuts + qty/leverage/price handlers and replace amount/rrBtns logic around lines 7554-8570.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\drawings\painter.js` — position pills updated for qty/leverage/margin/ROI; also contains prior range settings and label anchoring changes; keep `measureChipLayout`/no pane clamps.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\drawings\tools.js` — defaults; position default now has leverage 1; price_range/range settings capabilities.
- `E:\laragon\www\mijan\app.mijan.live\resources\js\chart\drawings\engine.js` — resetSelectedSettings position now resets qty/leverage; settings apply/persist emit flow.
- `E:\laragon\www\mijan\app.mijan.live\resources\views\livewire\common\chart\chart-page.blade.php` — position section already has qty/price/leverage/readouts/dynamic rr list + range settings section; ensure IDs/data attrs match workspace.
- `E:\laragon\www\mijan\app.mijan.live\resources\css\chart.css` — added shortcut wrapper/remove styles near `.chart-prop-rr`; existing chart-prop styles.
- `E:\laragon\www\mijan\app.mijan.live\app\Services\Chart\DrawingService.php` — settings whitelist/validation; must add qty/leverage validation; already supports price_range settings and existing position amount/modes/labels.
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\ChartDrawingApiTest.php` — add position qty/leverage tests; existing `test_position_size_and_risk_reward_settings_are_validated` must remain passing.
- `E:\laragon\www\mijan\app.mijan.live\tests\Feature\Chart\ChartPageTest.php` — add position markup/wiring assertions; existing range/anchoring/replay source assertions are brittle string checks.
- `E:\laragon\www\mijan\app.mijan.live\public\pwa-sw.js` — currently `APP_VERSION='1.0.65'`; bump to `1.0.66` after current task.
- `E:\laragon\www\mijan\app.mijan.live\README.md` — append position qty/leverage/shortcut notes after current tasks.

**Useful prior committed files:** `MicroCandleService.php` (range bar exact algorithm + micro replay), `ChartDataService.php` (replay bounds/availability/candles + candle type config incl range min/max multipliers), `chart-page.blade.php` range settings + custom ticks/range panels, `timeframe-picker.js` custom ticks/range saved chips.
</important_files>

<next_steps>
1. Finish `workspace.js` position properties implementation (propEls refs, load/persist shortcuts, render/add/remove, handlers, syncPositionSection, commit qty/price/leverage, update SL/TP qty conversions, fix/verify applyPositionRR single-click TP).
2. Update `DrawingService::sanitizeSettings` for qty/leverage validation.
3. Run `node --check` on modified JS files, `npm run build`, `php artisan view:clear`.
4. Add/update PHP tests (ChartDrawingApiTest position qty/leverage + ChartPageTest wiring/markup); run focused then full `php artisan test --compact`; fix any failures (keep existing tests passing; avoid browser/test view-cache race).
5. Live verify in shared page `9445af48-6cfa-4a96-bbbb-881c6bb48790` after bumping PWA to 1.0.66: position calculations (qty/price per qty/leverage → position value/margin/P&L/ROI), custom R:R shortcuts add/remove/persist, default 1:1..1:4 one-click TP with accurate target/readouts, reload persistence, reset, clean up temp drawing/test shortcuts; preserve user drawing 765 locked and final clean browser state.
6. Update README, bump PWA 1.0.66, Pint changed PHP, full tests, `git diff --check`, commit + push with trailer.
</next_steps>