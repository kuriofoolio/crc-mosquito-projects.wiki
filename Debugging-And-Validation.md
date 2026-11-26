---
type: reference
up: "[[Home_crc-mosquito-projects]]"
source: "/Users/MAC/Desktop/R_Projects/Actograms_in_Rethomics"
updated: 2026-11-26
---

# Debugging and validation

The retrieved history shows a debugging pattern of reporting the exact symptom, inspecting the relevant code and data selection, then rerunning the whole script after a targeted correction.

## Documented debugging episodes

| Symptom or question | Diagnosis and resolution | Evidence |
|---|---|---|
| `object 'excluded_animals' not found` after commenting out its definition | Keep `excluded_animals <- integer(0)` for no exclusions; leave the filter active. Use explicit original channel IDs when excluding. | 1 November, turn `01a1950a` |
| Blank violin after switching to an October input | Retained August filter likely selected no rows. Add all-days/range mode and an explicit empty-selection stop; print selected coverage. Historical response identified a likely cause, not a new measured data result. | 1 November, turn `01a1951f` |
| Repeated manual changes for each analysis range | Add `use_all_days` to the relevant script and derive plot dates from selected data. Changing one script does not change the others. | 1 November, turn `01a19513` |
| Full-experiment subtitle despite entering July dates | The all-days switch can bypass limits; partially rerunning can also retain old objects. Check selection before changing the heading. | 9 November, turns `01a1be59`, `01a1be5a` |
| Whether maximum-Z also requires `use_all_days` | Final inspection of the supplied maximum-Z code corrected earlier generic advice: it applies non-null boundaries directly and has no such switch. | 9 November, turn `01a1be5c` |
| Violin headings and counts left over from another experiment | Generate dates from retained data, experiment label from input basename and n from usable animal summaries; use a horizontal plot. | 9 November, turns `01a1be52-09fd`, `01a1be52-c815` |

The user explicitly requested explanation before a fix when diagnosing the full-duration subtitle. Respect that interaction preference when asked: establish what the current code does before changing it. Full replacement code was requested at several points to avoid ambiguous partial edits. Source: [Conversation evidence](Conversation-Evidence).

## Safeguards visible in current code

The actogram guards rectangle drawing when no positive counts exist, avoids zero division for inactive animals, parses calendar dates rather than incrementing day numbers, rejects duplicate/decreasing timestamps and overlapping bins, checks one monitor ID and expected raw format, and leaves unavailable coverage blue. These safeguards are visible today; the retrieved history does not establish the original occurrence of every failure they prevent.

The modern scripts extract actual channel suffixes rather than factor codes. Daily-total violin preserves all-missing daily totals as missing, validates IDs, checks empty selections and derives group counts. Maximum-Z records ties and labels undefined/no-data animals. Avoid assuming all scripts have the same safeguards.

## Numeric inspection of suspicious spikes

`numeric_check.R` selects animal 24 from an existing `dt28`, sorts by t, inspects activity frequencies, compares previous/next readings with `shift`, selects positive readings surrounded by zeros, and examines their values and inter-spike gaps. This is an exploratory diagnostic for possible filling artifacts. Repeated isolated values alone do not prove fabrication, interpolation, instrument error or animal death. The file is not a standalone reanalysis and supplies no saved verdict.

## Checks before interpreting a new run

1. Confirm the file and monitor type; distinguish mosquito counts from environmental channels.
2. Inspect raw first/last timestamps, record validity, gaps and bin duration; establish whether timestamps mark bin starts or ends.
3. Confirm original channel groups and experiment-specific exclusions. Do not infer death from zeros alone.
4. Print actual selected range and row count; verify the all-days/range mechanism used by that particular script.
5. Check daily coverage, usable group n, all-missing/constant animals and expected units before computing or comparing summaries.
6. Run the complete script, inspect saved output, title, date coverage, light/dark key, axes, orientation and filename.

This wiki creation did not run the analysis or certify existing figures. Pending differences are recorded in [Current differences](Current-Script-Differences).

See also: [Workflow](Workflow-And-Script-Evolution), [Plot definitions](Plot-Definitions), [Onset](Activity-Onset-Definition), [Time and light](Time-And-Light-Dark-Cycles), [Naming](Plot-Naming-Conventions), [Sources](Project-Sources).

Navigation: [Home](Home_crc-mosquito-projects) · [Index](index_crc-mosquito-projects)
