## 1. Overview

User (Hinglish) is building **Mijan** — a Laravel 13 + Livewire 4 + Tailwind 4 + Alpine + lightweight-charts v5 AI-assisted trading chart platform at `E:\laragon\www\mijan\app.mijan.live` (repo `https://github.com/hema-ntbcoding/app.mijan.live`, branch `main`, MySQL `mijan`, local app `http://127.0.0.1:8010`, Vite dev server on 5173 with `public/hot`).

Working style: brief planning, implement complete UI/UX, build + PHPUnit + Pint, live verify in shared integrated browser (`pageId 5553de77-0d0b-4ef1-ae7b-b0d56d9e4af7`, trader Rahul `USR-R9ZZ3I9`), commit/push with trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`, record session SQLite `planning_notes` (latest id 150).

Current phase: **AI Magic Prompt Box + mascot UI shell (Step 1)**. Latest request completed in code but not yet committed: add **fullscreen/expand icon button that scales the prompt to fill chart area** and ensure minimize behaves correctly. Functional/live verification done, PHPUnit passed 179/3557, build passed; latest `pint --test` runs hung twice (no PHP files changed in latest feature — only README, CSS, JS, Blade partial). Working tree has uncommitted changes to README, `ai-prompt.css`, `magic-prompt.js`, `ai-prompt.blade.php`.

## 2. History

1. **Smooth deep-history UX** — user approved bounded memory/prefetch/loader; implemented `after` pagination backend (`ChartDataService`, `ChartDataController`, `api.js`), frontend trimming (~4200 max → ~3000 target), prefetch 80 bars before edge, subtle history loader pill, live merge pause while trimmed newer, Jump-to-latest reload; verified live; commit `cf6a537`.
2. **AI Magic Prompt Box planning** — user asked plan; proposed mascot + prompt UI, model gateway/admin routing, tool-first router/scanners, streaming/history; user approved starting prompt box.
3. **Step 1 UI shell** — created `magic-prompt.js`, `ai-prompt.css`, `partials/ai-prompt.blade.php`, integrated into `workspace.js`; mascot + prompt box, drag, context chips, suggestions, mock reply, stop/reset, keyboard, responsive sheet; commit `8215c5d`.
4. **Mascot polish** — user wanted mouse-movement-reactive expressions and smaller/cuter icon; reduced 42px desktop / 38px mobile, added curious/focused/happy/excited states with brows/cheeks/ears, pupils + tilt, works under reduced-motion; commit `3e4e798`.
5. **Remove model picker** — user wants only own Mijan AI feel; removed provider/model UI and CSS/JS/localStorage hooks, header now only actions; admin-controlled model routing later; commit `5220d77`.
6. **Shortcut Space+M** — replaced Alt+A with `Space+M` opening/focusing composer; intercepted before drawing engine; moved price-range drawing shortcut to `Space+P`; updated tooltip/README; commit `5b6564b`.
7. **Hint tooltip redesign** — user disliked permanent black “Ask AI Space M” pill; replaced with hover/focus-only light glass tooltip `✦ Ask Mijan AI · Space M`, tail arrow, dark variant, hidden mobile; commit `539a4ca`.
8. **Reference image upload** — added attach button, file input, preview strip with remove, drag/drop, paste, validation (max 4 × 5 MB, PNG/JPG/WEBP/GIF/AVIF), image-only sending, user-bubble thumbnails, placeholder reply count, object URL cleanup; commit `3dc2756`.
9. **Resize + adaptive fonts** — user wanted resizable chat box with font/content adjusting; added TL + BR resize handles, clamped min 300×300, saved size/position, `--ai-scale` 0.86–1.26 based on width, scaled fonts + key controls; commit `fc8b3b1`.
10. **Latest uncommitted: fullscreen/expand button in chart area** — user: “1 full screen krne ka icon button bhi hona chahiye jo ki chart k area m scale krle or minimize ka bhi iss trh se”. Implemented header maximize/restore icon button; panel fills layer with 8px inset; restore exact prior layout; minimize resets maximized state. All verified live, tests/build pass; uncommitted; Pint hung twice.

## 3. Work Done

### Latest feature (uncommitted)

**`resources/views/livewire/common/chart/partials/ai-prompt.blade.php`**
- Header actions now: **maximize button** `[data-ai-maximize]` (`aria-pressed="false"`, label “Expand Mijan AI panel to chart area”), reset/new chat, minimize. Maximize button contains two SVGs: `[data-ai-maximize-expand]` and `[data-ai-maximize-restore]` (hidden initially).
- Previously added: attach button `[data-ai-attach]`, hidden file input `[data-ai-file-input]`, attachments strip `[data-ai-attachments]`, error `[data-ai-attach-error]`, two resize handles `[data-ai-resize="tl"]` / `[data-ai-resize="br"]`. Removed old `.ai-prompt__grip` header dots so TL resize handle fits corner; header padding-left 28px desktop.

**`resources/js/chart/magic-prompt.js`**
- Added refs `maximizeBtn`, `maximizeExpandIcon`, `maximizeRestoreIcon`; state `isMaximized`.
- Bind `onMaximizeClick`; remove listener in destroy.
- `syncMaximizeUI()`, `clearMaximized()`, `toggleMaximize()`, `setMaximized(on)`:
  - `on`: add `.is-prompt-maximized` to layer + `.is-maximized` to panel; update icons/aria/title; set font scale (1 mobile, else `updateFontScale()` reading maximized width); scroll messages.
  - off: clear class/state then `applyPromptLayout()` restores saved layout.
- `open()` clears maximized if set; `close()` calls `clearMaximized()` before hiding.
- `startPanelDrag` / `startPanelResize` return early when `isMaximized`.
- `clampInlinePositions` skips panel size/pos when `isMaximized`.
- `handleResize` while maximized updates scale (1 mobile, else `updateFontScale()`), no normal layout apply.
- Destroy removes maximize listener.

**`resources/css/ai-prompt.css`**
- `.ai-icon-btn[aria-pressed='true']` emerald active style (dark variant).
- `.ai-layer.is-prompt-maximized .ai-prompt` forces `left/top/right/bottom: 8px !important; width/height:auto !important; max-height:none !important; border-radius:18px; animation:none`.
- Maximized: resize handles `display:none`; header cursor default/touch-action auto; responsive padded content (`clamp`) for header/context/messages/composer; `.ai-msg__bubble { max-width: min(84%, 640px) }`; welcome text max 420px; suggestions `repeat(auto-fit, minmax(190px,1fr))`; mascot opacity 0/pointer none/scale .82.
- Earlier in same uncommitted batch: resize handle styles `.ai-prompt__resize` with `--tl {top:5px;left:5px}` / `--br {right:5px;bottom:5px}`, opacity 0.68, svg 13px, hover/focus emerald, `.is-resizing` rules; hidden in mobile media.
- Note: earlier committed `ai-prompt.css` already contains dual resize handles / adaptive `--ai-scale` / font size conversions and image attachment styles.

**`README.md`**
- Magic Prompt bullet updated with fullscreen/restore button behavior, resize handles, adaptive scaling details.

**Verified live (desktop single Playwright call at 820×780):**
- Normal panel `384×409` at x413/y266; layer x13/y143 w794/h624; inset left400/top123/right10/bottom92; scale 1; title 13px; handles flex/flex; mascot opacity 1; header cursor grab.
- After maximize click: panel `778×608` at x21/y151; inset all sides 8; scale `1.26`; title `16.38px`; `aria-pressed=true`, label “Restore Mijan AI panel size”; expand icon hidden/restore visible; handles none; mascot opacity 0; header cursor default.
- Header drag while maximized ignored (geometry unchanged).
- Restore click returns exact normal `384×409`, scale 1, handles visible, mascot visible, aria false.
- Maximize then minimize: panel hidden, `isMaximized=false`, layer class removed, aria-pressed false; reopening gives normal layout.
- Screenshot saved at session files `.../files/ai-prompt-maximized.png` and viewed — full chart-area panel looks good.

**Checks latest:** `php artisan test --compact` → **179 passed / 3557 assertions**; `npm run build` passed; `vendor\bin\pint --test` hung twice >120s/180s and was stopped (no PHP files changed in latest feature; prior runs passed). `planning_notes` id150 inserted.

### Recent commits / completed state

- **`fc8b3b1` Resizable + adaptive typography**
  - `magic-prompt.js`: constants `PROMPT_SIZE_KEY='mijan:ai:prompt-size'`, `BASE_PROMPT_WIDTH=384`, `MIN_PROMPT_WIDTH=300`, `MIN_PROMPT_HEIGHT=300`, `MIN_FONT_SCALE=0.86`, `MAX_FONT_SCALE=1.26`; refs `resizeHandles`; methods `setFontScale`, `updateFontScale`, `clearPanelSize`, `setPanelSize`, `normalizeDefaultPanelPosition`, `applyPromptLayout`, `startPanelResize(event, direction)`; saved layout restore/clamp.
  - `ai-prompt.css`: 20 `font-size` declarations converted to `calc(Xpx * var(--ai-scale, 1))`; adaptive overrides for avatar/icon buttons/chips/suggestions/messages/images/attachments/composer/textarea paddings; `.ai-prompt__resize` handles; header padding-left 28px, meta padding-right 18px.
  - Verified: TL drag -140/-80 → `524×489`, scale 1.26/title 16.38; saved restore after reload; BR shrink -80/-50 → `444×439`, scale 1.156; TL overshrink clamps to `300×300`, scale 0.86/title 11.18, inside layer.
- **`3dc2756` Reference image attachments**
  - `magic-prompt.js`: `MAX_ATTACHMENTS=4`, `MAX_IMAGE_BYTES=5*1024*1024`, `ALLOWED_IMAGE_TYPES=['image/png','image/jpeg','image/webp','image/gif','image/avif']`; state `attachments`, `objectUrls`, `attachErrorTimer`, `pendingAttachmentCount`; methods `hasFileTransfer`, `formatBytes`, `isAllowedImage`, `addFiles`, `handlePaste`, `removeAttachment`, `revokeUrl`, `revokeAllObjectUrls`, `clearAttachments`, `renderAttachments`, `showAttachError`, `hideAttachError`; bind attach/file input/attachments click/paste/panel dragenter-dragover-dragleave-drop; `syncComposer` enables send on text OR attachments; `handleSubmit` snapshots attachments, clears previews without revoking URLs, appends user message with thumbnails; `requestReply(prompt, attachments)` + `finishReply` acknowledges count; `appendMessage(role,text,attachments)`; `resetConversation` revokes all URLs; destroy revokes and removes listeners.
  - Fixed bug: attachment remove used `.closest('[data-ai-attachment]')` but item only had `data-ai-attachment-id`; changed to `.closest('.ai-attachment')`.
  - `ai-prompt.css`: attachments strip/thumb/remove, attach button, error, drag-over overlay “Drop image to attach”, `.ai-msg--user .ai-msg__bubble.has-media`, `.ai-msg__images`, `.ai-msg__image`, coarse pointer 16px input.
  - Verified: add 2, remove, invalid type/max-4 errors, drag/drop, paste, send image+text, reply count, reset objectUrls=0.
- **`539a4ca` Hover-only glass tooltip** — removed permanent black pill; `✦ Ask Mijan AI` + `Space M` kbd, tail arrow, hidden default/mobile/prompt-open/dragging.
- **`5b6564b` Space+M shortcut** — `handleGlobalKeydown` tracks spaceHeld in capture, intercepts Space+M before engine, calls `open()` + input focus; keyup/blur reset; `engine.js TOOL_SHORTCUTS` `price_range` moved from `m` to `p`; dock tooltip `Space + P`; mascot title/pill `Space M`; README updated.
- **`5220d77` Remove model picker** — no model/provider names in UI; JS model state/methods/localStorage removed; CSS model styles removed.
- **`3e4e798` Mascot smaller/reactive** — `magic-prompt.js` `reactTimer`, `lastPointer`, `hoveringMascot`, `isReactiveState`, `isLockedState` (`thinking`/`error`), `restoreBaseState`, `scheduleReactiveIdle`, `clearReactTimer`, `reactToPointer`; pointerenter/leave handlers; `applyEyeLook` now always runs (works under reduced-motion), sets `--ai-look-x/y`, `--ai-tilt`, `--ai-face-x/y`; speed/position thresholds → curious/focused/happy/excited; settle to listening if input focused/open else idle. SVG added brows, cheeks, additional mouths, left/right ear classes; CSS expressions/animations. Size 42px desktop/38px mobile.
- **`8215c5d` Step 1 shell** — initial module/partial/CSS/integration.

### Earlier baseline (from prior summary, all committed)
- Fyers provider, on-demand/deep history, all-segment sync 145,338 symbols, scalable search facets/types/options, AI drawing APIs/batch/tool-first policy, provider demo artifacts.
- Deep history UX commit `cf6a537`: backend `after` param in `ChartDataService::candles(..., ?CarbonInterface $after = null)` (symbol + dataset, returns `has_more_newer`), controller `parseTimestamp`, `api.js fetchCandles(..., after)`, workspace trimming/prefetch/subtle loader/history pill.
- Tests baseline 179 tests/3557 assertions.

## 4. Technical Details

- **Environment/tooling:** PowerShell 5.1, PHP 8.6/Laravel 13.49, Vite 8, `npm run build`, `php artisan view:clear` after Blade edits, `php artisan test --compact`, `vendor\bin\pint --test` (latest runs hung; no PHP changes in maximize feature). Shared integrated browser `pageId 5553de77-0d0b-4ef1-ae7b-b0d56d9e4af7`.
- **Integrated browser quirks:**
  - `window.innerWidth` fluctuates / resets toward ~614–638 (mobile media `max-width:639px`) between tool calls; `page.setViewportSize({width:820,height:780})` works at start of a single `runPlaywrightCode` call, but `page.screenshot`/other actions mid-call may reset viewport to pane width; do all desktop checks in one evaluate before screenshot.
  - `page.mouse` coordinates are scaled weirdly; use synthetic DOM `PointerEvent`/`KeyboardEvent` dispatch for reliable drag/resize/keyboard tests. `mascot.click()` via JS works.
  - `prefers-reduced-motion: reduce` is true in this browser; CSS animations off, transitions off; JS eye/expression reactions still work. `mp.reducedMotion` property removed.
  - Playwright `.hover()` failed with canvas intercept weirdness; tooltip validated via computed styles + temporary preview style; actual CSS hover selector is correct.
- **MagicPromptBox APIs/state:**
  - Exposed as `workspace.magicPrompt` (`window.mijanChart.getWorkspace().magicPrompt`); module imported in `workspace.js`, constructed after `initViewControls()`; `syncToolbar()` calls `magicPrompt.syncContext()`; `destroy()` destroys it.
  - Global shortcuts: document capture `keydown`; Space tracking; `Space+M` open/focus; Esc closes prompt and stops propagation; Alt+A removed. Prompt is non-modal; header drag; TL/BR resize; maximize; reset; minimize.
  - Mock `requestReply()` placeholder (no backend AI yet); replies mention gateway Step 2; attachments reply mentions count.
  - Storage keys: `mijan:ai:prompt-position`, `mijan:ai:prompt-size`, `mijan:ai:mascot-position`; legacy `mijan:ai:model` removed/unused.
  - Layout: `applyPromptLayout` applies saved size/position, clamps in layer; saves size/position on resize end, drag end; max size layer minus 8; min 300×300; maximize uses CSS class `.is-prompt-maximized` + layer `.is-prompt-maximized`; `--ai-scale` computed from width/384 clamped 0.86–1.26; mobile forces scale 1 and hides resize handles/tooltip.
- **Drawing shortcut conflict resolved:** `Space+M` now AI prompt; `Space+P` price range in `engine.js TOOL_SHORTCUTS` (`m` removed). Keyboard shortcuts README updated.
- **CSS:** `app.css` imports `chart.css` and `ai-prompt.css`; Tailwind utilities plus semantic `.ai-*` CSS; panel `backdrop-filter`; z-index layer 35; dark mode via `.dark`; reduced motion media disables animations/transitions only.
- **Viewport/layer geometry in desktop test:** layer ~794×624; default panel right10/bottom92 width 384; maximized left/top/right/bottom 8px.
- **Git state:** latest commits pushed up to `fc8b3b1`; uncommitted maximize batch in `README.md`, `resources/css/ai-prompt.css`, `resources/js/chart/magic-prompt.js`, `resources/views/livewire/common/chart/partials/ai-prompt.blade.php`.
- **Planning notes:** id 141 deep history, 142 smooth scroll, 143 prompt shell, 144 mascot reactive, 145 remove model picker, 146 Space+M, 147 hover tooltip, 148 images, 149 resize/adaptive fonts, 150 maximize (inserted).

## 5. Important Files

- `resources/js/chart/magic-prompt.js` (~1600+ lines now): `MagicPromptBox`; all prompt/mascot behavior, drag/resize/maximize, attachments, mock chat, shortcuts, expressions, storage. Most central.
- `resources/css/ai-prompt.css` (~1400+ lines): all AI prompt styles, mascot, tooltip, resizing, adaptive `--ai-scale`, maximized class, attachments, dark/reduced/mobile media.
- `resources/views/livewire/common/chart/partials/ai-prompt.blade.php`: mascot + panel markup; header actions including maximize/reset/minimize; context chips; suggestions; composer with attach/file input/attachments/error; TL/BR resize buttons.
- `resources/views/livewire/common/chart/chart-page.blade.php`: includes `@include('livewire.common.chart.partials.ai-prompt')` inside chart stage; price-range dock tooltip now `Space + P`.
- `resources/js/chart/workspace.js`: imports `MagicPromptBox`; constructs at init; `syncToolbar` calls prompt `syncContext`; destroy calls prompt destroy; AI action APIs for future gateway (`getChartContext`, `getCandlesForAi`, `runAiAction`, etc.).
- `resources/js/chart/drawings/engine.js`: `TOOL_SHORTCUTS` price range key changed `m` → `p`.
- `resources/css/app.css`: imports `./ai-prompt.css`.
- `README.md`: updated AI prompt/resize/maximize/shortcut/image docs; shortcuts section; AI foundation section.
- `tests/Feature/Chart/*`: unchanged by UI work; full suite 179 tests/3557 assertions passes.
- `resources/js/chart/api.js`, `ChartDataService.php`, `ChartDataController.php`: deep-history `after` support.
- Session artifacts in `C:/Users/Administrator/.copilot/session-state/013ae3b9-af2c-40f7-ab8d-f8e432908964/files/`: `ai-prompt-maximized.png`, `ai-prompt-resized-persisted.png`, `ai-prompt-attachment-preview.png`, `ai-prompt-attachment-conversation.png`, `ai-prompt-mobile.png`, `ai-prompt-no-model.png`, `ai-mascot-states/contact-sheet.png`, etc.
- Session SQLite `planning_notes` id150 latest.

## 6. Next Steps

**Immediate (finish latest maximize feature):**
1. `pint --test` hung twice after latest changes; no PHP changes were made (README/CSS/JS/Blade only). Either retry quickly or proceed noting prior Pint pass and PHPUnit pass.
2. Commit + push uncommitted 4 files with message like “Add chart-area fullscreen toggle to Mijan AI prompt” + trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.
3. Optionally reload shared page clean (last reload done; localStorage layout keys cleared; prompt closed default).
4. Reply concise Hinglish summary: fullscreen/restore button added, fills chart area with 8px inset, icons swap, exact layout restored, minimize resets state, adaptive fonts scale, verified geometry, tests 179 pass, build, commit hash.

**After that (roadmap):**
- Step 2 **backend AI model gateway + admin-controlled model settings** (server-side keys, Auto routing/fallback, DeepSeek/Gemini/ChatGPT/Claude providers; no provider UI for users; admin panel controls).
- Replace `MagicPromptBox.requestReply()` placeholder with real streaming gateway + reference image upload to backend; image attachments currently local previews/object URLs only.
- Step 3 tool-first AI router + deterministic FVG/candle scanners over existing `ChartWorkspace` AI action layer; preview/confirm for bulk/destructive; undo.
- Prompt history/audit; later Fyers token auto-refresh, background scheduler/watchlists, option metadata, tick/ws charts.

## 7. Checkpoint Title

**Prompt fullscreen toggle + resizable UI**