<overview>
Mijan is a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine 3 + lightweight-charts v5 trading platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`). User writes Hinglish and expects: implement request fully, live-verify in shared browser `9445af48-6cfa-4a96-bbbb-881c6bb48790` (currently `https://app.mijan.live/admin/chart`), clean test state, run targeted tests/Pint/Vite build, bump PWA version (`public/pwa-sw.js`), update README, commit+push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.

Current task in progress (partially implemented, not built/tested/committed yet): add a **lock icon** in the floating drawing quick-edit pill (bottom-center, alongside settings/copy/delete) so every drawing tool can be locked in place where plotted. Locked drawing should not move/resize/edit/delete until unlocked, persist across reload, and have clear UI state.
</overview>

<history>
1. **Chart-parity AI scanners** — commit `9dc39e9`, PWA 1.0.42
   - User complained bot marked wrong levels/FVG vs chart. Root cause: bot used simple 140-candle approx scanners while chart overlays use MQL-parity client algorithms over loaded/300 candles.
   - Rewrote JS scanners: `scan_swings` uses `computeSwingLevels` (STH/STL/ITH/ITL/LTH/LTL promotions, broken/used, `types`, `include_broken`, count max 50); `scan_fvgs` uses `computeFvgZones` (FVG/IFVG/VI, default chart overlay types, `unused_only` default false, count max 50); added `scan_blocks` using `computeBlockZones`; `scan_levels` derived from exact chart Levels; patterns max 20; cross-TF fetch 300 candles; current TF uses `workspace.candles`; labels compact, `extendRight:true`. Catalog has 18 tools; prompt matcher + guide updated. Live verified 10m 10 FVG exact match to backend, 1H STH/STL exact, blocks, ITH/ITL etc.

2. **AI feature permissions** — commit `900a059`, PWA 1.0.43; then **schema + withholding fix** commit `1ba3503`, PWA 1.0.44
   - User asked whether bot checks permission and refuses when lacking access. Added client `requireFeatureAccess` guards mapping: Levels→`scan_swings`/`scan_levels`, FVG→`scan_fvgs`, Blocks→`scan_blocks`, Replay→`control_replay`.
   - User reported ntb account (`user id 28`, `feature_access: ["levels","blocks","replay"]`, FVG blocked) got generic "Mijan AI abhi jawab nahi de paya" and bot showed FVG values/offered turn on. Logs showed DeepSeek 400: `Invalid schema for function 'get_chart_state': '/properties': [] is not of type "object"`. Fixed `'properties' => (object) []` so JSON `{}`.
   - Added server-side tool filtering: `AiToolCatalog::definitionsForPrompt(string $prompt, ?array $allowedFeatures = null)`, `AiChatService::toolDefinitionsFor($conversation, $prompt)` passes `$conversation->user->allowedFeatures()`; filters `scan_fvgs`, `scan_blocks`, `scan_swings`, `scan_levels`, `control_replay` by feature.
   - Added snapshot withholding: `AiChatService::formatContext(array $context, array $candles, ?User $user = null)` + `indicatorDataAllowed()` requires both context allowed and server `User::canAccessFeature()`; blocked features get only `unavailable — feature is blocked for this account...` lines; base prompt permission rule always included even tools disabled; refuse in one short sentence without revealing/deriving blocked values or suggesting turning on.
   - Live verified: admin prompt works; restricted context refuses; no FVG data leak; 0 drawings.

3. **Concise AI responses** — commit `5a3d50b`, PWA 1.0.45
   - User asked to limit output tokens/response length, and permission refusal just say feature not active (no admin/Traders detail/extra).
   - Added HARD DEFAULT 2–4 short lines (~60 words), compact marking confirmations, no tables/headings/CE/status/ids/timestamps/follow-up menus; detailed only on request (~150 words). Permission refusal one short sentence, no admin/Traders/enable/alternatives. Config `max_tokens_chat` 2000→800, `max_tokens_action` 4096→2048.
   - Live verified: allowed FVG mark reply 16 words/109 chars; blocked reply exactly `FVG aapke account me active nahi hai, isliye main ye mark nahi kar sakta.` (14 words/73 chars); trend reply 39 words.

