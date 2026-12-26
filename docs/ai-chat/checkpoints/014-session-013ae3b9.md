## 1. Overview

Mijan is a Laravel 13 + Livewire 4 + Tailwind CSS 4 + Alpine.js + lightweight-charts v5 AI-assisted trading chart platform at `E:\laragon\www\mijan\app.mijan.live` (GitHub `hema-ntbcoding/app.mijan.live`, branch `main`, app `http://127.0.0.1:8010`, MySQL DB `mijan`). The user speaks Hinglish and expects brief plans, complete premium UI/UX, real live verification in the shared browser, tests/build, and a commit + push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` after each step.

Steps through admin Trader Bot controls and hiding the bot icon for disabled traders are complete, tested, committed, and pushed at `6bb1abe`. The latest user request is to let admins control each trader's access to individual **market types**: only allowed instruments should appear, disallowed type chips should be hidden, and search must return no results for inaccessible markets. Only codebase exploration has been done for this new task; no edits have been made yet.

## 2. History

1. **Step 3 — Real chart tool execution (Trader Bot)**
   - Implemented DeepSeek/OpenAI-compatible tool calling with SSE `tool_calls` streaming, pending assistant tool-call persistence, `tool_results` continuation, and safe history replay.
   - Added `AiToolCatalog` with 8 tools: `get_drawings`, `create_drawings`, `update_drawing`, `delete_drawings`, plus deterministic client scanners `scan_fvgs`, `scan_swings`, `scan_levels`, `scan_candle_patterns`.
   - Deterministic scanners were added after real DeepSeek runs hallucinated FVG levels/timestamps; snapshot CSV now includes exact `time_epoch`.
   - Frontend `MagicPromptBox.requestReply()` runs a multi-round tool loop (max 5 rounds), executes tools client-side, updates status, handles errors/Stop, preserves conversation.
   - Live verified real DeepSeek flow (XAUUSD 1m, Rahul): STH plot, FVG plot, bullish engulfing marker, support/resistance plot, update color/text, delete drawing; 6 user turns / 7 tool calls / 0 tool errors; test data cleaned.
   - Commit `8fec401`, pushed. 200 tests passed.

2. **Drawings list button + x-popup**
   - Added list-icon button next to OHLC in chart header with count badge (hidden at 0, `9+` cap, active state).
   - Added `<x-popup name="chart-drawings-list" :drawer="true" :mobile-sheet="true" size="sm">` (`data-chart-drawings-popup`): desktop right drawer 320px, mobile bottom sheet; backdrop/X/Escape close.
   - Rows latest-first: colour swatch, smart title, AI pill, timeframe pill, detail subtitle; row click selects/focuses drawing (desktop keeps drawer open, mobile closes sheet), trash deletes persisted/undoable, empty state, signature-based render so selection doesn't rebuild DOM.
   - Live verified desktop 1100×800, mobile 390×844, select/delete/empty/Escape, no horizontal overflow; tests extended in `ChartPageTest`.
   - Commit `4a163db`, pushed.

3. **Admin Trader Bot access + prompt quota**
   - Migration `2026_12_25_000019_add_ai_bot_controls_to_users_table.php`: users columns `ai_access_enabled` boolean default true, `ai_prompt_limit` unsigned int default 50, `ai_prompts_used` unsigned int default 0. Real DB migrated; existing users default 50/0/allowed. Admin bypasses access/quota.
   - Added `AiAccessService` + exceptions `AiAccessDisabledException` (403) and `AiPromptLimitException` (429); `assertCanUseBot()` queries fresh DB flag; `consumePrompt()` atomic `DB::transaction` + `lockForUpdate`, increments used, blocks at limit; tool-round continuation does NOT consume quota; disabled/limit blocked before provider call/conversation/message.
   - Added `UserService::toggleBotAccess()` and `updatePromptLimit()` (integer 1..max `config('ai.chat.max_prompt_limit',100000)`), policy checked.
   - `TradersTableWidget` columns now include **Bot Access** toggle + `Allowed`/`Off` label and **AI Prompts** circular SVG progress ring (`used/limit` center; emerald `<75%`, amber `>=75%`, rose `>=100%`, slate muted when disabled) plus inline editable `Limit` input (`wire:change` on Enter/blur). `loadingExcept` includes `toggleLoginAccess,toggleBotAccess,updatePromptLimit`.
   - Added `data-trader-bot-toggle`, `data-trader-prompts` (`data-prompts-used`, `data-prompt-limit`, `data-prompt-percent`), `data-trader-prompt-limit` attributes for tests/live.
   - Added `User::booted()` defaults using config `AI_DEFAULT_PROMPT_LIMIT` (default 50); `.env.example` updated; config `ai.chat.default_prompt_limit`, `max_prompt_limit`.
   - Live verified admin toggle off/on Rahul, inline limit 50→5→50, DB updates; disabled trader real prompt → friendly 403 error bubble, no provider call; quota 1/1 real prompt success → used 1 and admin ring `1/1` rose 100%; second prompt → 429 friendly error. Cleaned test conversation and restored Rahul `allowed, 50, 0`.
   - Commit `c3d61aa`, pushed. 206 tests / 3812 assertions pass.

4. **Hide Trader Bot icon for disabled traders**
   - `AiAccessService::isAllowed(User)` added (admin true; trader fresh DB flag). `assertCanUseBot` uses it.
   - `ChartPage::render()` passes `aiBotAllowed`; `chart-page.blade.php` wraps `@include('livewire.common.chart.partials.ai-prompt')` in `@if ($aiBotAllowed ?? true)`.
   - `MagicPromptBox.destroy()` returns early after timer/listener-safe setup if `!this.layer`.
   - Tests added in `ChartPageTest`: disabled trader sees no `data-ai-layer`, mascot, prompt, `Ask Trader Bot`; admin still sees bot even with flag off.
   - Live verified Rahul off: 0 AI/mascot/prompt nodes, no "Trader Bot" text, 300 candles + canvases render, drawings list button present, 0 page errors; restored on: mascot/prompt/Rahul branding visible, prompt opens, 0 errors. Final Rahul state `allowed, 50, 0`.
   - Commit `6bb1abe`, pushed. Full suite 208 tests / 3824 assertions pass, Pint pass, Vite build pass.
   - Screenshots saved in session files: `trader-chart-bot-access-off.png`, `trader-chart-bot-access-on.png`.

5. **Latest request — per-user market type access (in progress, exploration only)**
   - User wants admin to control each user's market types; disallowed markets/instruments should not show on chart, their type chips should not show, and search must not return any results related to disallowed markets.
   - Explored `MarketType` enum, market data services, `ChartDataService`, `ChartDataController`, instrument picker JS, trader table/popover components, search tests. No files changed yet for this feature; working tree clean at `6bb1abe`.

## 3. Work Done

### Completed & committed

- **Step 3 real tool execution** (`8fec401`)
  - `app/Services/Ai/DeepSeekProvider.php`: `chat(..., ?array $tools = null)`; tool payload; streaming `delta.tool_calls` accumulation; non-stream parse; returns `tool_calls`; retains `reasoning_content`.
  - `app/Services/Ai/AiToolCatalog.php`: tool definitions + system guide for 8 tools.
  - `app/Services/Ai/AiChatService.php`: system prompt says tools connected; snapshot CSV `time_epoch,time_utc,open,high,low,close,volume`, latest/visible lines include `time_epoch`; buildMessages maps assistant tool_calls + `role: tool` messages and skips incomplete tool rounds; `recordToolResults` exact pending call validation; `completeToolCallMessage`; `completeAssistantMessage` stores `reasoning_content`.
  - `AiChatController` emits SSE `event: tool_calls` and stops (no `done`); `tool_results` continuation path; `AiChatRequest` validates `tool_results`.
  - `resources/js/chart/magic-prompt.js`: multi-round tool loop, `executeToolCalls`/`executeToolCall`, scanners (`scan_fvgs`, `scan_swings`, `scan_levels`, `scan_candle_patterns`) with ready plotting, Stop-safe loop.
  - `tests/Feature/Ai/AiChatTest.php`: tool-call/continuation/validation/interrupted history tests.

- **Drawings list drawer** (`4a163db`)
  - `resources/views/livewire/common/chart/chart-page.blade.php`: header button + x-popup `chart-drawings-list` markup.
  - `resources/js/chart/workspace.js`: `DRAWINGS_POPUP`, refs, keydown Escape, `bindDrawingToolbar` listeners, `syncDrawingToolbar` → `syncDrawingsList`, popup methods, row rendering, selection/deletion, trigger count/badge, destroy cleanup.
  - `resources/css/chart.css`: full `.chart-drawings-*` light/dark/responsive styles.
  - `tests/Feature/Chart/ChartPageTest.php`: markup assertions.

- **Admin Trader Bot access + quota** (`c3d61aa`)
  - New migration, `AiAccessService`, exceptions, `User` fields/casts/booted defaults, `UserService` methods, `TradersTableWidget` columns/methods, Blade cells, `AiChatController` access/quota, `config/ai.php`, `.env.example`, README, tests `TraderManagementTest` + `AiChatTest`.

- **Hide bot icon/prompt when disabled** (`6bb1abe`)
  - `AiAccessService::isAllowed`, `ChartPage`, `chart-page.blade.php`, `magic-prompt.js` destroy guard, `ChartPageTest` tests, README.

### Current state

- Git worktree clean at `6bb1abe`, pushed to `main`.
- Real DB migrated through `2026_12_25_000019`; users:
  - id1 admin allowed/50/0
  - id2 Rahul allowed/50/0 (restored after live tests)
  - id3 John allowed/50/0
  - id4 Jane allowed/50/0
  - id5 Vikramraj currently **ai_access_enabled=0, 50, 0** — observed externally during work (not changed by our scripts after migration; left untouched).
- Real DB `ai_settings`: DeepSeek, `deepseek-flash`, enabled, connected.
- Test data cleaned: user2 conversations 0, messages 0, drawings 0. A pre-existing user1 conversation id 9 ("hello", 18 messages) and user1 drawings ids 216/217 remain untouched.
- Shared browser pageId `5553de77-0d0b-4ef1-ae7b-b0d56d9e4af7` at `http://127.0.0.1:8010/trader/chart`, logged in Rahul, prompt closed, 1280×860, drawings empty.
- No edits yet for market type access task.

