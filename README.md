# Li-ion & LiPo Charging Guide

A short, source-backed reference on charging and operating Li-ion and LiPo cells: charge voltage, charge current, and charge, discharge and storage temperatures. Written for FPV and UAV pilots. The guide itself is in Ukrainian.

## Contents

| File | What it is |
| --- | --- |
| [`docs/charging-guide-uk.md`](docs/charging-guide-uk.md) | Source text (Markdown, Ukrainian) |
| [`index.html`](index.html) | Web version for GitHub Pages |
| [`docs/charging-guide-uk.pdf`](docs/charging-guide-uk.pdf) | Printable PDF |

## Key limits

- Standard Li-ion / LiPo: charge to **4.20 V ± 0.05 V per cell** (25.2 V for 6S). 4.35 V per cell is only for cells rated as LiHV.
- **No charging below 0 °C.** 0–5 °C: reduced current only. 5–45 °C: normal charging.
- CC/CV charging; standard current 0.5C; end of charge at 3–5 % of capacity.

Always check the datasheet of your specific cell. Every figure in the guide links to its source (Battery University, Samsung SDI, Grepow, LiPol Battery, HobbyKing).

## Build

```
pandoc docs/charging-guide-uk.md -s --css docs/style.css --toc --toc-depth=1 -M toc-title="Зміст" -o index.html
pandoc docs/charging-guide-uk.md -o guide.docx && soffice --headless --convert-to pdf guide.docx
```

## Disclaimer

Reference material only. It does not replace the manufacturer's datasheet. Handle lithium batteries at your own risk.
