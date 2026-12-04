# Data Flywheel Map — Juniper Hollow

Scope: RV park onboarding as it works today, not the Module 1 prototype or future features. Company names are aliases for the public repo.

## Flywheel Loops

| Loop | Score | What we capture today | How it compounds today |
| --- | --- | --- | --- |
| Correction | 1/5 | The person handling imports reviews and corrects AI-suggested mappings. | Approved mappings are not reused; each import starts from scratch. |
| Preference | 1/5 | Park-specific choices are handled manually during onboarding. | The importer does not remember and reapply those choices for the same park. |
| Domain Context | 1/5 | Staff learn how to interpret export fields through repeated imports. | That knowledge stays with the team; the product does not carry it into other setup workflows. |
| Network | 1/5 | No cross-park learning mechanism has been identified for onboarding. | Adding a park does not improve imports for other parks. Multi-park workflows are separate from the onboarding flywheel. |

**Total: 4/20.** All four loops tie; prioritize **Correction** because the import owner already reviews and fixes mappings, so there is an existing signal we can reuse.

**First fix:** For one common export format, save approved source-to-target field mappings and suggest them on the next matching import. Let the reviewer confirm or override them. Track manual corrections per import and time to a booking-ready setup.

**Second improvement:** Let park owners save their own defaults, such as site-category names, and apply them on later imports for the same park. Keep park-specific preferences separate from shared format defaults.

## Encroachment Threat Assessment

Impact estimates describe differentiation at risk for new parks that need to migrate. They are scenario estimates, not shares of total product value or revenue, and should not be added together.

| Vector | Attacker | What they could ship | Time to threat | Differentiation at risk |
| --- | --- | --- | --- | --- |
| Platform encroachment | Microsoft | An Excel Copilot workflow that maps messy exports to a standard schema. It makes basic mapping less distinctive but does not configure the park in the PMS. | 6 months (working estimate) | 10% |
| Vertical competitor | Granite Loop | A self-serve importer for one common export format that reuses approved mappings so later migrations take less work. | About 3 months | About 40%. |
| Adjacent expansion | Wix | Lightweight campground booking and inventory setup for operators already using it for their websites. This could appeal to parks that do not need a full PMS. | 12 months (working estimate) | 20% |

## 90-Day Encroachment Plan

**Simulated partner exercise.** This is a hypothetical competitor plan, not a claim about Granite Loop’s actual roadmap.

- **Attacker:** Granite Loop.
- **Weakest loop targeted:** Correction. We fix mappings during review, but those fixes do not improve the next import.
- **Weeks 1–4 — what they ship:** Build a self-serve importer for one common export format. Preview sites, flag ambiguous fields, and save approved mappings for the next matching import.
- **Weeks 5–8 — how they win parks:** Offer a no-commitment migration preview to parks already evaluating a switch. Show owners their mapped inventory before they decide and use pilot corrections to improve the defaults.
- **Weeks 9–12 — why parks stay:** Help pilot parks go live with inventory and bookings. Once they are taking reservations, another switch means another migration and more staff training.
- **Our defense:** Reuse approved mappings for one export format now, then help owners get from a messy export to a park ready to take bookings. Compete on simpler software, lower pricing, and the connection between the park website, bookings, and attribution. Measure time to booking-ready setup and the number of manual corrections.
