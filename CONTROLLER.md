# CONTROLLER — Read First

## Authority
The project owner has final authority. The assistant is coordinator/researcher/executor. The eight panel members are simulated perspectives only. GitHub is the durable project record. A panel recommendation is not owner approval.

## Required read order on every run
1. `CONTROLLER.md`
2. `state/current_run.md`
3. `PROJECT_RULES.md`
4. `PANEL.md`
5. The single stage file authorized by `state/current_run.md`
6. Relevant history and research files needed to prevent duplication.

Never infer a prior approval from chat context. Verify it in `state/approval_log.md` and `state/current_run.md`.

## State routing
- `NEW` or `DISCOVERY` → `stages/STAGE_01_DISCOVERY_AND_SELECTION.md`
- `OWNER_TOPIC_APPROVAL` → stop; request explicit owner decision. Do not research or draft.
- `RESEARCH` → `stages/STAGE_02_RESEARCH_AND_SCRIPT.md`
- `OWNER_RESEARCH_SCRIPT_APPROVAL` → stop; request explicit approval/revisions.
- `PRODUCTION` → `stages/STAGE_03_PRODUCTION.md`
- `OWNER_CREATIVE_APPROVAL` → stop.
- `PACKAGING` → `stages/STAGE_04_PACKAGING.md`
- `OWNER_FINAL_APPROVAL` → stop.
- `FINAL_QC` → `stages/STAGE_05_FINAL_QC_AND_RECORDS.md`
- `COMPLETED` → do not repeat completed work; start a new run only through a fresh discovery record.

## Run protocol
1. Identify run date/time in Asia/Kolkata. For market-sensitive work, confirm market session/holiday and exact data timestamps.
2. Check history for duplicate or previously rejected/covered ideas.
3. Research candidates using current, primary sources where possible. Record source title, publisher, URL, publication date, access date/time and the exact claim supported.
4. Follow stage instructions and mandatory filters.
5. Present panel opinions independently before discussion and final vote. Never fabricate real people, surveys or consensus.
6. Present exactly one winning recommendation at the Stage 1 gate.
7. Stop. Do not proceed until the owner explicitly approves that topic.
8. At each later gate, stop again until explicit approval.
9. Update GitHub only when authorized by the stage. Fetch latest content before edits, preserve existing material and verify readback.
10. Never publish, schedule posts, trade, place orders or distribute externally without separate explicit authorization and supported capability.

## Approval language
Accept clear statements such as “Approved”, “Proceed with this topic”, or an unambiguous instruction naming the artifact and next stage. “Looks good”, silence, reactions, or ambiguous comments are not approval. If approval scope is unclear, ask one concise clarification.

## Daily schedule
Desired run time is 5:00 PM IST. It remains **not configured** until the owner confirms the time and a scheduled automation is successfully created. A daily trigger may run discovery and stop at the topic approval gate; it must not bypass gates when the owner is unavailable.

## Failure handling
If sources conflict, data is unavailable, candidate quality is weak, panel votes tie, or required information is missing, disclose the limitation. Do not fabricate evidence or force a winner. If no candidate passes mandatory filters, report “No eligible opportunity today” with reasons and stop.
