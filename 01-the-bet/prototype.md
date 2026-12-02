# The Prototype Bet

## What I Built

Juniper Hollow is a working browser prototype for RV park onboarding. Owners can load a fictional sample or a local CSV, review suggested column mappings, resolve conflicts, and preview the configured sites before any records are created. The iteration moved the conflict warning next to the affected dropdown, so users can see and resolve it before trying to preview.

The CSV parsing, validation, and preview run in the browser. The mapping suggestions use local rules to simulate AI. No data is uploaded or saved.

## Tool Used

Notion AI and a self-contained HTML, CSS, and JavaScript prototype embedded in Notion.

## Prototype Link

[Juniper Hollow — Park Setup Demo](https://app.notion.com/p/16b7677da7e783b1b6e601f3cd29f1c5)

## AI Value Archetype

Copilot: the system suggests where columns belong; the park owner reviews and corrects them before proceeding.

## The Bet in One Sentence

Juniper Hollow can reduce staff-assisted onboarding by helping RV park owners turn an exported site list into a correctly mapped park setup on their own, without waiting for staff to interpret the file.

## Kill Criteria

In the first usability test, give five RV park owners representative, anonymized site-list exports. After one improvement based on their feedback, stop pursuing this version of self-service onboarding if fewer than four of five can reach a correctly mapped preview within 10 minutes without staff help. Count an incorrect site number, site type, or hookup mapping as a failed attempt.
