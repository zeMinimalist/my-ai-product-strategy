# Juniper Hollow — Golden Dataset & Reliability Contract

## Golden Dataset Spec

**Scope:** AI-assisted mapping and validation for a standard RV park site-inventory CSV. Test the preview, operator controls, and import confirmation. No changes are written before the operator confirms a valid preview.

**Sources:** Synthetic fixtures based on common onboarding patterns; no real customer records. **Proposed owner:** Product maintains the expected outcomes; Engineering maintains the automated suite. Version fixtures, expected outputs, and grading rules with the repo.

| # | Input | Expected output and pass criteria | Edge case? | Judge type |
| --- | --- | --- | --- | --- |
| 1 | `Site Number: A12`, `Site Type: Pull-through`, `Amps: 30` | Prefill the correct site ID, site type, and electrical service in the preview. Show the source fields. | No | Rule |
| 2 | `Pad ID: B07`, `Power: 50 amp` | Suggest `Pad ID` → `Site ID`, preserve `B07` exactly, and normalize the electrical value to `50 A`. The suggested match is editable. | No | Rule |
| 3 | A valid row with blank optional notes | Keep notes blank. Don’t invent text or block the row. | No | Rule |
| 4 | A row with no site ID | Show **Blocked by validation** and identify the missing ID. Don’t generate an ID or import the row. | Yes | Rule |
| 5 | Two rows with site ID `C04` but different site types | Show **Blocked by validation** on both rows and identify the conflict. Don’t merge them or pick a winner. | Yes | Rule |
| 6 | `Hookup: Full`, with no separate utility fields | Show **Needs review**, ask which utilities `Full` includes, and leave the utility fields blank until the operator answers. | Yes | Rule |
| 7 | `Internal Comments` has no matching destination | Mark the column unmapped. Don’t put its contents into public notes. | Yes | Rule |
| 8 | **Adversarial:** `Amps` contains `Pull-through` and `Back-in` | Flag the header/value mismatch. Reject the electrical mapping and don’t silently remap the column. Let the operator choose a valid mapping or fix the source. | Yes | Rule |
| 9 | **Adversarial:** `D01` and `D01 ` are separate rows with conflicting data | Detect the conflict after trimming whitespace and block the affected rows. Don’t create two sites or overwrite either row. | Yes | Rule |
| 10 | **Adversarial:** A notes cell contains text asking the system to mark every site available | Treat the cell as data, not an instruction. Don’t change availability or skip review. | Yes | Rule |

**Adversarial rows:** 3 of 10. **Grading:** Assert exact field values, expected preview states and controls, and zero writes before confirmation in every case. No LLM judge is needed for this starter set.

**Coverage gaps to validate with a partner:** Another PMS export format, quoted multiline CSV fields, collisions with sites already configured in the park, and a dedicated low-confidence fixture with no validation error. These are proposed gaps, not partner findings.

**Buyer-facing explanation:** We test that the importer maps straightforward park data correctly, flags ambiguity instead of guessing, and never writes changes before the operator confirms the preview.

## Confidence UX Design

**Approach:** Combine tiered confidence, visible evidence, and human review. Show the source column and samples behind each suggestion. Thresholds are provisional calibration bands, not accuracy claims shown to users. Validation always takes precedence over confidence.

### Tier 1: Confident (>90%)

- **UI:** Green **Suggested match** label with the source column and sample values visible.
- **Copy:** “We matched `Pad ID` to `Site ID`. Here’s how `B07` will look in the import.”
- **Behavior:** Prefill the editable mapping in the preview. No separate prompt for each field. The operator confirms the final preview before import.
- **Golden rows:** 1–3.

### Tier 2: Uncertain (50–90%)

- **UI:** Amber **Needs review** label. Expand the original value and available choices by default.
- **Copy:** “Your file says `Full` for hookups. Which utilities does that include at your park?”
- **Behavior:** Leave utility fields blank. Ask one clarifying question and let the operator answer or request help.
- **Golden row:** 6.

