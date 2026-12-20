# Plan

## Current

_(none)_

## Planned

### Select react-select parity (follow-ups)

Fine-grained react-select API aliases only if apps need them.

## Done

### Docs header links to the GitHub repo; GitHub and Copilot icons — Done (2026-12-20), not yet committed

**Goal:** The docs site (dotmonk.github.io/janus-elements) links to its source
repository with a GitHub icon. The kit gains `GithubIcon` and `CopilotIcon`.

**Steps:**
- [x] Spec: the docs header has a "GitHub" link to
      `https://github.com/dotmonk/janus-elements` containing `janus-github-icon`;
      the icon gallery shows both new icons, static and animated
- [x] `github.svg` / `github-animated.svg`: line-art Octocat in the kit style
      (24×24, stroke 1.75, round caps); the animated tail wags (-45° to 18°) and the head tilts
- [x] `copilot.svg` / `copilot-animated.svg` from the user's art: id-based clip
      paths and fixed size dropped, scaled into 24×24, `currentColor`; the
      animated head bobs and the eyes blink twice
- [x] `icon/github.js`, `icon/copilot.js`, icons barrel, export manifest,
      `sync-ui-exports.mjs` for `package.json`, docs import map
- [x] `Button href headIcon=${GithubIcon}` labelled "GitHub" after Export CSS in
      `docs/App.js`; bump the `App.js?v=` cache-buster
- [x] Gallery, README icon list, CHANGELOG
- [x] `januse format` on `src/janus/ui/Button.js` (pre-existing format failure
      from 6563653 that blocked `./check.sh`; approved)
- [x] Pinned export count in `package.test.js` 95 → 97
- [x] `./check.sh`

**Decisions (approved 2026-12-20):**
- The art the user supplied as `github.svg` is the Copilot logo, so it became
  `CopilotIcon`, and `GithubIcon` is a newly drawn Octocat.
- `CopilotIcon` stays filled: redrawing it as line art would lose the mark.
- Names `GithubIcon` / `CopilotIcon` give elements `janus-github-icon` and
  `janus-copilot-icon` (`GitHubIcon` would give `janus-git-hub-icon`).
- The link opens in the same tab.

**Validation:** host `januse format --check` (352 files clean) and
`januse lint` (219 files clean). Icons rendered with Inkscape next to `folder`
and `user` and checked by eye. The first `./check.sh` hung about 24 minutes in `docker
build` (a busy shared Docker host), then failed on the Button.js format issue;
the second failed only on the pinned export count. Final `./check.sh` exit 0:
`format --check` 352 files clean, node:test 154/154, Playwright 705 passed
(702 before, plus the header link spec in 3 browsers).

**Limitations:** No red run of the new specs: the first run failed at format
before reaching them. The animations were checked only for loading (the
animated SVG is served), not watched by eye.

### RichTextarea registers ChevronIcon itself — Done (2026-11-28), not yet committed

**Goal:** A deep import of `janus-elements/ui/rich-textarea` works on its own. It
rendered `<ChevronIcon>` (toolbar menu chevrons) without importing
`./icon/chevron.js`, so apps that skip the `janus-elements/ui` barrel crashed
with "Unknown component <ChevronIcon>" (found by the dotmonk.github.io CMS).

**Steps:**
- [x] Spec (red): on `test.html` (no kit loaded), import only `RichTextarea.js`,
      render one, and expect no page error plus a `janus-chevron-icon` inside it
- [x] Import `./icon/chevron.js` in `RichTextarea.js`; CHANGELOG
- [x] `./check.sh`

**Done when:** that spec passes in all three browsers and `./check.sh` passes.
calendarChrome already imports the icon, so no other `<ChevronIcon>` user needed
changes.

**Validation:** `./check.sh`.
- Red first: the new spec failed in all three browsers with "Unknown component
  <ChevronIcon>".
- Final `./check.sh` exit 0: `format --check` 346 files clean, node:test 154/154,
  Playwright 702 passed (699 before, plus 3).

### RichTextarea upload hook — Done (2026-11-28), not yet committed

**Goal:** Let apps upload images and files from the RichTextarea image and link
popovers, through an optional `onUpload` prop. Requested for the dotmonk.github.io
CMS, which pins the resulting commit.

**Decisions (approved 2026-11-28):**
- API: `onUpload?: (file: File, kind: "image" | "link") => Promise<string>`, which
  resolves to the URL to insert.
