# Solar Project Calculator

A single-page web app that models the 25-year financial performance of a residential or commercial solar PV system. Input a US state and system size (kW DC) and instantly see upfront cost, annual generation, IRR, payback period, and a full year-by-year cash flow table.

## Live Demo

Open `index.html` in any modern browser, or serve it locally:

```bash
cd solar-calculator
python3 -m http.server 8080
# then open http://localhost:8080
```

No build step, no dependencies to install — everything is loaded from CDN (React 18, Tailwind CSS).

## Financial Model

| Parameter | Value |
|---|---|
| Installed cost | $2.50 / W |
| Annual generation | 1,400 kWh / kW (location-agnostic) |
| Electricity price | State residential average (electricchoice.com) |
| Electricity price escalation | 2.5% / year |
| O&M costs | $15 / kW / year (flat) |
| Investment Tax Credit (ITC) | 30% of installed cost, applied in Year 0 |
| Financing | All equity (no debt) |
| Project horizon | 25 years |

### Year 0 Cash Flow
```
Net CF₀ = −(System kW × 1,000 W/kW × $2.50/W) + 30% ITC
```

### Years 1–25 Cash Flow
```
Revenue_n = Annual kWh × Electricity rate × (1.025)^(n−1)
Net CF_n  = Revenue_n − (System kW × $15)
```

### IRR
Solved via bisection over the 26-element cash flow vector (Year 0 through Year 25).

### Payback Period
Simple cash payback: the first year at which cumulative cash flows turn non-negative, interpolated linearly within that year.

## Project Structure

```
solar-calculator/
├── index.html   # complete app (React components + financial logic + styles)
└── README.md
```

## Key Design Decisions

- **Single-file architecture**: all JavaScript (financial engine + React UI) lives in `index.html` via a `<script type="text/babel">` block. No build toolchain required — reviewers can open the file directly.
- **Bisection IRR solver**: more robust than Newton's method for edge cases (very low electricity states, tiny systems).
- **Linear payback interpolation**: gives a fractional year rather than rounding to the nearest integer, which is more accurate for investor reporting.
- **Electricity rates embedded**: the 51 state/DC rates from electricchoice.com are hardcoded to avoid a runtime HTTP call, keeping the app fully offline-capable.
