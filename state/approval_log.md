# Approval Log

Record explicit owner approvals only. Each entry identifies the run, artifact/version and the exact scope authorized. “Not recorded (legacy)” means the original approval record did not capture that field; do not backfill by guessing.

| Date (IST) | Run ID | Stage | Artifact/topic | Artifact version | Owner decision (exact) | Scope authorized | Next state |
|---|---|---|---|---|---|---|---|
| 11 Dec 2026 | TSI-2026-12-11-001 | Stage 1 — Topic selection | Grid-scale battery energy storage paired with utility solar in India, anchored by NLC India Renewables' 1,000 MW solar + 660 MW / 2,640 MWh award | Not recorded (legacy) | “Approved” | Authorizes Stage 2 deep research only; no script, production or publication approval | RESEARCH |
| 11 Dec 2026 | TSI-2026-12-11-001 | Stage 2 — Research and scripts | `research/2026-12-11-bess-stage-2.md` | Not recorded (legacy) | “Approved stage” | Authorizes Stage 3 production planning only; no publishing or distribution | PRODUCTION |
| 11 Dec 2026 | TSI-2026-12-11-001 | Stage 3 — Creative direction | `production/2026-12-11-bess-stage-3-plan.md` | Not recorded (legacy) | “Approved proceed” | Authorizes Stage 4 packaging only; no publishing, scheduling or distribution | PACKAGING |
| 11 Dec 2026 | TSI-2026-12-11-001 | Stage 4 — Final package | `content/2026-12-11-stage-4-final-package.md` (archived at `content/2026-12-11/TSI-2026-12-11-001-final-package.md`) | Not recorded (legacy) | “Approved final” | Authorizes Stage 5 final QC and records only. Does not authorize recording changes to locked script, uploading, scheduling, publishing or distribution | FINAL_QC; creator timing check outstanding |
| 11 Dec 2026 | TSI-2026-12-11-002 | Stage 1 — Topic selection | MTAR Technologies — proposed ₹1,000 crore Telangana expansion and precision-engineering growth opportunity | Not recorded (legacy) | “Proceed with mtar” | Authorizes Stage 2 deep research and draft script preparation only; no Stage 3 production, final assets, recording changes, publishing or distribution | OWNER_RESEARCH_SCRIPT_APPROVAL |
| 11 Dec 2026 | TSI-2026-12-11-003 | Stage 1 — Topic selection | Crude oil price decline and its potential impact on Indian investors — sector winners, losers and India macro transmission | Not recorded (legacy) | “Proceed with crude oil topic” | Authorizes Stage 2 deep research and draft script preparation only; no Stage 3 production, final assets, publishing, scheduling or distribution | OWNER_RESEARCH_SCRIPT_APPROVAL |

| 11 Dec 2026, 8:07 PM IST | TSI-2026-12-11-006 | Stage 1 — Topic and format selection | CUMI–Infineon proposed India SiC semiconductor materials opportunity | Stage 1 discovery artifact `research/2026-12-11-daily-discovery-006.md`; approved scope: YouTube Short | “Yt Short” (after prior assistant clarification of formats) | Authorizes Stage 2 deep research and one YouTube Short script (30–60 seconds) only. Instagram Reel and long-form YouTube video are excluded. No production, packaging, publication, scheduling or distribution approval. | RESEARCH |

| 11 Dec 2026 | TSI-2026-12-11-006 | Stage 1 — Format-scope amendment | CUMI–Infineon proposed India SiC semiconductor materials opportunity | `research/2026-12-11-cumi-sic-stage-2.md` (Instagram Reel addition) | “Insta reel please” | Adds an Instagram Reel (exactly 30 seconds) to the previously approved YouTube Short (30–60 seconds). Authorizes Stage 2 script preparation for the Instagram Reel only. No production, packaging, publication, scheduling or distribution approval. | OWNER_RESEARCH_SCRIPT_APPROVAL |

## Stage 5 QC note — prior BESS run
Primary-source checks passed for the 236 GWh BESS planning projection, the ₹14,500 crore VGF composition and the NLC project award. The Instagram Reel's exact 30-second duration remains unverified because no spoken recording/export was supplied. The BESS run is not marked completed until creator-side timing and remaining export checks are confirmed.

## Rules
- Never infer approval from silence, emoji, ambiguous praise or approval of a different stage.
- Each approval authorizes only the immediately stated next stage.
- Research approval, content/package approval and publication authorization are separate permissions.
- Stage 5 final QC pass authorizes only the request for publication authorization; it does not authorize upload or scheduling.
- Publishing, scheduling or distribution requires a separate platform/account/export-specific authorization recorded in state/publication_log.md.
- Preserve legacy approval wording and scope. Do not invent missing timestamps, artifact versions or checksums.