- When `onUpload` is set, the open popover shows an `Upload…` button that opens a
  file picker (`accept="image/*"` for images). The resolved URL fills the URL field,
  and an empty alt/label field takes the file name. The user still clicks Apply, so
  there is one insert path.
- While an upload is pending the button is disabled and `aria-busy`. A rejection
  shows its message in the popover (`role="alert"`) and inserts nothing. A result
  that arrives after the popover has closed or reopened is ignored.
- Without `onUpload` the popover is unchanged.
- Out of scope: paste or drop of files into the editor.

**Steps:**
- [x] Baseline `./check.sh`
- [x] Acceptance specs first (red): upload button presence/absence, image fill +
      apply, link fill + apply with existing label kept, rejection message, `accept`
- [x] Implement in `RichTextarea.js`, types in `RichTextarea.d.ts`
- [x] Docs section example, README table row, CHANGELOG
- [x] Minimize, harden, final `./check.sh`

**Done when:**
1. A RichTextarea without `onUpload` has no Upload button in either popover.
2. With `onUpload`, choosing `pic.png` in the image popover calls
   `onUpload(file, "image")`, then fills the URL with the resolved value and the alt
   with `pic.png`. Apply emits `![pic.png](<url>)`.
3. In the link popover with selected text, uploading `doc.pdf` keeps the label and
   fills the URL. Apply emits `[<label>](<url>)`.
4. A rejected `onUpload` shows the error text in the popover and changes nothing.
5. `./check.sh` passes.

**Validation:** `./check.sh`.
- Baseline: exit 0, node:test 154/154, Playwright 687 passed (about 1m05s total).
- Red first: the 4 new specs × 3 browsers gave 9 failures. The "no Upload button
  without onUpload" spec passed, as a regression pin.
- First green attempt: Apply was not found and the alert vanished. Cause: see the
  first hardening finding.
- Final `./check.sh` exit 0: `tsc` clean, `format --check` 346 files clean,
  node:test 154/154, Playwright 699 passed (1.0m). `januse lint src docs/sections`:
  242 files clean.

**Hardening findings:**
- Fixed: the hidden file input's native `change` bubbled to the host, where the
  parent's `onChange` prop received an Event. The parent then re-rendered, which
  reset the popover labels to "Apply link". It now stops propagation, as
  CodeEditor does.
- Open, pre-existing, not verified: the popover's URL and alt/label text inputs
  probably bubble `change` (on blur) to the host the same way, so a parent
  `onChange` would get an Event. Not fixed, because it is outside this phase.
- Security: inserted URLs still go through `safeUrl` at render, so a `blob:` or
  `data:` URL returned from `onUpload` is dropped (documented in the props table).
- Test gaps: no spec covers a result that arrives after the popover was closed or
  reopened (it is ignored by a token check), or the disabled/`aria-busy` state
  while an upload is pending.
- No new dependency.

### GitHub issues #1–#4 — Done (2026-11-20)

