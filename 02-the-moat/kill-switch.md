# Kill Switch Audit — Juniper Hollow

## Scope

This audit covers the current internal RV park import workflow, not the prototype or a future customer-facing AI integration. The person handling imports uses Notion AI to suggest field mappings and reviews the suggestions manually. The PMS does not call an AI provider for this workflow.

## Vendor Dependency Assessment

| Dimension | Current state | Risk | 48-hour action |
| --- | --- | --- | --- |
| Provider | Notion AI is the workspace and tool used for mapping. Another model can be selected in Notion if the current model is unavailable. That does not cover a Notion outage. | M | If one model is unavailable, use another available model within Notion and compare its suggestions with a verified example. If Notion is unavailable, use an approved tool outside Notion. |
| Abstraction | There is no provider SDK or PMS code to swap. Portability depends on being able to take the mapping instructions and field definitions out of Notion. | M | Use an offline copy of the mapping instructions, field definitions, and anonymized test export. Recreate the task in the fallback tool without relying on Notion context. |
| Routing | Model and tool selection are manual. There is no automatic fallback for this workflow. | M | Choose the fallback based on whether the model or the workspace is affected. If the fallback fails validation, map manually or pause the import rather than apply unchecked suggestions. |
| Eval | The import owner reviews the mappings. No cross-tool regression test or timed recovery drill has been run. | M | Compare fallback output against a manually verified mapping. Check at least site number, site type, and hookup type before letting the output inform a live import. |

## Portability Score

**Partial.** A model outage can be worked around within Notion. Switching away from Notion within 48 hours appears feasible, but has not been demonstrated. No provider integration needs to be rewritten; the risk is losing the instructions and workflow context the operator relies on.

## Stress Scenarios

### If Notion AI doubles in price tomorrow

Within 48 hours, compare the additional subscription cost with the manual mapping time AI avoids. The likely decision is to keep it if the time savings still outweigh the higher cost. Human review remains part of the workflow; the savings are in generating and checking mappings, not eliminating review. Changing models within Notion would not address a Notion price increase.

### If Notion launches a competing importer

Basic spreadsheet mapping would be less distinctive. What remains defensible is the path from an export to an RV park ready to take bookings, with inventory, the park website, booking, and attribution working together. Compete on how quickly an owner can get live with verified data, not on column mapping alone.

## Action Plan

- **This week:** Save the mapping instructions, field definitions, and one verified, anonymized export outside Notion.
- **This month:** Run that sample in another approved AI tool. Compare the suggestions with the verified mappings and note the corrections and time required.
- **This quarter:** Run a timed drill without accessing Notion. Keep the rating at Partial until the operator can reproduce and verify a usable mapping within 48 hours.
