# html-slides

<p align="center">
  <a href="https://32lwk.github.io/html-slides/"><img src="https://img.shields.io/badge/Live_Demo-Interactive_Decks-0f766e?style=for-the-badge" alt="Live Demo"></a>
  <a href="https://agentskills.io/"><img src="https://img.shields.io/badge/Agent_Skills-SKILL.md-6366f1?style=for-the-badge" alt="Agent Skills"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License"></a>
  <a href="https://github.com/32Lwk/html-slides/stargazers"><img src="https://img.shields.io/github/stars/32Lwk/html-slides?style=for-the-badge" alt="GitHub Stars"></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.ja.md">日本語 (Full Japanese Guide)</a> · <a href="https://32lwk.github.io/html-slides/">🚀 Interactive Live Demo</a>
</p>

![html-slides — Polished 1920×1080 HTML slides, every time](docs/img/hero.png)

**An AI Agent Skill (`SKILL.md`) for building polished, offline-ready 1920×1080 HTML slide decks with consistent quality.**
Charts, auto-routed diagrams, vector maps, Python-computed numbers, themed illustrations, PNG export, and **automatic headless-Chrome layout checks** — all in one self-contained package.

Built on the open [Agent Skills](https://agentskills.io/) specification (`SKILL.md`), so it works out of the box in **Cursor**, **Claude Code**, **Codex**, and other skill-capable agents — and every script also runs standalone with Node and Python.

> **Try it live in your browser:** [32lwk.github.io/html-slides](https://32lwk.github.io/html-slides/)
> Explore the interactive **Pitch Deck (EN)**, **26-slide Business Plan (JA)**, **Marketing Plan**, and **Consulting Report** decks directly — no install required.
> *(Every image in this README is exported directly from `examples/`.)*

---

## Quick Install

### Option 1: Agent Skills CLI (`skills.sh`)

```bash
npx skills add 32Lwk/html-slides
```

### Option 2: Clone directly into your agent's skills folder

```bash
# Cursor
git clone https://github.com/32Lwk/html-slides.git ~/.cursor/skills/html-slides

# Claude Code
git clone https://github.com/32Lwk/html-slides.git ~/.claude/skills/html-slides

# Install map dependencies (d3-geo, topojson-client)
cd ~/.claude/skills/html-slides/scripts && npm install
```

Then just ask your agent:
- *"Create a 12-slide investor pitch deck for …"*
- *"Turn this marketing plan into HTML slides with a funnel and positioning map"*
- *"Run layout checks and export PNGs"*

**Requirements:** Node 18+, Chrome or Edge (for headless layout checks & PNG export), Python 3 (`numpy`; `Pillow` optional for illustration post-processing).

---

## What You Get

![Charts, diagrams, maps, tables, and pitch mode](docs/img/features.png)

Each deck is a **single HTML file** (`1 slide = 1 <section>`) fixed at `1920×1080` that scales smoothly to any screen. CSS, JS, data, and maps are embedded directly in the file, and fonts (`Inter`, `Noto Sans JP`) are bundled — so **decks open completely offline**.

| Feature | Details | Example |
|---|---|---|
| **Takeaway-first layout** | Consistent structure: kicker → one-sentence takeaway headline → body → summary strip → footnote | [cover](examples/demo/png/01-cover.png), [cards](examples/demo/png/03-value.png) |
| **Built-in SVG charts** | Zero external chart libraries: bar (stacked, 100%, horizontal), line, area, donut, scatter, bubble, waterfall, Sankey, Gantt — defined in one `data-chart` JSON | [growth](examples/demo/png/12-growth.png), [waterfall](examples/demo/png/13-unit.png), [Sankey](examples/demo/png/14-mix.png), [Gantt](examples/demo/png/16-roadmap.png) |
| **Auto-routed diagrams** | Swimlanes, relationship diagrams (dashed = money flow), cycles, pyramids, issue trees, 2×2 matrices, Venn diagrams — arrows auto-route between box IDs | [lanes](examples/demo/png/08-lanes.png), [loop](examples/demo/png/09-loop.png) |
| **Offline vector maps** | Pacific-centered world maps (fills, city points, arcs), country maps, and Japanese prefecture choropleths with Okinawa inset from Natural Earth | [world](examples/demo/png/04-markets.png), [Japan](examples/demo/png/05-farms.png) |
| **Computed numbers** | Python computes your model → outputs JSON → headlines, KPIs, and charts reference `@path` / `data-f` so numbers never drift across slides | [kpi](examples/demo/png/11-kpi.png) |
| **Automatic layout checks** | Headless Chrome detects clipped text, sparse/lopsided slides, off-canvas elements, tiny fonts, missing data, empty maps, and broken links | [check](docs/img/check.png) |
| **Doc & Pitch modes** | `doc` (readable handout, ≥ 22px body) and `pitch` (stage-ready, all text ≥ 54px enforced, speaker notes & synced presenter timer via `N`/`P`) | [pitch sheet](examples/demo/png-pitch/sheet.png) |
| **6 built-in themes** | `green`, `navy`, `mono`, `blue`, `wa`, `dark` — switchable in one command or customized via CSS variables | [themes](docs/img/themes.png) |
| **Appendices & Finance** | Auto-numbered sources, assumptions table, linked glossary, and quarterly P&L / cash flow / break-even tables (`templates/finance.py`) | [P&L](examples/demo/png/20-fin-pl.png), [sources](examples/demo/png/25-src-1.png), [glossary](examples/demo/png/26-gl1.png) |
| **Adversarial review** | `audit.mjs` cross-checks numbers & citations across pages; agent role-plays 20 domain experts × 5 tough questions and grades A/B/C | [review](examples/demo/review/slides-review.md) |

---

## Use Cases

![Marketing and consulting slide examples](docs/img/usecases.png)

Beyond startup pitch decks and business plans, the same takeaway-headline system works out of the box for:
- **Marketing plans** ([live demo](https://32lwk.github.io/html-slides/usecases/marketing.html)) — funnels, 4-quadrant bubble positioning, channel CAC, campaign Gantt charts
- **Consulting reports** ([live demo](https://32lwk.github.io/html-slides/usecases/consulting.html)) — executive KPI summaries, issue trees, 2×2 priority matrices, profit waterfall bridges
- **Research & analysis reports** — regional maps, comparison tables, reproducible Python-backed charts
- **Internal docs & training** — swimlane workflows, cycle diagrams, timelines, checklists

```html
<!-- Example: Waterfall chart in one HTML element -->
<div class="chart" style="height:640px" data-chart='{"type":"waterfall","unit":"$M","fmt":{"d":1},"items":[
  {"label":"Current OP","v":12,"total":true},{"label":"Pricing","v":3.5},{"label":"Inventory","v":2.5},
  {"label":"Sourcing","v":2.5},{"label":"IT Cost","v":-0.5},{"label":"Target OP","total":true,"color":"accent"}]}'></div>
```

---

## Automatic Layout Checks

![Before and after automatic layout check](docs/img/check.png)

`export.mjs --check` renders every slide in headless Chrome and highlights layout defects (overflow, lopsided/sparse whitespace, off-canvas elements, tiny fonts, missing data, broken internal links) in red overlays until every page passes cleanly.

---

## Pitch Mode & 6 Themes

![Pitch demo 7 slides](examples/demo/png-pitch/sheet.png)

![6 built-in themes](docs/img/themes.png)

Switch themes anytime without rewriting slides:

```bash
node scripts/deck.mjs set slides.html --theme dark
node scripts/export.mjs slides.html --theme navy --out /tmp/navy   # preview without modifying
```

---

## Manual CLI Usage (No Agent Required)

Every workflow step is also runnable directly from the terminal:

```bash
S=<path-to-html-slides>/scripts
node $S/deck.mjs new ./my-deck --mode pitch --theme navy --lang en --title "My Deck"
node $S/inject-data.mjs ./my-deck/slides.html data.json
node $S/make-map.mjs maps.json --into ./my-deck/slides.html
node $S/export.mjs ./my-deck/slides.html --check
node $S/export.mjs ./my-deck/slides.html --sheet
```

In the browser: `←` `→` or `Space` to navigate, `F` for fullscreen, `N` for speaker notes, `P` for synced presenter window. Link directly to any slide via `slides.html#slide-id`.

---

## Repository Structure

| Path | Contents |
|---|---|
| [SKILL.md](SKILL.md) | Main Agent Skill instructions (Japanese; generates both `--lang en` and `--lang ja` decks) |
| [README.ja.md](README.ja.md) | Complete Japanese documentation with detailed walkthroughs and code examples |
| [reference/](reference/) | Detailed guides for charts, diagrams, maps, data binding, finance, illustrations, and review |
| `assets/` | Themes, CSS, runtime, SVG chart/diagram renderers, bundled fonts, Natural Earth geo data |
| `scripts/` | `deck.mjs`, `export.mjs`, `inject-data.mjs`, `make-map.mjs`, `build-sources.mjs`, `build-glossary.mjs`, `audit.mjs`, `build-review.mjs`, `to_webp.py` |
| `templates/` | Starter templates (`doc.html`, `pitch.html`, `finance.py`, `maps.json`) |
| `examples/` | Full 26-slide doc demo, 7-slide English pitch demo, marketing & consulting use-case decks |

---

## License

The skill itself is licensed under the [MIT License](LICENSE). Bundled fonts (Noto Sans JP, Inter) are under the SIL OFL 1.1 and map data is from Natural Earth (public domain). See [THIRD_PARTY.md](THIRD_PARTY.md) for details.
