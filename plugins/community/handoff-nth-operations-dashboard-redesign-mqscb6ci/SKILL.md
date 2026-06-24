# Handoff: NTH Operations Dashboard redesign

## Overview
A redesign of the **NIM Test Hub (NTH) web console** — the operator dashboard served at
`/` → `/static/nss.html`. It covers the full single-page app: Overview, Runs, Schedules,
Ad-hoc, Analysis, Trend, Chat, Agent status, Agent memory, Monitor, Runners, Studio, Settings.

The redesign ships **two switchable visual skins** that share one DOM:
- **SaaS** — rounded cards (8–12px), soft shadows, brand-green accents, card-based dashboard.
- **Editorial** — square corners (2px), hairline rules, no shadows, serif display + mono labels,
  numbered mastheads, ledger-style rows. A "print / report" aesthetic.

The skin is driven by `data-skin="saas" | "editorial"` on `<html>`, persisted to
`localStorage['nth-skin']`, toggled from a control in the app header.

## About the design files
`nth-dashboard-proposal.html` in this bundle is a **design reference created in HTML** — a
prototype showing the intended look and behavior. It is **not** production code to ship as-is.
The task is to **recreate this design inside the existing NTH codebase**, which is a
**FastAPI-served static app using Alpine.js + hand-written CSS** (`src/nim_test_hub/static/nss.html`,
`nss.css`, `nss.js`). Keep that stack and its existing API-wired Alpine logic; port the **visual
layer and a few new interaction patterns** onto it. See `MIGRATION.md` for the per-view mapping
from prototype markup to the existing Alpine views.

The prototype uses **ECharts** (CDN) for charts and **Material Symbols Outlined** for icons — both
already match the visual language; if the live app doesn't yet bundle ECharts, that is a new
dependency to add (or substitute the charting lib already in use).

## Fidelity
**High-fidelity.** Final colors, typography, spacing, corners, shadows, and interactions are all
specified. Recreate pixel-faithfully using the codebase's existing patterns. Exact token values are
in the **Design Tokens** section and in the prototype's `:root` / `:root[data-skin="editorial"]`
blocks.

## The two-skin system (read first)
Everything keys off CSS custom properties. Base `:root` = **SaaS**. A
`:root[data-skin="editorial"]` block overrides the same variables, and a set of
`:root[data-skin="editorial"] .selector { … }` rules change shape/structure (square corners,
hairline ledgers, serif/mono type, flattened fills). To port: define both token sets once, gate the
structural overrides on the attribute, and the whole app re-skins for free. Charts re-theme via a
`THEME` JS object keyed by skin (`THEME.saas` / `THEME.editorial`), re-rendered on toggle.

## Screens / Views

> Shared chrome on every view: a left **product nav** (236px, brand lockup + grouped nav items
> Project / Testing / Insights / Agents / Operate / System + footer account), and a top **app
> header** (page title + crumb on the left; on the right: Date-range control, SaaS/Editorial skin
> toggle, "Trigger run" primary button, refresh icon). The date-range control is only shown on
> **temporal** views (Overview, Trend, Runs, Monitor) and hidden — but space reserved — elsewhere.
> In Editorial, every view gets a numbered masthead (`01 / OVR`, `02 / RUNS`, …): a small mono
> section number in a 64px gutter, a serif H1, and a one-line description.

1. **Overview** — fleet health. SaaS: left filter rail (cluster scope segmented control, project
   search, Export CSV, stacked KPI cards incl. a "Pass rate" lead card with a sparkline) + content
   (greeting banner, Weekly Throughput ECharts area/line/bar chart with Runs/GPU-hrs toggle, two
   donut charts Outcome Mix + GPU Fleet Mix, 30-day calendar heatmap). Editorial: filter rail and
   greeting banner are hidden; replaced by the numbered masthead + an edge-to-edge hairline
   "pulse grid" of 4 tiles, then the same charts full-width.
2. **Runs** — execution history. Metric strip (Runs 7d / Pass rate / Median duration / Running now)
   + toolbar (search, status filter chips, cluster select, Export CSV) + a table (Model/Project,
   Trigger, Status pill, Result bar pass/fail/err, Cluster tag, Duration, Started, row actions).
   Clicking a row opens a **right slide-over** with run detail (stat grid, cluster/trigger/started,
   pipeline progress bars).
