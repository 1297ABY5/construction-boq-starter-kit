# Construction & Interiors BOQ Starter Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made for](https://img.shields.io/badge/for-contractors%20%7C%20fit--out%20%7C%20interior%20design-blue.svg)](#who-this-is-for)

Free, open-source CSV templates and Markdown checklists for **global construction, fit-out and interior design teams**. They cover the commercial side of a project: building a Bill of Quantities (BOQ), costing materials and labour, checking a BOQ before you submit a price, tracking variation orders, and closing out the project at handover.

No sign-up, no email gate, no region-specific assumptions. Works with any measurement system, cost classification or contract form. The CSV example columns are labelled USD only to make the sample data clear; replace them with your own currency.

## Contents

- [Who this is for](#who-this-is-for)
- [What's included](#whats-included)
- [Quick start](#quick-start)
- [The project control workflow](#the-project-control-workflow)
- [How the BOQ columns are calculated](#how-the-boq-columns-are-calculated)
- [How to use these well](#how-to-use-these-well)
- [Contributing](#contributing)
- [License](#license)

## Who this is for

- Contractors and fit-out companies preparing BOQs and priced proposals
- Quantity surveyors, estimators and project managers checking costs and changes
- Interior designers and design studios pricing and controlling their own projects
- Small developers and business owners who want to understand a contractor's BOQ

## What's included

| File | Use it when… | Time to complete |
|---|---|---|
| [`templates/boq-cost-estimation-starter.csv`](templates/boq-cost-estimation-starter.csv) | You are building or checking a BOQ with material and labour costs per line | 1–3 hours, depending on project size |
| [`checklists/pre-tender-boq-audit-checklist.md`](checklists/pre-tender-boq-audit-checklist.md) | Before you submit a price: quantity takeoff, exclusions, contingency, escalation and subcontractor quotes | 45–90 min |
| [`templates/variation-order-change-log.csv`](templates/variation-order-change-log.csv) | During the project, to record every change, its cost and schedule impact, and its approval status | Ongoing |
| [`checklists/project-handover-and-snag-checklist.md`](checklists/project-handover-and-snag-checklist.md) | Before and at handover: quality inspection, snag/punch list, as-built documents, warranties and retention | Used across the close-out period |

All rows in the CSV templates are **example data** and are labelled as such. Replace them with your own items and rates.

## Quick start

```bash
git clone https://github.com/1297ABY5/construction-boq-starter-kit.git
cd construction-boq-starter-kit
```

Or open any file above and click **Raw** to copy it. The CSVs open in Excel, Google Sheets, LibreOffice or Numbers.

1. **Price the work** with the [BOQ cost estimation starter](templates/boq-cost-estimation-starter.csv). Enter quantities and unit costs; the subtotal and total columns show the formulas to use.
2. **Check before you submit** using the [pre-tender BOQ audit checklist](checklists/pre-tender-boq-audit-checklist.md).
3. **Track changes** during construction in the [variation order change log](templates/variation-order-change-log.csv).
4. **Close out** with the [project handover and snag checklist](checklists/project-handover-and-snag-checklist.md).
5. Replace every placeholder in `[square brackets]` with real details and delete any section that doesn't apply.

## The project control workflow

```
 Drawings & specifications ──► Quantity takeoff ──► BOQ with material & labour costs ──► Pre-tender audit ──► Submit price ──► Variation order log ──► Handover, snags & retention
```

## How the BOQ columns are calculated

| Column | Formula used in the example rows |
|---|---|
| Line Subtotal USD | Quantity × (Material Unit Cost + Labor Unit Cost) |
| Total Line Cost USD | Line Subtotal + (Quantity × Material Unit Cost × Waste %) |

In this template, **waste is applied to the material cost only**, because it covers offcuts, breakage and ordering allowance. If your business applies waste or an allowance differently (for example to labour as well), change the formula and note it in the Notes column so reviewers know which method you used.

Some tips:

- **Units:** use consistent units such as `m2`, `m3`, `lm` (linear metre), `no.` (number) or `item`. If you work in imperial units, use `sq ft`, `lf` and so on throughout.
- **Provisional sums:** mark allowances that will be firmed up later (for example FF&E) in the Notes column.
- **Overheads and profit** are not included in the example lines. Add them as separate lines or as a percentage at the bottom, and state which approach you used.
- **Taxes** are not included. Add them according to the rules that apply where the project is delivered.

## How to use these well

- **Measure from the latest drawings.** Record the drawing revision you measured from, so a later revision can be compared.
- **Write down exclusions.** Many disputes start with something one party assumed was included.
- **Get changes approved in writing before doing the work** where your contract requires it, and keep the variation log up to date.
- **Keep one version of the truth.** Store the current BOQ and variation log in one shared location with clear version names.
- **Follow your contract.** Payment, variation and retention rules depend on the contract and local law; these templates are a record-keeping aid, not a substitute for them.
- **Safety first on site.** Inspections and snagging should follow the site's health and safety requirements.

## Contributing

Contributions from anywhere in the world are welcome: better wording, translations, new checklists, or lessons from real (anonymised) projects. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © 2026 Rustic Ridge. Use, adapt and share freely, including commercially. Templates are not engineering, quantity surveying, legal or financial advice.

## Free printable companion

Before your estimators spend time on quantity takeoff and pricing, it helps to decide whether the tender is worth bidding on. The free [Bid/No-Bid Decision Checklist (Tender & RFP)](https://rusticridge.gumroad.com/l/free-bid-no-bid-checklist?utm_source=github&utm_medium=readme&utm_campaign=free_checklist) is a 2-page PDF ($0) for that earlier decision. It uses 5 knockout checks and 12 weighted criteria, then records GO, CONDITIONAL or NO-GO. If you decide to price the work, continue with the [pre-tender BOQ audit checklist](checklists/pre-tender-boq-audit-checklist.md) in this repo. The checklist is a quick-start companion. The full Tender & RFP Bid-Winning Operating System is one of the 10 toolkits in the [$149 All-Access Bundle](https://rusticridge.gumroad.com/l/all-access-bundle?utm_source=github&utm_medium=readme&utm_campaign=construction-boq-starter-kit).

---

<sub>

**Want the full Excel/PDF toolkit?** These starters cover the essentials. From [Rustic Ridge](https://rusticridge.gumroad.com?utm_source=github&utm_medium=readme&utm_campaign=construction-boq-starter-kit): the paid [Construction & Interiors BOQ, Costing & Project Control Toolkit](https://rusticridge.gumroad.com/l/construction-boq-toolkit/LAUNCH25?utm_source=github&utm_medium=readme&utm_campaign=construction-boq-starter-kit), also available on [Payhip](https://payhip.com/b/Rc758?utm_source=github&utm_medium=readme&utm_campaign=construction-boq-starter-kit). Use code `LAUNCH25` for 25% off. Want all 10 toolkits? Get the [$149 All-Access Bundle](https://rusticridge.gumroad.com/l/all-access-bundle?utm_source=github&utm_medium=readme&utm_campaign=construction-boq-starter-kit).

</sub>
