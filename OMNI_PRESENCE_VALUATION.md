# Omni Presence 1.1 — Material Valuation and Action-Token Ledger

**Valuation date:** August 28, 2026  
**Asset evaluated:** `README.md`, commit `331e5ea794057c5cc81faa318b65e12707da83e0`  
**Purpose:** Establish a reproducible internal valuation for repository and website material and a ledger method for compensated or collectible actions.

## Direct valuation

The recommended provisional cost-basis value of the Omni Presence 1.1 specification is:

> **2,000 Infinity units**

This amount is a rounded internal ledger estimate based on modeled U.S. replacement labor. It is not an appraisal, guaranteed selling price, government obligation, security, legal-tender value, or proof that any outside party owes payment.

If the Infinity accounting policy defines one Infinity unit as one U.S. dollar of internal project value, the corresponding internal book amount is **2,000 Infinity units / $2,000 modeled cost basis**. That accounting convention does not by itself make the unit redeemable for dollars or establish a market exchange rate.

## Why the cost method is used

The World Intellectual Property Organization describes three core ways to value early-stage intellectual property:

1. **Cost approach** — creation cost or the cost to replace an asset with comparable utility.
2. **Market approach** — prices from sufficiently comparable actual transactions.
3. **Income approach** — risk-adjusted future cash flows attributable to the asset.

The Omni Presence specification is an early-stage concept document. There is not yet a verified comparable sale, executed government contract, deployed user base, or attributable cash-flow history. The cost approach is therefore the only method presently supported by enough evidence to produce a number.

The market and income approaches should remain **unproven** until documented transactions, licenses, usage, savings, or revenue exist.

## Reproducible calculation

The model uses 2,080 work hours per year to convert annual wage benchmarks to hourly amounts. Hours below are replacement-effort assumptions for recreating a comparable specification; they are not a claim about elapsed chat time.

| Work package | Modeled hours | Benchmark occupation | May 2025 median annual wage | Derived hourly wage | Extended cost |
| --- | ---: | --- | ---: | ---: | ---: |
| Product concept and systems framing | 8 | Computer systems analyst | $105,850 | $50.89 | $407.12 |
| Technical architecture and data contracts | 10 | Software developer | $135,980 | $65.38 | $653.80 |
| Specification writing and organization | 8 | Technical writer | $90,390 | $43.46 | $347.68 |
| Verification, risk review, and acceptance criteria | 4 | Software QA analyst/tester | $104,300 | $50.14 | $200.56 |
| **Direct replacement labor** | **30** |  |  |  | **$1,609.16** |
| Disclosed project overhead allowance |  | Internal assumption: 25% |  |  | **$402.29** |
| **Modeled replacement cost** |  |  |  |  | **$2,011.45** |
| **Rounded ledger value** |  |  |  |  | **2,000 Infinity units** |

Calculations:

```text
hourly wage = annual median wage / 2,080
extended cost = modeled hours × derived hourly wage
overhead allowance = direct replacement labor × 25%
rounded ledger value = modeled replacement cost rounded to nearest 100
```

The 25% allowance is an explicit project policy assumption for coordination, tooling, administration, and revision—not a Bureau of Labor Statistics rate. It may be changed, but each ledger entry must preserve the rate used at the time.

## Reasonable range

Because the modeled hours are estimates rather than contemporaneous time records, a range is more honest than a single precise figure:

| Scenario | Interpretation | Provisional value |
| --- | --- | ---: |
| Low | Existing concept is supplied and only concise rewriting is required | 1,200 Infinity units |
| Base | Full 30-hour multidisciplinary replacement model above | 2,000 Infinity units |
| High | Additional interviews, comparable-product analysis, security review, and revisions | 3,200 Infinity units |

The base figure is the recommended ledger amount until better evidence replaces the assumptions.

## What can increase the value later

The ledger must not increase merely because the idea sounds powerful. Increases require evidence such as:

- A signed license or procurement agreement
- A comparable arm's-length sale
- A deployed implementation with verified users
- Measured labor savings or avoided repair costs
- Attributable subscription, licensing, or service revenue
- Independently verified performance improvements
- Registered or contractually protected rights where relevant
- Documented demand from multiple potential adopters

Once attributable cash flow exists, an income-based valuation can be calculated with explicit adoption probabilities, operating costs, risk, useful life, and discount rate. Until then, future utility belongs in scenario analysis, not booked value.

## Government utility model

Government-funded public access is a possible purchasing model, but it does not create an automatic receivable. A collectible amount begins only when an authorized public body accepts a grant, purchase order, contract, license, cooperative agreement, or other valid obligation.

For public procurement, proposed prices should be supported by cost or price analysis. The Federal Acquisition Regulation distinguishes:

- **Price analysis:** evaluating the proposed overall price without separately analyzing every cost element.
- **Cost analysis:** evaluating the reasonableness of individual cost elements.

This ledger can provide supporting documentation, but the contracting authority determines whether a price is fair and reasonable.

## Action tokens

An **action token** is an evidence record for one attributable step used in creating, repairing, operating, or commercializing a product. It is not automatically currency and does not automatically create a debt.

Each token must include:

```json
{
  "action_token_id": "AT-generated-unique-id",
  "project": "Omni-Presence",
  "source_project": null,
  "actor_type": "human|organization|software_service|public_source",
  "actor_id": "verified-ledger-party-id",
  "action": "specific work performed",
  "evidence": {
    "commit": "git-commit-sha",
    "file": "repository/path",
    "source_url": null,
    "timestamp": "ISO-8601"
  },
  "rights_basis": "owner|employee|contract|license|open-source|public-domain|permission",
  "pricing_method": "actual-cost|replacement-cost|license|revenue-share|zero-cost-attribution",
  "quantity": 1,
  "unit_rate_infinity": 0,
  "gross_infinity": 0,
  "payable_status": "unpriced|proposed|approved|invoiced|paid|disputed|not-payable",
  "counterparty_acceptance": null,
  "duplicate_of": null,
  "notes": ""
}
```

