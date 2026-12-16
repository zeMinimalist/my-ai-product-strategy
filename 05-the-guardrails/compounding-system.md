# Module 5 — The Guardrails

**Juniper Hollow · AI-assisted site inventory import**  
Submission draft. The current workflow is staff-led; the customer-facing pilot and its controls below are proposed. The pilot covers one standard site inventory export format.

## Feedback Loops

| Loop | Input | Intended output | Compounds today? | Status |
| --- | --- | --- | --- | --- |
| Recursive learning | Verified corrections to import mappings and validation errors | Editable mapping suggestions for future imports of the same format, plus regression cases | No | Broken: staff learn from corrections, but there is no owned path to reuse them in the product. |
| Cross-domain transfer | Site types and utility hookups verified during onboarding | Same-park defaults and validation checks for booking setup | No | Missing: there is no structured handoff from import review to booking setup. |
| Network intelligence | Approved, non-customer-specific patterns from recurring export formats | Tested mappings that could help other parks using the same format | No | Missing: there is no approved process for sharing format-level patterns across parks. |

**Diagnostic:** 3 loops mapped; 0 compound today. Active / broken / missing: 0 / 1 / 2. More imports currently mean more volume, not a better importer.

**Broken loop identified by partner:** Pending. No classmate finding was supplied for this draft. The working diagnosis is that a staff correction fixes today's import but does not change the next one.

### Fix Plan

1. **Capture:** When an operator confirms a correction, record the mapping change, export format/version, and reason. Keep the correction park-scoped by default; don't store raw CSV contents in the learning log.
2. **Verify:** Product owns weekly triage and confirms whether the correction is park-specific or a generic format rule. Engineering turns the verified issue into a regression case, including a conflicting-format example where the rule must not apply.
3. **Reuse:** Engineering versions the approved rule and uses it only when the export format and schema match. Otherwise fall back to the ordinary review flow. The rule suggests a mapping in preview; it never writes to live inventory. No raw CSVs or park-identifiable data go into shared rules.
4. **Measure:** Compare manual corrections per completed import for the same format before and after reuse. Call the loop an improvement only if corrections fall without more validation misses or bypassed blocks. Disable the rule if it regresses.

## Context Connectivity

Today, import knowledge stays with onboarding staff and doesn't reach the next import or booking setup. First close the mapping feedback loop. Then make verified site types and utility hookups available to the same park's booking setup as editable suggestions, with their source visible. Import approval is not booking approval.

**Three-month freeze test:** Juniper Hollow could still compete in the short term on integrated website and booking workflows, attribution, and hands-on support. But a frozen importer would not gain a learning advantage from more use. The test is whether later imports of the same format require fewer corrections with the model and application code held fixed, using only newly verified mapping rules.

## Governance Policy

### Scope

The pilot covers AI-assisted field mapping and a validation preview for a standard site inventory CSV. It excludes guest records, payments, pricing, live availability publishing, and customer-facing promises about booking readiness.

### Autonomy Boundaries

| Decision | Level | Who approves / why |
| --- | --- | --- |
| Suggest or prefill column mappings in the editable preview. | Auto | No approval needed; the preview does not change live data. |
| Ask for clarification on an ambiguous column or value. | Auto | The operator supplies or confirms the answer; AI does not guess. |
| Commit validated rows to live site inventory. | Human approval | An authorized park operator approves the preview, even at high AI confidence. Only the import service writes approved, validated rows. |
| Infer a missing critical value, such as a site ID. | Never auto | Leave it unresolved; the operator must provide a verified value. |
| Bypass a hard validation block. | Never auto | No override. Correct the affected rows and revalidate. |
| Publish availability or say the park is ready for bookings. | Never auto | Outside pilot scope. A successful inventory import does not establish booking readiness. |

### Escalation Triggers

