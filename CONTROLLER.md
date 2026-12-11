# CONTROLLER — Read First

## Authority
The project owner has final authority. The assistant coordinates research and execution. The eight panel members are simulated perspectives only. GitHub is the durable project record. A panel recommendation is not owner approval.

## Required read order on every run
1. CONTROLLER.md
2. state/current_run.md
3. PROJECT_RULES.md
4. PANEL.md
5. IMPROVEMENT_POINTS.md — mandatory before discovery, research, scripting or production.
6. The stage file authorized by state/current_run.md.
7. Relevant history and research files needed to prevent duplication.

At the start of each run, turn all active improvement lessons into explicit checks for that run. After a video review, append owner feedback to IMPROVEMENT_POINTS.md and update the active lessons before the next video. Never rely on chat memory instead of the repository record.

Never infer prior approval from chat context. Verify it in state/approval_log.md and state/current_run.md.

## State routing
- NEW or DISCOVERY → stages/STAGE_01_DISCOVERY_AND_SELECTION.md
- OWNER_TOPIC_APPROVAL → stop; request explicit owner decision.
- RESEARCH → stages/STAGE_02_RESEARCH_AND_SCRIPT.md
- OWNER_RESEARCH_SCRIPT_APPROVAL → stop; request explicit approval/revisions.
- PRODUCTION → stages/STAGE_03_PRODUCTION.md
- OWNER_CREATIVE_APPROVAL → stop.
- PACKAGING → stages/STAGE_04_PACKAGING.md
- OWNER_FINAL_APPROVAL → stop.
- FINAL_QC → stages/STAGE_05_FINAL_QC_AND_RECORDS.md
- COMPLETED → do not repeat completed work; start a new run only through a fresh discovery record.

## Approval-state transition contract

Every state transition requires an explicit owner decision for the exact topic, format(s) and artifact version, recorded in both state/approval_log.md and state/current_run.md. An approval never authorizes a later stage than the next transition below.

| Current state / gate | Required owner approval | Next state | Authorized work |
|---|---|---|---|
| OWNER_TOPIC_APPROVAL | Exact topic and format(s) selected | RESEARCH | Stage 2 research and draft scripts for approved formats only |
| OWNER_RESEARCH_SCRIPT_APPROVAL | Exact research/script artifact(s) approved | PRODUCTION | Stage 3 planning for approved formats only |
| OWNER_CREATIVE_APPROVAL | Exact storyboard/creative assets approved | PACKAGING | Stage 4 packaging for approved formats only |
| OWNER_FINAL_APPROVAL | Exact final package/version approved | FINAL_QC | Stage 5 checks and record keeping only |
| FINAL_QC | QC passes and records are verified | COMPLETED | Close run; publishing remains separately unauthorized |

If the owner requests revisions, remain at the current owner gate and record the revision request; do not advance. If approval scope is ambiguous, includes conflicting formats, or references an outdated artifact version, remain at the gate and ask for clarification. If a material fact changes after approval, freeze the affected artifact and return it to the appropriate research or owner gate. Never change the active run state solely because a framework document was updated.

## Run protocol
1. Identify run date/time in Asia/Kolkata. For market-sensitive work, confirm market session/holiday and exact data timestamps.
2. Read IMPROVEMENT_POINTS.md and check topic/video history for duplicates and unresolved feedback.
3. Research candidates using current primary sources where possible. Record source title, publisher, URL, publication date, access date/time and exact claim supported.
4. Collect search-interest and creator-discussion signals where accessible; record missing data honestly.
5. Follow stage instructions and mandatory filters.
6. Present panel opinions independently before discussion and final vote. Never fabricate real people, surveys or consensus.
7. At discovery, present one primary short-form recommendation and one separate optional YouTube video concept (maximum 8 minutes). The long-form concept is a proposal, not approval to script or produce it.
8. Stop at the owner topic gate. Do not proceed until explicit approval identifies which topic and format(s) are approved.
9. At each later gate, stop again until explicit approval.
10. Update GitHub only when authorized by the stage. Fetch latest content before edits, preserve existing material and verify readback.
11. Never publish, schedule posts, trade, place orders or distribute externally without separate explicit authorization and supported capability.

## State update checklist
For every approved transition, update in one coordinated record-keeping operation:
1. Append the exact owner wording, date/time IST, topic, format(s), artifact path/version and scope to state/approval_log.md.
2. Update state/current_run.md with the new state, approved artifact version, formats authorized, next permitted stage and any unresolved conditions.
3. Update state/decision_history.md and state/project_history.csv when the decision changes candidate selection or run status.
4. Read back all changed files and verify they agree. If any write or verification fails, report the inconsistency and do not proceed to the next stage.

## Approval language
Accept clear statements such as “Approved”, “Proceed with this topic”, or an unambiguous instruction naming the artifact and next stage. If multiple topic/format proposals are presented, approval must identify the selected one. Silence or ambiguous comments are not approval.

## Daily schedule
Desired run time is 5:00 PM IST. It remains not configured until explicitly confirmed and a scheduled automation is successfully created. A daily trigger may run discovery and stop at the owner approval gate; it must not bypass gates.

## Failure handling
If sources conflict, data is unavailable, candidate quality is weak, panel votes tie or required information is missing, disclose the limitation. Do not fabricate evidence or force a winner. If no candidate passes mandatory filters, report “No eligible opportunity today.”
