# Juniper Hollow — Cost Curve & Pricing Strategy

**Scope:** One standard CSV import for a representative RV park in its onboarding month. This is a planning scenario, not actual company margins or vendor pricing.

## Packaging decision

- **Leader:** Integrated booking and reservation management for RV parks.
- **Filler:** AI-assisted self-serve onboarding for standard CSV imports.
- **Killer:** Assisted migration for messy exports or multiple data sources that require manual review.
- **Killer usage %:** 20% of newly onboarding parks (unvalidated planning estimate).
- **Bundle or add-on:** Bundle standard self-serve onboarding. Offer complex migration as a one-time paid add-on.

## Cost Model

### Feature clusters and inference cost

| Feature cluster | Complexity | Model tier and candidate | Cost/request | Volume share | Weighted cost/request |
| --- | --- | --- | ---: | ---: | ---: |
| Map familiar CSV columns | Simple | Small — GPT-5 nano | $0.01 | 60% | $0.006 |
| Interpret ambiguous fields and inconsistent values | Medium | Mid — GPT-5 mini | $0.04 | 20% | $0.008 |
| Resolve conflicting mappings or unusual layouts | Complex | Frontier — GPT-5 | $0.18 | 20% | $0.036 |
| **Blended** | | | | **100%** | **$0.050** |

**Inference per standard import:** 20 requests × $0.05 = **$1.00**. The request count is informed by the back-and-forth in the current staff-led workflow; it is not measured self-serve API usage. The split and tier costs are planning allowances, not vendor quotes.

### Revenue and delivery assumptions

- **Revenue:** 150 sites × 40% occupancy = 60 occupied sites on an average night. At a 55% long-term / 45% short-term mix, 33 long-term reservations × $3/month = $99. The remaining 27 occupied sites × 30 nights ÷ 3 nights per short-term stay = 270 reservations × $3 = $810. **Total: $909 for a full month of bookings.** A partial first month can earn less.
- **Routine support:** 2 hours per park per month × $50/hour = **$100** in both cases.
- **Standard onboarding labor:** 60 minutes today (**$50.00**) versus 10 minutes on average with self-serve (**$8.33**), including imports that need no team assistance. The $50/hour labor rate and the 10-minute target are planning assumptions.
- **Excluded:** Hosting and absorbed transaction costs. Current staff-side AI subscription costs are not allocated to individual imports. The model does not include fees or delivery costs for complex migrations.

## Cascading Strategy

- **Triage model:** GPT-5 nano (candidate).
- **Frontier model:** GPT-5 (candidate); GPT-5 mini is the intermediate tier.
- **Routing rule:** Reuse confirmed mappings without an AI call where possible. Start with the small model for familiar fields, escalate ambiguous fields to the mid-tier model, and reserve the frontier model for unresolved conflicts. Send mappings that still fail validation to a person rather than importing them.
- **Expected cascade ratio:** 80% non-frontier / 20% frontier (60% small, 20% mid, 20% frontier). Shares are of model calls, not imports. At this split, frontier accounts for 72% of modeled inference spend.

## Pricing Model

| Field | Decision |
| --- | --- |
| Strategy | **Penetrate:** bundle standard self-serve onboarding to make switching easier. |
| Unit of work | One completed complex migration: data imported and verified, and the park ready to take bookings. |
| Base fee | $0/month **in new AI fees**. Existing reservation pricing is unchanged. |
| Usage price | Test a **one-time $250 fee per completed complex migration**. No charge per AI prompt or retry. |
| Current pricing | $3 per short-term reservation; $3 per month per long-term reservation. |
| Proposed AI pricing | Standard CSV onboarding included; assisted complex migration sold separately. |
| Model | Outcome-based migration add-on; core reservation pricing remains usage-based. |

**Labor test:** At an assumed three hours of hands-on work and $50/hour, a complex migration costs $150 in labor, leaving $100 of the test fee before inference and other direct costs. Validate staff time and willingness to pay before setting a final rate.

## Stress Tests

All figures are per park in its onboarding month. Revenue and non-inference costs are held constant to isolate each stress. The 2× case doubles AI requests, not staff time or routine support.

| Calculator line | Base case | +50% inference cost | 3× inference cost | 2× AI requests |
| --- | ---: | ---: | ---: | ---: |
| AI requests | 20 | 20 | 20 | 40 |
| Blended cost per request | $0.05 | $0.075 | $0.15 | $0.05 |
| Modeled COGS | $109.33 | $109.83 | $111.33 | $110.33 |
| Revenue, full month of bookings | $909.00 | $909.00 | $909.00 | $909.00 |
| Modeled gross profit | $799.67 | $799.17 | $797.67 | $798.67 |
| Modeled gross margin | 88.0% | 87.9% | 87.8% | 87.9% |

Tripling inference adds $2 per park in this scenario. The bigger risk is failing to reduce staff time or creating rework. Track reviews and retries separately so the next model can account for usage and labor rising together.

## Board One-Pager

**Recommendation:** Pilot standard CSV self-serve onboarding at no extra charge. Keep reservation pricing unchanged and test a $250 one-time fee for assisted complex migrations.

| Per park in its onboarding month | Today: staff-led import | Proposed: self-serve import | Change |
| --- | ---: | ---: | ---: |
| Reservation revenue, full month of bookings | $909.00 | $909.00 | — |
| Routine support | $100.00 | $100.00 | — |
| Hands-on onboarding labor | $50.00 | $8.33 | −$41.67 |
| AI inference | Not separately allocated | $1.00 | +$1.00 modeled |
| **Total modeled COGS** | **$150.00** | **$109.33** | **−$40.67** |
| **Modeled gross profit** | **$759.00** | **$799.67** | **+$40.67** |
| **Modeled gross margin** | **83.5%** | **88.0%** | **+4.5 percentage points** |

**Why it works:** Reducing hands-on setup from 60 to 10 minutes drives the improvement. At 3× inference cost, modeled gross profit remains $38.67 higher per standard import. The case does not rely on migration fees, faster activation, or improved retention.

**Pilot and downside protection:** Start with one common CSV format. Measure hands-on minutes per import, time to booking-ready, and mapping errors that require rework. Keep human review for uncertain mappings. If staff time does not fall or errors increase, fix the workflow before expanding it.
