---
type: reference
up: "[[Home_crc-mosquito-projects]]"
source: "/Users/MAC/Desktop/R_Projects/Actograms_in_Rethomics"
updated: 2026-11-26
---

# Current script differences and open questions

The local scripts preserve several stages of development, so established methodological choices and current implementation must be read separately.

Reviewed 26 November 2026 against local HEAD `ecd5243a24b476d86ac13b802c47126638d2af16`; no analysis scripts were edited or executed for this wiki. See [Sources](Project-Sources).

| Area | Current evidence | Follow-up before standardizing |
|---|---|---|
| Configurations differ | Actogram and group-Z use `TcEight_example/Monitor13_10.txt` and all days with no exclusions. Violin and maximum-Z use `2026_09/Monitor13.txt`, select 22–25 August, and exclude 1,2,4,5,8,10,11,12,13,16,18,21,26,28. | Confirm each intended dataset and window from its contents; a September folder can contain other dates. These are saved settings, not universal defaults. |
| Names and formats | Group-Z retains generic CSV/PNG/PDF; maximum-Z uses `_onset` exports while earlier requested naming used `_offset.png`. | Agree whether to apply the earlier image convention or preserve later exports. |
| Undefined Z | Group-Z substitutes zero for nonpositive SD and can fail when SD is NA; maximum-Z uses missing scores with explicit outcomes. | Align policy deliberately and report unavailable animals. |
| Timestamp boundaries | Actogram uses complete end-stamped intervals; statistical filters act on reconstructed timestamps. | Establish bin semantics across import routes before exact comparisons. |
| Timezone | Main scripts use UTC for parsing; group-Z clock formatting omits `tz`; older dusk code uses system-local time. | Verify all plotted clock components use the intended written-time convention. |
| Coverage | Daily-total violin includes partial days; group-Z pools readings rather than equal-weight animal/day profiles. | Choose completeness and weighting rules suited to the analysis; do not silently reinterpret old outputs. |
| Validity | Actogram explicitly reads raw status and light. Statistical imports rely on damr plus differing downstream checks. | Inspect installed importer behavior and real retained gaps before claiming identical handling. |
| Dusk and grouping | First-hour script contains fixed July times and factor-code IDs; sex-specific script assumes odd/even sex and a 28-hour cycle. | Treat them as separate historical workflows requiring configuration/ID review. |
| T-cycle length | Main actograms advance 24-hour calendar rows and scheduled shading repeats daily. | For a non-24-hour biological T-cycle, decide which plots should use clock time versus cycle phase; the current code does not infer this automatically. |
| Periodogram | Optional, disabled by default, range 14–34 hours in current actogram code. | Validate its separate damr time origin and selected lighting regime before enabling; this branch was not executed here. |

## Historical claims versus verified facts

Earlier assistant replies sometimes state that files were fixed or outputs generated. This wiki treats them as historical reports unless current code or retrieved execution evidence supports them. Screenshots and old attachments were not used as measurements. The prior YAML schema is a workflow specification, not executable configuration; it is not automatically loaded by the R scripts.

See also: [Workflow](Workflow-And-Script-Evolution), [Debugging](Debugging-And-Validation), [Plot definitions](Plot-Definitions), [Onset](Activity-Onset-Definition), [Time and light](Time-And-Light-Dark-Cycles), [Naming](Plot-Naming-Conventions).

Navigation: [Home](Home_crc-mosquito-projects) · [Index](index_crc-mosquito-projects)

Referenced by: [SCHEMA_crc mosquito projects](SCHEMA_crc-mosquito-projects).
