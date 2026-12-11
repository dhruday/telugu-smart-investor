# Stage 5 — Final Quality Control and Record Keeping

## Entry condition
Proceed only after explicit owner approval of the complete final package for the selected format(s).

## Final QC and freshness gate
Verify every final claim against the approved claim-to-source matrix and the latest available source. For each time-sensitive claim, record:
- Last verified value/status and its source timestamp.
- Freshness threshold selected for the claim type and why it is appropriate.
- Re-check date/time IST and current source timestamp.
- Whether the new evidence changes the approved thesis, number, risk, beneficiary map, title or script.

Re-check relevant prices/market data, exchange filings, company announcements, macro releases, fund factsheets/portfolios, IPO status, regulator notices and source corrections as applicable. There is no universal freshness period: set a conservative threshold at research time based on volatility and release cadence. Re-check again immediately before publication in Stage 6.

If a material fact changes, a source is corrected/withdrawn, or a claim falls outside its freshness threshold, freeze affected assets. Return the claim to Stage 2 research and the relevant owner approval gate before restoring it. If the original source is inaccessible, seek a primary or independent replacement; do not rely solely on a cached headline or unsupported summary. Record unresolved source conflicts and remove or qualify claims that cannot be reconciled. Critical unresolved facts mean QC FAIL / HOLD, not a conditional pass.

## General QC
Verify:
- Factual claims match cited sources and timestamps.
- No unsupported forecast, guaranteed return, misleading hook or hidden material risk.
- Script runtime and language requirements are met: Reel exactly 30 seconds, Short 30–60 seconds, optional YouTube video maximum 8 minutes.
- The second-by-second audit is complete and no dead seconds remain without a deliberate reason.
- Every active lesson in IMPROVEMENT_POINTS.md has been checked and exceptions explained.
- Clear verdict, viewer learning outcome and beneficiary/non-beneficiary map are present where evidence supports them.
- Instagram and YouTube assets are internally consistent.
- Copyright, privacy, disclosure and platform-policy issues are addressed.
- All owner revisions and locked content are respected.
- All links and references are usable.
- External publication/distribution remains unperformed unless separately authorized.

## Asset provenance gate
Before QC passes, every non-trivial image, video, audio track, chart, font, template and other production asset must have an entry in the run's asset register. Record asset ID, filename/use, creator/provider, original URL or generation method, retrieval/generation date, licence/permission evidence, permitted platforms and commercial-use scope, attribution requirement, modification, expiry/restrictions and final disposition. Mark generated assets as generated. Do not use assets with unknown or incompatible rights; do not assume music licensed for one platform is cleared for another. Verify charts and data visuals against source data and preserve source files where possible.

## Short-form final-render QC — mandatory for approved Reel/Short

Check the actual exported file, not just the script or editing timeline:
- Instagram Reel final export is exactly 00:30; YouTube Short is between 00:30 and 01:00. Record measured duration from the final file/player.
- Export is vertical 9:16; resolution and frame rate meet the platform/production specification selected for the run. Record actual export properties rather than assuming them.
- Audio is intelligible and synchronized; no clipping, abrupt cut-offs, unintended silence or music masking speech.
- Spoken copy, captions and on-screen text match the approved script; subtitle timing, spelling, Telugu glyph rendering and line breaks are checked.
- Text remains inside safe areas, legible on a phone, high-contrast and not obscured by platform UI.
- No black frames, frozen frames, missing assets, unintended overlays, visual glitches or abrupt transition errors.
- Charts, figures, labels and source notes are readable, correctly dated and not distorted or misleading.
- First frame and opening seconds deliver the approved hook; final verdict and CTA are present and not cut off.
- Cover/title/caption promises match the approved content and do not imply guaranteed returns.
- Exported audio, captions, visual sequence and final runtime are checked against the approved artifact version.
- Record export filename/version, actual runtime, resolution, aspect ratio, frame rate, QC date and Pass / Revise result. Any critical failure returns to revision; do not mark complete.