## 4. Technical Details

### Environment / quirks

- Windows PowerShell 5.1. Use `.NET` UTF8 no BOM for special chars; PowerShell console shows UTF-8 mojibake but `view`/`edit` tools handle actual UTF-8.
- Use here-string piped to tinker for DB queries to avoid PowerShell quote stripping:
  ```powershell
  @'
  ...
  '@ | php artisan tinker
  ```
- Do NOT run dependent tinker DB update and Playwright prompt in parallel — race caused a request to see old state.
- PHP 8.6, Laravel 13, Livewire 4, PHPUnit 13, Pint. Tests use SQLite `:memory:` RefreshDatabase; real app MySQL `mijan`.
- `php artisan test` full suite; `vendor\bin\pint --test <files>`; `npm run build`; `php artisan view:clear` after Blade edits.
- Real app login: `/auth/login`, Livewire inputs `#identity`, `#password` (not `input[name=email]`), submit `button[type="submit"]`; admin `admin@mijan.live` / `password`.
- Integrated browser:
  - `browser` global is NOT available in `runPlaywrightCode`; use `const browser = page.context().browser(); const ctx = await browser.newContext(...)`.
  - `page.click` can fail with false overlay/toolbar intercept errors after viewport/screenshot changes or transitions; use `page.evaluate(() => element.click())` for deterministic DOM event tests, and `elementFromPoint` for hit testing.
  - `page.screenshot` resets viewport to pane size (~1024/max) causing layout shift; set viewport and avoid mixing screenshot mid-click sequences.
  - New admin context login worked; closed context each run.