4. **Theme toggle icon disappeared after refresh** — commit `d7ad56b`, PWA 1.0.46
   - Root cause: all 3 theme SVGs used Alpine `x-cloak` + `x-show`; blank until Alpine boots/if state invalid.
   - Fix: CSS-driven icons via `html[data-theme]` set in head before paint; SVGs got `.theme-toggle__icon--light/dark/system`; CSS shows sun/moon/monitor, system/legacy/missing falls back to monitor. Alpine store normalizes invalid saved theme to `system`. Live verified all modes visible after refresh.

5. **Minimized drawing dock flashed open on refresh** — commit `8828cbb`, PWA 1.0.47
   - Root cause: dock markup renders open; JS reads `localStorage['mijan:chart:draw-dock'] === '0'` and collapses after boot.
   - Fix: `engine.blade.php` head script `restoreDrawDockState()` sets `html[data-draw-dock-collapsed]` before paint; CSS `chart.css` rules collapse dock/hide scroll/show expand icon; `workspace.applyDrawDock()` calls `document.documentElement.toggleAttribute('data-draw-dock-collapsed', !open)`. Live trace showed first frame `display:none`, `anyOpenFlash:false`; open state works.

6. **Collapsed dock aligned with Mijan AI mascot baseline** — commit `7deb389`, PWA 1.0.48 (latest committed)
   - Cause: Tailwind `-translate-y-1/2` still active (`translate:none` dropped by CSS minifier), dock lifted 18.8px; bottom was 34px vs mascot 36px.
   - Fix: collapsed dock `bottom: 2.25rem` (36px), `--tw-translate-x: 0px; --tw-translate-y: 0px; transform:none`. Live verified dock bottom 671.2px == mascot bottom 671.2px, delta 0; center diff 2.2px due height 42 vs 37.6.

7. **CURRENT TASK (partially edited, uncommitted)** — lock markings in place + lock icon in quick-edit pill
   - Inspection done: quick-edit pill markup in `chart-page.blade.php` lines ~330–344; engine drag/resize/delete/settings methods; workspace quick-edit sync; backend `DrawingService::sanitizeSettings` whitelist flags; drawings list row builder.
   - Already edited: engine.js helper + guards + `toggleSelectedLock()`, DrawingService flag, quick-edit markup lock button, workspace constructor/listeners/sync/drawings list partially. Not yet built/tested/README/PWA bump/commit.
</history>

<work_done>
**Latest committed state:** commit `7deb389` on `main`; PWA `1.0.48`; working tree was clean before current task; tests last 75 passed / 944 assertions.

**Current uncommitted edits made so far for lock feature:**

- `resources/js/chart/drawings/engine.js`:
  - Added helper `function isDrawingLocked(drawing) { return drawing?.settings?.locked === true; }` after imports.
  - `getToolbarState()` now returns `selectedLocked: selected ? isDrawingLocked(selected) : false`.
  - `hitTestAt()` skips selected handle hit tests when locked.
  - `bodyCursor()` returns `'pointer'` for locked; `handleCursor()` returns `'pointer'` when locked.
  - `redraw()` skips `paintHandles` when selected locked.
  - `handlePointerDown()` after finding drawing: if locked → `host.notify('Drawing locked hai — pehle unlock karo.')`, redraw, emit, return (prevents drag/resize; selection still happens before).
  - `handleDblClick()` after selecting drawing: if locked → notify, redraw, emit, return (no properties/text edit).
  - `commitEditor()` existing drawing: if locked → redraw/return.
  - `deleteSelected()`: if locked → notify `'Drawing locked hai — delete se pehle unlock karo.'`, return.
  - `duplicateSelected()`: copies settings with `locked` deleted so duplicate is unlocked.
  - Added `toggleSelectedLock()` before `previewSelectedSettings`: cancels drag, clears preview, snapshots, toggles `settings.locked`, `pushAction({type:'update', ...})`, redraw/emit/persistUpdate, toast `'Drawing locked · position fixed'` or `'Drawing unlocked · ab move/edit kar sakte ho'`.
  - Guards added returning early if locked for `previewSelectedSettings`, `applySelectedSettings`, `applySelectedPoint` (returns false), `commitSelectedSettings` (restores preview before settings if locked), `resetSelectedSettings`.
