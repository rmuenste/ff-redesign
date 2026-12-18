---
name: add-benchmark
description: Add a new benchmark page, or a new code's results to an existing benchmark page, on the FeatFloWer redesign website (this repository). Use when asked to publish a benchmark, a DNS-validation case, or a second/third code (FEAT3, waLBerla, Lethe, ...) on the site, or to migrate a legacy featflow.de benchmark. Covers the files a benchmark consists of, the converter, the registry and wiring, the tests to extend, visitor-language rules, and the branch/PR workflow.
---

# Adding a benchmark to the FeatFloWer website

`docs/benchmark-template.md` is the authoritative specification. Read it in full before
starting; this skill is the working order and the rules around it. If the two disagree,
the template wins: follow it and fix this file in the same branch.

Also read before writing code:
- `docs/project_state.md`: what exists, the latest decisions per page, and the *Next* list.
- `docs/design-system.md`: *Benchmark Page Components*, *Content Rules*, *Comparison Model* (under *Application Patterns*).
- The reference implementation that matches the job:
  - classical benchmark (DFG/CFD-benchmarking tradition): `src/pages/FlowAroundCylinderPage.tsx`, `src/data/fac3.tsx`
  - DNS-validation page: Hindered Settling (`scripts/convert-hindered-settling-data.mjs` is the converter template)
  - full end-to-end addition: `git show --stat e142bd8` (Jeffery Orbit)
  - a further code on an existing page: `scripts/convert-sedimentation-feat3-data.mjs`

## 0. Decide what is being added

| Job | Shape |
|---|---|
| New benchmark | registry entry + page + data module + converter + assets + tests (sections 2-7 below) |
| New code on an existing benchmark | companion converter only: `scripts/convert-<id>-<code>-data.mjs` reading `scripts/source-data/<id>/<code>/` (section 4 below) |
| New study on an existing benchmark (a sensitivity, a control run) | companion converter `scripts/convert-<id>-<topic>.mjs` + a result tab |

Before building, confirm with the user what goes public. Site rule (owner): **clean results
only**. A result is ready when it forms a coherent, settled story; open investigations,
defect hunts and provisional numbers stay off the site. When in doubt, ask.

## 0a. Place it in the catalogue

The catalogue (`/benchmarks`, `src/BenchmarksIndex.jsx`) filters on three fields of the
registry entry in `src/data/benchmarks.ts` (`BenchmarkMeta` in `src/data/types.ts`). Settle
them with the user before building; they also drive the hero chips.

| Field | Meaning | Values today | Adding a new value |
|---|---|---|---|
| `suite` | the programme the benchmark comes from | `Core benchmarks` (established community benchmarks: RB3, RB2, FAC3, SED, FSI), `DNS validation` (the DNS campaign: DKT, HS, NV, OBK, JEF) | Free string; the filter list is derived from the entries (`benchmarkSuites`), so a new suite appears by using it. But `src/data/benchmarks.test.ts` pins the exact list, and the hero rules (template section 1) define naming only for these two suites: a new suite needs a decision on whether its pages are named by tag or by short title, recorded in the template. Ask the owner. |
| `model` | the physics | `Two-Phase`, `Newtonian`, `Particulate`, `Fluid-Structure` | Free string, derived the same way (`benchmarkModels`); reuse an existing value unless the physics really differs. |
| `dimension` | the space the simulation runs in | `2D`, `3D` | Typed `"2D" \| "3D"`; the filter options are hard-coded in `BenchmarksIndex.jsx`. Anything else is a code change. |

The other fields (`tag`, `shortTitle`, `reynolds`, `levels`, `summary`, `thumb`,
`comparisonAxis`, `tabs`) are in template section 3. `tabs` must equal the page's own tab
row (`src/pages/hero.test.ts`).

## 1. Work on a branch of its own

- Never work on `master`, and never on another feature's branch (its PR would carry your
  changes). Start from the current remote master in a separate worktree:
  ```bash
  git fetch origin
  git worktree add -b feat/<id>-<topic> ../ff-redesign-<topic> origin/master
  cd ../ff-redesign-<topic> && npm ci
  ```
- Branch names: `feat/<...>` for content, `chore/<...>` for sweeps, `fix/<...>` for repairs.

