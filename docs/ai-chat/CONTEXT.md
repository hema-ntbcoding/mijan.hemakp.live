# Mijan — Session Context (handover from `app.mijan.live` chat)

Ye file us purani AI-coding chat ka consolidated context hai jisme ye platform bana tha. Isko padh ke is copy (`mijan.hemakp.live`) me bhi **wahi working format** follow karna hai.

## 1. Source chat

| Field | Value |
|---|---|
| Session ID | `013ae3b9-af2c-40f7-ab8d-f8e432908964` (VS Code agent-host) |
| Original folder | `E:\laragon\www\mijan\app.mijan.live` |
| Original repo | `hema-ntbcoding/app.mijan.live`, branch `main` |
| Period | 23 Dec 2026 13:57 UTC → 26 Dec 2026 14:43 UTC |
| Volume | **368 user turns**, **203 commits** (latest `7bd7268`, 27 Dec 04:01 NZ), 27 summary checkpoints |
| Model | VS Code Copilot Chat + extension **DeepSeek V4 for Copilot** (`deepseek/deepseek-flash` = DeepSeek V4.1 Flash) |
| Raw state | `c:\Users\Administrator\.copilot\session-state\013ae3b9-af2c-40f7-ab8d-f8e432908964\` → `events.jsonl` (~209 MB), `session.db` (156 `planning_notes`, 18 `todos`, 2 roadmap `session_state` rows), `checkpoints/` |
| Checkpoints (copy in this repo) | `docs/ai-chat/checkpoints/001…027` + `index.md` |
| Roadmap (raw) | `session_state` → `roadmap_strategy_lab`, `roadmap_funded_simulator` |

Original repo commits: `Set long/short defaults: SL 2.000 and TP 4.000 price distance` (`7bd7268`) — is copy ka source byte-identical hai (initial commit `fb4a444`).

## 2. Working agreement (aisa hi chalta tha)

- User **Hinglish** me baat karta hai; reply bhi Hinglish + simple English.
- **Plan first**: topic-by-topic planning jab tak user final na bole; phir **step-by-step** implement.
- Har change par expected:
  - **Full implementation** (half-done nahi), premium/polished UI/UX, **fully responsive** (300px → desktop, mobile drawer/bottom-sheet `x-popup` pattern).
  - **Live verification** shared browser page me (`https://mijan.hemakp.live/admin/chart` / `/trader/chart`) + screenshots/console/network check.
  - **Tests**: `php artisan test --compact` (targeted file first, phir full suite).
  - **Pint**: `vendor\bin\pint --test` (ya `vendor\bin\pint`).
  - **Vite build**: `npm run build` (Blade-only change ho to `php artisan view:clear` kaafi hai). Production par `npm run dev` / `public/hot` kabhi nahi.
  - **README update** (relevant section me detailed bullet + tests count).
  - **PWA version bump**: `public/pwa-sw.js` → `APP_VERSION` (abhi `1.0.79`), har user-visible change par.
  - **Commit + push** (`main`), message body me kya change hua + `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.
- Commit style: `Add …`, `Fix …`, `Upgrade …`, `feat(chart): …`, `fix(chart): …` (mixed, descriptive).
- Caches: DB/config change ke baad `php artisan optimize:clear`.
- Server timings/latency rules: live endpoints throttled (chart live poll 5s; Fyers 4s/symbol shared cache), heavy kaam queue/CLI me.

## 3. Stack & test setup

Laravel 13.49 · Livewire 4.4 · Tailwind 4 · Alpine 3 (Livewire bundled) · Vite 8 · MySQL 8.4 · PHPUnit 13 · Pint · lightweight-charts v5 · flatpickr · dayjs · html2canvas-pro · jspdf · blade-heroicons · PWA (`public/pwa-sw.js`, `manifest.webmanifest`, offline page).
PHP: composer.json `^8.3` par locked deps **PHP ≥ 8.4.1** maangte hain (local 8.6).

`phpunit.xml`: `DB_CONNECTION=sqlite`, `DB_DATABASE=:memory:`, `CACHE_STORE=array`, `QUEUE_CONNECTION=sync`, `SESSION_DRIVER=array`, `MARKET_ON_DEMAND_ENABLED=false`.

Current health (is copy par aaj chalaya): **303 tests passed / 5,158 assertions**.

## 4. Feature inventory (kya-kya bana hua hai)

### Roles & routes
- `admin`: `/admin/dashboard`, `/admin/chart`, `/admin/traders`, `/admin/ai-prompts`, `/admin/integrations/fyers`, `/admin/integrations/ai`
- `trader`: `/trader/dashboard`, `/trader/chart`
- `/auth/login` (email ya username), `/logout`, `/impersonate/{user}`, `/impersonate-leave`, `/app/hard-reset`, `/up`
- `/chart/data/*`: instruments, search, candles, replay, replay/bounds, replay/availability, levels, fvg, blocks, live, drawings (index/store/batch/update/destroy)
- `POST /ai/chat` (auth + throttle `ai-chat` 20/min), `/integrations/fyers/callback` (auth + admin)

### Admin console
- **Traders**: create/edit/block/suspend/soft-delete, login-access toggle, impersonate; **Bot Access** toggle; **AI prompts ring + limit** (default 50, 1–100000); **Permissions** modal → 10 market types (Forex, Metal, Crypto, Index, Synthetic, Equity, Futures, Options, Commodity, Currency) + 4 special chart features (Levels, FVG, Blocks, Replay).
- **AI Prompts**: history + live search (trader/prompt/response) + live stats.
- **AI Settings**: DeepSeek key (encrypted `ai_settings.api_key`), model (`deepseek-flash` / `deepseek-v4-pro`), base URL (HTTPS only), deep-thinking toggle, enable kill-switch, Test connection.
- **Fyers Integration**: OAuth login URL / auth-code paste / callback, encrypted token, status/expiry, Reconnect/Disconnect, symbols sync.
- Dashboard widgets (stats, recent users).

### Chart workspace (JS: `resources/js/chart/` ~1.2 MB)
- `workspace.js` (main controller), `magic-prompt.js` (Trader Bot UI), `drawings/` (`engine.js`, painter, tools, position, mapper, geometry, layer), `indicators/` (swing-levels, fvg-zones, block-zones), `timeframe-picker.js`, `instrument-picker.js`, `quote-layer.js`, `api.js`, `theme.js`, `ai-markdown.js`, `pwa/pwa-engine.js`.
- **Top bar**: instrument picker (server-side search 145k+ symbols, type/provider filters, recents), timeframe/candle-type picker, OHLC legend toggle, drawings list, volume toggle, range measure mode, canvas settings, fullscreen, indicators (Levels/FVG/Blocks) + Replay, Ask Mijan AI.
- **Timeframes**: Time — seconds `1s…45s`, minutes, hours, days/weeks + custom; **Ticks** — `5…2000` presets + custom 5–5000; **Range** — auto base (XAUUSD `1.000`) × `0.5…10` + custom symbol-aware range. `m` = minutes, `M` = months (case sensitive).
- **Quote pill countdown**: Time `mm:ss`, Ticks remaining ticks, Range remaining price distance; last 10% amber.
- **Indicators** (button click opens settings popup, master switch ON karna zaroori; default OFF):
  - Levels: STH/STL/ITH/ITL/LTH/LTL — color, label, mark/line toggle, used grey/hide, opacity, counts, reset.
  - FVG: FVG [Buy]/[Sell], IFVG [Support]/[Resist], VI — color, label, opacity, used, 50% C.E. midline, unmitigated only.
  - Blocks: OB [Demand]/[Supply], BB [Support]/[Resist], RB [Wick Demand]/[Wick Supply] — same customization + 50% mean midline.
- **13 dock tools**: Cursor, Pencil/Brush, Pin point, Trend line, Horizontal line, Vertical line, Price range, Long position, Short position, Fibonacci retracement, Rectangle, Ellipse, Text note. Shortcuts: `Space+B/S/H/V/R/T/L/F/E/P` (chart par cursor wali jagah), `Space+M` = Trader Bot prompt.
- **Common properties**: color/width/fill, coordinates (price+time UTC), labels/price-axis labels, reset. Quick-action bar (bottom center) = Edit (settings icon), Lock, Duplicate, Delete.
- **Long/Short tool**: Qty, price per qty, Leverage (1–1000x); live calc: position value, margin, risk, reward, P&L, ROI; R:R shortcut chips (default 1:1…1:4, custom add/remove, localStorage); SL/TP units Pts/%/Amt; **defaults: qty 0.01, leverage 500, SL 2.000, TP 4.000 in Pts mode (absolute price distance: gold 3630.250 → long SL 3628.250, TP 3634.250; short inverted)**; live fill progress.
- **Pin point**: price/date/time toggles, custom text + alignment, info box color/position, HR/VR independent toggles + colors. **Rectangle**: extend L/R, price labels. **Fib**: editable levels. **Text note**: max 200 chars, 10–32px.
- **Drawings**: per-user persistence (DB `chart_drawings`), lock/duplicate/undo/redo, list drawer with delete; AI markings (`fvg_zone`, `candle_marker`).
- **Canvas settings** (right-click context) → timer/spread toggle, ask/bid price toggle, candle color, etc. **Favorites tools box** (star on hover; draggable). **Range measure mode**. **Fullscreen** safe-area (PWA notch/punch-hole).
- **Replay**: time-based (1m base) + **millisecond-accurate Ticks/Range replay**; availability check (`replay/availability`), bounds/previous, nearest/Use-nearest; paused start, play/step, speeds 0.25–2x (default range), draggable/resizable widget (min 75% size, fit-content, aspect ratio lock), "Step next tick/range bar"; no future data leak; MTF partial candles from revealed 1m candles only.
- **PWA**: install popup, offline page, auto-reload on update, hard-reset button (normal click = reload, 3s hold = full reset), version in `public/pwa-sw.js`.

### Chart backend
`ChartDataService` (instruments, search, chartConfig, candles, live, replay), `DrawingService`, `MicroCandleService` (tick/range bars from `market_ticks`), `TimeframeAggregator` (1m base → higher, native 1D/1W), `SecondCandleService`, `BlockZonesService`, `FvgZonesService`, `SwingLevelsService`, `MarketOnDemandService` (on-demand Fyers backfill + throttled live), `ChartDataController`, `ChartDrawingController`, `FyersCallbackController`.

### Market data
- **Exness** — MetaTrader 5 terminal + local bridge `tools/mt5-bridge/bridge.py` (`127.0.0.1:8765`; `ExnessProvider` → `/health /symbols /quote /rates`), symbols mapped `XAUUSD → XAUUSDm` etc.
- **Binance** — public klines + book ticker (`https://data-api.binance.vision`).
- **Fyers** — OAuth v3 data-only, shared admin connection (`market_connections`, encrypted), token daily **6:30 AM IST** expire, `FyersProvider`, `FyersConnectionService`, `FyersSymbolSyncService` (145k+ symbols, segments NSE_CM/BSE_CM/NSE_FO/NSE_CD/MCX_COM).
- **Custom datasets** — synthetic generator (`chart_datasets`, `chart_dataset_candles`, `dataset:generate`), visibility private/public.
- **Raw ticks pipeline** — `market:collect-ticks` (Exness 1s live ticks → `market_ticks`), `market:import-ticks`, `market:rollup-seconds` (→ `market_second_candles`), `market:collect` (live candles + quotes), `market:backfill` (history, resumable, `--queue` → `BackfillCandlesJob`).
- Tables: `data_sources`, `symbols`, `market_candles`, `market_quotes`, `market_ticks`, `market_second_candles`, `data_sync_runs`, `chart_datasets`, `chart_dataset_candles`, `chart_drawings`, `market_connections`, `ai_settings`, `ai_conversations`, `ai_messages`, users/sessions/cache/jobs etc.

### Mijan AI / Trader Bot (DeepSeek gateway)
- `config/ai.php` → provider `deepseek` (`https://api.deepseek.com/chat/completions`), model `deepseek-flash` (V4.1 Flash — vision + tool calling), alternate `deepseek-v4-pro`; limits: max_prompt_chars 2000, images ≤ 4 × 5 MB (data URL, signature verified), input candles 200, context 80, history 8 msgs / 4000 chars, tool result 1200 chars, max_tokens chat 800 / action 2048, throttle 20/min.
- `DeepSeekProvider` (SSE streaming, reasoning_content, multimodal content blocks, error normalization 401/402/429/5xx), `AiChatService` (system prompt persona, same-language reply, **trading/markets-only scope lock** + first-name personalisation only, snapshot anchored to latest candle epoch for prompt-cache friendliness, tool schemas only on action/scan intent), `AiToolCatalog` (chart tools: timeframe change, chart/instrument change, custom timeframe, Levels/FVG/Blocks toggle, replay set/start, drawings plot/modify/delete, scanners), `AiAccessService` (per-user `ai_access_enabled`, `ai_prompt_limit`, `ai_prompts_used`; admin bypass), `AiPromptHistoryService`, `AiSettingsService`.
- UI: **Trader Bot** prompt box (`magic-prompt.js`) — 9:16 portrait default, resizable + draggable + fullscreen/maximize, image upload, personalized welcome (`Hello, {name}`), 3 difficulty quick prompts (simple/medium/advanced), mascot reacts to mouse, streaming markdown, Stop, conversation persistence.
- Hard rules: model selection UI sirf admin me; trader ko sirf "Mijan AI" dikhta hai; provider/model/key client ko kabhi nahi; AI disabled/unconfigured → 503; quota exceed → 429 friendly; response short & to-the-point.

## 5. Product rules (yaad rakho)

- **Admin ko hamesha full access** (market types, features, bot, quota bypass) — restrictions test karne ke liye trader account ya impersonate use karo.
- **Bot access OFF** → trader ke chart se AI icon/prompt box + `/ai/chat` blocked.
- **AI quota**: sirf accepted prompt count; invalid image/validation/config error par consume nahi; tool continuation par double count nahi.
- **Market type disabled** → picker/search hide + candle API blocked. **Special feature disabled** → header hide + API blocked.
- **Levels/FVG/Blocks buttons default OFF**; popup ka master switch ON karna zaroori.
- **Fyers token daily 6:30 AM IST expire** → Admin → Fyers Integration → reconnect.
- **Ticks/Range candles & ms replay** ke liye `market_ticks` zaroori; missing history → clear 422 (fake data nahi).
- `market_ticks`, `market_candles`, `market_quotes` bina backup/plan ke delete mat karo.

## 6. Roadmap (session_state se, aakhri state)

- **Replay engine** — 1m base canvas bar-close replay, MTF partial candles with `as_of` cutoff/no lookahead, lazy history bounded by cursor. ✅ Done.
- **Strategy Lab (internal only)** — `strategy_lab_enabled` permission for select team users; safe JSON strategy/indicator DSL with whitelist evaluator (no arbitrary code); AI generates structured schema with validation/repair loop; deterministic backtest engine (reuse replay/as-of MTF); metrics/equity/trades; versioning; audit logs. Later: replay manual/paper trade, walk-forward/optimization.
- **Funded / Paper simulator** — admin-configurable account plans (Practice/Evaluation/Funded simulated); server-authoritative order/position engine with bid/ask fills, SL/TP, P&L ledger; risk rules (profit target, daily/total drawdown, min days, consistency, lot/risk caps); account dashboards + chart Buy/Sell ticket; dedicated admin controls; audit/idempotency. `QuoteSource` abstraction so live feed and replay timeline share the execution engine.
- **Phase order**: replay engine (1m as-of MTF) → simulator core on live → replay/paper-trading integration → Strategy Lab AI generation/backtest. v1 me no real payouts / broker execution; disclaimers required.
- Other ideas noted along the way: MT5 EA/script generation, multi-trader multi-account strategy execution on MT5, trade journaling/scorecards on chart, alerts/watchlist.

## 7. Pending / open observations (is copy ke liye)

- Copy is source-identical to original `app.mijan.live` (latest `7bd7268`), DB `mijan_hemakp_live` = clone of `mijan` (26 Dec ~15:23 UTC snapshot).
- **Collectors (`market:collect`, `market:collect-ticks`, MT5 bridge) currently write to original DB `mijan`**, not `mijan_hemakp_live` → is copy me live candles/ticks update nahi ho rahe (candles max 2026-12-26 15:23 UTC, second candles max 2026-12-24 18:44 UTC). Live data chahiye to is copy ke liye alag collectors chalane padenge (Fyers duplicate polling/rate-limit ka dhyan).
- **Fyers token expired** in this copy (`market_connections` expires 2026-12-25 01:00, last_error `Invalid input`) → Admin → Fyers Integration → reconnect.
- DeepSeek `ai_settings` copied (same APP_KEY) — connected, enabled, `deepseek-flash`.
- Queue worker/scheduler is copy ke liye nahi chal raha (`jobs` 0).
- Checkpoint 027 overview code se thoda peeche hai: commit `7bd7268` ke baad defaults **SL 2.000 / TP 4.000 (Pts = price distance)** hain (027 me 250 points/1:2 likha tha).
- README title/Status aur `docs/DEPLOY_HOSTINGER_SHARED.md` purane (app.mijan.live / Hostinger) — is copy ka live hosting Apache vhost + Let's Encrypt + local MySQL hai (see below).

## 8. This copy (`mijan.hemakp.live`) — live setup

- Live: **https://mijan.hemakp.live** (Apache vhost → `E:\laragon\www\hemakp\mijan.hemakp.live\public`, Let's Encrypt via win-acme, production `.env`, DB `mijan_hemakp_live`).
- Local dev env backup: `.env.backup` (APP_URL `http://127.0.0.1:8001`, APP_ENV local) — restore: copy back + `php artisan optimize:clear`.
- Original live copy: `https://app.mijan.live` (`E:\laragon\www\mijan\app.mijan.live`, DB `mijan`).

## 9. Raw extracted context (is session ke files folder me)

`c:\Users\Administrator\.copilot\session-state\3cbc0ac1-bc61-475d-83fc-ee624b9cde0f\files\orig-context\`
- `user-messages-timeline.txt` — 368 user messages (index, time, length, text)
- `assistant-responses-full.txt` — saare assistant replies (~720k chars)
- `checkpoint-overviews.txt` — 27 checkpoint overviews + history heads
- `planning-notes.txt` — 156 planning notes (vision, data-sources, strategy, chart, AI, steps 1–66, roadmap)
- `turn-350.txt` — "Complete Control Guide" (admin + chart + tools + replay + AI)
- `turn-262…265.txt` — replay/MTF, Strategy Lab, funded simulator, XAUUSD history planning
- `turn-366.txt`, `turn-367.txt` — copy creation + setup instructions (ye copy ka origin)
