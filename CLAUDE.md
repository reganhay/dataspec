# DataSpec — project handover

DataSpec is a small installable web app (PWA) for building **data structure files** — machine-readable
descriptions of a dataset that Claude (or a script) can use to generate realistic **fake** data.

- Live: https://dataspec.reganhay.com
- Repo: https://github.com/reganhay/dataspec (branch `main`)
- Owner: Regan (reganhay). Main use is on a Samsung DeX setup, where it's installed as a standalone app.

## Why it exists

Regan builds data projects (e.g. survey analysis in Python/Jupyter) that later run on real data on a
council device. Real data must never be pasted into personal devices or AI tools. DataSpec lets him
describe the *shape* of a dataset (header + invented examples + rules) so fake data can be generated for
building and testing, then the finished code runs on real data elsewhere.

**Core principle: the app must never encourage entering real data.** Examples are typed by hand,
multi-cell pastes into the example grid are blocked, and personal-data columns are flagged. Keep it that way.

**Omitted columns** are columns the real file has but the project doesn't use. They still get invented
examples and still appear in the fake data, so the project code that drops them gets tested on fake data
before it meets the real file. "Omit" only marks a column; it never hides it from step 3 or the export.

## Look and feel

Styled as a printed official form, "Form DS1" (Dec 2026 · PR #5), so any teacher can use it: a paper sheet
on a warm grey background with a thin oxblood band down the left, serif (Georgia) headings, a reference box
top right (DS1, spec version, "Invented only", "This browser"), numbered parts ("Part 1" black label + title
in a ruled box) and numbered questions (1.1, 1.2…), cream fill-in boxes with thin black borders, ruled tables,
a "Do not enter real data" box in oxblood, a red "NOT USED" stamp on omitted rows, and a double-ruled footer.
Colours: ink #1b1b1b, paper #fffefa, desk #e7e3da, accent oxblood #8c1d18 (used sparingly). No gradients,
emoji, rounded cards or bright accents. Examples are generic (school library loans), not tied to Regan's own
projects. UI text: short plain sentences, words not symbols (no ⚠ or ✕), buttons say what they do.
**If spec_version changes, also update the "Spec version" row in the DS1 box** (it is hard-coded in the HTML).

## User flow (5 steps in `public/index.html`)

1. **About the dataset** – name, what one row represents, realism/relationship rules, row count, locale.
2. **Column headings** – read live as you paste or type (150 ms debounce, no button). Detects the
   delimiter (tab/comma/semicolon/pipe), shows numbered column chips, flags blank/duplicate names
   (renamed `column_N` / `name_2`). Chips start highlighted; clicking one marks that column omitted (greyed,
   struck through, `omitted` Set of names). Omitted columns stay in step 3 (struck-through name, still
   need examples) and step 4 (marked "(omitted)"), keep normal personal-data flagging, and are exported
   with their examples plus `omit: true`.
3. **Example values** – always visible on the same page; grid of one row per column × N examples
   (default 3, add/remove). Rows update live from step 2. Typed examples follow their column by name,
   then by position (so fixing a typo in a name keeps them); removed columns are kept in `exStash` for
   the current spec so pasting them back restores their examples. If step 4 exists, a header change
   shows "The headings have changed. Select Check columns to update Part 4." (the "Check columns"
   button, `#btnAnalyse`, runs the analysis).
4. **Check each column** – inferred type, meaning, rules, null %, unique, personal data. Manual edits to
   type/rules/unique/personal are remembered (`*Edited` flags) and survive re-analysing.
5. **Output** – JSON or Markdown preview, Download (`<slug>.dataspec.json|md`), Copy, Save to app.

Toolbar under the form header: "Start a new form" (`#btnNew`), "Import a spec file" (`#btnImport`, re-opens a `.dataspec.json`).
Saved specs (localStorage key `dataspec.saved.v1`) are in a collapsible "Your saved specs" panel above step 1,
with Open and Delete (Delete asks to confirm). Footer states that nothing leaves the browser.

## Files

```
public/
  index.html            Whole app: HTML + CSS + JS in one file, no build step, no dependencies
  sw.js                 Service worker – network-first, cache fallback for offline. CACHE name = version
  manifest.webmanifest  PWA manifest (standalone, ink theme colour, icons)
  icon-192.png / icon-512.png   Maskable icons (generated with Pillow – simple grid motif)
wrangler.jsonc          Cloudflare Worker config: static assets from ./public + custom domain
README.md               Short public readme
CLAUDE.md               This file
```

### Key JS pieces (index.html)

- State: `headers[]`, `exRows[row][col]`, `exStash{name: values[]}`, `omitted` (Set of names), `cols[]` (per-column spec), `currentId`, `view` ('json'|'md').
- Parsing: `detectDelim()`, `splitLine()` (handles quoted CSV fields).
- Inference: `inferType(name, values)` uses header-name keywords + regex (`RX`) over all examples.
  Types: integer, decimal, percentage, currency, boolean, date, datetime, time, email, phone, postcode,
  url, id, first_name, last_name, full_name, category, text.
- `suggestRules()` – range from numeric examples, date format, allowed values for categories,
  `pattern ??###` for IDs (bothify style: `?` letter, `#` digit). `isPII()` flags personal data.
- `buildSpec()` → JSON spec; `toMarkdown()` → Markdown version; `parseRules()` turns the free-text rules
  box into `min/max`, `format`, `pattern`, `allowed_values` or `notes`.
- Saving: `snapshot()` / `restore()` (restore also upgrades old saves that stored raw `ex` text).

## Spec format (spec_version "1.1")

```jsonc
{
  "spec_version": "1.1",
  "dataset": { "name", "description", "row_meaning", "realism_rules", "created" },
  "file_format": { "type": "csv", "delimiter": ",", "header_row": true, "encoding": "utf-8", "column_order": [] },
  "columns": [{
    "name", "type", "description",
    "omit",            // 1.1: true = in the real file but not used by the project; "omit_note" added
    "example_values": [],
    // optional, from rules: "min", "max", "format", "pattern", "pattern_key", "allowed_values", "notes"
    "nullable", "null_percent", "unique", "personal_data", "faker_hint"
  }],
  "generation": { "default_rows", "locale", "seed": 42, "personal_data_columns": [],
                  "omitted_columns": [],   // 1.1
                  "instructions_for_ai": [] }
}
```

Version history: 1.0 original. 1.1 (Dec 2026) adds `omit` / `omit_note` per column and
`generation.omitted_columns`. Omitted columns are generated like any other column from their examples
(the real file has them, so project code that drops them gets tested). Import treats 1.0 specs as having nothing omitted.

If you change the format: bump `spec_version`, keep Import able to read older versions.

## Deployment

- Cloudflare **Workers Builds** watches `main`. Every push runs `npx wrangler deploy` (no build command).
- `wrangler.jsonc` claims `dataspec.reganhay.com` as a custom domain on each deploy (zone `reganhay.com`
  is on the same Cloudflare account). Worker name must stay `dataspec` to match the dashboard project.
- **After changing anything in `public/`, bump `CACHE` in `public/sw.js`** (currently `dataspec-v6`) so
  installed copies pick up the new version. Installed copies update after the app is opened and reloaded once.
- **Workflow:** make changes on a branch, open a PR (pull request), and merge only after Regan approves.
  Merging to `main` deploys live. Check the `Workers Builds: dataspec` check on the merge commit.
- **Known quirk:** Cloudflare's preview build for non-`main` branches fails (first seen on PR #1). The cause is
  unknown because the logs are only in the Cloudflare dashboard, and the config passes
  `wrangler versions upload --dry-run`. It doesn't block anything: `main` builds succeed. Ignore it on PRs
  unless Regan wants branch previews fixed.
- Claude Code cloud sessions can't reach `dataspec.reganhay.com` (proxy blocks it), so verify the deploy
  through the `main` build check rather than by fetching the site.
- Known history: the Cloudflare ↔ GitHub account link broke once ("This project is disconnected from your
  Git account"). Fix was reconnecting GitHub in Cloudflare, then pushing a **new** commit — builds only fire
  for pushes made after the connection is restored. Fallback if it breaks again: GitHub Actions with
  `cloudflare/wrangler-action` and repo secrets `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`
  (then disable Cloudflare's own builds to avoid double deploys).
- Optional tidy-up: set `"workers_dev": false` and `"preview_urls": false` in `wrangler.jsonc` to serve
  only from the custom domain.

## Constraints to respect

- Must work offline and as an installed PWA on Chrome / Samsung Internet (DeX, Android).
- Single static app, no backend, no build tooling unless there's a real need. No external CDNs
  (offline + privacy).
- Data stays in the browser (localStorage). Never add analytics or send spec contents anywhere.
- GitHub is blocked on Regan's school network – development happens at home / on mobile data or via
  Claude Code cloud sessions.
- UK English in the UI; default locale `en_GB`.

## Testing

No test suite yet. Current approach: serve `public/` (`python3 -m http.server`) and drive it with
Playwright – paste a header, fill example cells, analyse, edit a rule, re-analyse, save/restore, import,
check no console errors. Worth turning into a proper `tests/` script.

Cases worth keeping in that script (all checked by hand-written Playwright runs in Dec 2026):
- Step 3 visible with an empty-state note before any header; rows appear as a header is pasted or typed
  character by character.
- Renaming a column keeps its examples (positional match); reordering keeps them (name match); clearing
  the header then pasting it back restores examples.
- After analysing, changing the header shows "The headings have changed. Select Check columns to update Part 4." (the "Check columns"
   button, `#btnAnalyse`, runs the analysis).
- All chips start selected (`aria-pressed="true"`); toggling a chip keeps its row and examples in step 3,
  sets `omit` in the export, lists it in `generation.omitted_columns`; un-omitting after analysing updates
  step 4 and the output without re-analysing.
- Save → New → restore keeps omitted columns; importing a 1.1 spec keeps them; a 1.0 spec imports with
  nothing omitted.

## Change log

- Dec 2026 · PR #1: step 3 always visible on the setup page and driven live by the header box ("Use this
  header" button removed).
- Dec 2026 · PR #2: header chips toggle columns as omitted; spec_version 1.1.
- Dec 2026 · PR #3: omitted columns stay in step 3 with examples and are generated from them (not placeholders).
- Dec 2026 · PR #5: restyled as an official-looking form (Form DS1) for any teacher; generic library-loans examples;
  example buttons now hidden until a header is pasted. No spec format change.

## Ideas / roadmap (not committed to – check with Regan)

- **Generate fake data in the app** (preview 10 rows + CSV download) from the spec, seeded.
- Export a ready-to-run Python generator script (Faker + pandas) alongside the spec.
- Per-column distribution hints (e.g. "mostly 3–4", weighted categories) and cross-column rules
  (year group ↔ date of birth) captured as structured fields, not just free text.
- Multi-table specs with foreign keys (e.g. pupils ↔ responses).
- Scottish-education presets: year groups S1–S6, SCN-style IDs, SIMD deciles, SHANARRI indicators.
- Export/import all saved specs as one backup file (localStorage is per device/browser).
- Optional dark theme (the app was dark before PR #5); keyboard shortcuts for the example grid.
- Automated Playwright tests + GitHub Action to run them before deploy.