3. **Schedules** — recurring plans. Metric strip + toolbar (search, state chips, sort, **New
   schedule**) + a **ledger list** of rows (name/project, cadence + cron, next run, owner avatar,
   last-result bar, enable toggle, edit + more actions). **New schedule** and the per-row **edit**
   open a **right slide-over form** (name, owner, enabled, frequency, local time, weekly day [enabled
   only when Weekly], NSS ref, scope, suite, runner tags, agent run policy checkboxes, Cancel/Save).
4. **Ad-hoc** — trigger a one-off run. Two columns: a form (creator, NSS ref, pipeline scope, test
   suite, runner tags, advanced NSS vars in a `<details>`, agent run-policy checkboxes,
   Trigger/Reset) + a side stack (live JSON **payload preview** that updates on input, a tip card,
   and a "created task" card revealed after submit).
5. **Analysis** — pytest triage. Left rail = selectable run list (model, project, status, age);
   right = detail (verdict word + score /10, Passed/Failed/Errored/Tool-calls stats, triage summary,
   quality-dimension bars, and an analysis chat thread + composer). Selecting a run swaps the detail.
6. **Trend** — three tabs. **Charts**: pass-rate ECharts (bars = pipelines, line = pass-rate on a
   secondary axis) + Tests-and-Frequency table + Resource-Usage table. **Workbench**: 3 context cards
   + a JSON dump. **Insights (A2UI)**: prompt textarea + preset chips + a generated insight surface.
7. **Chat** — agent dialog. Left = conversation list; right = chat panel (header with agent badge +
   skill chips, scrolling thread of user/assistant bubbles, quick-action chips, composer). Sending
   appends a user bubble + a mocked assistant reply.
8. **Agent status** — bridge health metric strip + a Call-Latency ECharts panel (P50 area line +
   P95 dashed line, with a 4-up summary) + a Recent-Calls table.
9. **Agent memory** — claude-mem worker. Metric strip + Worker Health + Processing Posture KV cards +
   project pills + two expandable record ledgers (Session Summaries, Observations).
10. **Monitor** — live ops. Metric strip + three panels: Active Runs (status pills), Pipeline Status
    breakdown, Top SKUs capacity (utilization bars).
11. **Runners** — GPU fleet. Metric strip + toolbar + inventory table (SKU, family **tag**, runner
    tag, total/online/idle/busy, utilization bar, row actions).
12. **Studio** — external workflow (EXT). Metric strip + Operator Actions (action rows) + Pinned
    Facts (accent cards) + a horizontal Workflow node strip (Trigger → Expand → Execute → Triage →
    Report).
13. **Settings** — defaults form (pipeline ref, timeout, default runner tags, GitLab PAT, clear-PAT,
    Save/Reload, PAT-configured status) + Projects list.

## Interactions & behavior
- **View switching**: nav items carry `data-view`; one view container (`#view-<name>`) is visible at
  a time (`hidden` on the rest). Title/crumb update; chart-bearing views lazily build/resize their
  charts on first show (charts can't size inside a hidden/0-width container — build on show and
  resize via `setTimeout`, not `requestAnimationFrame`).
- **Skin toggle**: sets `data-skin`, persists to localStorage, re-renders all charts via the `THEME`
  map.
- **Slide-overs** (Runs detail, Schedule editor): fixed full-height right panel + dimmed backdrop;
  open on row/edit/new click, close on backdrop click, close button, or `Escape`. Schedule editor
  title + primary-button label switch between "Schedule run"/"Edit schedule"+"Save schedule"; fields
  pre-fill on edit; save writes to the list (new = prepend, edit = in-place) and re-renders.
- **Forms**: Ad-hoc payload preview re-serializes on every input. Weekly-day select enables only when
  frequency = Weekly.
- **Animation**: restrained, 120–200ms, ease `cubic-bezier(0.22,1,0.36,1)`. Charts use **no** grow
  animation (set `animation:false`) to avoid blank frames. Status "running" pill has a pulsing dot.
