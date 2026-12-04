# Frasers Group / Accent Group — Transaction Model Review

**Review date:** 4 December 2026  
**Workbook reviewed:** [Frasers_Accent_Takeover_Model_v8.xlsx](../transaction-case-studies/frasers-accent/Frasers_Accent_Takeover_Model_v8.xlsx)  
**Workbook valuation date:** 13 November 2026  
**Status:** Published working model; further rebuild and validation required. Not a complete integrated merger model.

## 1. Scope and workbook structure

The v8 workbook contains 24 worksheets and approximately 1,933 formula cells. Its schedules cover transaction assumptions, timing and consideration; Accent historical financials and standalone forecasts; low, base and high operating scenarios; rent-adjusted FCFF DCF and valuation sensitivities; offer premium, ownership and control-threshold analysis; trading comparables and precedent references; Frasers / Accent illustrative merger economics and synergy assumptions; EPS accretion / dilution; and source notes, formula checks and model-scope controls.

The model is best described as a **takeover valuation and illustrative accretion / dilution model**. It is not a fully integrated merger model.

## 2. Mechanical integrity and control status

| Control | Workbook result |
|---|---|
| Checks sheet overall status | OK |
| Formula review flags | 0 |
| Open source / methodology items | 9 |
| Controls sheet overall status | OK |
| Open model-control items | 4 |
| Controls marked NOT BUILT | 1 |
| Controls marked ERROR | 0 |
| Integrated balance sheet and three-statement cash flow | NOT BUILT |

The workbook contains 1,933 formula cells. No formula-error values were found in the cached worksheet results during this review. The visible # in Controls is a header marker, not an Excel error.

These checks establish only that the programmed tests pass. They do not independently validate every formula, source, accounting treatment, forecast assumption or transaction term.

## 3. Selected model-derived outputs

| Metric | v8 output |
|---|---:|
| Offer price | A$0.65 / share |
| Low-case DCF | A$0.729 / share |
| Base-case DCF | A$0.994 / share |
| High-case DCF | A$1.396 / share |
| Base-case WACC | 12.05% |
| Base-case terminal value / enterprise value | 66.0% |
| Illustrative FY+1 EPS accretion | 5.2% |
| Illustrative FY+2 EPS accretion | 6.4% |
| Illustrative FY+3 EPS accretion | 7.9% |

The DCF scenarios and accretion outputs depend on analyst assumptions for operating performance, WACC, terminal growth, synergies and financing. The terminal value represents approximately 66% of base-case enterprise value, making the valuation sensitive to long-term assumptions.

The accretion calculation is illustrative. It does not yet incorporate a fully integrated pro forma balance sheet, a complete purchase-price allocation or a detailed debt schedule. The model's FY+1 to FY+3 periods align with Accent FY27E to FY29E, rather than calendar years.

## 4. Critical issues to resolve

### A. Transaction consideration and share count

The model compares approximately A$315.8m of headline maximum consideration with approximately A$301.3m implied by 463.5m basic non-bidder shares at A$0.65. The A$14.5m difference implies approximately 22.3m additional securities, but these have not been confirmed as options or rights and are excluded from the model's share count.

Reconcile the bidder's statement and offer mechanics, relevant share classes, options and fully diluted share count. Do not use the residual as a factual securities balance.

### B. Ownership and accounting treatment

The workbook records Frasers' holding as 150.296m shares, approximately 25.00% of Accent's 601.186m shares on issue. Approximately 6.0m additional shares would be required to reach 26%, assuming the share count remains unchanged.

The source notes refer to Form 604 dates of 19 and 20 November 2026. Resolve this discrepancy against the original filing and use one consistent date throughout the workbook.

Determine the correct accounting treatment at each ownership level. Distinguish the existing associate investment from newly acquired shares, and do not attribute 100% of Accent earnings to Frasers without a supported consolidation assumption. If control is obtained, model the relevant step-acquisition accounting and remeasurement of any previously held interest.

### C. Purchase accounting

Accent book net assets remain blank in Inputs, and goodwill is therefore not calculated. The model's identifiable-intangibles percentage and useful-life assumptions are illustrative rather than supported by a valuation exercise.

Populate the source balance sheet and build fair-value uplifts, identifiable intangibles, deferred tax, goodwill, transaction costs and amortisation. Link these adjustments into pro forma earnings and EPS.

### D. Integrated financial statements and funding

The integrated balance sheet and three-statement cash flow are explicitly marked NOT BUILT. A complete merger model requires sources and uses, cash available, debt capacity, debt tranches, fees, amortisation, interest on average debt, tax effects, refinancing and a balanced pro forma opening balance sheet.

