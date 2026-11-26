---
type: reference
up: "[[Home_crc-mosquito-projects]]"
source: "/Users/MAC/Desktop/R_Projects/Actograms_in_Rethomics"
updated: 2026-11-26
---

# Plot naming conventions

The established general rule is to derive the output prefix from the monitor input basename, removing only its final extension.

Use `tools::file_path_sans_ext(basename(monitor_file))`. For `Monitor13_10.txt`, the prefix is `Monitor13_10`; for `Monitor13.txt`, it is `Monitor13`. Preserve the suffix's exact spelling, capitalization and spaces. Evidence: the user's 1 November reference-image naming request and reported Drive updates, turn `01a1953b`; later maximum-Z and violin discussion on 9 November. The earlier attachment itself was not inspected during this reconstruction.

## Requested convention versus present local implementation

| Plot | Earlier requested filename | Current local exports on 26 November |
|---|---|---|
| Actogram | `{prefix}_actograms.pdf` | Matches; multipage PDF. |
| Daily-total violin | `{prefix}_violin.png` | Matches; PNG only, 300 dpi, white background. |
| Group Z-score | `{prefix}_Z score.png` | `group_z_score_activity_profile.png`, `.pdf`, `.csv`; generic filenames still in local code. |
| Maximum individual Z (“onset” / earlier “offset”) | `{prefix}_offset.png` | `{prefix}_onset.png`, `{prefix}_onset.pdf`, `{prefix}_onset.csv`, `{prefix}_all_tied_peak_readings.csv`. |

The 1 November assistant reported editing Drive copies and instructed downloading them. The current local files demonstrate that those reported changes were not uniformly reflected locally. The later 9 November maximum-Z script again uses `_onset` with extra exports. Do not treat either suffix or PNG-only behavior as globally resolved; preserve the distinction until the user selects a standard for that metric. The script file `create_offset_plot.R` itself does not indicate offset-time detection.

## Other output families

The older dusk script saves fixed names: `daily_total_activity.csv`, `first_hour_dusk_activity.csv`, `daily_dusk_activity_percentage.csv`, `mean_first_hour_dusk_percentage_per_animal.csv`, `first_hour_dusk_percentage_group_summary.csv`, and `first_hour_dusk_activity_percentage_violin.png` / `.pdf`.

The separate Monitor20 generator saves `Monitor20_actogram.png`, `Monitor20_violin_plot.png`, `Monitor20_z_score_plot.png`, `daily_channel_totals.csv`, `daily_coverage.csv` and `z_score_profiles.csv`. These are documented exceptions, not the core mosquito naming standard.

## Plot headings and overwrite behavior

The current violin title includes the input-derived experiment name; subtitles report actual retained timestamps and captions report actual exclusions. Actograms identify mosquito number, group and monitor plus displayed coverage. Group-Z and maximum-Z titles are still generic. Folder names such as `2026_07` are organizational labels and do not prove recorded dates.

The main filename patterns do not encode selected window or exclusion set. Rerunning the same monitor and output directory can overwrite earlier outputs. If multiple runs must be retained, choose separate output directories or agree an added naming rule before changing the standard. Do not silently add dates or rename outputs while merely documenting them.

See also: [Workflow](Workflow-And-Script-Evolution), [Onset definition](Activity-Onset-Definition), [Plot definitions](Plot-Definitions), [Debugging](Debugging-And-Validation), [Current differences](Current-Script-Differences), [Sources](Project-Sources).

Navigation: [Home](Home_crc-mosquito-projects) · [Index](index_crc-mosquito-projects)

Referenced by: [Conversation Evidence](Conversation-Evidence).