- Live test data cleanup: always restore Rahul user2 to allowed/50/0 and delete user2 `ai_conversations` (cascade messages) + user2 drawings; do not touch other users' data.
- Streamed responses in tests are lazy; call `$response->streamedContent()` before asserting assistant message persistence; `Http::fake` response stream should use a closure returning fresh `Http::response` for multiple calls.

### Market access exploration facts (for next task)

- **MarketType enum** `app/Enums/MarketType.php`: values `forex`, `metal`, `crypto`, `index`, `synthetic`, `equity`, `futures`, `options`, `commodity`, `currency`. No helper methods yet.
- Real DB symbol counts by type: commodity 175, crypto 4, currency 185, equity 23285, forex 3, futures 669, index 200, metal 2, options 120815. Data sources: exness, binance, custom, fyers (all active).
- Real datasets: id1 `XAU Crash Drill 1995` (`XAUUSD*`, user_id null, private, ready), id2 `BTC Momentum Demo 2026` (`BTCDEMO`, user_id null, public, ready) — both synthetic (`datasetPayload` returns `market_type: 'synthetic'`).
- **`App\Services\Chart\ChartDataService`** (important line refs from inspection):
  - constructor deps `MarketOnDemandService`, `TimeframeAggregator`.
  - `instruments(?User $user)` ~line 39: `Symbol::with('source')->active()->whereHas('source' active)` limited to `market.chart.instruments_list_limit` (500), + `accessibleDatasets($user)`, times/defaults.
  - `chartConfig(?User $user)` ~line 78: datasets limit 50, `resolveDefaultSymbol()` (line ~123, currently takes NO user), 12 symbols, prepends default symbol, `default_instrument` fallback; needs allowed-type filtering and user-aware default.
  - `searchInstruments(query, source, limit, offset, ?User $user, ?string $type)` ~line 155:
    - `$symbolsBase = fn() => DB::table('symbols')->join('data_sources', ...)->where active`.
    - `$applyTokens` matches code/name/source code/name.
    - matrix grouped scan by `data_sources.code` + `symbols.market_type` → source facets and type counts.
    - `$facets` from active DataSources except custom, plus custom Datasets facet.
    - `$allDatasets = $this->accessibleDatasets($user)`; `$matchingDatasets = $type === null ? filter(...) : collect()`.
    - hardcoded `$typeLabels` (options, futures, equity, index, commodity, currency, forex, crypto, metal) — missing synthetic; extra types handled via typeCounts; typeFacets loop includes `if ($count > 0 || $key === $type)` → must prevent disallowed requested type from leaking.
    - `$matchedSymbolsBuilder` closure adds source/type filters; `symbolsTotal` computed from matrix filtered by source/type; `totalInstruments = array_sum(facets counts)`.
    - list fetching uses `$symbolsTotal`; ranking; dataset inclusion only source null/custom; returns `items,total,total_instruments,limit,offset,next_offset,has_more,facets,types`.
  - `candles(instrumentKey, timeframe, limit, before, user, ensureHistory, after)` ~line 576:
    - symbol branch `Symbol::with('source')->find($id)` no permission check → should reject disallowed symbol; dataset branch `accessibleDatasets($user)->find($id)`.
    - dataset synthetic permission must filter `accessibleDatasets`.
  - `accessibleDatasets(?User $user)` ~line 770: ready datasets where public or null user_id or own user_id (admin sees all user_id not null); no synthetic filter yet.
  - `instrumentPayload(Symbol)` returns `key:'symbol:id', type:'symbol', id, code, name, market_type, source, source_name, digits`.
  - `datasetPayload(ChartDataset)` returns `key:'dataset:id', type:'dataset', ..., market_type:'synthetic', source:'custom'`.
  - `parseKey` expects `symbol:{id}` / `dataset:{id}`.
