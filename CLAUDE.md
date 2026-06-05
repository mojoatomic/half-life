# CLAUDE.md

## What this is

A single-file, self-contained pharmacokinetics dashboard. First-order, one-compartment
model: dose decay, multi-dose accumulation, steady state, and washout — for any drug, by
supplying its half-life.

- **`half-life-dashboard.html`** — the entire app. HTML + CSS + JS in one file, with ECharts
  embedded inline (~940 KB). No build step, no external network requests. Open it in a browser.
- **`Drug_Halflife_Calculator.xlsx`** — the source spec the dashboard was built from. Treat it
  as the reference model: the engine's formulas and anchor values come from here.

## Workflow

- **Work on `main`.** Commit directly to `main`. Keep commits small and focused — one logical
  change each — so a regression is easy to locate and revert.
- **Only commit when asked.** Don't auto-commit.
- **Never claim "done" without verifying** (see below). This is non-negotiable here — the cost
  of this project has been regressions shipped as "verified."

## Hard invariants — do not break these

1. **Self-contained.** No CDN, no external `<script src>`, no network deps. ECharts is inlined
   on purpose so the file works offline as one artifact. Render new things (e.g. the math in the
   About modal) with plain HTML/CSS, not an added library.

2. **The three orthogonal axes.** The preset/dosing model keeps these *independent*. Collapsing
   any two together is the root cause of the recurring preset bugs:
   - **Axis A — drug identity (PK):** `t½`, `τ`. *What the drug is.*
   - **Axis B — regimen shape:** fixed single dose vs. titration schedule. *How it's dosed.* The
     Fixed/Step-up toggle moves **only** this axis.
   - **Axis C — units:** time/amount labels. *Presentation only.* Never part of identity.
   - Selected drug is **explicit asserted state** (`activePreset`) — set when the user picks it,
     cleared **only** on a deliberate Axis-A edit (t½/τ). Never re-derive identity by matching
     values. If you find yourself comparing parameters to guess the selected preset, stop — that
     is the bug pattern.

3. **Engine matches the workbook.** With defaults `C₀=5, t½=5, τ=7`, the engine must produce:
   `k=0.1386, r=0.3789, peak=8.0506, trough=3.0506, avg=5.1525, R=1.6101, t→5%=21.6096`.
   Any engine change must still hit these.

## Verify before claiming done

Logic sims in `node` are necessary but **not sufficient** — they pass while the real DOM wiring
breaks (this is exactly how step-up rendering regressed). After any change:

```bash
# 1. JS parses, DOM ids referenced by the script all exist
python3 -c "import re; open('/tmp/app.js','w').write(re.findall(r'<script>(.*?)</script>', open('half-life-dashboard.html').read(), re.S)[-1])"
node --check /tmp/app.js
node -e "const fs=require('fs'),h=fs.readFileSync('half-life-dashboard.html','utf8'),a=fs.readFileSync('/tmp/app.js','utf8');const r=[...new Set([...a.matchAll(/num\('([^']+)'\)/g)].map(m=>m[1]))];const miss=r.filter(id=>!h.includes('id=\"'+id+'\"'));console.log(miss.length?'MISSING: '+miss:'ids ok ('+r.length+')')"

# 2. preset keys ⇄ dropdown options stay in sync (no orphans either way)
```

Then **exercise the actual rendered paths in a browser** — don't infer them:
- Blank load renders the empty state (charts show the hint, KPIs show `—`).
- Each preset renders both views: pick it, then toggle Fixed ⇄ Step-up — charts must redraw and
  the drug must stay selected in the dropdown.
- Lamotrigine (step-default) and Mounjaro (fixed-default) both render non-blank.
- Editing t½/τ clears the selected drug; editing dose/schedule/units does not.

If you can't confirm the rendered behavior, say so plainly rather than reporting it as working.
