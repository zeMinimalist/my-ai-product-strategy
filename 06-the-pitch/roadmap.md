# Three-Horizon Roadmap & Board Pitch

## AI Evaluation

Draft based on the committed M1–M5 artifacts and the AI Bet Evaluator's six-lens, 1–5 rubric. Scores are strategic judgments, not measured results.

| Dimension | Score | Strengths | Gaps | Recommendation |
| --- | --- | --- | --- | --- |
| Bet Validation | 3/5 | Specific workflow, prototype, and explicit stop rule. | Staff-led experience does not show operators can complete it on their own. | Run the five-operator test with representative exports and log time, critical errors, and staff help. |
| Capability Gaps | 3/5 | One format and a preview-only copilot make the pilot bounded. | Production validation, rollback, and reusable corrections have not been demonstrated. | Build one end-to-end import path with conflict checks and a rehearsed fallback before adding formats. |
| Defensibility | 2/5 | Integration with park setup and booking gives the product context a generic spreadsheet tool lacks. | Basic mapping is copyable; the flywheel scores 4/20 and no loop compounds today. | Show that verified, format-scoped rules reduce manual corrections on later imports without increasing validation misses. |
| Pricing Alignment | 3/5 | Standard import stays bundled; the model explicitly stresses inference cost. | The margin lift depends on staff savings and a full month of bookings; it is not measured and excludes hosting and transaction costs. | Log total delivery cost and realized revenue per pilot park, including support time and complex exceptions. |
| Trust and Reliability | 4/5 | Concrete release gates, operator confirmation, hard blocks, and owned escalations. | Ten golden cases are a starter set; supported-format variations and production thresholds remain untested. | Add low-confidence, existing-site collision, and multiline CSV fixtures before expanding the pilot. |
| Impact and Scale | 2/5 | A 60 → 10 staff-minute target and latency/review metrics make progress testable. | At 10× volume, manual review could become the bottleneck, and bad reusable rules could repeat errors. | Track staff escalation rate and minutes per completed import; expand only if both review capacity and validation quality hold. |

**Overall Score: 3/5.** Fund a small validation pilot, not rollout.  
**Biggest Risk:** The importer shifts work from staff to operators without making onboarding faster or more reliable.  
**Top 3 Actions:**
1. Run the five-operator test. After one iteration, stop this version if fewer than four reach a correct preview in ten minutes without staff help.
2. Close the first verified-correction loop for one export format; measure corrections per completed import and watch for validation regressions.
3. Measure staff time, escalation rate, inference cost, and realized first-month revenue before using modeled margin lift to justify expansion.

## Roadmap

**Proposed backlog for the class exercise**, derived from M1–M5; not a Jira export or delivery commitment. Revisit horizons monthly. “Ship” here means internal pilot preparation, not a customer launch.

### Horizon 1 — Ship (0–4 weeks)

| Initiative | Strategy component | Why it ships now | Confidence |
| --- | --- | --- | --- |
| Choose one standard site-inventory export format and document its required fields and manual fallback. | Bet | The staff-led workflow already provides mapping instructions and examples. | High |
| Turn the 10 golden cases into a repeatable release check. Add existing-site collision and low-confidence fixtures. | Contract | The expected results are documented; the rule-based tests do not require a new model capability. | High |
| Start logging staff minutes, correction counts, escalation reasons, preview latency where available, and model calls where measurable. | Margin | Start with the current staff-led baseline so the pilot has a comparison. Avoid logging raw CSV contents. | High |

### Horizon 2 — Validate (1–3 months)

| Initiative | Strategy component | Hypothesis | Kill criteria | Confidence |
| --- | --- | --- | --- | --- |
| Pilot a self-serve mapping preview for one format, with deterministic checks and operator approval before writes. | Bet | Operators can reach a correct preview without staff help and reduce staff handling time. | After one iteration, stop this version if fewer than 4 of 5 operators reach a correct preview within 10 minutes unaided. Wrong critical mappings fail the attempt. Any invented critical value pauses suggestions for that format. | Medium |
| Reuse verified mapping corrections on later imports of the same format. | Moat | Format-scoped suggestions reduce manual corrections without increasing validation misses. | By the end of H2, defer reuse if comparable imports show no reduction in corrections; disable the rule immediately if it causes a validation miss. If the sample is too small, keep it in validation rather than declaring success. | Medium |
| Compare assisted and self-serve imports on support time, inference, and first-month economics. | Margin | A standard import can approach 10 staff minutes versus the 60-minute planning baseline without a higher support burden. | Do not expand on the modeled margin case if measured staff time plus inference and exception handling erase the savings. | Medium |

### Horizon 3 — Explore (3–6 months)

| Initiative | Strategy component | What must be true first | Confidence |
| --- | --- | --- | --- |
| Try one additional export format on anonymized fixtures. | Bet | The first format passes the usability and reliability gates, and customer discovery shows repeated demand for the second format. | Low |
| Test whether verified site types and hookups help the same park configure bookings faster. | Moat | Import data is reliably mapped, traceable to source, and safe to reuse for the same park. Booking setup still requires its own review. | Low |