## Long-form final-render QC — mandatory for approved long-form
Check the final rendered video, not only the script:
- Runtime is 8:00 or less; chapter timestamps match the actual rendered timeline.
- Every chapter has a clear purpose, a distinct viewer takeaway and evidence appropriate to its claims.
- Chapter order creates a coherent progression; transitions explain why the next section matters.
- The opening delivers the title/thumbnail promise quickly; no prolonged greeting or setup.
- Evidence density remains adequate throughout; figures have units, dates, context and on-screen source attribution where practical.
- Visuals change purposefully and support the explanation; no repetitive stock footage or static slides used merely to fill time.
- No repeated insight, unnecessary recap, dead air, padding or jargon-heavy stretch.
- Examples, counterarguments, risks and beneficiary/non-beneficiary analysis are balanced and accurately qualified.
- The final verdict answers the opening question and matches the evidence; CTA does not displace the conclusion.
- Title and thumbnail promise is fulfilled by the video; neither exaggerates certainty or likely returns.
- Final export audio, captions/subtitles, text legibility, aspect ratio, transitions and source/disclaimer visibility are checked.
- Record final rendered runtime, chapter timestamps, export/version identifier and QC outcome. Any failed critical check returns to revision; do not mark complete.

## Post-video feedback and analytics
After the owner reviews the completed video, capture their feedback in IMPROVEMENT_POINTS.md. Where provided, record platform analytics: views, impressions, CTR where applicable, average view duration, average percentage viewed, retention curve/drop-off points, viewed-vs-swiped-away for Shorts, likes, comments, shares and subscribers gained. Include upload age, measurement window and source. Diagnose likely weaknesses without claiming causation from limited data. Convert each issue into a root cause, next-video action, priority and verification check. Update active lessons for the next run.

### Analytics diagnosis protocol
Use same-format videos and comparable upload-age windows as the baseline; do not import universal benchmark thresholds. Diagnose in this order:
1. Low impressions/reach: check topic demand, distribution eligibility, posting context and sample size before changing the creative.
2. Weak CTR (long-form) or weak viewed-vs-swiped-away (Shorts): test title/thumbnail promise or first-frame/hook clarity respectively; do not change the whole thesis without evidence.
3. Strong initial response but sharp early retention drop: inspect the exact opening seconds for mismatch, slow setup, unclear claim or delayed payoff.
4. Mid-video retention drop: map the drop to the relevant sentence/visual/chapter; check repetition, complexity, pacing and missing transitions.
5. Good retention but weak engagement/conversion: inspect verdict usefulness, audience question, CTA relevance and comment/share prompt.
6. Strong views but weak average percentage viewed: compare runtime and retention shape with same-format peers; inspect whether the video is too long or payoff arrives too late.

For every diagnosis record the observation, comparable baseline and window, plausible root-cause hypothesis (not asserted causation), one prioritized change for the next video, and the metric/check that would confirm or reject it. Avoid changing multiple major variables at once where practical. Treat small samples and immature upload windows as provisional.

## Records
Fetch latest versions before every edit. Update only relevant files:
- state/current_run.md: completion date, approved artifact versions and next state.
- state/approval_log.md: exact owner approvals and dates.
- state/decision_history.md: winning topic, panel votes, dissent and owner decision.
- state/project_history.csv: selected topic and status; retain rejected candidates and reasons. Append format_proposed, format_created, format_published, video_url, publication_date, content_angle, reused_topic and new_catalyst fields; preserve all existing rows and values.
- state/publication_log.md: separate platform-specific publication permission and outcome.
- Create a per-run copy of `research/ASSET_REGISTER_TEMPLATE.md` under the dated content folder; maintain full provenance and rights for all production assets.
- IMPROVEMENT_POINTS.md: owner feedback, analytics context, actions and next-video checks. Do not write to the obsolete DAILY_IMPROVEMENTS.md as the active feedback log.
- Save approved deliverables under content/ using a dated run folder.

## Verification
After every GitHub write, read the file back and verify content. Do not claim records are updated unless readback confirms them.

## Completion
Stage 5 QC pass advances only to OWNER_PUBLICATION_AUTHORIZATION. It does not mark the run COMPLETED and does not authorize upload, scheduling or distribution. Close the run only after Stage 6 publication outcome/owner-operated publication verification and the agreed monitoring record are complete.
