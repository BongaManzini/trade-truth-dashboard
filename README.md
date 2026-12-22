# Trade Truth Dashboard

**Discipline:** Software Engineering

An interactive single-page dashboard tracking South Africa's bilateral trade balance, AGOA status, and major global trading corridors. It uses audited SARS customs records and international trade databases to show actual import/export flows and test trade-shock scenarios rather than relying on headlines.

Live demo: https://bongamanzini.github.io/trade-truth-dashboard/

## What it does

The dashboard covers South Africa's trade performance from 2000 through Q3 2026 (+R169.0B sovereign trade surplus) across eight major corridors: China (R920B two-way), European Union (R860B), United States (R510B, SA surplus), African Continent via SADC & AfCFTA (+R300B export surplus), India (R320B), UAE & Gulf Region (R240B), Japan (R230B), and the United Kingdom via SACUM-UK EPA (R190B).

- **Bilateral Gain Matrix:** Breaks down key imports (solar panels, refined diesel, generic medicines) against key exports (chrome, PGMs, assembled vehicles, citrus) and notes the mutual dependencies in each corridor.
- **"What-If" Trade Shock Simulator:** Lets you toggle individual partners on or off to recalculate South Africa's national trade balance, export revenue loss, and deprived imports. Includes domestic and regional impact notes plus one-click presets (*US / AGOA Severance*, *China Mineral Freeze*, *India Fuel & Pharma Shock*, and *African Regional Border Halt*).
- **Macro Comparison Chart:** Compares exports vs. imports across all eight corridors in Chart.js with ZAR/USD currency toggles.
- **Data Hub, News Wire, and Fact Check:** Links directly to institutional sources (SARS Customs, ITC Trade Map / UN Comtrade, the dtic, OEC, World Bank WITS, USITC DataWeb, SARB Quarterly Bulletin, and NAMC), tracks policy events (AGOA review timeline, China avocado/apple access, AfCFTA guided trade, EU CBAM, Transnet port modernization), and addresses four common claims around foreign aid (<0.3% of the national budget) and single-partner reliance.

## Stack

- HTML5 and Vanilla JavaScript (ES6+)
- Tailwind CSS (CDN)
- Chart.js
- Lucide Icons
- Google Fonts (Plus Jakarta Sans, JetBrains Mono)

## Running locally

The app is self-contained in `index.html` with CDN-loaded dependencies and no build step.

```bash
git clone https://github.com/BongaManzini/trade-truth-dashboard.git
cd trade-truth-dashboard
```

Open `index.html` directly in your browser, or serve the folder with a local static server:

```bash
python3 -m http.server 8000
```