| Trigger | Response and owner |
| --- | --- |
| Ambiguous column or field mapping | Flag it in preview; the park operator resolves it before affected rows can be imported. |
| Missing required site ID | Validator blocks the affected row; the operator corrects it and reruns validation. |
| Conflicting duplicate site records | Validator blocks conflicting rows; the operator reconciles them against the source. |
| Operator requests help with an unresolved import | Onboarding receives only the minimum necessary, in-scope row details and error reasons, not the full CSV. |
| AI invents a critical value | Engineering pauses suggestions for that format, investigates, adds a regression case, and reruns the golden suite before re-enabling suggestions. |
| Guest or payment data appears in the upload | Stop processing before model submission and request a site-only export; route suspected exposure to the privacy owner. |

### Audit Cadence

| When | Owner | Review |
| --- | --- | --- |
| Before every prompt or model change goes live | Engineering | Run all 10 M4 golden cases. Any failure blocks release. |
| Weekly during the pilot | Product + Engineering | Review verified corrections and escalations; turn recurring issues into regression cases or approved, format-scoped rules. |
| Monthly during the pilot | Product + privacy owner | Sample imports to verify approval before writes, no blocked rows imported, and adherence to access and retention rules. Assign each issue an owner and due date. |

### Regulatory Exposure and Data Controls

Applicable privacy regimes, risk classification, vendor processing terms, retention periods, and named owners must be confirmed before the pilot. Send only fields needed for mapping. Do not train models on customer data or retain raw CSVs in logs or reusable model memory. Restrict access to authorized staff and use an approved deletion process. Log approvals, validation outcomes, and tool activity without recording raw file contents.

## Agent Topology

No autonomous agent is in scope. The mapper can propose changes in preview but has no live-write tool. Use only approved mapping tools and endpoints, rate-limit calls, and log action metadata. Engineering owns deterministic validation and the controlled import service. The park operator approves validated rows; Onboarding owns unresolved assistance; Product owns triage of corrections. If validation or approval is missing, the import service must not write the affected rows.

## Shadow AI Audit

**Evidence status:** Discovery draft. No customer-side AI workarounds have been reported to us yet. These five rows are hypotheses, not observed customer behavior. The team's own use of AI to assist imports is internal and excluded.

| Possible customer workaround | Signal source to check | Gap | Frequency | Adjacent spend | Provisional decision |
| --- | --- | --- | --- | --- | --- |
| Use AI to clean or reformat a site inventory CSV before handoff. | Onboarding walkthroughs | Workflow | Unknown | Unknown | Build a guided import preview if confirmed. |
| Paste import errors into an AI tool to figure out what to fix. | Import support tickets and follow-up interviews | Trust | Unknown | Unknown | Build row-level explanations and next steps if confirmed. |
| Use AI to summarize exported occupancy or revenue reports. | Reporting interviews with park managers | Capability | Unknown | Unknown | Partner if demand recurs and a reporting integration fits. |
| Use an external AI tool to draft or translate guest messages. | Interviews with front-desk staff | Workflow | Unknown | Unknown | Partner if staff repeatedly switch tools for this. |
| Use AI to compare reservation fees across booking mixes. | Sales calls and lost-deal follow-ups | Pricing | Unknown | Unknown | Ignore as a product feature for now; revisit if it repeatedly blocks purchases. |

- **Workarounds found:** 0 confirmed; 5 hypotheses.
- **Build candidates:** 2 provisional; 0 evidence-backed.
- **Adjacent spend:** Unknown, not $0. The HTML export defaults blank spend to $0.
- **Pattern assessment:** Not enough evidence to rank frequency or name a dominant gap.

**Roadmap brief:** Validate the import-related hypotheses first because they are directly relevant to the pilot, not because their frequency has been established. Ask the next three onboarding customers to walk through how they prepare their site inventory export, what tools they use, and what each tool does. If they mention AI, record how often they use it and what they pay. Update this audit with verified findings before making roadmap commitments based on it.
