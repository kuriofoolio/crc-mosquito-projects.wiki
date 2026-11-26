---
type: reference
up: "[[Home_crc-mosquito-projects]]"
source: "/Users/MAC/Desktop/R_Projects/Actograms_in_Rethomics"
updated: 2026-11-26
---

# Plot definitions and animal groups

The main plots answer different questions and must preserve their experimental units and grouping rules.

## Established three-group layout

| Group | Original monitor channels | Roster size before exclusions |
|---|---|---|
| Female virgin | 1, 3, 5, 9, 11, 13, 17, 19, 21, 25, 27, 29 | 12 |
| Male | 2, 4, 10, 12, 18, 20, 26, 28 | 8 |
| Mated female | 6, 7, 8, 14, 15, 16, 22, 23, 24, 30, 31, 32 | 12 |

Source: group-assignment sections in the four main plotting scripts. This is the recorded channel-loading arrangement, not a universal sex mapping. Extract the original channel suffix after `|` in damr IDs; `as.integer(id)` can return factor positions. Exclude animals before statistics, keep their original numbers, and derive sample sizes from usable plotted animals. In the historical July example, excluding 21 and 25 leaves roster counts 10/8/12; usable counts still depend on data.

## Actograms

Raw counts, one animal per PDF page, successive calendar-date rows, 48-hour double plotting, configured dawn reference. One fixed display scale per animal; scales can differ across animals. Read [Time and light](Time-And-Light-Dark-Cycles) for bin and shading semantics.

## Daily-total violin

`create_violin_plot.R` sums finite counts per animal/calendar day and then averages available daily totals for each animal. Each point is one animal's mean daily total, not one minute or one day. Horizontal violins compare the three groups; boxplots show median/IQR; point jitter stays on the group axis. A density is drawn only where a group has at least two distinct usable animal values. Undefined animal summaries are omitted and reported; labels use actual usable n. Partial days remain included without filling missing hours. A short day can therefore have a lower total simply because coverage is shorter.

## Group-Z profile

`create_z_plot.R` computes each animal's Z-score over the retained period, then averages observations by group and exact fractional clock hour across days. The code comment says “group × hour,” but no integer-hour binning occurs. Current aggregation pools readings; unequal coverage can produce unequal animal/day contributions. The exported `n` counts nonmissing readings, not animals. Group colors are green (female virgin), blue (male), red (mated female).

Current code assigns zero if SD is not positive and does not robustly handle all-missing SD; this is an implementation limitation, not a methodological endorsement. The maximum-Z script handles undefined scores differently. See [Current differences](Current-Script-Differences).

## Maximum-Z plot

One maximum standardized reading per animal, horizontal axis = maximum Z-score, vertical axis = original animal number. See the exact [user-defined onset metric](Activity-Onset-Definition).

## First-hour dusk violin

`create_first_hour_avg.R` averages each animal's daily dusk percentages; each animal contributes one value. This differs from the daily-total violin's mean count. The stored July schedule and all historical script settings need checking before reuse.

## Monitor20 exception

`generated_by_codex/monitor20/README.txt` and `generate.R` describe channel/sensor plots with unverified units. Their violin uses daily sums per channel with one point per complete valid day; their Z profiles average 30-minute daily profiles equally across days. Those are different units and weighting from the main mosquito group scripts. Do not apply Monitor13's animal groups to Monitor20 without evidence.

See also: [Workflow](Workflow-And-Script-Evolution), [Onset](Activity-Onset-Definition), [Time and light](Time-And-Light-Dark-Cycles), [Naming](Plot-Naming-Conventions), [Debugging](Debugging-And-Validation), [Sources](Project-Sources).

Navigation: [Home](Home_crc-mosquito-projects) · [Index](index_crc-mosquito-projects)
