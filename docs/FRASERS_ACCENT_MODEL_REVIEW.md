# Frasers Group / Accent Group — Transaction Model Review

**Review date:** 4 December 2026  
**Workbook reviewed:** v9 working draft, generated from the published v8 workbook  
**Repository status:** v9 is committed in the case-study folder and is the canonical working workbook  
**Workbook valuation date:** 13 November 2026  
**Status:** Improved working takeover valuation and illustrative accretion / dilution model. Not a completed integrated merger model.

## 1. Scope and workbook structure

The v9 working draft contains **28 worksheets and approximately 2,106 formula cells**. It retains the v8 transaction assumptions, historical financials, standalone forecasts, scenarios, DCF, valuation bridge, trading comparables, precedent references, premium analysis, synergy schedules, merger economics, accretion / dilution and source / control framework.

Four schedules have been added:

| New schedule | Purpose | Current status |
|---|---|---|
| Acquisition_Accounting | IFRS 10 control assessment; step-acquisition bridge; fair value of previously held interest; NCI; PPA; deferred tax; goodwill; amortisation | OPEN — control, acquisition date, NCI, book net assets and fair-value inputs not evidenced |
| Integrated_Model | Opening balance sheet input map; linked income statement / cash flow; cash, PP&E and retained-earnings roll-forwards | OPEN — complete opening balance sheet and supporting schedules are not in the source set |
| Funding_Returns | Sources and uses, debt / cash funding, financing cost, five-year exit MOIC and IRR | Illustrative — not a committed financing plan or fully diligenced returns case |
| Offer_Sensitivity | Offer-price sensitivity and headline consideration gap | Mechanical sensitivity only; unexplained securities remain unresolved |

## 2. Mechanical integrity and control status

| Control | v9 working-draft result |
|---|---:|
| Worksheets | 28 |
| Formula cells | Approximately 2,106 |
| Cached formula-error values | 0 |
| #REF! formula strings | 0 |
| Checks sheet overall status | OK |
| Formula review flags | 0 |
| Open source / methodology items | 10 |
| Controls sheet overall status | OK |
| Open model-control items | 8 |
| Controls marked ERROR | 0 |
| Integrated balance sheet status | OPEN |
| Acquisition accounting / PPA status | OPEN |

The model was recalculated and checked for cached formula errors. The programmed checks passing does not independently validate source data, economic assumptions, accounting treatment or transaction terms.

## 3. Key transaction and valuation outputs retained from v8

| Metric | Model output |
|---|---:|
| Offer price | A$0.65 / share |
| Low-case DCF | Approximately A$0.73 / share |
| Base-case DCF | Approximately A$0.99 / share |
| High-case DCF | Approximately A$1.40 / share |
| Base-case WACC | Approximately 12.05% |
| Base-case terminal value / enterprise value | Approximately 66.0% |
| Illustrative FY+1 EPS accretion | Approximately 5.2% |
| Illustrative FY+2 EPS accretion | Approximately 6.4% |
| Illustrative FY+3 EPS accretion | Approximately 7.9% |

These remain assumption-driven model outputs, not validated fair values or an investment recommendation. The DCF remains sensitive to terminal value and the accretion model remains illustrative.

## 4. Priority diligence and model limitations

### A. Consideration and diluted share count

The headline maximum payable of approximately A$315.8m exceeds the A$301.3m basic-share amount by approximately A$14.5m. This implies approximately 22.3m additional securities at A$0.65, but the security type and actual quantity remain unverified. The model does not assume that the residual represents options or rights.

### B. Ownership and control

Frasers' recorded holding is approximately 150.296m shares, or 25.00% of Accent's 601.186m basic shares. The v9 acquisition schedule separates the existing stake from shares acquired in the offer and includes a manual control switch.

**The model does not assume that 26% automatically gives Frasers control.** Control requires an IFRS 10 assessment of substantive rights, relevant activities, exposure to variable returns and the ability to use power to affect returns. The control switch remains off pending evidence.

The Form 604 is dated 20 November 2026 and records the underlying change in relevant interest on 19 November 2026. The source note should distinguish the document date from the effective change date.

### C. Purchase-price allocation

The v9 schedule includes a step-acquisition bridge, remeasurement of the previously held interest, NCI, identifiable intangibles, deferred tax, goodwill and amortisation. It does not calculate goodwill while control is unconfirmed and book net assets / NCI / fair-value adjustments remain missing.

The current 12% identifiable-intangibles assumption and 10-year useful life are placeholders, not a valuation. Asset-specific valuations, tax bases, useful lives and accounting policy choices remain necessary.

### D. Integrated three-statement model

The v9 Integrated_Model adds a structured opening balance-sheet map and linked forecast cash-flow / roll-forward framework. It deliberately does not insert a balancing plug or populate unsupported balances. Opening cash, PP&E, other assets and liabilities, gross debt, share capital and retained earnings require primary-source extraction. Full working-capital, fixed-asset, tax, lease and debt schedules are still needed before the balance sheet can be called integrated or balanced.

### E. Funding and returns

The funding bridge now separates consideration, advisory costs and financing fees, and reconciles sources to uses. The illustrative base case currently funds the cash requirement with new debt because the existing-cash funding assumption is 0%. This is an assumption, not a financing commitment.

The model does not calculate Frasers debt / EBITDA because bidder EBITDA is not present in the source workbook. It does not substitute adjusted PBT for EBITDA. The five-year exit MOIC / IRR is a simplified illustration and excludes interim distributions, tax leakage, exit costs, refinancing and other financing effects.

### F. Market data, WACC and comparable companies

The valuation date is 13 November 2026. Accent's last available share-price close is dated 12 November; Frasers' share price, FX and Australian 10-year yield are dated 13 November. These mixed observation dates are stated explicitly. The Form 604 document date is 20 November 2026, while the underlying change in relevant interest occurred on 19 November 2026.

Peer raw betas remain unpopulated. ERP, beta, size premium, cost of debt and gearing require dated support. The peer set still has mixed reporting periods and earnings bases; the precedent sample remains too thin for a robust statistical control-premium conclusion.

### G. Forecasts, synergies and EPS

FY27 scenario drivers and synergy assumptions remain analyst overlays. The model still requires a consistent statutory / adjusted EPS bridge, source-supported synergy timing and probability weighting, integration-cost validation and a full pro forma financing / PPA link into earnings.

## 5. Release gates

- [ ] Reconcile bidder's maximum payable to the offer document and fully diluted capital structure.
- [ ] Confirm the workbook labels the Form 604 document date as 20 November 2026 and the underlying change date as 19 November 2026; refresh the holding only from a later primary filing.
- [ ] Complete IFRS 10 control assessment and document acquisition date.
- [ ] Populate carrying value of the existing interest and NCI measurement.
- [ ] Extract Accent's complete FY26 balance sheet and tie it to primary filings.
- [ ] Complete fair-value work, deferred tax and PPA.
- [ ] Complete the opening pro forma balance sheet and three linked statements.
- [ ] Build gross debt, cash, refinancing, interest, fees and repayment schedules.
- [ ] Source bidder EBITDA before calculating leverage.
- [ ] Standardise peer financials and source raw betas.
- [ ] Reconcile statutory / adjusted EPS and link PPA / financing costs.
- [ ] Validate synergies, implementation costs and downside cases.
- [ ] Close all source and model-control items or disclose them clearly.

## 6. Publication statement

The v9 working draft is more complete than v8 as a **takeover valuation and illustrative accretion / dilution model**, but it is not a completed merger model, fairness opinion, fully validated investment-banking transaction model or investment recommendation. It should remain labelled **In development** until the release gates above are resolved.
