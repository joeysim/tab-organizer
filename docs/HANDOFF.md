# HANDOFF — Tab Organizer

**Last updated:** 2026-11-18
**Repo:** github.com/joeysim/tab-organizer (public, MIT)
**Branch:** `main`, clean, in sync with `origin/main`
**HEAD:** `c859a04`
**Tests:** 149 passing across 16 files · typecheck clean · `verify-build` PASS
**`dist/`:** `2.4.3-dev.1eee44d` (gitignored — rebuild to refresh)
**Last release:** `v2.4.3`. Everything below is unreleased.

This supersedes the baseline in `docs/superpowers/specs/2026-11-03-next-steps-design.md`,
which was written before the plan-execution fixes, summaries, and the UI review.

---

## 1. What the product is

A Chrome MV3 extension that replaces tab sprawl with one dashboard: search open tabs,
group them into real `chrome.tabGroups`, save selections as collections, and run AI
plans (close / group / move / ungroup / save / focus) that must be approved before
they execute, with an undo bar.

Stack: TypeScript + vanilla DOM, Vite for the newtab page, esbuild for the service
worker (single file, no shared chunks — see §7). No UI framework.

---

## 2. State of the work

### Released (`v2.4.3`)

Dashboard, search, tab groups, collections, dark mode, keyboard nav, AI grouping that
only touches ungrouped tabs, settings modal (provider cards, API key, System/Light/Dark).

### Unreleased on `main` (11 commits since the tag)

| commit | what |
|---|---|
| `31fd848` | AI plans v1 — tools + selectors, preview → approve → undo; background `reopenTabs` |
| `74e2122` | plans see all tabs incl. app windows *(reverted in `4e6d557`)* |
| `4e6d557` | app windows hidden by default + "Include app windows" setting |
| `1d9f739` | work-based grouping prompt (+`why` per group), right AI pane, duplicate-ID fix |
| `8152131` | **The Lab** — bottom-center button, baked recipes, local proposals, composer |
| `920bf9e` | next-steps spec (stale baseline, see header) |
| `2110804` | **four data-integrity fixes** in plan execution |
| `1eee44d` | **tab summaries + prompt-injection hardening** |
| `c859a04` | two UI direction mockups |

---

## 3. How to run it

```bash
pnpm install
pnpm build          # dev build -> dist/, version_name carries the git hash
pnpm build:release  # clean semver, for packaging
pnpm package        # release/tab-organizer-<version>.zip, manifest at archive root
pnpm test
pnpm typecheck
node scripts/verify-build.js
```

Load: `chrome://extensions` → Developer mode → Load unpacked → `…/tab-organizer/dist`.
The version chip in the extension card tells you which build is loaded — use it before
debugging anything.

---

## 4. Decisions that are still open

**A. UI direction — the main open question.**
Two mockups from an external review, neither chosen, no product code written:
`docs/mockups/option-a.html` (Tab Inventory: dense table, batch bar with counts) and
`docs/mockups/option-b.html` (Group Board: groups as lanes, pending AI plan banded
across the bottom). Serve them with `python3 -m http.server -d docs/mockups`.

The recommendation on the table: **Option A as the base, adopt B's inline plan band**
(seeing "keep this / close that" on the real rows beats reading action cards in a modal).
Review findings that apply to either direction are listed in §6.

**B. Does the Lab need conversation context?**
Each request is standalone. A right pane once had a thread that made "now do the same
for figma" work; the Lab replaced it. Recommendation: yes, eventually, but inside the
plan modal rather than a persistent column.

**C. Default grouping model.**
Measured: `glm-5.3-flash` matched `muse-spark-open` exactly (ARI 1.000 on 20 labelled
tabs) with fewer reasoning tokens. Currently `muse-spark-open`. One-line change in
`src/lib/ai/lunaroute.ts`, then re-verify on two live sets.

---

## 5. Not verified in a real browser

The biggest risk. Everything above is covered by jsdom/unit tests, a headless harness
with a mocked `chrome.*`, and `verify-build`. Only these have been seen in real Chrome:

- the keyboard fix (40 cards, 6× ArrowDown, no page scroll)
- the settings toggle layout
- the summaries modal *rendering* (not driven end-to-end — the harness hit CORS on
  `fetch`, which the real extension avoids via `executeScript`)

**Smoke test before releasing.** Walk: Lab opens (⌘K, Esc, click-outside) · proposals
reflect real tabs · "Group tabs by project" → drag/×/rename · "Close duplicate tabs" →
approve → **Undo restores** · "Summarize my tabs" on real pages · settings toggle hides
app-window tabs live.

---

## 6. Known issues not fixed

From two independent reviews (mine + Claude Opus). Verified by reading code, not by
reproducing.

**Verified bug, unfixed:**
- `Cmd/Ctrl+K` also moves the card highlight — `case 'k'` in `src/newtab/app/keyboard.ts:60`
  ignores modifiers. Reproduced in a browser.

**Should-fix (unfixed):**
1. **`/` stops working when no cards are rendered** — `src/newtab/app/keyboard.ts:20` returns early on
   `cards.length === 0`, so after a zero-result search you cannot focus the search field.
