# CLAUDE.md

## Project Overview

Infrared Sauna ROI Calculator for Sunlighten. A single-page static web application that helps potential customers estimate cost savings and break-even timelines for purchasing a Sunlighten infrared sauna versus ongoing wellness service expenses.

## Architecture

**Single-file application** — all HTML, CSS, and JavaScript live in `index.html`. There is no build system, no dependencies, no bundler, no package manager, and no server-side code.

### Structure within `index.html`

- **Lines 1–481**: CSS styles (embedded `<style>` block)
- **Lines 482–641**: HTML markup with two tab panels
- **Lines 643–836**: JavaScript (embedded `<script>` block)

### Two Calculator Tabs

1. **ROI Calculator** (`tab-roi`): Users enter current wellness spending across categories. Calculates monthly/annual/5-year savings and break-even period against sauna purchase price.
2. **Cost Per Session** (`tab-tco`): Users set usage frequency and electricity cost. Calculates per-session and per-day cost at 5/10/20-year horizons, with a comparison table against alternative wellness services.

### Key JavaScript Components

- `DATA` array (line 667): Defines all ROI categories and line items. Each item has an `id`, `name`, `note`, and optional `flat` flag (flat = monthly spend input only; non-flat = frequency x cost-per-session).
- `buildUI()`: Dynamically renders line-item input forms from `DATA`.
- `calculate()`: Sums all line items, computes savings and break-even for Tab 1.
- `updateTCO()`: Computes cost-per-session and cost-per-day for Tab 2.
- `switchTab(id)`: Toggles between the two tabs.
- `onPriceChange(sourceId)`: Syncs the sauna price input between both tabs.
- `fmt(n)` / `fmtCents(n)`: Currency formatting helpers.

### ROI Categories

- Recovery & Bodywork (spa, massage, cryo, PT, chiro)
- Aesthetics (IV drip, LED facials, microneedling, collagen)
- Pain Relief (OTC meds, Rx anti-inflammatory, topical treatments)
- Wellness & Immunity (immune supplements)
- Sleep & Stress (sleep aids, meditation apps)

## Design System

- **Brand color**: `#E8581A` (Sunlighten orange)
- **Background**: `#FAF6F0` (warm off-white)
- **Dark surface**: `#2D2A26` (used in results section)
- **Border/muted**: `#EDE8E3`
- **Text**: `#2D2A26` primary, `#6B6560` secondary, `#9B9490` tertiary
- **Font stack**: System fonts (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, ...`)

## Development

### Running Locally

Open `index.html` directly in a browser. No build step or server required.

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Or use any local server
python3 -m http.server 8000
```

### Testing

There are no automated tests. Verify changes manually by:
1. Opening `index.html` in a browser
2. Entering values in both calculator tabs
3. Confirming calculations are correct
4. Testing print output (Print/Save as PDF button)
5. Testing mobile responsiveness (viewport < 500px)

### Conventions

- All code is vanilla HTML/CSS/JS — no frameworks or libraries
- No module system; everything is in the global scope
- Input elements use inline `oninput` handlers
- DOM element IDs follow patterns: `cost_<itemId>`, `freq_<itemId>`, `sub_<itemId>` for line items
- CSS uses class-based selectors; no CSS preprocessor
- Print styles are included via `@media print`
- Mobile breakpoint at 500px via `@media (max-width: 500px)`

### Adding a New Line Item

1. Add an entry to the appropriate section in the `DATA` array
2. Include: `id` (unique), `name`, `note`, and optionally `flat: true`
3. The UI and calculations are handled automatically by `buildUI()` and `calculate()`

### Adding a New Category Section

1. Add a new object to the `DATA` array with `section`, `icon`, and `items`
2. No other changes needed — `buildUI()` renders it automatically