Build linked buyer and target income statements, balance sheets and cash flow statements. Include balance checks and a cash roll-forward.

### E. Market data and source-note consistency

The workbook valuation date is 13 November 2026. Frasers' share price, GBP/AUD and the Australian 10-year yield are recorded as refreshed to 13 November, while a market-data note still states that those values remain dated 21 October. Reconcile the stale note to the actual input sources and dates.

The Accent price is recorded as the last available close on 12 November 2026. Keep the different observation dates explicit rather than implying all inputs are same-day market data.

### F. Cost of capital and DCF

The base-case WACC is approximately 12.05%, with a 6.0% equity risk premium assumption and a 1.30x relevered beta assumption. The peer beta cross-check is unpopulated. Source and date-stamp raw peer betas, unlever and relever them, and document the selected beta.

The terminal value is approximately 66.0% of base-case enterprise value. Retain the exit-multiple cross-check, expand sensitivity analysis and explain the implications of terminal-value dependence.

### G. Comparable companies and precedents

The peer set mixes reporting periods and earnings bases. Rebuild it with explicit inclusion criteria, a common valuation date, consistent lease treatment and clear LTM / NTM labels. The precedent sample is too thin to support a statistically meaningful control-premium range; retain individual precedents as context only until the sample is expanded.

### H. Forecasts, synergies and EPS

The FY27 scenario drivers and synergies remain analyst overlays. Separate revenue and cost synergies, gross and net synergies, run-rate and phased delivery, probability weighting, implementation costs and one-off integration costs. Include a zero-synergy downside and break-even synergy analysis.

Reconcile statutory and adjusted EPS bases before presenting accretion / dilution as a decision-useful output. Check that existing associate earnings are not double-counted when modelling the post-transaction earnings contribution.

## 5. Target architecture for the next release

| Order | Worksheet | Purpose |
|---:|---|---|
| 1 | Cover / Guide | Scope, date, units, version, sheet map and limitations |
| 2 | Summary | Transaction snapshot, valuation range, key outputs and decision framework |
| 3 | ModelChecks | Formula, accounting, sources & uses, balance-sheet and source-gate checks |
| 4 | Timing | Financial year-ends, stub periods, close date and forecast timing |
| 5 | DealAssumptions | Offer price, ownership, consideration mix, fees, close date and transaction terms |
| 6 | Sources_Uses | Purchase consideration, refinancing, fees and funding sources |
| 7 | Buyer_Historical | Frasers reported and adjusted historical financials |
| 8 | Target_Historical | Accent reported and adjusted historical financials |
| 9 | Buyer_Forecast | Standalone Frasers earnings / EPS assumptions |
| 10 | Target_Forecast | Accent standalone operating forecast and linked statements |
| 11 | Debt_Schedule | Existing and new debt, cash funding, interest, fees and amortisation |
| 12 | Purchase_Accounting | Asset step-ups, intangibles, deferred tax and goodwill |
| 13 | ProForma_BS | Combined opening balance sheet and purchase accounting |
| 14 | ProForma_IS | Combined earnings, synergies, financing and amortisation |
| 15 | Accretion_Dilution | Standalone vs pro forma EPS by period and funding case |
| 16 | Valuation | Target DCF and enterprise-to-equity bridge |
| 17 | Trading_Comps | Standardised comparable companies |
| 18 | Precedents | Sourced deal screen and transaction multiples / premiums |
| 19 | Sensitivities | Offer price, funding mix, rates, synergies, WACC and terminal growth |
| 20 | Sources | Source register, analyst assumptions and open diligence questions |

## 6. Release gates

- [ ] Bidder's statement and offer terms independently reconciled.
- [ ] Fully diluted share count and consideration reconciled.
- [ ] Form 604 date and ownership inputs reconciled.
- [ ] Ownership and accounting treatment documented.
- [ ] Historical statements tied to primary filings.
- [ ] Standalone forecasts linked and internally consistent.
- [ ] Sources equal uses.
- [ ] Debt schedule and financing costs integrated.
- [ ] Purchase accounting and pro forma balance sheet complete.
- [ ] Integrated cash flow and balance checks complete.
- [ ] Pro forma EPS and synergies reconciled on a consistent basis.
- [ ] DCF and comparable-company outputs tied to valuation summary.
- [ ] Sensitivity centres tie to base case.
- [ ] All source and model-scope gates closed or clearly disclosed.

## 7. Publication statement

The v8 workbook is suitable for publication as a documented **working takeover valuation and illustrative accretion / dilution model**. It should not be described as a completed merger model, fairness opinion, fully validated investment-banking transaction model or investment recommendation until the outstanding release gates are resolved.