- **`ChartDataController`** endpoints use `$request->user()`: `/chart/data/instruments`, `/search` (q/source/type/limit/offset), `/candles`, `/live`. Unauthorized/inaccessible instrument currently throws InvalidArgumentException only for invalid key; service errors for disallowed should return safe error/empty (probably `ValidationException`/422 or 403; ensure no data leak).
- **Instrument picker** `resources/js/chart/instrument-picker.js`: initial `instruments` from workspace config (`symbols`, `datasets`), `types` set from search payload; `activeType` chip filters items by `market_type`; search calls `${searchUrl}?q/source/type/limit/offset`; types row hidden when `types.length===0`; `types` includes `all` synthetic? No, built from payload types. Server payload filtering is sufficient to hide type chips and results; chart config initial symbols/datasets must also be filtered.
- **Workspace** initializes `new InstrumentPicker({ instruments, searchUrl, onSelect })`; uses `config.symbols` + `config.datasets`; default instrument from config. No JS filtering needed if backend filters, though could add defense in depth.
- **Admin UI options for market access**: Traders table has 8 columns now (`Trader`, `Status`, `Login Access`, `Bot Access`, `AI Prompts`, `Login`, `Joined`, `Actions`); `x-table` horizontally scrolls; can add `Markets` column. `x-popover-menu` supports custom `$trigger`/slot and teleports panel to body (`x-teleport="body" wire:ignore`), but nested Livewire checkboxes inside teleported slot may need `wire:ignore` caveats. Alternative: `TraderFormDrawer` edit/add form section with checkboxes or a dedicated drawer; need decide. Existing `User` fillable/casts/booted, `UserService::create/update` currently no market fields. Likely add `market_access` JSON nullable (null = all default, `[]` = none), admin bypass, all MarketType values as default. Could add `MarketType::label()` / labels and `User::allowedMarketTypes()/canAccessMarketType()`.