**Goal:** Resolve the four open GitHub issues from a consumer app: form submit with
`Button` (#1), `null`/`false` template slots (#2), form participation of fields behind
`display: contents` hosts (#3), and `januse lint|format --exclude` (#4).

**Steps:**
- [x] Acceptance tests first, red where behaviour changes
- [x] #1 Regression test: `<Button type="submit|reset">` submits/resets a native form;
      an `@`-prefixed prop (`@submit=${fn}`) throws, naming the `on…` form; README form pattern
- [x] #2 `null`, `undefined`, `false`, `true` render nothing, as a slot and inside arrays;
      `0` still renders; README
- [x] #3 `name`, `form`, `required`, `autocomplete` reach the native control of Input,
      Textarea, NumberInput, RangeInput, ColorInput, FileInput, Checkbox, Switch; README
      section on the host model, events and forms
- [x] #4 Repeatable `--exclude <pattern>` on `januse lint` and `format` (`*`, `**`, `?`,
      relative to cwd, built-in matcher); README and usage text
- [x] CHANGELOG

**Done when:**
1. A `<form onSubmit>` containing `<Button type="submit">` and `<Input name="user">` fires
   on click and its `FormData` holds `user`; `type="reset"` resets it.
2. `<form @submit=${fn}>` and `<Button @click=${fn}>` throw an error that names `onSubmit`
   / `onClick`.
3. `${null}`, `${false}`, `${true}` and `[a, null, false]` render without error and
   without text; `${0}` renders `0`.
4. Each of the eight fields given `name`, `form`, `required`, `autocomplete` has them on
   its native control, and a native form's `FormData` includes its value.
5. `januse lint|format --exclude "frontend/lib" --exclude "**/*.min.js" frontend` skips
   those files and directories; without `--exclude` behaviour is unchanged.

**Decisions (approved 2026-11-20):**
- #1 does not reproduce at HEAD: `Button` has forwarded `type` since it was added; probed in
  all three browsers. Likely cause in the consumer app: `@submit` is not Janus syntax and
  was silently dropped. Only `@`-prefixed prop names throw (on any element; an `@` attribute
  is invalid HTML anyway); other function props on HTML elements keep being dropped, as
  `src/tests/index.js` pins.
- #2 follows React: booleans and nullish values are holes.
- #3 forwards an explicit attribute list rather than all props. Select, the pickers,
  CodeEditor and RichTextarea stay `onChange`-only (documented).
- #4 `--exclude` only, no ignore file; no glob dependency.

**Cause found for #1:** `parseTag` skipped any character outside `[a-zA-Z0-9-]` before a
prop name, so `@submit=${fn}` became a prop `submit` holding a function, which HTML
elements drop. `@` now starts a prop name, so the new check sees it.

**Validation:** `./check.sh` (unit + browser in Docker).
- Baseline: exit 0, `tsc` clean, `format --check` 344 files clean, `node --test` all pass,
  Playwright 657 passed (5.7 min, with a probe container running alongside).
- Red first: `forms.spec.js` failed on every field attribute and on `FormData` (the reset
  test passed: existing behaviour, kept as a regression pin); the `test.html` harness
  failed on the new slot and `@` cases; `januse-exclude.test.js` failed 4/4 (exclude
  values were walked as targets).
- After #1–#3: Playwright 684 passed, 3 failed, all the harness page on the `@` cases,
  which led to the `parseTag` cause above; after the fix the harness, forms and render
  specs passed 69/69.
- Final `./check.sh` exit 0: `tsc` clean, `format --check` 346 files clean, `node --test`
  154/154, Playwright 687 passed (5.6 min). `januse lint src scripts bin`: 228 files clean.

**Hardening findings:**
- Fixed: `--exclude ""` or `./` matched the project root, so `januse lint --exclude "" .`
  silently checked nothing. It is now a usage error (test added).
- `render(container, null)` now empties the container, and a component may render
  `null`. Both crashed before.
- `name=""` used to be skipped by NumberInput, RangeInput, ColorInput and FileInput; it is
  now set as an empty attribute, which `FormData` ignores just the same.
- Open, pre-existing: `parseTag` still drops other characters in front of a prop name
  silently (`:click`, `.value` become `click`, `value`).
- Open, pre-existing: `InputProps.type` and `CheckboxProps.value` are declared in the
  `.d.ts` files but ignored; Input is always `type="text"` and a checked Checkbox submits
  `on`.
- Open, pre-existing: `januse lint|format` print paths relative to the package install
  directory, so from a consumer app they start with `../`.
- Patterns become regular expressions with every literal escaped; a pathological
  `**/**/**/…` pattern could backtrack slowly on long paths. Local CLI input; accepted.

**Limitations:**
- Select, the date and time pickers, CodeEditor and RichTextarea do not take part in
  native forms (documented).
- `bin/januse.mjs` was already outside `januse format` at HEAD and still is; `bin/` and
  `scripts/` are not in the format gate.
- Playwright took 5.6 min alone, above the 5-minute per-batch budget (the 2026-11-14 runs
  took 1.2 min on unchanged specs). The gate was not split; that is the user's call.
- GitHub issues are not closed or answered; that needs the user.

### `januse format` idempotent on script/style bodies — Done (2026-11-14)

**Goal:** One `januse format` pass produces output that a second pass leaves unchanged,
including HTML with `<script>`/`<style>` bodies (found formatting gold-janus-example's
`index.html`, whose import map also lost its JSON nesting).

**Cause:** preserved bodies were stripped of only one leading and one trailing newline,
so the indentation line before the closing tag became a blank line, and an empty
`<script src>` gained one on the second pass. Every body line was also `trimStart`ed to a
single indent.

**Steps:**
- [x] Test first: an import map plus an empty `<script src>`, exact output and a second
      pass; red on both the flattening and the blank line
- [x] Preserved bodies drop whitespace-only edge lines and their common indent, keeping
      relative nesting, at the existing depth (two levels below the tag)
- [x] Reformat the repo once: 50 files, 52 blank lines removed, no other change

**Validation:** gold-janus-example's `index.html` formatted twice: second pass identical,
JSON nesting kept. Reformatting a copy of `docs` and `src` changed only blank lines (0
non-blank lines differ). `./check.sh` exit 0: `tsc` clean, `format --check` 344 files
clean, `node --test` 149/149, Playwright 657 passed. `januse lint src` clean.

**Limitations:** bodies keep the existing two-level indent below their tag. Content of
`<pre>`/`<textarea>` is still re-indented, which changes its whitespace as before.

### `januse dev --sync` works in Docker — Done (2026-11-14)

**Goal:** `--sync` replaces its target inside the `janus-check` image, so the docs-based
Playwright tests run against the current `src/janus` instead of the `docs/lib` copied from
the host when the image was built.

**Cause:** the sync moves the old target aside with `rename`. Docker's overlayfs cannot
rename a directory that comes from an image layer and fails with `EXDEV`, so every sync in
the image printed `Sync failed: EXDEV …` and left `docs/lib/.staging-<pid>` behind. (An
earlier note here said the sync never finished; the error line had been cut from the
output.)

**Steps:**
- [x] Test first: `januse-sync-exdev.test.js` makes `renameSync` of the target throw
      `EXDEV`; red with the same message as in the image
- [x] On `EXDEV`, remove the old target instead of moving it aside, then rename the staged
      copy into place

**Done when:** in the image, `januse dev --sync "src/janus:docs/lib/janus"` prints
`Synced` and `docs/lib/janus` matches `src/janus`.

**Validation:** the new test passes on the host. In `janus-check` with the fixed scripts
mounted: the first run takes the `EXDEV` path and syncs, a second run (target now in the
container layer) syncs by rename; both leave `docs/lib` matching `src`. `./check.sh` exit 0:
`tsc` clean, `format --check` 344 files clean, `node --test` 148/148, Playwright 657
passed. `januse lint src` clean. Outside the gate, `scripts/` already had 7 files the
formatter would change (including `createDev.mjs` at HEAD) and 2 lint findings; unchanged.

**Limitations:** on the `EXDEV` path the target is briefly missing between the removal and
the rename, so a request in that moment can 404. Only the first sync in a fresh container
takes that path.

### Fields are border-box — Done (2026-11-14)

**Goal:** A width given to a field includes its padding and border, so `width: 100%` no
longer overflows its container (reported from gold-janus-example: the chat Textarea
overflowed its Panel), without changing how built-in components look.

**Steps:**
- [x] Test first: `field-sizing.spec.js` (Input and Textarea at 240px and 100%); red in all
      three browsers, 22px too wide
- [x] `theme.field` sets `box-sizing: border-box`
- [x] Components that size their own field add its padding and border back (approved
      2026-11-14): Select, DatePicker, DateTimePicker, WeekPicker, MonthPicker,
      DateRangePicker, the calendar year input, CodeEditor, RichTextarea, Textarea
- [x] README and CHANGELOG

**Done when:**
1. An Input or Textarea given a width is exactly that wide.
2. Every element on every docs page keeps its size.

**Decisions:** Keep current sizes by adding padding and border to each component's own
min size (`calc(11rem + 22px)`), rather than accepting smaller components or opting them
out of border-box. Native `<select>` and `<input type="color">` are already border-box in
browsers, so the calendar month select, the TimePicker period select and ColorInput need
nothing.

**Validation:**
- Size of every element on all 24 docs pages, before (HEAD) and after, in Chromium,
  Firefox and WebKit, with `docs/lib` synced by `docs/sync-lib.sh`: Chromium 0 changes;
  Firefox and WebKit only sub-pixel differences on animated icons and spinners. Two
  baseline runs matched exactly. Before the compensation the same comparison showed Select
  16px narrower, date pickers 17–22px narrower and Textarea 14px shorter.
- Calendar year input (popup open) 86px before and after in all three browsers; empty
  Textarea, CodeEditor, RichTextarea, Select and pickers identical before and after.
- `./check.sh` exit 0: `tsc` clean, `format --check` 343 files clean, `node --test`
  147/147, Playwright 657 passed. `januse lint src`: 214 files clean.

**Limitations:** Fields keep their 2px margin, so `width: 100%` sits 2px past the
container's content edge on the right; `calc(100% - 4px)` fits exactly.

### HMR reload waits for the server; register rejects name clashes — Done (2026-11-14)

**Goal:** Fix two problems from the 2026-11-14 gold-janus review: after the dev server
restarts, the page reloads only once it answers again (9.1); `Component.register` throws on
a name already taken by another class and accepts an explicit name, so minified class
names still work (9.3).

**Steps:**
- [x] Tests first: HMR client in `node:test` (vm with fake socket, fetch and timers);
      register behaviour in a Playwright spec
- [x] HMR client polls the page with backoff after the socket closes, then reloads
- [x] `Component.register(Class, name?)`: throws on a clash outside an HMR update; `name` overrides `Class.name`
- [x] README and `index.d.ts` updated
- [x] `./januse` added to `exports.manifest.json` (approved 2026-11-14), so
      `sync-ui-exports.mjs` keeps it and the package test passes; entries without
      `types` are allowed

**Done when:**
1. After the HMR socket closes, the page does not reload while fetching it fails, and
   reloads once a fetch succeeds.
2. Registering a different class under a taken name throws, naming the element, unless an
   HMR update is being applied (then it hot-swaps as before), including on pages the dev
   server serves.
3. Registering the same class twice is still a no-op.
4. `Component.register(Minified, "ExplicitWidget")` defines `janus-explicit-widget` and
   `<ExplicitWidget />` renders it.

**Decisions:**
- Poll with `fetch(location.href)`, backoff 250 ms doubling to 5 s; no attempt limit.
- Name clash is an `Error`, not a console warning, so it cannot go unnoticed.
- The HMR client counts in-flight updates in `globalThis.__JANUSE_HMR_UPDATING__`; only
  registrations during an update hot-swap. `__JANUSE_HMR__` alone is set on every dev page,
  so keying on it would hide clashes during development.

**Validation:** `./check.sh` (unit + browser in Docker).
- `./check.sh`: exit 1. `tsc` clean, `format --check` 342 files clean, `node --test` 147
  tests, 146 pass; the one failure is the pre-existing manifest test below. The gate
  stops there, so its Playwright step did not run.
- Browser tier run separately in the same image (`docker run … janus-check npx playwright
  test`): 645 existing tests pass, so no page in this repo registers two classes under one
  name. The new `register.spec.js` failed in all three browsers on whitespace only (the
  formatter had spread the test templates over several lines); after trimming
  `textContent` it passes 9/9 (3 tests × 3 browsers).
- `januse-hmr-reconnect.test.js`: 3 pass; red before the implementation.
- `januse lint`: 213 files clean.

**Hardening findings:**
- An app that imports the same component from two different URLs (say an import map and a
  direct path) used to get the first class silently; it now throws at startup. Intended,
  but it can surface in apps that worked before.
- The reload poll has no attempt limit: a tab left open on a stopped dev server fetches
  every 5 s until closed. Dev-only; accepted.

**Gate fix (same phase, approved 2026-11-14):** `./januse` was hand-added to
`package.json` `exports` but missing from `exports.manifest.json`, from which
`sync-ui-exports.mjs` generates `exports`; a sync would have dropped it. It is now in the
manifest; the sync script and `package.test.js` accept entries without `types`, and the
expected export count is 95. Running the sync leaves `package.json` byte-for-byte
unchanged.

**Final validation:** `./check.sh` exit 0: `tsc` clean, `format --check` 342 files clean,
`node --test` 147/147, Playwright 651 passed (1.2 min).

### januse dev uses cwd as document root — Done (2026-11-08)

**Goal:** `januse dev` serves `process.cwd()` (and resolves `--watch` /
`--sync` against it) so the CLI works for this repo’s docs and for apps that
depend on janus-elements.

**Decisions:** Keep `packageRoot` as the install path; add `projectRoot()` =
cwd. Lint/format already collected files from cwd; only `dev` was package-rooted.

**Validation:** `node --test src/tests/januse-dev-root.test.js` — 2 pass
(cwd temp dir marker + package `docs/`). Full `./check.sh` not re-run here
(user taking over).

### Playwright webServer in CI — Done (2026-11-03)

**Goal:** GitHub Actions can start the docs server. Playwright must not
call a bare `januse` bin; `npm ci` does not put the package's own bin on
`PATH`, so the shell exits 127.

**Validation:** `node --test src/tests/package.test.js` passed (5). With a
`PATH` that has no `januse`, bare `januse` exits 127 and
`node bin/januse.mjs dev …` serves `http://127.0.0.1:8000/docs/`.
`./check.sh` was not re-run here.

### Publish januse as npm bin — Done (2026-11-03)

**Goal:** Ship `januse` on the package `bin` field with `bin/` and
`scripts/januse/` in `files`; relative CLI paths use cwd.

**Validation:** `npm pack --dry-run` lists `bin/januse.mjs`; package tests.
