---
type: concept
up: "[[Home_crc-mosquito-projects]]"
source: "/Users/MAC/Desktop/R_Projects/Actograms_in_Rethomics"
updated: 2026-11-26
---

# Activity onset definition

In this project, the user-defined “onset” metric is the maximum individual activity Z-score over the retained analysis period.

## Explicit user definition

On 27 October, in “Shift Actogram To Dawn,” the user requested each animal's maximum Z-score across the experiment, retained as an individual reading and plotted sideways. The latest supplied maximum-Z script on 9 November also permits a selected window. Evidence: [conversation](Conversation-Evidence), turns `01a17e64-1867-764a-9671-1fc0dea2abf3` and `01a1be5c-5b70-71b7-89dc-430d037aaba0`; current implementation: `create_offset_plot.R`, sections 7–11.

## Exact calculation

For animal i, retain observations in the chosen window, compute its mean and sample standard deviation, then calculate `z_it = (activity_it - mean_i) / sd_i`. The plotted value is `max(z_it)` across all finite retained readings. Do not average by day or group before taking the maximum. Use the imported recording resolution.

The present script replaces nonfinite or negative activity with missing values, preserves genuine zeros, and returns undefined Z-scores for fewer than two finite observations or zero SD. It selects the earliest tied maximum after sorting by animal and datetime, reports the tie count, and exports all tied readings separately.

## Interpretation and display

This measures peak standardized activity. It does not estimate the time an activity bout begins or ends. Animal number is the vertical axis; maximum Z-score is the horizontal axis; segments start at zero, points mark maxima, and labels show the values. The saved peak timestamp and `peak_hours_after_dawn = (clock_hour - 6) %% 24` describe the maximum's timing, not biological onset. The current dawn subtraction is hardcoded in this script.

Selecting different dates changes each animal's mean and SD as well as the candidate maximum. The maximum also depends on recording resolution, observation duration, missingness and extreme readings; comparisons need those conditions recorded.

## Selection and names

Use `analysis_start <- NULL` and `analysis_end <- NULL` for all imported observations. Non-null boundaries apply `datetime >= analysis_start` and `datetime < analysis_end` independently. There is no `use_all_days` switch in the current maximum-Z script.

The script filename is `create_offset_plot.R`, the earlier requested image suffix is `_offset.png`, and the current code exports `_onset.png`, `_onset.pdf`, `_onset.csv` and `_all_tied_peak_readings.csv`. These labels have coexisted; neither label changes the calculation. See [Naming](Plot-Naming-Conventions) before changing output behavior.

See also: [Plot definitions](Plot-Definitions), [Time selection](Time-And-Light-Dark-Cycles), [Debugging](Debugging-And-Validation), [Current differences](Current-Script-Differences), [Sources](Project-Sources).

Navigation: [Home](Home_crc-mosquito-projects) · [Index](index_crc-mosquito-projects)
