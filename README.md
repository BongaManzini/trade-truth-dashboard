# Trade Truth: South Africa's Global Trade Reality & Bilateral Ledger
### An Interactive Economic Dashboard Using Official SARS Customs Data, What-If Scenarios & Multi-Source Statistics

> **Live Dashboard**: [https://bongamanzini.github.io/trade-truth-dashboard/](https://bongamanzini.github.io/trade-truth-dashboard/) 
> **Built by**: Bonga Manzini (BSc Informatics student at UNISA)

---

## About This Project

Whenever political news breaks about South Africa's international relations, public discourse often falls into sensationalist panic regarding immediate sanctions, trade collapse, or foreign aid cuts without checking actual customs records.

I pulled official trade statistics from the South African Revenue Service (SARS) customs database, the Department of Trade, Industry and Competition (the dtic), and international trade databases. 

South Africa is not an aid-dependent country—it is a **multi-trillion rand global trading nation that runs a multi-billion rand sovereign trade surplus (+R 169.0 Billion through Q3 2026)**.

This dashboard maps out South Africa's primary global trading relationships:
- **China** (Largest bilateral partner: R920B two-way trade)
- **European Union** (Largest trading bloc: R860B two-way trade)
- **United States** (Major bilateral partner: R510B two-way trade with SA surplus)
- **African Continent (SADC & AfCFTA)** (Primary manufacturing export market: +R300B export surplus)
- **India** (Vital fuel and pharmaceutical partner: R320B)
- **Japan** (PGMs and industrial technology: R230B)
- **United Kingdom** (Post-Brexit SACUM-UK EPA partner: R190B)
- **UAE & Gulf Region** (Energy, refined fuel, and agricultural partner: R240B)

For every partner, the dashboard shows exactly **what South Africa gains (imports)**, **what the partner gains from us (exports)**, the **mutual strategic interdependence**, an **interactive "What-If" scenario simulator**, and connects to verified **multi-stat institutional sources** and a **real-world trade news wire**.

---

## Key Features

1. **Bilateral Gain Matrix ("What We Gain vs What They Gain")**:
   - Itemized breakdown of essential imports (e.g., solar panels, refined diesel, generic medicines) and critical exports (e.g., chrome, PGMs, assembled vehicles, citrus).
   - Strategic Interdependence explanation for why neither side can unilaterally sever trade without severe domestic cost.

2. **"What-If" Trade Shock Simulator**:
   - Interactively toggle countries ON or OFF to simulate severing trade relationships.
   - Live recalculation of South Africa's national trade balance, export revenue loss, and import items deprived.
   - Dual-impact analysis: Detailed breakdown of the **Domestic Impact on South Africa** and the **Impact on Foreign Partners & the Regional Economy**.
   - 1-click presets: *US / AGOA Severance*, *China Mineral Freeze*, *India Fuel & Pharma Shock*, *African Regional Border Halt*.

3. **Multi-Stat Institutional Data Hub**:
   - Direct links to authoritative international and domestic databases tracking different statistical angles:
     - **SARS Customs**: Monthly audited surplus, physical container manifests.
     - **ITC Trade Map (UN Comtrade)**: Global commodity rankings (#1 in PGMs and Chrome).
     - **The dtic**: AfCFTA preferential tariff lines and bilateral EPA rules.
     - **OEC (Observatory of Economic Complexity)**: Economic complexity index and product space trees.
     - **World Bank WITS**: Applied Most-Favoured-Nation (MFN) tariffs and trade openness.
     - **USITC DataWeb**: US-SA bilateral trade balance and AGOA utilization rates.
     - **SARB Quarterly Bulletin**: Current account deficit/surplus as % of GDP and foreign reserves.
     - **NAMC**: Fresh fruit carton export volumes and phytosanitary market clearance.

4. **Real-World News & Policy Wire**:
   - Live-updating feed of verified trade developments (AGOA review timeline, China avocado/apple market access, AfCFTA guided trade, EU CBAM carbon border tax, and Transnet port modernization).

5. **Macro Comparison Chart (Chart.js)**:
   - Interactive bar chart comparing SA Exports vs Imports across all 8 corridors with ZAR/USD currency toggles.

6. **Empirical Fact Check**:
   - Debunking 4 common viral myths regarding foreign aid, single-nation reliance, raw rock exports, and trade deals as charity.

---

## The 11 Questions: The Facts Behind The Project

### 1. Who is this for?
- Business and informatics students, economists, journalists, policymakers, exporters, and citizens interested in South Africa's authentic global economic standing.

### 2. Where does this focus on?
- South Africa's top 8 international trading corridors: China, the European Union, the United States, the African Continent (AfCFTA/SADC), India, Japan, the United Kingdom, and the UAE/Gulf region.

### 3. Why did I build it?
- Public debates often confuse foreign aid with commercial trade. Real-world international trade is based on mutual economic self-interest and commercial necessity, not charity.

### 4. How does the dashboard work?
- Simple single-page interface with clear navigation tabs: Bilateral Gain Matrix, "What-If" Scenario Simulator, Macro Chart, News Wire, Sources Hub, and Fact-Check Dossier.

### 5. When does this cover?
- Longitudinal trade performance from 2000 through the audited 2026 SARS monthly customs releases.

### 6. The Problem I Noticed
- Many narratives assume South Africa's economy can be switched off overnight by a single partner, or that foreign aid finances state operations. In reality, South Africa operates a diversified, multi-polar trading network, and aid accounts for less than 0.3% of the national budget.

### 7. Where I Got The Data
- SARS Customs monthly trade statistics, DTIC trade policy papers, US Department of Commerce records, and International Trade Centre (ITC) trade maps.

### 8. Why I Trusted This Source
- SARS is the statutory authority that audits and records every physical shipping container, bulk cargo ship, and air freight manifest crossing South African borders.

### 9. How I Built It
- Single-page responsive architecture with vanilla JavaScript, Tailwind CSS, Lucide icons, and Chart.js, designed with a warm, inviting slate-navy color theme.

### 10. What I Hope To Achieve
- An accessible, verifiable economic reference that anyone can consult to anchor geopolitical discussions in real trade numbers.

### 11. Why This Matters In Real Life
- Trade flows represent real domestic jobs: automotive assembly workers in Rosslyn and Kariega, citrus farmers in Limpopo and the Western Cape, platinum miners in Rustenburg, and factory workers producing mining machinery for African neighbors.

---

## Tech Stack
- **HTML5 & Vanilla JavaScript (ES6+)**
- **Tailwind CSS (CDN)**
- **Chart.js** (Interactive macroeconomic data visualization)
- **Lucide Icons**
- **Google Fonts (Plus Jakarta Sans & JetBrains Mono)**

---

## Contributing & Pull Requests

Have additional trade data or want to add commodity HS-code drilldowns?
1. Fork this repository
2. Create your branch (`git checkout -b feature/partner-trade`)
3. Add comments explaining your changes
4. Submit a Pull Request!
