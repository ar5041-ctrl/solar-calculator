# Fram Energy — Solar Project Calculator

A single-page web app that models the 25-year financial performance of a residential or commercial solar PV system. Select a US state and system size (kW DC) to instantly see upfront cost, annual generation, IRR, payback period, and a full year-by-year cash flow table — with CSV and PDF export.

## Live Demo

> **[framenergy-solar-calculator.netlify.app](https://framenergy-solar-calculator.netlify.app)**
> *(or replace with your GitHub Pages URL after deployment)*

To run locally:

```bash
cd solar-calculator
python3 -m http.server 8080
# open http://localhost:8080
```

No build step, no dependencies to install — everything is loaded from CDN (React 18, Tailwind CSS, html2pdf.js).

---

## Features

| Feature | Description |
|---|---|
| State selector | Residential electricity rates for all 50 states + DC (source: electricchoice.com) |
| Tiered $/W cost curve | Installed cost declines with system size (1 kW → $3.50/W, 1 MW → $1.30/W) |
| 25-year cash flow table | Year-by-year: generation, revenue, O&M, ITC credit, capex, net CF, cumulative CF |
| Panel degradation | 0.5%/yr output decline applied to generation and revenue each year |
| IRR | Solved via bisection — robust for non-conventional cash flow profiles |
| Payback period | Simple cash payback, linearly interpolated for fractional years |
| PDF report | One-page summary with key metrics and milestone cash flow table |
| CSV export | Full 26-row table (Year 0–25) with metadata header |
| URL hash | State + system size encoded in the URL hash for shareable links |

---

## Financial Model

### Parameters

| Parameter | Value |
|---|---|
| Installed cost | Tiered $/W curve (see table below) |
| First-year generation | 1,400 kWh/kW DC (location-agnostic specific yield) |
| Panel degradation | 0.5%/yr |
| Electricity price | State residential average (electricchoice.com) |
| Electricity escalation | 2.5%/yr |
| O&M | $15/kW/yr (flat) |
| Investment Tax Credit | 30% of hardware cost, applied in Year 0 |
| Financing | All equity (no debt) |
| Project horizon | 25 years |

### Installed Cost Curve

| System Size | $/W |
|---|---|
| 1 kW | $3.50 |
| 5 kW | $3.00 |
| 10 kW | $2.70 |
| 25 kW | $2.40 |
| 50 kW | $2.10 |
| 100 kW | $1.80 |
| 500 kW | $1.50 |
| 1,000 kW | $1.30 |

Values between anchors are linearly interpolated.

### Cash Flow Formulas

**Year 0**
```
Net CF₀ = −Capex + ITC
        = −(kW × 1,000 × $/W) + 30% × hardware cost
```

**Years 1–25**
```
Generation(n) = kW × 1,400 × (1 − 0.005)^(n−1)     [kWh, with degradation]
Revenue(n)    = Generation(n) × electricity rate × (1.025)^(n−1)
Net CF(n)     = Revenue(n) − (kW × $15)
```

**IRR** — solved via bisection over the 26-element cash flow vector (Year 0–25). Bisection is preferred over Newton-Raphson because it always converges given a sign-change bracket, avoiding divergence on non-conventional cash flow profiles.

**Payback** — first year at which cumulative cash flows turn non-negative, with linear interpolation within that year for a fractional result.

---

## Project Structure

```
solar-calculator/
├── index.html   # complete app — financial engine + React UI + styles
└── README.md
```

All JavaScript (financial model + React components) lives in a single `<script type="text/babel">` block inside `index.html`. No build toolchain required — open the file directly in any modern browser, or serve it with any static file server.

---

## Tech Stack

| Library | Version | Purpose |
|---|---|---|
| React | 18 (CDN) | UI components and reactive state |
| Babel Standalone | latest (CDN) | In-browser JSX transpilation |
| Tailwind CSS | latest (CDN) | Utility-first styling |
| html2pdf.js | 0.10.1 (CDN) | Client-side PDF generation from DOM |

---

## Deploying to GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Set source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After ~1 minute, your live URL will be `https://<username>.github.io/<repo>/solar-calculator/`.
