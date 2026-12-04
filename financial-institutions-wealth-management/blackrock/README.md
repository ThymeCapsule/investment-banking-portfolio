# BlackRock, Inc. — Asset Management Valuation & Strategic Analysis

<sub>FINANCIAL INSTITUTIONS · ASSET MANAGEMENT · AUM ECONOMICS · DCF · TRADING COMPARABLES</sub>

**Status:** Research and model architecture  
**Company:** BlackRock, Inc. (NYSE: BLK)  
**Latest financial period used for initial baseline:** Quarter ended 30 September 2026 (Q3 2026)  
**Historical reference:** FY2025 Form 10-K  
**Currency:** US dollars unless otherwise stated

## Executive question

How much durable earnings power can BlackRock generate from its global asset-management, private-markets and technology platform, and what valuation is supported by recurring fee growth after separating market-driven AUM appreciation, net flows, performance fees, acquisitions and non-recurring items?

This case will build an operating-led valuation rather than applying a simple multiple to headline AUM. Assets under management are not company-owned assets and should not be treated as revenue or enterprise value.

## Initial fact base

| Metric | Reported figure | Period / basis |
|---|---:|---|
| Ending AUM | US$15.488tn | 30 September 2026 |
| Average AUM | US$15.460tn | Q3 2026 |
| Quarterly net flows | US$205.466bn | Q3 2026 |
| Trailing 12-month net flows | Approximately US$868.6bn | To 30 September 2026 |
| Revenue | US$7.752bn | Q3 2026 |
| GAAP operating income | US$2.328bn | Q3 2026 |
| GAAP operating margin | 30.0% | Q3 2026 |
| Adjusted operating income | US$3.330bn | Q3 2026 |
| Adjusted operating margin | 47.8% | Q3 2026 |
| FY2025 revenue | US$24.216bn | FY2025 |
| FY2025 adjusted operating income | US$9.600bn | FY2025 |
| FY2025 ending AUM | US$14.042tn | 31 December 2025 |

Q3 2026 reported revenue grew 19% year on year. The company's release attributed growth to market levels, organic base-fee growth, higher performance fees and technology services and subscription revenue. Adjusted operating income grew 27% year on year. GAAP and adjusted results must remain separately presented in the model.

## AUM bridge: required architecture

The operating model will forecast AUM by product group and distinguish organic growth from market and currency effects.

**Core roll-forward**

