# Juniper Hollow — Living AI Product Strategy

> Pilot an AI-assisted importer for one RV park site-inventory CSV format. Help operators reach a correctly mapped preview without staff help, while keeping live writes behind deterministic validation and explicit operator approval.

## Strategy at a Glance

| Component | Status | Key artifacts |
| --- | --- | --- |
| The Bet · M1 | Committed; pilot unvalidated | [Diagnostic](01-the-bet/diagnostic.md) · [Prototype](01-the-bet/prototype.md) |
| The Moat · M2 | Committed; no compounding loop active | [Flywheel](02-the-moat/data-flywheel.md) · [Kill switch](02-the-moat/kill-switch.md) |
| The Margin · M3 | Committed; modeled estimates | [Cost curve](03-the-margin/cost-curve.md) |
| The Contract · M4 | Committed; targets not measured | [Golden dataset and contract](04-the-contract/golden-dataset.md) |
| The Guardrails · M5 | Committed; proposed pilot controls | [Compounding and governance](05-the-guardrails/compounding-system.md) |
| The Pitch · M6 | Complete; pilot proposed | [Evaluation, roadmap and pitch](06-the-pitch/roadmap.md) |

## The Bet (M1)

- **Product:** Juniper Hollow connects RV park websites, bookings, and park management. The proposal is a mapping copilot, not an autonomous importer.
- **Vulnerability:** Contextual moat 3/5, data advantage 1/5, platform exposure 2/5. Overall confidence: medium. Competitors may match basic mapping before Juniper Hollow learns from corrections.
- **Test:** Five RV park owners use representative, anonymized exports. After one improvement, stop this version if fewer than four reach a correctly mapped preview within 10 minutes without staff help. An incorrect site number, site type, or hookup mapping fails the attempt.

## The Moat (M2)

- **Flywheel:** 4/20 today. Staff correct errors, but verified mappings aren't reused. Start with versioned, format-specific suggestions and regression tests. Track corrections per completed import and time to a booking-ready setup separately.
- **Threat and response:** A vertical competitor can copy the mapping UI. A harder-to-copy advantage would combine verified import knowledge with integrated booking and website workflows, attribution, and support. That is a hypothesis, not a proven moat.
- **Portability:** Partial. A fallback outside Notion appears feasible but has not been demonstrated within 48 hours. Rehearse it with portable instructions and anonymized fixtures.

## The Margin (M3)

- **Pricing:** $3 per short-term reservation or $3 per month per long-term reservation. Standard import is bundled; a $250 one-time fee for complex migration is a pricing test, not an established price.
- **Model:** $909 for a full month of bookings at a modeled 150-site park. Planning assumptions include 40% occupancy, $50/hour staff cost, 60 → 10 staff minutes per standard import, and 20 model calls at $0.05 blended per call ($1 per import). The planned call mix is 60% small, 20% mid, and 20% frontier.
- **Stress test:** Modeled gross margin moves from 83.5% to 88.0%, or 87.8% at 3× inference cost. This is a partial comparison that omits hosting and transaction costs, not actual company gross margin. Measure staff minutes and first-month booking revenue in the pilot.

## The Contract (M4)

- **Release gate:** Pass all 10 golden cases, including three adversarial cases, before prompt or model changes ship. Pilot targets: ≥95% correct sampled field decisions, zero invented critical values, and ≤10s p95 preview latency for supported CSVs up to 200 site rows.
- **User control:** Show source evidence in preview, route ambiguity to the operator, and never let high confidence or approval bypass validation. Only the import service writes approved, validated rows.

## The Guardrails (M5)

- **Compounding:** 0 of 3 loops compound today. Give Product ownership of correction triage and Engineering ownership of versioned rules and regression tests. Keep park-specific corrections park-scoped.
- **Governance:** Six autonomy boundaries, six escalation triggers, and three audit checkpoints (pre-release, weekly, monthly). No autonomous agent, guest or payment processing, or claims of booking readiness. Regulatory and vendor-data checks are pre-pilot work.
- **Shadow AI audit:** Zero confirmed customer workarounds, five hypotheses, and unknown frequency and spend. Validate through onboarding walkthroughs and support follow-ups before making roadmap commitments.

## The Pitch (M6)

- **Evaluation:** 3/5. The strategy supports a bounded validation pilot, not a rollout. Defensibility and impact at scale are the least proven areas.
- **Roadmap:** Prepare one export format and its tests; validate usability, correction reuse, and actual delivery costs; explore more formats only after the first meets the gates.
- **Decision requested:** CEO + Leadership approval for a proposed two-month pilot, capped at $15,000 including allocated staff time, with three part-time contributors and no new hires. Return with a go/no-go decision based on measured results.
- **Artifacts:** [AI evaluation](06-the-pitch/roadmap.md#ai-evaluation) · [Roadmap](06-the-pitch/roadmap.md#roadmap) · [Board pitch](06-the-pitch/roadmap.md#board-pitch) · [M1 Baseline vs. Now](06-the-pitch/roadmap.md#m1-baseline-vs-now)