## 2. Source data

- Curated inputs go to `scripts/source-data/<id>/` (or `<id>/<code>/` for a further code):
  plain text/CSV series plus a run table (`<code>_runs.csv`) with one row per published run
  (case, level, steps, dt, end time, the headline numbers the converter re-checks).
- The inputs are exported from the simulation trees by a script that lives with the
  simulations (FeatFloWer: `tools/tencate_export_series.py` and siblings in the FeatFloWer
  repo; FEAT3: `export_ffredesign.py` in its run tree). Write such an exporter for a new
  code instead of copying files by hand, and record its path in the PR description.
- Never edit derived numbers into source by hand; the converter derives them.

## 3. Converter (`scripts/convert-<id>-data.mjs`)

Follow template section 5. Essentials:
1. Validate the input and fail loudly (sizes, non-numeric values, every series against its
   run-table row).
2. `resetGeneratedOutputs(outDir, ownedPaths, { benchmarkId })` from
   `scripts/lib/output-dir.mjs`, declaring only the paths it writes; `media/gallery/` is
   never a converter's to delete.
3. Write Plotly trace JSON under `public/benchmark-assets/<id>/plots/<metric>/`, downloads
   under `downloads/`, and the zip with `scripts/lib/zip.mjs` (deflated for text bundles).
4. `writeManifest(outDir, benchmarkId, entries, preserved)`: one entry per file.
5. Derived numbers to `src/data/generated/<id>.json`.
6. DNS pages: append the benchmark's rows to `scripts/source-data/dns/dns_validation_datasheet.csv`
   (append, never replace) and ship the datasheet as a download only. No page renders its rows.

Run by hand (`node scripts/convert-<id>-data.mjs`); the build does not run converters.
Commit what it generates. Re-run any converter whose shared output (manifest, datasheet
copy) you touched, and check the diff is only what you intended.

## 4. A further code on an existing page (companion converter)

- Owns its files by name: `plots/<metric>/<code>-*.json`, `downloads/<code>/`, and
  `src/data/generated/<id>-<code>.json`. Download names must be unique across the benchmark
  (`feat3_velE1_L2.txt`, not a second `velE1_L2.txt`): the reference-data index keys on names.
- Merges into the same manifest; core and companion converters must give an identical
  manifest in any run order. Prove it: run them in both orders and diff.
- On the page the code is one more series group, legend entries `<Code> <level>`.
  Encoding: where colour is free, the code gets its own colour and marker; where colour
  already carries level or case (Particle Sedimentation), the code is the line style and
  there are no markers. Solid and dashed are taken there (FeatFloWer, FEAT3): a further code
  needs a new line style, which is a design decision for the owner. Ask before choosing.
- A code whose resolution levels differ from the page's level labels gets its own labels
  (cells per diameter, D/h); do not file it under a level it does not match.

## 5. Page and data module

- Tabs, in this order: Introduction · Definition · results tab(s) · further study tabs ·
  Reference Data (· Conclusion and Bibliography last, classical pages only). Introduction,
  Definition and Reference Data are fixed in label and id (`introduction`, `definition`,
  `reference-data`). The results tab is often called Results, but may carry a specific
  label (FSI: FSI Tests / CFD Tests / CSM Tests; NV: Baseline / Concentration Series;
  OBK: Ratio Ladder; JEF: The Orbit). **No Validation tab.**
- Give each distinct aspect of the result its own tab (a study, a sensitivity, a control
  run) rather than one long Results page. Besides readability this keeps loading light: a
  page renders only the active tab (`{tab === "..." && <XTab />}`), a `ComparisonPanel`
  fetches its plot JSON when it mounts, and Plotly itself is loaded lazily on the first
  plot. Keep that pattern; do not render hidden tabs or prefetch plot files.
- But keep the tab row short: at most six tabs (owner decision, 2026-12-18; the most any
  page has today: FSI, NV, OBK, JEF), labels of one or two words. The row never wraps; on
  a phone it scrolls sideways, which works well (checked by the owner on a phone), so
  leave that behaviour as it is. When a further aspect would make a seventh tab, put it inside an existing
  tab instead: a selector above one `ComparisonPanel` (the sedimentation case selector),
  the panel's own metric selector, or a divider-headed section (FAC3's case blocks).
  More than six needs the owner's decision.
