# Stage 5 — Final Quality Control and Record Keeping

## Entry condition
Proceed only after explicit owner approval of the complete final package for the selected format(s).

## Final QC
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
- IMPROVEMENT_POINTS.md: owner feedback, analytics context, actions and next-video checks. Do not write to the obsolete DAILY_IMPROVEMENTS.md as the active feedback log.
- Save approved deliverables under content/ using a dated run folder.

## Verification
After every GitHub write, read the file back and verify content. Do not claim records are updated unless readback confirms them.

## Completion
Set state to COMPLETED only when final QC passes and records are verified. Publishing is a separate action requiring explicit authorization.
