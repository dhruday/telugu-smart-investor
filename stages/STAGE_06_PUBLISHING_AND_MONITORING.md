# Stage 6 — Publishing and Post-Publication Monitoring

## Entry condition and hard authorization gate
Enter only from OWNER_PUBLICATION_AUTHORIZATION after Stage 5 QC has passed. Before any upload, scheduling or distribution, verify a separate, current owner authorization in both state/current_run.md and state/publication_log.md.

The authorization must identify all of:
- Run ID and exact topic.
- Platform and exact account/channel.
- Exact final export filename and immutable version identifier (prefer SHA-256 checksum where available).
- Exact approved title, thumbnail/cover, caption/description, hashtags, disclosures and other package version.
- Action: publish now or schedule; if scheduling, exact date, time and timezone.
- Any platform-specific scope or restrictions.
- Owner's unambiguous wording and authorization timestamp in IST.

Generic “approved”, script approval, package approval, QC pass, or permission for one platform does not authorize another platform or a changed export/package. If any item is missing, stale or mismatched, stop and ask. Do not infer permission from prior runs.

## Pre-publication freshness and integrity check
Immediately before upload/scheduling:
1. Re-check every material time-sensitive claim against current primary sources and record timestamps in the claim matrix.
2. Check for new exchange filings, company announcements, regulator notices, corrected/withdrawn sources, market-price changes, macro releases, fund portfolio/factsheet changes or IPO-status changes relevant to the content.
3. Verify the approved export checksum/version and package files match the owner-authorized versions.
4. Verify all assets have complete provenance and rights for the selected platform, territory, commercial use and publication date.
5. Confirm caption, title, thumbnail, source notes, disclaimers and spoken/subtitle content remain consistent.
6. Confirm the selected account/channel, audience setting, visibility, tags and schedule are exactly as authorized.

If a material change affects the thesis, risk, numbers, beneficiary map or title promise, stop. Return to Stage 2 and obtain the required renewed approvals; do not patch the published-ready export silently. Minor platform metadata corrections that do not alter claims still require logging and owner confirmation if they change the approved package.

## Publishing execution
- Use a publishing integration only if it is actually available, authorized and supports the requested platform/action. Never claim to have uploaded, scheduled or published without a verified platform response.
- If no supported publishing capability is available, provide the owner with the exact verified upload steps and checklist. The owner performs the upload; the assistant records only what the owner confirms or what can be independently verified from a public URL.
- Do not request or store passwords, one-time codes, recovery codes or session tokens.
- Do not bypass platform restrictions, copyright checks, account security or disclosure requirements.
- Do not publish to additional platforms or accounts under a single-platform approval.
- For scheduled content, record the platform's schedule confirmation and exact displayed date/time/timezone. A schedule confirmation is not proof that the item later published successfully.

## Publication verification and records
After publishing, verify the public item through the platform response or public URL where possible. Record:
- Run ID; platform; account/channel; public URL or platform content ID.
- Actual publication date/time and timezone, or scheduled date/time and timezone.
- Exact export/package version and checksum.
- Published title, thumbnail/cover, caption/description and disclosure version.
- Platform result/status, verification method, verification timestamp and any warnings.
- Any discrepancy from the authorized package and corrective action.

If publication cannot be verified, mark status UNVERIFIED, disclose the limitation and do not claim success. If the platform rejects, removes, limits or flags the item, record the exact notice and do not repeatedly resubmit without diagnosing the cause and obtaining any required owner approval.

## Post-publication monitoring
Agree a practical first review window with the owner; do not assume a cadence or send unsolicited recurring updates. Capture analytics at clearly stated upload ages and measurement windows:
- Views, impressions/reach and platform distribution indicators.
- CTR where applicable; viewed-vs-swiped-away for Shorts where available.
- Average view duration, average percentage viewed and retention/drop-off curve.
- Likes, comments, shares, saves where available and subscribers/followers gained.
- Platform warnings, copyright claims, restrictions, comments requiring factual correction and material audience misunderstandings.

Record source (platform analytics or public page), capture date/time, upload age, measurement window and missing metrics as N/A. Compare only with same-format content at comparable upload ages. Apply the Stage 5 analytics diagnosis protocol; treat small samples as provisional and do not claim causation.

If a material factual error, rights issue, privacy issue or misleading claim is discovered after publication, alert the owner promptly, preserve evidence and recommend the appropriate correction, edit, pause or removal. Do not independently alter or remove a published item unless separately authorized and supported.

## Closeout
Update state/publication_log.md, state/current_run.md, state/project_history.csv and state/decision_history.md as applicable. Verify all writes by readback. Mark the run COMPLETED only when publication outcome is accurately recorded, any agreed monitoring window is complete, analytics/limitations are logged and outstanding corrective actions have an owner/status. If the owner chooses not to publish, record NOT_PUBLISHED_BY_OWNER and close only after explicit owner direction; do not represent it as published.