### Design direction for market access (planned, not implemented)

- Add migration for `users.market_access` JSON nullable (or similar), cast array, fillable; default null meaning all allowed for existing/new traders; explicit `[]` meaning no market access. Admin bypass all.
- Add `MarketType` helper `values()` and labels (Forex, Metal, Crypto, Index, Synthetic, Equity, Futures, Options, Commodity, Currency) for consistent facets/admin UI.
- Create a central `MarketAccessService` or `User` methods:
  - `allowedMarketTypes(User $user): array` (admin → all; null/invalid → all; else intersect saved values with valid enum values).
  - `canAccessMarketType(User, ?string $type): bool`.
- Filter `ChartDataService`:
  - `chartConfig()`: symbols `whereIn('market_type', allowed)`, datasets only if `synthetic` allowed, default symbol chosen among allowed types, `default_instrument` null when no allowed.
  - `instruments()`: same symbol/dataset filtering.
  - `searchInstruments()`: apply allowed type WHERE to `$symbolsBase`; filter dataset matching by synthetic allowed; if allowed list empty → return empty items/total/facets/types; if requested `$type` not allowed → empty result (no type facet leak); typeFacets only for allowed market types (+ allowed synthetic if datasets? consider); source facets counts filtered automatically. Ensure `total`, `total_instruments`, matrix all filtered; `type` synthetic handling for datasets optional/consistent.
  - `candles()`: reject symbol whose market_type not allowed; dataset access respects synthetic.
  - possibly `resolveDefaultSymbol(?User)`.
- Admin UI: add per-trader market type selection (all types chips/checkboxes with selected summary), save via `UserService::updateMarketAccess`; show count/chips in Traders table. Need default all selected; allow none. Tests for admin update/denial, filtered chart config/search/facets/candles/no leakage, forbidden search returns empty items/facets/types, disallowed type filter returns empty, datasets excluded when synthetic off, default symbol falls back to allowed type or null.
- README update and live verify with a trader restricted to e.g. Forex only: instrument picker hides other type chips, search returns no equity/crypto/etc, direct search for disallowed ticker empty, direct candles forbidden, admin can change and restore.

## 5. Important Files

