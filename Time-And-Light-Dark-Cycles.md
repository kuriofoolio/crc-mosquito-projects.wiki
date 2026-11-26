---
type: concept
up: "[[Home_crc-mosquito-projects]]"
source: "/Users/MAC/Desktop/R_Projects/Actograms_in_Rethomics"
updated: 2026-11-26
---

# Time and light–dark cycles

The project distinguishes recorded timestamps, a dawn-relative plotting reference, recorded light state, and experiment-specific dusk windows.

## Recorded clock

Current actogram code parses date/time columns 2 and 3 for every row, including explicit English-month matching and two-digit years mapped to 2000 + year. The newer statistical scripts read the first timestamp to set `damr::read_dam_file`'s origin, then reconstruct `datetime = recording_start + t`. `clock_tz = "UTC"` preserves written monitor clock values without DST shifts; it does not establish the instrument's physical timezone. A trimmed file's first record is not necessarily the biological experiment start. Sources: current scripts and [historical workflow](Workflow-And-Script-Evolution).

## Actogram coordinates and coverage

In `create_actogram.R`, `dawn_hour <- 6`, `bin_seconds <- 60`, and timestamps label bin ends. Each bin represents `[timestamp - bin_seconds, timestamp)`. Rows begin at the dawn reference on their calendar date; pre-dawn observations belong to the preceding row. Each row spans 48 hours and advances 24 hours. The right half repeats the next row's left half. This duplication is display only.

Raw beam-break bars share one scale per animal across displayed days, based on that animal's selected maximum. Valid coverage is white or grey; absent/invalid coverage remains pale blue. Genuine zero activity is valid coverage without an activity bar. By default, display stops at the last valid reading (`include_trailing_invalid <- FALSE`).

## Light and darkness

`shading_mode <- "recorded"` uses raw column 10: 0 = dark, 1 = light. The actogram validates these values in status-1 rows. Grey means sensor-reported darkness; white means reported light. `dawn_hour` positions the x-axis; it does not override measured light transitions.

The explicit alternative `shading_mode <- "scheduled"` assumes `scheduled_light_hours` of light starting at dawn each 24-hour day. Its current configured duration is 12 hours. Treat that as an assumed schedule and label it accordingly. It does not automatically model a non-24-hour T-cycle or drifting lights-off times.

## Selected days

Actograms, daily-total violins and group-Z profiles use `use_all_days`: TRUE ignores configured date limits; FALSE applies them. Maximum-Z uses nullable boundaries instead. The worked July request was 30 July–2 August inclusive: start `2026-07-30 00:00:00`, end `2026-08-03 00:00:00`.

Statistical scripts use `datetime >= start` and `datetime < end`. Actograms retain complete end-stamped bins with `timestamp - bin_seconds >= start` and `timestamp <= end`. Therefore midnight-boundary membership can differ. Do not claim exact cross-plot agreement until this convention is explicitly aligned. Subtitles should show actual retained observations or displayed coverage, distinguished from requested limits.

## First hour after dusk

`create_first_hour_avg.R` uses supplied per-date dusk windows for the July example, not a calculated T-cycle offset:

| Date in 2026 | First dusk hour |
|---|---|
| 30 July | 21:30–22:30 |
| 31 July | 21:29–22:29 |
| 1 August | 21:28–22:28 |
| 2 August | 21:26–22:26 |

For each animal/day, compute 100 × first-hour count / daily count, then average the available daily percentages per animal. Zero daily totals yield undefined percentages. These schedules are specific to that example, and the script still uses a hardcoded origin and system-local `tz = ""` in places.

The separate `mosquito_sex_specific_activity_summaries.R` instead assumes 28-hour cycles and dusk 14 hours into each cycle. Its odd/even sex layout differs too. Do not silently transplant that schedule or layout into the three-group analysis.

## Group-Z clock axis and environmental files

The main group-Z profile uses 0–24 clock hours since midnight, not hours since dawn. Its `format(datetime, ...)` calls omit an explicit timezone, so verify display consistency on the executing machine. The generated Monitor20 workflow uses a 06:00 reference but explicitly does not assert dawn or light/dark shading; its documentation treats channel units as unverified environmental measurements.

See also: [Onset definition](Activity-Onset-Definition), [Plot definitions](Plot-Definitions), [Debugging](Debugging-And-Validation), [Current differences](Current-Script-Differences), [Sources](Project-Sources).

Navigation: [Home](Home_crc-mosquito-projects) · [Index](index_crc-mosquito-projects)