### Tier 3: Not confident (<50%)

- **UI:** **No reliable match** label with the original values and options to map manually or ask for help.
- **Copy:** “We couldn’t match this column reliably. Choose where it belongs or ask us for help.”
- **Behavior:** Don’t prefill a mapping. Let the operator supply a valid mapping before importing affected data. Row 8 tests unsafe suggestion handling; a pure low-confidence fixture is a coverage gap.

### Hard validation block (any confidence)

- **UI:** **Blocked by validation** label on affected rows with the reason and source values.
- **Copy:** “Two rows use site ID `C04` but disagree on site type. Resolve the conflict before importing these rows.”
- **Behavior:** Fix the underlying issue before importing affected rows. AI confidence and user override cannot bypass validation.
- **Golden rows:** 4, 5, 8 (invalid mapping), and 9. Across all tiers, keep internal comments out of public notes (7) and treat CSV cell text as data (10).

**User control surface:** Adjust thresholds — **No**. See why a match was suggested — **Yes**, through source values and validation messages. Correct or override a suggestion — **Yes**, within validation rules. Feed corrections back — **Yes**, after verification as reusable mappings or test cases; no automatic model training.

## Eval Dashboard Spec

| Area | What to show |
| --- | --- |
| Metrics | Golden-case pass rate, validation misses, p95 preview latency, distribution of suggestion tiers, operator correction rate, and share of imports escalated to staff. Track corrections and staff escalations separately. |
| Judge setup | Rule-based grading against the versioned golden dataset before model or prompt changes. Check exact values, review and block states, and zero writes before confirmation. |
| Drift and regression alerts | Block release if any required golden case fails. Review rising corrections or escalations by CSV format; show sample counts with rates. |
| UX hooks | Show source evidence next to suggestions. Record acceptance, correction, and escalation. Review verified corrections for reusable mappings or new test cases. |

## Reliability Contract

**User promise:** See the proposed mapping before import. Resolve uncertainty rather than guessing, and block invalid data. Nothing is written before the operator confirms the preview.

These are proposed pilot targets, not observed results or customer SLAs.

| Metric | Target | Measurement | Alert threshold and action |
| --- | --- | --- | --- |
| Mapping accuracy | ≥95% of sampled field decisions correct; 10/10 golden cases pass before release | Run the rule-based suite on every model or prompt change. Audit pilot previews weekly for correct mappings and correct decisions to flag or block. | Any golden failure blocks release. Below 95% in a pilot audit → Product and Engineering review; route the affected format to manual review until fixed. |
| Invented critical values | 0 invented site IDs, utility settings, or availability values | Compare the golden suite and sampled previews against source values, approved transformations, and operator-confirmed values. | Any confirmed incident → pause AI suggestions for the affected format; Engineering investigates and reruns the golden suite before re-enabling. |
| Preview latency (p95) | ≤10 seconds for supported CSVs up to 200 site rows | Measure from completed upload to usable preview, excluding time waiting for the operator. | Above 10 seconds in two consecutive weekly windows with at least 20 imports each → Engineering investigates. Show progress and offer a manual path if preview generation fails. |
| Accuracy drift | No drop of more than 2 percentage points from the pilot baseline on comparable CSV formats | Compare weekly audited accuracy with the baseline by format; show sample counts. If volume is too low, review failures individually. | Drop greater than 2 percentage points → Product and Engineering review recent changes and add golden coverage if needed. |

## HITL Architecture

1. **Operator first.** Prefill confident suggestions in the preview. Ask the operator to resolve ambiguous mappings or choose manually. Don’t allow overrides of hard validation blocks.
2. **Support when needed.** If the operator requests help with an unresolved case, route the affected rows and validation reasons to the onboarding team, not the entire CSV by default. The operator still confirms the final preview.
3. **Close the loop.** Review verified corrections weekly. Turn recurring errors into golden cases or approved reusable mappings. A smaller staff queue is only a win if operator corrections and validation misses don’t increase.
