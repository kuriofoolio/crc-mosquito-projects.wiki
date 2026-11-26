---
type: synthesis
up: "[[Home_crc-mosquito-projects]]"
source: "/Users/MAC/Desktop/R_Projects/Actograms_in_Rethomics"
updated: 2026-11-26
---

# Workflow and script evolution

The project uses R to turn mosquito monitor recordings into reproducible plots, while the wiki preserves the choices and debugging that shaped those scripts.

## Evidence and limits

This reconstruction combines the retrieved “Shift Actogram To Dawn” conversation, its associated Codex execution history, and the local scripts inspected on 26 November 2026. The retrieved execution history covers 27 October–9 November; earlier events are included only where supported by current code or later discussion. It is not a complete transcript of the project's lifetime. The local Git repository contains one commit, `ecd5243`, dated 12 November, so Git alone cannot establish the earlier sequence. See [Sources](Project-Sources).

## Development sequence

| Evidence date | Change or request | What carried forward |
|---|---|---|
| Earlier stage; exact order unavailable | Sex-specific summaries and first-hour dusk analyses exist as separate scripts | Their assumptions differ from the newer three-group plotting workflow; do not use them as interchangeable templates. |
| 27 October | User explicitly defined onset as the maximum individual Z-score across the experiment and requested a sideways plot | Individual standardization, one maximum per animal, raw recording resolution, horizontal display. |
| 1 November | Changing monitor files exposed an undefined exclusion list and stale August filters in October analyses | Keep `excluded_animals` defined; introduce all-days/range switches; stop on empty selections; derive subtitles from retained observations. |
| 1 November | Actogram review checked dates, labels, exclusions, missing coverage and empty activity bars | Read actual timestamps; calendar-date rows at dawn; show gaps; guard empty rectangle calls; configurable labels and output folder. |
| 1 November | User requested output naming to match a reference image | Input-derived prefix; actogram PDF; `_offset.png`, `_violin.png`, and exact `_Z score.png` image suffixes in the reported Drive edits. |
| 9 November | User requested automatic experiment/date headings and horizontal violins | One mean daily total per mosquito, dynamic group counts, file-derived title, actual selected dates, PNG-only violin. |
| 9 November | User queried why the subtitle still covered the whole experiment | Distinguish `use_all_days` scripts from maximum-Z's nullable boundaries; rerun the entire script. |
| 9 November | User requested a reusable analysis schema | Historical YAML specification documented these conventions; this wiki checks them against the present local code. |

Sources: [conversation evidence](Conversation-Evidence), especially turns `01a17e64`, `01a1950a`, `01a1951f`, `01a19526`, `01a1953b`, `01a1be52`, and `01a1be5c`.

## Current script responsibilities

| Script | Calculation and display |
|---|---|
| `create_actogram.R` | Base R; raw counts; one PDF page per included animal; calendar rows with a dawn reference; 48-hour double plotting. |
| `create_violin_plot.R` | Sum counts per animal/calendar day, average available daily totals per animal, compare groups horizontally. |
| `create_z_plot.R` | Standardize each animal over retained observations; pool Z-scores by group and exact clock time; line plot. |
| `create_offset_plot.R` | Despite its filename, implements the user-defined maximum-Z “onset” metric, and currently exports `_onset` files. |
| `create_first_hour_avg.R` | July-specific first-hour dusk percentages using explicit per-date dusk times; separate from daily-total violin. |
| `mosquito_sex_specific_activity_summaries.R` | Separate two-sex, 28-hour-cycle assumptions; not the three-group channel layout. |
| `numeric_check.R` | Interactive inspection of one animal's counts and isolated spikes; depends on an existing `dt28` object. |

## Working procedure

Choose the script for the biological question. Verify activity versus environmental input, monitor filename, paths, dates, groups, exclusions, bin duration and clock reference. Apply selection before statistics. Run the complete script, inspect selected coverage and group counts, then inspect the plot and saved filename. Record consequential methodological decisions here with source evidence. A wiki entry does not execute or configure the R scripts.

See also: [Plot definitions](Plot-Definitions), [Debugging](Debugging-And-Validation), [Time and light](Time-And-Light-Dark-Cycles), [Naming](Plot-Naming-Conventions), [Current differences](Current-Script-Differences).

Navigation: [Home](Home_crc-mosquito-projects) · [Index](index_crc-mosquito-projects)