- `app/Services/Chart/DrawingService.php`:
  - Added `'locked'` to boolean flag whitelist in `sanitizeSettings()` foreach list (`showLabels`... `showPriceLabels`, now `locked`), so lock persists via create/update API.
- `resources/views/livewire/common/chart/chart-page.blade.php`:
  - Added lock button between properties and duplicate in `[data-chart-quick-edit]`:
    `<button type="button" data-chart-quick-edit-lock title="Lock drawing position" aria-label="Lock drawing position" aria-pressed="false" class="chart-quick-edit-lock inline-flex h-7 w-7 ...">` with closed padlock SVG.
- `resources/js/chart/workspace.js`:
  - Constructor added `this.quickEditLockBtn = root.querySelector('[data-chart-quick-edit-lock]');`.
  - Listener added: `this.quickEditLockBtn?.addEventListener('click', () => this.engine?.toggleSelectedLock());`.
  - `syncDrawingToolbar(state)`:
    - `propsBtn` disabled if no selection OR selectedLocked; title accordingly.
    - Sets lock button `disabled`, `.is-locked` class, `aria-pressed`, title/aria-label `Lock/Unlock drawing position`.
    - Sets `quickEditPropsBtn` disabled if no selection/locked; title `'Unlock drawing to edit settings'`.
    - Sets `quickEditDuplicateBtn` disabled if no selection; title `'Duplicate drawing (copy is unlocked)'`.
    - Sets `quickEditDeleteBtn` disabled if no selection/locked; title `'Unlock drawing to delete'`.
  - `openDrawingProperties()` guard: if selected drawing `settings?.locked === true` → `showDrawToast('Drawing locked hai — pehle unlock karo.')` and return.

**Not yet done in current task:**
- Add `.chart-quick-edit` disabled/lock active styles in `resources/css/chart.css`.
- Drawings list lock badge + disable delete for locked in `buildDrawingListRow` and guard `deleteDrawingFromList` (planned but not edited yet).
- Backend test for locked create/update/validation in `tests/Feature/Chart/ChartDrawingApiTest.php`.
- ChartPageTest assertions for `data-chart-quick-edit-lock` / title/aria maybe.
- Possibly guard `deleteAll`? Decision currently leave `deleteAll` clearing all; `deleteDrawings` batch AI/list currently not blocked (workspace list guard still to add).
- PWA bump to `1.0.49`, README update, `npm run build`, `php artisan view:clear; php artisan view:cache` (Blade changed!), Pint/tests, live verify, commit+push.

**Live/browser state:**
- Shared page `9445af48-6cfa-4a96-bbbb-881c6bb48790` at admin chart, XAUUSD 1m; dock currently collapsed (`localStorage['mijan:chart:draw-dock']='0'`), theme system; only user drawing id `582`; no AI drawings; overlays OFF. PWA init scripts from Playwright may still exist in page context (harmless; page has multiple addInitScript traces).
- Temp files `inspect_ntb.php`, `ntb_dump.txt`, `inspect_mtf.php` were deleted. No temp files known remaining in session folder.
- Logs earlier showed transient `MissingAppKey`/view rename 500s due concurrent test/live requests; resolved/transient.
</work_done>