`Ending AUM = Beginning AUM + Net Flows + Market Movement + FX + Acquisitions/Other]

Model at least the following product groups:

- Equity — active and ETF / index
- Fixed income — active and ETF / index
- Multi-asset
- Alternatives — private markets and liquid alternatives
- Digital assets
- Currency and commodities
- Cash management

The model should distinguish long-term AUM from cash-management AUM. Average AUM, not simply period-end AUM, should be the principal base-fee revenue driver. Use average balance conventions consistently (monthly or quarterly averages) and reconcile to reported revenue where disclosure permits.

## Revenue build

Revenue should be separated into economically different streams:

1. Investment advisory, administration and securities-lending revenue.
2. Performance fees.
3. Technology services and subscription revenue, including Aladdin.
4. Distribution, service and other revenue, as disclosed.

For base fees, calculate product-level fee yield using reported revenue divided by the appropriate average AUM base. Do not assume one blended fee rate across products: equity ETFs, active strategies, private markets and cash management have materially different fee economics.

FY2025 disclosure provides a useful mix reference: private-markets revenue represented a larger share of base fees and securities-lending revenue than its share of average AUM. The model should preserve this product mix distinction and separately test fee compression, mix shift and organic flows.

## Profitability and earnings

Forecast compensation and benefits, general and administration, distribution and servicing, and other operating costs using reported classifications where available. Build GAAP operating income first. Present company-reported adjusted measures as a separate reconciliation, not as a substitute for GAAP.

Model acquisition-related amortisation, contingent consideration and other adjustments transparently. Do not mechanically apply the Q3 2026 adjusted margin to all forecast years without a cost-driver bridge.

## Valuation framework

The intended valuation toolkit is:

- DCF based on a forecast of operating earnings and free cash flow to the firm, with a clearly explained treatment of corporate cash, debt, non-controlling interests and acquisition-related obligations.
- Trading comparables using relevant asset managers and financial-services platforms, with differences in product mix, private-markets exposure, performance-fee contribution, technology revenue and growth explicitly discussed.
- Sensitivity analysis for AUM growth, net flows, market returns, fee yield, operating margin, discount rate and terminal growth.
- A cross-check using valuation multiples against earnings and, where appropriate, fee-related earnings. AUM multiples are supplementary only and require careful comparability.

No target price or valuation conclusion is published in this initial research note. Those outputs require a fully sourced model, a valuation date, share-price and capital-structure inputs, and a completed review.

## Strategic questions to investigate

### 1. ETF and index scale

Assess the durability of ETF and index inflows, the impact of fee competition, and the balance between scale benefits and fee-rate pressure. Separate organic flows from market appreciation.

### 2. Private markets expansion

Evaluate how private-markets growth affects fee yield, fundraising, deployment, realisations, performance-fee volatility and operating costs. Acquired AUM should be distinguished from organic growth. Avoid assuming private-markets fee rates apply uniformly across strategies.

### 3. Aladdin and technology services

Assess subscription revenue, client retention, cross-selling, implementation cycles and margin contribution. Treat technology revenue as a distinct business driver rather than capitalising all AUM growth into technology value.

### 4. Acquisition strategy and integration

Review the strategic contribution and financial integration of major acquisitions, including Global Infrastructure Partners and HPS Investment Partners. Separate acquired AUM, purchase accounting, financing costs, amortisation and realised synergies. Any acquisition thesis must be supported by disclosed evidence.

### 5. Market sensitivity and revenue resilience

Stress-test a decline in equity and fixed-income markets, net outflows, foreign-exchange movements and lower performance fees. Analyse the offset, if any, from cash-management flows and subscription revenue.

## Scenario design

The workbook should contain internally consistent bear, base and bull cases. Each scenario should be driven by explicit assumptions rather than arbitrary valuation haircuts.

| Driver | Bear case | Base case | Bull case |
|---|---|---|---|
| Net flows | Lower / negative in selected channels | Evidence-based normalisation | Sustained broad-based inflows |
| Market appreciation | Weak or negative | Long-run assumption supported by reference data | Stronger market environment |
| Fee yield | Greater compression / adverse mix | Product-specific trend | More favourable mix |
| Private markets | Slower fundraising and deployment | Disclosed strategy growth, conservatively modelled | Stronger fundraising and fee-generating AUM |
| Technology revenue | Slower subscription growth | Evidence-based growth | Stronger multi-product adoption |
| Operating margin | Cost deleverage | Explicit cost-driver bridge | Scale efficiencies and disciplined costs |

These are scenario directions, not numerical forecasts. Numerical assumptions must be populated from cited company disclosures, market data and clearly labelled analyst judgement.

## Model checks and release gates

- AUM roll-forward reconciles by product and in aggregate.
- Product AUM totals reconcile to reported disclosures.
- Net flows, market movement, FX and acquisition impacts are not double counted.
- Average AUM methodology is consistent with the revenue forecast.
- Fee yields reconcile to reported base-fee revenue where data permits.
- Performance fees are separated from recurring base fees.
- GAAP income statement reconciles; adjusted results bridge transparently.
- DCF cash flows, discount periods, terminal value and enterprise-to-equity bridge are internally consistent.
- Sensitivity tables reproduce the model's base case.
- Comparable-company definitions, dates and accounting bases are consistent.
- All material assumptions have sources or are explicitly labelled analyst assumptions.

## Source register

1. [BlackRock Q3 2026 earnings release — 14 October 2026](https://www.blackrock.com/corporate/newsroom/media/press-releases/blackrock-reports-third-quarter-2026) — quarterly AUM, flows, revenue, operating income, adjusted results and management commentary.
2. [BlackRock Q3 2026 Form 10-Q — quarter ended 30 September 2026](https://www.sec.gov/Archives/edgar/data/2012383/000119312526447043/blk-20260930.htm) — business overview, financial statements and AUM disclosures.
3. [BlackRock 2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/2012383/000130817926000264/blk015204-arsa.pdf) — historical AUM by product and region, revenue by product, fee mix and annual financial statements.

The source cut-off for this initial note is 4 December 2026. Refresh filings, market data, share count, debt, cash and peer-company data before producing a valuation.

## Publication status and limitations

This is the initial research note and model blueprint. It is not a completed DCF, trading-comparables analysis, investment recommendation or price target. The figures above are reported company data; forecasts, scenario assumptions and valuation outputs have not yet been built. Subsequent releases should preserve source dates, distinguish reported from derived and assumed figures, and include a workbook review before publication.

Independent educational portfolio research only. Not investment advice or a recommendation to buy or sell securities.