### Unmapped — Cut or Rethink

| Initiative | Why it's unmapped | Recommendation |
| --- | --- | --- |
| Add a public-facing AI guest chatbot. | It does not test import adoption, economics, or the correction loop. | Defer. Revisit only with separate customer evidence and its own reliability case. |

### Mapping Disagreements

- Map the operator-approved preview to **Bet**, not Contract: it tests whether operators can self-serve. The **Contract** supplies its release and safety gates.
- Map verified correction reuse to **Moat**, not Guardrails: the experiment tests whether subsequent imports improve. **Guardrails** govern what can be reused, by whom, and when to disable it.

## Board Pitch

**Audience:** CEO + Leadership Team. **Decision:** Approve a bounded pilot, not a rollout. The staffing and budget below are planning assumptions for the class pitch, not confirmed costs or availability.

**Thesis (1 sentence):**
Juniper Hollow should pilot a self-serve site inventory import that lets RV park operators get to a correctly mapped preview without waiting for our onboarding team.

**The case:**
1. Why now: Our onboarding team already reviews and corrects AI-assisted mappings by hand. That gives us a specific workflow to test and a baseline to measure against before we build support for more formats. We do not need to assume a market inflection to justify the pilot.
2. What's defensible: The mapping UI is copyable. The potential advantage is a library of verified, format-specific corrections tied to the website, booking, and park setup workflow. Today the flywheel is 4/20 and no loop compounds. This pilot should prove whether later imports actually require fewer corrections without increasing validation misses.
3. The economics: The delivery model targets **60 → 10 staff minutes** per standard import, at **$1 in estimated inference per import**. At a modeled 150-site park, the partial gross-margin comparison is **83.5% → 88.0%**, holding at **87.8% at 3× inference cost**. It assumes a full month of bookings and excludes hosting and transaction costs. Standard import stays bundled under existing reservation pricing. The pilot must measure staff time, exceptions, and realized revenue before we claim the uplift.

**The risks:**
1. Trust / failure modes: A bad mapping could create the wrong site or utility configuration. Show the source and the proposed mapping, block missing IDs and conflicting duplicates, and require operator approval before the import service writes. Pass all 10 golden cases before release; any invented critical value pauses AI suggestions for the affected format.
2. Scale / governance: At 10× volume, exceptions could overload Onboarding and a bad reusable rule could spread across imports. Track staff minutes, escalations, and validation misses. Product verifies corrections, Engineering versions and can disable rules, and park-specific corrections stay park-scoped. The pilot doesn't publish availability or handle guest or payment records.
3. Competitive: A vertical competitor could match one-format self-serve mapping before we prove a learning advantage. Don't respond by racing to add formats. After one iteration, stop this version if fewer than **4 of 5 operators** reach a correct preview in **10 minutes without staff help**. Stop or defer correction reuse if it increases validation misses or shows no improvement on comparable imports, respectively.

**The ask:**
Approve **up to $15,000 in total pilot budget, including allocated staff time, over two months**, with **one engineer at 0.5 FTE**, **one product lead at 0.25 FTE**, and **one onboarding specialist at 0.1 FTE** (three people part-time, 0.85 FTE combined; no new hires). Confirm rates and availability before treating the cap as approved. Use the time to ship a guarded preview for one format, run the five-operator test, and report actual handling time, cost, and reliability. Defer work on a second format and booking-setup expansion during the pilot. Return with a go/no-go decision, not an automatic rollout.

### Presenter Notes

- **Opening line:** “We should test whether RV park operators can import their site inventory without waiting for our team to map it for them.”
- **If you only get 60 seconds:** “Start with one format and a preview the park operator approves. The risk is that we move the work to operators instead of removing it, so we’ll test whether four of five can reach a correct preview in ten minutes unaided. I’m asking for a two-month pilot capped at $15,000 with three part-time contributors, then a go/no-go decision.”
- **Hardest question:** “Why fund something a competitor can copy?” **Answer:** “Don’t fund the mapping UI as a moat; fund a short test of whether verified corrections make later imports faster and safer within our existing booking workflow.”

## M1 Baseline vs. Now

**M1 baseline** ([Prototype bet](../01-the-bet/prototype.md#the-bet-in-one-sentence))

> Juniper Hollow can reduce staff-assisted onboarding by helping RV park owners turn an exported site list into a correctly mapped park setup on their own, without waiting for staff to interpret the file.

**Now — my three-sentence answer to the CEO**

Our AI strategy is to help RV park operators import site inventory without waiting on staff, starting with one CSV format and a preview that an operator must approve before validated rows are written. We’ll test whether the pilot reduces staff time from 60 to 10 minutes per standard import and whether verified mapping corrections make later imports easier without increasing validation misses. We’ll stop this version if, after one improvement round, fewer than four of five operators reach a correctly mapped preview in ten minutes unaided, and we’ll only consider expansion once we have measured evidence on cost and reliability.

**What changed:** M1 described a promising feature; M6 defines a bounded investment with a learning loop, safety gates, and a decision about whether to proceed.
