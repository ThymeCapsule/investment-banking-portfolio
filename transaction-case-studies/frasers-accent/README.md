# Frasers Group / Accent Group — Takeover Valuation and Merger Analysis

<sub>FLAGSHIP TRANSACTION CASE STUDY · IN DEVELOPMENT</sub>

## Case question

Assess Frasers Group's A$0.65 per-share cash offer for the shares in Accent Group that it does not already own. What is the offer's implied valuation, how does it compare with Accent's standalone value under different operating scenarios, and what would the acquisition do to Frasers' earnings and capital structure?

## Transaction snapshot

- Frasers launched an unconditional, all-cash on-market offer at **A$0.65 per Accent share** on 15 June 2026.
- Frasers declared A$0.65 **best and final** on 28 October 2026; it stated that the consideration would not be increased. [Frasers announcement — best and final offer price](https://cdn-api.markitdigital.com/apiman-gateway/ASX/asx-research/1.0/file/2924-03154131-2A1706534).
- The workbook records Frasers' holding as **150.296m shares / approximately 25.00%**. The source register and check notes refer to Form 604 notices dated 19 and 20 November 2026; reconcile the notice date against the original filing before final release. [Form 604 — change in substantial holding](https://company-announcements.afr.com/asx/ax1/49071131-e463-11f1-a91c-125e5cae6bdb.pdf).
- The offer period has been extended to **29 January 2027**. [Offer-period extension report](https://insideretail.com.au/business/financial/frasers-extends-offer-for-accent-group-shareholders-in-takeover-bid-202609).
- Accent's Independent Board Committee recommends that shareholders reject the offer. [Accent target statement and shareholder information](https://www.accentgr.com.au/investor/target-statement).

The A$0.65 offer price is not a live market price or a confirmed transaction outcome. The offer remains subject to its stated period and applicable takeover mechanics.

## Published working model

**[Download the Frasers–Accent takeover model v8](Frasers_Accent_Takeover_Model_v8.xlsx)**

The v8 workbook is stored in this repository. It contains 24 worksheets covering transaction assumptions, consideration, standalone historicals and forecasts, DCF valuation, trading comparables, precedent references, offer-premium analysis, ownership thresholds, synergies, illustrative merger economics, accretion / dilution, source notes and model controls.

The workbook is a **takeover valuation and illustrative accretion / dilution model**, not a complete integrated merger model.

### Selected model outputs

At the workbook's **13 November 2026** valuation date and selected base scenario:

| Metric | Model output |
|---|---:|
| Offer price | A$0.65 / share |
| Low-case DCF | A$0.73 / share |
| Base-case DCF | A$0.99 / share |
| High-case DCF | A$1.40 / share |
| Base-case WACC | 12.05% |
| Base-case terminal value / enterprise value | 66.0% |
| Illustrative FY+1 accretion | 5.2% |
| Illustrative FY+2 accretion | 6.4% |
| Illustrative FY+3 accretion | 7.9% |

These are model-derived outputs, not independently validated fair values or a fairness opinion. The DCF is particularly sensitive to terminal value, and the accretion analysis is not supported by a complete integrated pro forma balance sheet and three-statement forecast.

### Model-control status at v8

- Formula and programmed integrity checks return **OK**.
- The workbook reports **9 open source / methodology items**.
- The separate controls sheet reports **4 open items**, including the unresolved consideration reconciliation, missing peer beta inputs and missing Accent book net assets.
- The integrated balance sheet and three-statement cash flow are **not built**.
- The headline maximum payable of approximately A$315.8m exceeds the basic-share cost of approximately A$301.3m by A$14.5m. The implied 22.3m additional securities have not been verified and remain excluded from the model's per-share share count.

Mechanical checks do not validate the quality of assumptions, source interpretation or accounting treatment.

## Priority work remaining

1. Reconcile the bidder's headline maximum consideration to the bidder's statement, basic shares, options and other securities. Do not treat the implied 22.3m residual securities as confirmed dilution.
2. Reconcile the Form 604 notice date and standardise the ownership source note across the workbook.
3. Resolve contradictory market-data commentary: the market input values are recorded as refreshed to 13 November, while one source-note cell still says Frasers' share price, FX and the Australian 10-year yield remain dated 21 October.
4. Complete peer beta sourcing and document the equity risk premium, size premium, cost of debt and gearing assumptions.
5. Populate Accent's book net assets and complete purchase-price allocation, including identifiable intangible assets, deferred tax and goodwill.
6. Build sources and uses, a detailed debt schedule, integrated buyer / target forecasts, a pro forma balance sheet and cash flow statement.
7. Reconcile statutory and adjusted EPS bases; expand synergy timing, probability weighting, integration costs and break-even analysis.
8. Standardise trading comparables and expand the precedent set, with consistent reporting periods and lease treatment.

## Required conclusion format

The final case study will answer:

1. What is the undisturbed share price and offer premium?
2. What equity value and enterprise value does the offer imply?
3. What does the standalone DCF and trading-comparables analysis indicate?
4. What are the key strategic and financial reasons for / against the transaction?
5. How do cash, debt and any scrip funding affect pro forma EPS and leverage?
6. What synergies are required for EPS neutrality and what is the downside if they are delayed or not achieved?
7. Which assumptions and transaction terms are most important to the valuation?

## Release status

**In development.** The workbook is published as v8 for transparency, but transaction consideration, accounting, source consistency, peer calibration and integrated merger-model scope remain subject to validation. No fairness opinion, investment recommendation or price target is expressed.

Independent educational modelling work only.


## v9 working revision — 4 December 2026

A v9 working revision has been prepared with four additional schedules:

- **Acquisition_Accounting:** control assessment, previously held interest remeasurement, NCI, purchase-price allocation, deferred tax, goodwill and post-acquisition amortisation. Control is a manual IFRS 10 assessment; a 26% holding is not treated as automatic control.
- **Integrated_Model:** linked income-statement and cash-flow framework, opening balance-sheet input map and forecast roll-forwards. It remains explicitly **OPEN** because the source workbook does not yet contain the full opening balance sheet and supporting debt / fixed-asset schedules.
- **Funding_Returns:** sources-and-uses funding bridge, illustrative debt funding, five-year exit MOIC / IRR and explicit disclosure that bidder EBITDA is not sourced for leverage analysis.
- **Offer_Sensitivity:** offer-price sensitivity and a visible reconciliation of the A$14.5m headline-consideration difference / approximately 22.3m implied additional securities.

The v9 file is a **working draft**, not a final integrated merger model. Mechanical checks return OK, with **10 open source / methodology items** and **8 open model-control items**. The PPA and integrated balance sheet remain open pending source inputs and accounting judgements. The repository still contains the v8 workbook; the v9 workbook is supplied separately in this conversation and must be uploaded to the repository before this page can link to it.

The revised workbook has 28 worksheets and approximately 2,106 formula cells. No cached formula-error values or #REF! formulas were identified in the final recalculated file. These are mechanical checks only and do not validate assumptions or accounting judgements.