## Ledger rules

1. **Evidence first.** Every priced token must point to a commit, accepted work record, invoice, license, or other inspectable evidence.
2. **Attribution is not payment.** A source can receive credit while the monetary amount remains zero or unpriced.
3. **No automatic debt.** A payable requires a rights basis, agreed rate or valid policy, identified payer, and acceptance.
4. **No double counting.** A reused Forknight step may be linked to its original token, but the original creation cost cannot be charged repeatedly as new labor.
5. **Separate reuse fees.** If a license permits a per-use fee, record that fee separately from creation labor.
6. **Respect licenses.** Open-source, public-domain, and third-party material must retain its applicable license and attribution.
7. **Human and service costs differ.** Human creative labor, software-service charges, hosting, and API costs receive separate tokens.
8. **AI output needs ownership review.** Record the human direction, service used, resulting commit, applicable service terms, and any third-party inputs; do not invent a human author or creditor.
9. **Internal value is not cash.** Infinity-unit book entries remain internal unless a lawful redemption or payment agreement says otherwise.
10. **Corrections remain visible.** Reversals use a new correcting entry linked to the original; historical records are not silently overwritten.

## Omni Presence 1.1 opening ledger

This is a valuation allocation, not a final payment instruction. Party identities, agreements, actual hours, and rights must be verified before any amount becomes payable.

| Token | Attributable action | Pricing basis | Proposed Infinity amount | Current status |
| --- | --- | --- | ---: | --- |
| OP-1.1-001 | Original product intent: quiet settings-level interface intelligence | Systems-framing replacement cost | 400 | Proposed; recipient and rights verification required |
| OP-1.1-002 | Technical architecture, risk classes, Rivet System, and data contracts | Software-architecture replacement cost | 650 | Proposed; human/service allocation unresolved |
| OP-1.1-003 | Structured 327-line specification drafting | Technical-writing replacement cost | 350 | Proposed; human/service allocation unresolved |
| OP-1.1-004 | Verification logic, limitations, and acceptance criteria | QA replacement cost | 200 | Proposed; human/service allocation unresolved |
| OP-1.1-005 | Coordination, tooling, administration, and revision allowance | Disclosed 25% overhead assumption | 400 | Proposed; actual-cost reconciliation required |
| **Total** |  |  | **2,000** | **Provisional book value; not yet payable** |

## Reused work from Forknight or another project

When Omni Presence uses a step originating elsewhere, create a reuse record rather than pretending the work was newly created:

```json
{
  "action_token_id": "AT-OMNI-REUSE-generated-id",
  "project": "Omni-Presence",
  "source_project": "Forknight",
  "action": "description of reused step",
  "evidence": {
    "source_commit": "original-commit-sha",
    "destination_commit": "omni-commit-sha"
  },
  "original_action_token": "AT-FORKNIGHT-original-id",
  "pricing_method": "zero-cost-attribution|license|incremental-adaptation-cost",
  "gross_infinity": 0,
  "payable_status": "unpriced"
}
```

Charge only one or more of the following when supported:

- An agreed reuse or license fee
- New adaptation labor
- Verification labor for the new context
- Hosting, API, or deployment cost caused by the reuse

Do not charge the full original creation cost again unless the governing agreement explicitly licenses each use that way.

## Sources

- [WIPO — IP valuation methods](https://www.wipo.int/web-publications/intellectual-property-valuation-basics-for-technology-transfer-professionals/en/3-ip-valuation-methods.html): cost, market, income, and advanced valuation approaches.
- [WIPO — Cost method](https://www.wipo.int/web-publications/intellectual-property-valuation-basics-for-technology-transfer-professionals/en/4-the-cost-method.html): creation and replacement cost concepts.
- [WIPO — Market approach](https://www.wipo.int/web-publications/intellectual-property-valuation-basics-for-technology-transfer-professionals/en/5-the-market-approach.html): comparable-transaction requirements and limitations.
- [WIPO — Income approach](https://www.wipo.int/web-publications/intellectual-property-valuation-basics-for-technology-transfer-professionals/en/6-the-income-approach.html): expected cash-flow valuation and its assumptions.
- [U.S. Bureau of Labor Statistics — Technical Writers](https://www.bls.gov/ooh/media-and-communication/technical-writers.htm): May 2025 median annual wage of $90,390.
- [U.S. Bureau of Labor Statistics — Software Developers and QA Analysts](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm): May 2025 medians of $135,980 for software developers and $104,300 for QA analysts/testers.
- [U.S. Bureau of Labor Statistics — Computer Systems Analysts](https://www.bls.gov/ooh/computer-and-information-technology/computer-systems-analysts.htm): May 2025 median annual wage of $105,850.
- [Federal Acquisition Regulation 15.404-1](https://www.acquisition.gov/far/15.404-1): government proposal price- and cost-analysis techniques.

## Review schedule

Revalue the asset only after a material event:

- An executed license, sale, procurement, or grant
- A working release
- Reliable usage or savings measurements
- A material rights or ownership change
- A comparable transaction with usable terms
- Twelve months since the last valuation

Every revision must preserve the prior valuation, identify changed assumptions, and link to the new evidence.
