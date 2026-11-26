---
type: source-summary
up: "[[Home_crc-mosquito-projects]]"
source: "https://chatgpt.com/c/2659659f-a958-8328-90a1-d975a038a335"
updated: 2026-11-26
---

# Project sources and provenance

This wiki reconstructs project practice from retrieved conversations and the current local code, with explicit limits on historical completeness.

## Conversation sources

- ChatGPT project: **Mosquito T-Cycles Analysis**.
- Chat: **Shift Actogram To Dawn**, ID `2659659f-a958-8328-90a1-d975a038a335`; [open conversation](https://chatgpt.com/c/2659659f-a958-8328-90a1-d975a038a335). The chat tool returned five latest turns without an older-page cursor.
- Associated Codex execution history: `6ae0dd3b-1e78-8191-8072-7c4bc43bd0d8` on the durable host. Both available pages were read, yielding 16 turns from 27 October–9 November 2026. [Conversation evidence](Conversation-Evidence) preserves relevant excerpts and stable turn IDs.
- Related local chat **Explain project purpose**, ID `01a136ee-6825-7a60-8171-e216f7d205a5`, was inspected for background and the Monitor20 exception. Its earlier reports are not a fresh verification of sensor units or output correctness.

This is the history exposed by the available tools, not a claim to have read every older ChatGPT message or every chat in the project. Unretrieved early debugging is not invented. Referenced historical image contents and cloud schema attachments were not fully retrieved; current local source is used to check implementation claims.

## Local source snapshot

Project root: `/Users/MAC/Desktop/R_Projects/Actograms_in_Rethomics`. Remote: `https://github.com/kuriofoolio/crc-mosquito-projects.git`. HEAD: `ecd5243a24b476d86ac13b802c47126638d2af16`, dated 12 November 2026. The single local commit is titled “added project files.” Source files below were read on 26 November; fingerprints are also stored in `source-manifest.json` beside the wiki pages. Repository links require access to that GitHub repository.

- [`create_actogram.R`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/create_actogram.R) — 723 lines; SHA-256 `2f0c898ce42240e3955e2b641ab322ec59b57673af599832d2222d1682e175f2`.
- [`create_violin_plot.R`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/create_violin_plot.R) — 564 lines; SHA-256 `31e97d37add95e63a5d3e25a57ed4912c231c8acb89028dea590b26940f3adfe`.
- [`create_z_plot.R`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/create_z_plot.R) — 433 lines; SHA-256 `aab37194493dd504ec0acdcb9d7406b9e6dd106db7fc8574764ad7e9c90aa2eb`.
- [`create_offset_plot.R`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/create_offset_plot.R) — 248 lines; SHA-256 `27ecfef720ffa417335578a27e0bae4f54f0c768a1de3463883eee763549dae2`.
- [`create_first_hour_avg.R`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/create_first_hour_avg.R) — 755 lines; SHA-256 `5f84c5e8af645ad02800be54417638b887231bbea7a0412fb5776df21c1b426c`.
- [`mosquito_sex_specific_activity_summaries.R`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/mosquito_sex_specific_activity_summaries.R) — 214 lines; SHA-256 `e875564f801747fc1160fc50c7c78607e5e1bdf54165125995962223d956610c`.
- [`numeric_check.R`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/numeric_check.R) — 36 lines; SHA-256 `98843232bb88aa08c5555ba3137e73f0fee2d705ceee1d498a64a4efa71e262b`.
- [`generated_by_codex/monitor20/generate.R`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/generated_by_codex/monitor20/generate.R) — 59 lines; SHA-256 `db9de9be9058495192124f03a20dd4b3d6bbe2a61a219b0cfd1922753714eb92`.
- [`generated_by_codex/monitor20/README.txt`](https://github.com/kuriofoolio/crc-mosquito-projects/blob/ecd5243a24b476d86ac13b802c47126638d2af16/generated_by_codex/monitor20/README.txt) — 18 lines; SHA-256 `5789cc4e59f06d430532a82bcb4c1a8b17fabb504f98accf7a6ed580933b864c`.

## Evidence precedence

User definitions establish intended meaning. Present code establishes current implementation. Prior assistant replies establish what was recommended or reported at the time, not proof that every local file received the change. Raw measurements require a verified dataset and actual run; none were produced by this documentation pass.

Local pre-existing worktree changes included `.DS_Store` modifications and deleted example monitor files. They were left untouched. No synthetic data or plot results were introduced.

## Wiki maintenance

The wiki is a separate Git repository attached to `https://github.com/kuriofoolio/crc-mosquito-projects.wiki.git`, checked out as `.llm-wiki/` inside the R project. Git author identity was configured from the user’s supplied details. Preserve the existing Home page and append each documentation operation to the wiki log; commit content and log separately.

See also: [Workflow](Workflow-And-Script-Evolution), [Debugging](Debugging-And-Validation), [Onset](Activity-Onset-Definition), [Time and light](Time-And-Light-Dark-Cycles), [Plot definitions](Plot-Definitions), [Naming](Plot-Naming-Conventions), [Current differences](Current-Script-Differences).

Navigation: [Home](Home_crc-mosquito-projects) · [Index](index_crc-mosquito-projects)

Referenced by: [SCHEMA_crc mosquito projects](SCHEMA_crc-mosquito-projects).

Referenced by: [log_crc mosquito projects](log_crc-mosquito-projects).
