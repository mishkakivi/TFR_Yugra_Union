# TFR Yugra 0.0.6.3.8.3.0 — First Year Loop Review

## Changes in this build

- Preserved the focus placeholder and verified that all 208 focus definitions still point to `GFX_goal_YGU_focus_placeholder_working`. The associated `.gfx` sprite definition and PNG remain in the archive.
- Extended the existing `YGU_gameplay` chain with an end-of-first-year policy review (`YGU_gameplay.3`). It is scheduled 270 days after the existing supply-crisis event, which follows the first policy choice and the first-month review.
- Added four distinct policy outcomes: basic services, export resilience, open reporting/audit, and a long-term regional pact. Each outcome feeds existing state variables and, where appropriate, the existing reporting-system flag.
- Added a save-migration fallback: saves that already completed the first two crises before this update can still receive the new review once.
- Adjusted the early supply event's wording so it does not assert that a winter occurs a fixed 75 days after YGU forms.
- Added English and German localisation for the existing first-year loop and the new review; Russian remains supported.
- Kept the original project content and earlier reports in the archive.

## Static checks performed

- The input archive passed ZIP CRC validation before editing.
- 182 `.txt`, `.gfx`, `.gui`, and `.mod` script/layout files were checked for balanced braces; no brace-balance issues were found.
- Focus tree count: 208; placeholder icon references after editing: 208.
- Checked that the annual-review event keys are present in Russian, English, and German localisation.
- The output archive was re-opened and passed ZIP CRC validation.

## Limitations

This was a static file audit, not a launch inside Hearts of Iron IV. The game parser, actual event presentation, and compatibility with the user's locally installed TFR version remain unverified. The `supported_version` value was retained from the input descriptor rather than guessed.