2. **Undo into a group Chrome already deleted** — leaving a group empty deletes it, so
   undoing a move returns `{error}` that nothing checks; the toast still says "Undone".
   `src/newtab/app/ai.ts:403-412`.
3. **Later plan steps see pre-plan state** — `validatePlan` resolves everything up front
   and `state.groups` is only reloaded after the loop, so `createGroup "X"` then
   `moveToGroup "X"` creates two groups. The group lookup is `src/newtab/app/ai.ts:333`;
   the misleading comment claiming otherwise is `src/lib/ai/tools.ts:187`.
4. **Escape while renaming a group closes the whole preview** — the rename field is a
   `contenteditable` span, not an `INPUT`, so `src/newtab/app/keyboard.ts:48` treats Escape as
   "close modal". `src/newtab/app/collections.ts:620`.
5. **"Move to Ungrouped" creates a group named "Ungrouped"** — real ungrouped tabs have
   id `-1`, excluded by the lookup at `src/newtab/app/ai.ts:333`, so the create-branch runs.
6. **Claude `planActions` has no timeout** — `src/lib/ai/claude.ts` passes only the
   caller's signal. (`complete()` does have the 45 s timeout.)

**Review findings on the UI** (apply whichever direction you pick):
cards waste the space that reads titles (280px min column, hidden close button) ·
selection hides its own purpose (batch actions appear only after selecting, `Close`
doesn't say how many) · three competing surfaces, the Lab pill hides its value and
doesn't advertise ⌘K · two competing cursors (`j`/`k` paint an outline without moving
DOM focus) · empty state conflates "search miss" with "no tabs" · dark muted text at
**4.37:1 / 3.90:1**, below 4.5.

---

## 7. Things that will bite you

- **`extractPageContent` must stay self-contained** (`src/background/content/extract.raw.ts`,
  `// @no-bundle`) because `chrome.scripting.executeScript({ func })` serialises the
  function. `scripts/verify-build.js` asserts no import leaks into `dist/background.js`.
- **Background is built by esbuild, not Vite**, and copied to `dist/background.js`.
  Vite's shared chunks broke the service worker once; keep it single-file.
- **`dist/newtab/index.html` and `dist/newtab/newtab.html` must stay identical** — the
  action opens `newtab.html`; a stale copy shipped without CSS once.
- **Duplicate element IDs break the UI silently.** The plan modal once reused the classic
  preview's IDs, so `getElementById` returned the hidden modal. `tests/ai-modal-ids.test.ts`
  now guards it.
- **`showModal()` must set `display: flex`**, not `block` — `.modal` is a flex column and
  `.modal-body` needs `flex:1;min-height:0` to scroll.
- **API key lives in `chrome.storage.local`**, theme preference in `sync`. Migrations for
  both are in `src/shared/storage/index.ts`; the legacy `sessions` → `collections` shim
  migrates once and then removes the old key.
- **Plan execution is approval-gated for a reason.** The background catches its own errors
  and replies `{error}` rather than throwing, so every action goes through `send()` in
  `ai.ts`, which throws on error. Keep that.
- **Tab titles and page text are hostile input.** `safeText()` flattens newlines, rewrites
  `[ID:` and `<>`, and the prompts declare everything inside `<tabs>`/`<page>` to be data.
  Do not interpolate raw titles into a prompt.

---

## 8. Measured results — do not re-litigate without new data

Grouping/embedding investigation (harness lived in `/tmp`, not committed — ask for it to
be recreated):

| idea | result |
|---|---|
| LunaRoute embeddings | **blocked** — no embedding-capable model; `/v1/embeddings` returns `model_not_embedding_capable` |
| Raw page text in the grouping prompt | **hurts** — ARI 0.143 → −0.071; shared domain vocabulary merges distinct projects |
| Mozilla Readability + TF-IDF clustering | **no gain** — −0.071 vs 0.143 for titles alone |
| Hand-rolled density extractor | 24% more tokens than Readability; +348% on a news page |
| Per-tab "decision model" | **worse and 20× cost** — ARI 0.281–0.871, 20 calls, 15–36 s vs 1.000, 1 call, 2.8 s |
| LLM summary per tab | **the one win** — ARI 0.143 → 0.737 on URL-opaque tabs; now shipped as summaries, deliberately *not* fed to the planner |

Readability costs 10.5 KB gzipped and **mutates the DOM** it is given (216 KB → 19 KB on
Wikipedia), so it needs `document.cloneNode(true)` if ever adopted.

---

## 9. Suggested next order

1. **Pick a UI direction** (§4A) — everything else is guesswork until the shape is chosen.
2. **Smoke test the unreleased surface** (§5) — 30 minutes of clicking.
3. **Fix the six should-fix items** (§6) — the first two are cheap and user-visible.
4. **Switch the default model** (§4C) — one line, immediate cost win.
5. **Release `v2.4.4`** — bump both version fields, `build:release`, `package`, inspect the
   zip, tag, `gh release create`. Gated on step 2.
