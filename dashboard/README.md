# ITR-2 LTCG Dashboard

A single-file, offline calculator for **Long-Term Capital Gains (LTCG)** as reported in
**ITR-2** (the form for individuals/HUFs with salary + capital gains and no
business income). Open [`itr2-ltcg.html`](itr2-ltcg.html) in any browser — no
server, no build step, no network. Your numbers never leave the page.

It encodes the LTCG rules from the `itr-india` skill's
[`capital-gains-other-sources.md`](../skills/itr-india/references/capital-gains-other-sources.md)
and [`tax-regimes-and-slabs.md`](../skills/itr-india/references/tax-regimes-and-slabs.md).

## What it computes

| Head | Rule applied |
|---|---|
| **§112A** (listed equity / equity MF / business-trust units, STT paid, > 12 mo) | 12.5% on/after 23-Jul-2024 (10% before), after the **₹1,25,000** annual exemption |
| **Grandfathering** (acq. before 1-Feb-2018) | cost = max(actual cost, min(FMV-31-Jan-2018, sale value)) |
| **§112** (land/building, unlisted shares, debt, gold, bonds) | 12.5% without indexation; **resident individual/HUF** property acquired before 23-Jul-2024 may opt for **20% with indexation** — the dashboard flags the lower of the two using the CII table |
| **Loss set-off** | current + brought-forward **LTCL only against LTCG**; **STCL against any CG**; unabsorbed LTCL carried forward 8 years |
| **Resident basic-exemption relief** | shortfall of (basic limit − other slab income) reduces taxable LTCG (residents only) |
| **Surcharge** | capped at **15%** on §111A/§112A/§112 gains; **4% cess** on tax + surcharge |
| **No §87A rebate / no Chapter VI-A deduction** | against special-rate LTCG |
| **Quarterly breakup** | gains split by accrual quarter for §234C advance-tax interest |

## Use

1. Set the assessment year, residential status, age band, regime, and your other
   (slab-rated) income.
2. Add one row per scrip/asset under §112A and §112. Enter exact **sale dates** so
   each row picks the correct rate around the 23-Jul-2024 change. Tick the
   grandfathering box for pre-1-Feb-2018 equity and enter the 31-Jan-2018 FMV.
3. Enter any STCL / current LTCL / brought-forward LTCL to set off.
4. Read the live computation on the right, expand the quarterly breakup and the
   "rules applied" panel, and **Print / PDF** the result for your records.

Click **Load worked example** to see a populated case.

## Disclaimer

Not professional tax advice. Rules change every assessment year — re-confirm the
current-year rates, the ₹1,25,000 exemption, the CII, surcharge thresholds and the
23-Jul-2024 change against [incometax.gov.in](https://www.incometax.gov.in) before
filing. This tool covers the LTCG heads only; your total tax also depends on slab
income, other special-rate income (STCG 111A, VDA 115BBH), TDS and 234B/234C
interest. The taxpayer remains responsible for the figures filed.