- `app/Services/Chart/ChartDataService.php` — central market config/search/candles/access logic; next task must filter symbols/datasets/default/search/candles and prevent leaks.
- `app/Http/Controllers/Chart/ChartDataController.php` — chart data endpoints pass `$request->user()`.
- `app/Enums/MarketType.php` — 10 market type cases; add values/labels helpers.
- `app/Models/User.php` — has AI fields/casts/booted defaults; add `market_access` fillable/cast + allowed market helpers or use service. Existing booted block sets AI defaults (`ai_access_enabled`, `ai_prompt_limit` from config, `ai_prompts_used`).
- `app/Services/Ai/AiAccessService.php` — `isAllowed()`, `assertCanUseBot()`, `consumePrompt()` with atomic lock; admin bypass.
- `app/Http/Controllers/Ai/AiChatController.php` — enforces access/quota; normal prompt consumes quota; tool_results only access check.
- `app/Livewire/Panels/Admin/Traders/Widgets/TradersTableWidget.php` + `resources/views/livewire/panels/admin/traders/_widgets/traders-table-widget.blade.php` — admin trader table with 8 columns; Bot Access toggle + AI Prompts ring/inline limit; likely place for Markets control.
- `app/Services/UserManagement/UserService.php` — `toggleBotAccess`, `updatePromptLimit`; add market access update method.
- `app/Livewire/Panels/Admin/Traders/Widgets/TraderFormDrawer.php` + `resources/views/livewire/panels/admin/traders/_modals/trader-form-drawer.blade.php` — alternative/additive place for market access checkboxes in create/edit.
- `resources/views/components/popover-menu.blade.php` — teleporting popover component with `$trigger`/slot; note `wire:ignore` on teleported panel.
- `resources/js/chart/instrument-picker.js` — renders type chips from search `types`, filters by `market_type`; relies on backend payloads.
- `resources/js/chart/workspace.js` — chart config initialization + drawings list + popup/AI visibility integration.
- `resources/js/chart/magic-prompt.js` — Trader Bot; no-layer guard added in destroy.
- `resources/views/livewire/common/chart/chart-page.blade.php` — wraps AI prompt include with `$aiBotAllowed`; drawings popup/header button.
- `app/Livewire/Common/Chart/ChartPage.php` — passes `aiBotAllowed` via `AiAccessService::isAllowed`.
- `tests/Feature/Chart/InstrumentSearchTest.php` — existing search tests (facets/types/provider filters); extend for market permissions.
- `tests/Feature/Chart/ChartDataApiTest.php` — instruments/candles/dataset visibility tests; extend for access restrictions.
- `tests/Feature/Chart/ChartPageTest.php` — chart markup/tests including AI prompt hiding.
- `tests/Feature/Ai/AiChatTest.php` — 17? tests incl. bot disabled/quota/tool continuation/admin bypass.
- `tests/Feature/TraderManagementTest.php` — AI bot controls table tests; add market access tests.
- `database/migrations/2026_12_25_000019_add_ai_bot_controls_to_users_table.php` — existing AI columns migration; create `2026_12_25_000020_...` for market access.
- `config/ai.php` — AI quota config (`default_prompt_limit`, `max_prompt_limit`).
- `config/market.php` — timeframes/config/defaults/providers (no per-user permissions yet).
- `README.md` — updated for Steps 3, drawings drawer, admin bot controls, hidden bot icon; update for market access next.
- Session files artifacts:
  - `C:/Users/Administrator/.copilot/session-state/013ae3b9-af2c-40f7-ab8d-f8e432908964/files/`
  - `ai-chart-tool-sth-plot.png`, `ai-chart-tool-fvg-plot.png`, `ai-chart-tool-execution-final.png`
  - `chart-drawings-list-desktop.png`, `chart-drawings-list-selected.png`, `chart-drawings-list-mobile.png`, `chart-drawings-list-mobile-empty.png`
  - `admin-traders-bot-controls.png`, `admin-traders-bot-controls-full.png`, `admin-trader-row-quota-live.png` (row element screenshot came out odd/pane-cropped; full screenshot is good)
  - `trader-chart-bot-access-off.png`, `trader-chart-bot-access-on.png`