<technical_details>
- **Env/commands:** Laravel 13/PHP 8.6, Livewire 4, Tailwind 4, Alpine 3, Vite 8, MySQL. Windows path `E:\laragon\www\mijan\app.mijan.live`. Targeted test command: `php artisan test tests/Feature/Ai tests/Feature/Chart/ChartPageTest.php tests/Feature/Chart/ChartDrawingApiTest.php --compact`; Pint `vendor\bin\pint --test ...`; build `npm run build`; after Blade edits run `php artisan view:clear; php artisan view:cache` (Windows `rename(): Access is denied` transient 500 if concurrent browser/test; rerun).
- **PWA version:** `public/pwa-sw.js` `APP_VERSION`; bump and live reload auto-triggers navigation sometimes (Playwright evaluate can get `Execution context was destroyed`; wait/retry).
- **Permission checks:** `AiToolCatalog::definitionsForPrompt($prompt, $allowedFeatures=null)` filters scanners/replay; `AiChatService::toolDefinitionsFor` passes user allowedFeatures; `formatContext` withholds blocked features (server+client allowed check); base prompt always includes permission refusal; `MagicPromptBox.requireFeatureAccess` client guard; `get_chart_state` schema must keep `(object) []`.
- **Concise AI config:** `config/ai.php` `max_tokens_chat=800`, `max_tokens_action=2048`; tests assert these values.
- **Theme icons:** `resources/views/components/theme-toggle.blade.php` CSS classes; `app.css` drives via `html[data-theme="light"/"dark"]` and fallback monitor; Alpine store normalizes invalid saved theme; no `x-show/$store.theme.mode`.
- **Draw dock:** `engine.blade.php` head `restoreDrawDockState()` sets `data-draw-dock-collapsed`; `chart.css` collapsed rule uses `bottom: 2.25rem` and CSS var translate resets; `workspace.applyDrawDock()` syncs attribute. Note minifier dropped `translate: none`, so use `--tw-translate-x/y: 0px`.
- **Drawing engine lock architecture:** `settings.locked` boolean; `isDrawingLocked`; `toggleSelectedLock`; backend sanitizes bool `locked`; `recordSettingsChange` coalesces settings changes but toggle uses `pushAction` direct. `deleteAll` currently clears all including locked. `duplicateSelected` strips locked. `paintHandles` hidden locked.
- **Quick-edit bar:** fixed at bottom-center; 4 buttons now; `placeQuickEdit` uses actual `offsetWidth` so fine. `syncDrawingToolbar` gets state from engine `emit()`; state includes `selectedLocked`.
- **Drawings list:** `syncDrawingsList` signature includes `settings` so lock changes re-render list; `buildDrawingListRow` creates rows; `deleteDrawingFromList` currently calls `engine.deleteDrawings([id])` without lock guard.
- **Potential pitfall:** `persistUpdate` API response replaces `drawing.settings` with server response; backend must whitelist `locked` (done). `MagicPromptBox` AI create/update may pass `locked` in settings; backend accepts. `DrawingService::sanitizeSettings` boolean validation uses filter_var; invalid yields 422.
- **Pint/format:** use proper indentation in PHP only; JS/CSS no formatter.
- **Danger:** Existing user drawing id `582` must not be deleted; cleanup delete scope `ai` only. Live testing lock should use temporary drawing or restore state (do not leave locked test drawing; delete generated test drawing carefully, verify id not 582).
</technical_details>

