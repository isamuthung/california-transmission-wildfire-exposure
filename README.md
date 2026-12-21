# California Transmission Wildfire Exposure — Findings Brief

**Live page:** https://isamuthung.github.io/california-transmission-wildfire-exposure/

An interactive one-page brief summarizing a screening-level analysis of how much of California's ≥115 kV transmission network sits inside CAL FIRE Very High Fire Hazard Severity Zones and 1990–2024 wildfire perimeters. It includes an interactive map, the method, results charts, a ranked table of the most exposed lines, and caveats.

**Full analysis, code and data pipeline:** https://github.com/isamuthung/Wildfire-Exposure-of-California-Transmission-Infrastructure

## Contents

- `index.html` — the page (static HTML; d3 loaded from cdnjs)
- `tx.json`, `vh.json`, `fire.json`, `ca.json` — simplified map layers exported from the analysis outputs (transmission lines with per-line exposure, merged Very High hazard area, merged 1990–2024 burned footprint, California outline)

Exposure here means spatial co-location only, not risk or likelihood of failure. Data: CAL FIRE FHSZ (SRA 2023, LRA 2025), CAL FIRE FRAP fire perimeters (fire24_1), HIFLD transmission lines.