- Hero: copy from a page of the same suite; breadcrumb, chips and the one green title part
  follow template section 1 (`src/pages/hero.test.ts` checks them).
- Plots only through `<ComparisonPanel specs={...} />` fed by `PlotSpec`s; asset URLs only
  through `benchmarkAssetPath(id, path)`. No static result images.
- Tables in `DataTable` with typed rows; numeric columns right-aligned.
- Results end with the finding in one sentence.
- Layout only with the `styles.css` classes (`split`, `kpi-grid`, `stack`); no fixed
  multi-column inline grids (`src/responsive.test.ts`).

### Visitor language (enforced)

Write for a visitor: what was measured and how far it sits from its reference. No
procedure narrative, no campaign bookkeeping, no datasheet rows. Banned on pages, captions,
chips, table headers and download descriptions: certified, twin, bitwise, gate(d), pin(ned),
binary, commit, rundir, job ids, datasheet case ids, protocol, verdict, PASS/RECORDED labels,
owner, review, superseded, staged, cluster or machine names, campaign. Full list and the
exceptions in template section 1. DNS pages: add the page to `PAGES` in
`src/pages/visitor-language.test.ts`.

Sources: the experiment (or the analytic solution) is the reference a page measures
against. Ten Cate's lattice-Boltzmann runs are not a reference (calibrated hydrodynamic
radius, single resolution): no LBM numbers in tables. Never quote literature numbers from
memory: take them from the source file or paper in the repo.

## 6. Wiring and tests

Do template section 6 (registry `src/data/benchmarks.ts`, `src/App.tsx` route + `routeLabels`,
`src/data/reference-data.tsx`, optional gallery, `docs/project_state.md` section, regenerate
`src/data/generated/reference-index.json` with `node scripts/build-reference-index.mjs`) and
section 7 (extend `benchmarks.test.ts`, `reference-data.test.ts`, `hero.test.ts`,
`assets.test.ts`, gallery tests if there is a still; add `src/data/<id>.test.ts` pinning every
derived number against the source's own printed values).

Then, all three must pass before committing:
```bash
npm run test
npm run build
npm run test:e2e     # after the build; 390 px and 768 px, every tab of every page
```
Look at the page yourself in `npm run preview` (both themes, phone width) before the PR.

## 7. Commit, push, PR

- Commit messages: `<page>: <what changed>` (e.g. `sedimentation: add FEAT3 alongside FeatFloWer
  at three mesh levels`), with the attribution lines the session requires.
- Pushing a feature branch and opening its PR are owner-authorized for this repository.
  **Never push or merge `master`**; the owner merges. Pushes and `gh` need the owner's SSH
  agent: if they fail with "Permission denied (publickey)", ask the owner to load the key.
- Write the PR body to an untracked `PR_<TOPIC>.md` at the repo root (these stay untracked),
  then `gh pr create --base master --title ... --body-file PR_<TOPIC>.md`. Sections, as in
  earlier PRs: Summary (headline numbers), What is added (files), Reviewer notes, Test plan.
- `gh pr edit` fails on this repository (Projects-classic GraphQL) while looking as if it
  worked. Change title or body with the REST endpoint and verify:
  ```bash
  python3 -c "import json;print(json.dumps({'title':open('T').read().strip(),'body':open('PR_<TOPIC>.md').read()}))" > /tmp/patch.json
  gh api -X PATCH repos/rmuenste/ff-redesign/pulls/<N> --input /tmp/patch.json -q .title
  ```
- CI runs the unit tests, the build and the mobile-layout e2e on every PR (`.github/workflows/ci.yml`);
  merging to master deploys to GitHub Pages (`pages.yml`). Playwright jobs are pinned to
  `ubuntu-24.04`; leave that pin until Playwright is upgraded.

## Done means

- The page (or the new series) renders the converter's output, nothing hand-copied.
- `npm run test`, `npm run build`, `npm run test:e2e` pass locally and in CI.
- `docs/project_state.md` has a dated section saying what was added and any decision taken.
- The PR is open from a feature branch, with numbers in its summary that match the page.