- **Responsive**: < 1080px the left nav collapses to a single-row horizontal scroller (not a tall
  wrap); multi-column grids collapse to one column.

## State management
Prototype state is local/in-memory placeholder data; in the real app these map to existing Alpine
state and API calls. Key state: `activePage`/current view, `data-skin`, selected run (Runs detail),
selected analysis run, schedule list + editor draft + edit index, ad-hoc form model, chat thread,
trend active tab. **Do not rewrite the API-wired Alpine logic in `nss.js`** — reuse the existing
`x-data` models and fetch calls; only restructure markup/classes and add the two new slide-over
interactions.

## Design tokens

**Shared status / segment colors** (both skins use the same data semantics; Editorial shifts a few):
- Pass `#76b900` (seg) · Fail `#e5484d` · Error `#f5a524` · track `#eef0ec`
- Status pill SaaS: pass `#3f6d00` on `#e9f5d2`, fail `#b4282d` on `#fdecec`, err `#9a6400` on
  `#fdf1d9`, running `#1f5fb0` on `#e7f0fc`, queued `#5a5f57` on `#eef0ec`.

**SaaS skin (`:root`)**
- primary `#76b900`, primary-dark `#4c7a00`, primary-bright `#b3e07a`, primary-wash `#e9f5d2`
- ink `#000`, body `#1a1a1a`, mute `#636363`, mute-2 `#7a7f76`
- canvas `#fff`, surface-soft `#f7f7f7`, page `#f4f5f3`
- hairline `#ccc`, hairline-strong `#5e5e5e`, hairline-soft `#eceae4`
- radius-card `12px`; shadow-md `0 1px 2px #141e0a0a, 0 2px 8px #141e0a0d`; soft `0 10px 28px #18220a12`
- chart series: pass `#76b900`, fail/L40S `#5b9bf5`, A100 `#9b8afb`, total `#1d1f1c`
- type: `"NVIDIA Sans", arial, sans-serif` (UI + display), `ui-monospace, "SF Mono", Menlo` (mono)

**Editorial skin (`:root[data-skin="editorial"]`)**
- primary `#76b900`, primary-dark `#3c5e00`, primary-wash `#eef0e6`
- mute `#888888`, surface-soft `#f1efe9`, page `#f8f7f4`, hairline `#d9d6d0`,
  hairline-strong `#b8b3ab`, hairline-soft `#e7e3db`
- radius-card `2px`; shadows `none`
- chart series: pass `#4f7a1c`, fail `#0074df`, err `#b67a00`
- status pill: pass `#3c5e00`/`#eef0e6`, fail `#b8311a`/`#f6e9e6`, err `#9a6400`/`#f4ecdb`,
  run `#0074df`/`#e6eff8`
- type: display `'Iowan Old Style','Charter',Georgia,serif`; mono `'IBM Plex Mono','JetBrains Mono',
  ui-monospace,Menlo`; UI `-apple-system,system-ui,sans-serif`

**Spacing**: 4 / 8 / 14–16 / 24 / 48 scale. **Icon hit targets** ≥ 30px (nav/actions 38px).

## Assets
- **NVIDIA Sans** fonts — already in the repo at `src/nim_test_hub/static/fonts/NVIDIASans_*.ttf`
  (the prototype references that exact relative path). No new font files needed.
- **NVIDIA logo** — inline SVG in the nav brand (green "eye" mark). Reuse the repo's existing logo.
- **Material Symbols Outlined** — loaded from Google Fonts CDN; the live app already uses it
  (`material-symbols.css`).
- **ECharts 5.5.1** — CDN `<script>`. New dependency only if not already bundled.

## Files
- `nth-dashboard-proposal.html` — the complete prototype (HTML + CSS + JS, both skins, all 13 views).
- `MIGRATION.md` — per-view mapping from prototype components to the existing `nss.html` Alpine views,
  plus the recommended porting order.

Target files in the live repo to modify: `src/nim_test_hub/static/nss.html`, `nss.css`, `nss.js`.

## Provenance

Formalized by Open Design from candidate 7928eb70-13c1-44ae-8304-7e85e7ba4725.