<important_files>
- `resources/js/chart/drawings/engine.js` — drawing engine; lock guards/toggle added. Need verify no missed mutation paths (`applySelectedSettings`, `handleDragMove`, etc.), paintHandles skip, duplicate strips lock.
- `resources/js/chart/workspace.js` — quick-edit lock button wiring + sync state + props guard added; still need drawings list lock badge/delete guard. Key areas: constructor ~300–310, listener ~4830–4836, `syncDrawingToolbar` ~4932–5010, `openDrawingProperties` ~6680, `buildDrawingListRow` ~5150–5220, `deleteDrawingFromList` ~5330.
- `resources/views/livewire/common/chart/chart-page.blade.php` — quick-edit pill markup; lock button inserted; need test.
- `resources/css/chart.css` — add `.chart-quick-edit` disabled/lock active styles; `.chart-drawings-lock` badge style if added; existing theme/dock selectors near top 370–400, quick edit styles may not exist.
- `app/Services/Chart/DrawingService.php` — `sanitizeSettings` bool whitelist now includes `locked`; add API test.
- `tests/Feature/Chart/ChartDrawingApiTest.php` — add locked persistence/validation test; patterns around existing flag tests lines 198–225/360–400.
- `tests/Feature/Chart/ChartPageTest.php` — existing tests for reload/theme/dock; add quick-edit lock markup assertion maybe.
- `app/Services/Ai/AiChatService.php` / `AiToolCatalog.php` — recent AI changes committed; avoid unrelated edits.
- `resources/views/layouts/engine.blade.php` — `restoreDrawDockState` head script committed.
- `resources/views/components/theme-toggle.blade.php` + `resources/css/app.css` — CSS-driven theme icon committed.
- `config/ai.php`, `public/pwa-sw.js`, `README.md` — update PWA version/README for lock feature.
- `app/Services/Chart/DrawingService.php` tests / `ChartDrawingApiTest.php` — backend lock flags.

</important_files>

<next_steps>
- Finish lock feature:
  1. Add CSS in `chart.css`:
     ```
     .chart-quick-edit button:disabled { opacity:.35; cursor:not-allowed; }
     .chart-quick-edit [data-chart-quick-edit-lock].is-locked { color:#d97706; background:rgb(245 158 11/.14); }
     .dark .chart-quick-edit [data-chart-quick-edit-lock].is-locked { color:#fbbf24; background:rgb(245 158 11/.16); }
     ```
     maybe ensure disabled hover doesn't apply; optional.
  2. Workspace drawings list: in `buildDrawingListRow` add lock badge if `drawing.settings?.locked === true` (small padlock SVG / `.chart-drawings-lock` with title `'Locked in place'`), disable `remove` button + title `'Unlock drawing to delete'`; in `deleteDrawingFromList(id)` guard if locked: toast `'Drawing locked hai — delete se pehle unlock karo.'`, return. Style `.chart-drawings-lock` + disabled delete state in chart.css.
  3. Consider `deleteDrawings` batch/list/AI semantics: currently quick delete/key guarded; list guarded after step 2; deleteAll clears all (explicit), okay. Maybe protect `deleteDrawings` if called from list only; leave AI/clear all behavior.
  4. Add backend test in `ChartDrawingApiTest` for `locked` create/update/string bool/invalid validation and persistence. Add ChartPageTest markup test (lock button data attr/title/aria-pressed, maybe CSS).
  5. Run `npm run build`, `php artisan view:clear; php artisan view:cache`, Pint + targeted tests (AI + chart page + drawing API; expect ~76+ tests); fix failures.
  6. Bump PWA `1.0.49`, update README with lock icon + behavior + persistence/live verification.
  7. Live verify in shared browser: create/select a temporary drawing (e.g. horizontal line via direct `workspace.runAiAction({type:'create_drawings', drawings:[...]})` or UI), click `[data-chart-quick-edit-lock]`; verify button `.is-locked`, `aria-pressed=true`, title Unlock, settings/delete disabled; attempt pointer drag/handle move → coordinates unchanged; reload → still locked; click lock to unlock → drag works, settings/delete enabled; duplicate copy unlocked; delete test drawing; verify only original user drawing remains; check no console errors.
  8. Commit+push with trailer; clean any temp test data.
- Note: ensure no accidental deletion of user drawing id `582`.
</next_steps>