## 6. Next Steps

Implement per-user market type access (no edits yet):

1. **Schema/model**
   - Create migration `2026_12_25_000020_add_market_access_to_users_table.php` adding `market_access` JSON nullable after AI fields (or similar). Run real `php artisan migrate --force` after code ready; tests auto-migrate.
   - Update `User` fillable/casts `'market_access' => 'array'`, booted defaults if needed (prefer null = all allowed; explicit [] = none).
   - Add `MarketType::values()` and `label()`/labels map.
   - Add `allowedMarketTypes()`/`canAccessMarketType()` (on User or `MarketAccessService`); admin bypass; null/default all values; sanitize stored values against enum.

2. **Backend filtering**
   - Modify `ChartDataService`:
     - helper allowed types.
     - `chartConfig()` + `instruments()`: filter symbols by allowed market types; only include datasets when synthetic allowed; `resolveDefaultSymbol(?User)` picks allowed default/candle symbol; null default if none.
     - `searchInstruments()`: `$symbolsBase` whereIn allowed market types; datasets only if synthetic allowed; handle requested `$type` not allowed (return zero/empty facets/types) and empty allowed list; filter type labels/facets so disallowed types never appear even with zero count/requested; filter `total`, `total_instruments`, matrix/source facets accordingly; consider synthetic type dataset behavior.
     - `candles()`: reject symbol if type not allowed (likely `ValidationException`/InvalidArgumentException; ensure HTTP returns 422/403 with no data), dataset accessible respects synthetic.
   - Check `ChartDataController` no leaking raw exception details if desired; current invalid key ValidationException 422 acceptable.
   - Consider search suggestions leaked via `chartConfig` embedded symbols/datasets and instrument picker "recent" localStorage — initial config filtered prevents server data leak; recent localStorage could still show stale disallowed instrument from before restriction? Instrument picker filters recent items against loaded `instruments`? Inspect if needed; requirement search no results handled server-side; maybe guard recent/hidden items in JS if needed.
   - Possibly restrict any other market lists/endpoints if found (admin endpoints should remain full; admin bypass).

3. **Admin UI**
   - Add market access editor in admin Traders area (likely new **Markets** column with `x-popover-menu` multi-select chips/checkboxes or a drawer section in TraderFormDrawer). Must show all 10 market types, selected state, save immediately via Livewire method (e.g., `updateMarketAccess(int $userId, array $types)`), policy-checked via `UserService`, notify toast; show summary count/chips in row; responsive.
   - Ensure `loadingExcept` includes new method; data attributes for tests; admin can select none/all; `allowedMarketTypes` null default all.

4. **Tests**
   - `TraderManagementTest`: admin toggles market types / saves empty / validates invalid values; non-admin denied; new user defaults all.
   - `InstrumentSearchTest` / `ChartDataApiTest`: allowed types filtered from config/instruments/search/facets/type chips; disallowed type query returns empty items/types/facets/no counts; direct candles for disallowed symbol rejected; datasets hidden when synthetic off; admin/all-default unaffected; existing tests should still pass (default null/all).
   - `ChartPageTest` maybe config/data attr assertions if UI changes.

5. **Verify/live/docs/commit**
   - Run `php artisan test`, Pint, `npm run build`; run real migration on MySQL.
   - Live via admin context (`page.context().browser().newContext`, login `/auth/login` `#identity`/`#password`) set Rahul to e.g. Forex only + maybe synthetic off; reload shared trader chart; verify picker types/chips/search no disallowed results, default instrument fallback, etc.; then restore Rahul to default all (`market_access` null or all values) and clean any test data/conversations; keep other users unchanged.
   - Update README with market access section; commit+push with trailer.

## 7. Checkpoint Title

Admin bot controls and market access planning

(Alternative 2-6 words: "Trader bot controls complete; market access pending")