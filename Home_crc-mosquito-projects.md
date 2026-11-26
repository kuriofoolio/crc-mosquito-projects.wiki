---
type: index
up: "[[index_crc-mosquito-projects]]"
---

# Mosquito T-Cycles Analysis

Project memory for mosquito activity analysis in R: how the scripts evolved, what each plot measures, how debugging shaped the workflow, and how outputs are named.

Prepared from accessible history and current scripts on 26 November 2026.

Start with [Workflow](Workflow-And-Script-Evolution), then check [Current differences](Current-Script-Differences) before reusing a saved script configuration.

## Categories

## Workflow and methods

- [Workflow And Script Evolution](Workflow-And-Script-Evolution) — The project uses R to turn mosquito monitor recordings into reproducible plots, while the wiki preserves the choices and debugging that shaped those scripts.
- [Plot Definitions](Plot-Definitions) — The main plots answer different questions and must preserve their experimental units and grouping rules.
- [Activity Onset Definition](Activity-Onset-Definition) — In this project, the user-defined “onset” metric is the maximum individual activity Z-score over the retained analysis period.
- [Time And Light Dark Cycles](Time-And-Light-Dark-Cycles) — The project distinguishes recorded timestamps, a dawn-relative plotting reference, recorded light state, and experiment-specific dusk windows.

## Practice and implementation

- [Debugging And Validation](Debugging-And-Validation) — The retrieved history shows a debugging pattern of reporting the exact symptom, inspecting the relevant code and data selection, then rerunning the whole script after a targeted correction.
- [Plot Naming Conventions](Plot-Naming-Conventions) — The established general rule is to derive the output prefix from the monitor input basename, removing only its final extension.
- [Current Script Differences](Current-Script-Differences) — The local scripts preserve several stages of development, so established methodological choices and current implementation must be read separately.

## Source summaries

- [Project Sources](Project-Sources) — This wiki reconstructs project practice from retrieved conversations and the current local code, with explicit limits on historical completeness.
- [Conversation Evidence](Conversation-Evidence) — Selected retrieved messages preserve the provenance of the project choices; assistant replies remain historical statements.

## Maintenance

Use the [Index](index_crc-mosquito-projects) and [Schema](SCHEMA_crc-mosquito-projects). Read relevant pages at session start and record consequential decisions after verification. The R scripts remain executable sources of truth for implementation; documentation changes do not alter analyses.

Referenced by: [Edge Types](Edge-Types).

Referenced by: [Home](Home).

Referenced by: [log_crc mosquito projects](log_crc-mosquito-projects).

See also: [Sidebar](_Sidebar).
