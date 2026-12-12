# Decision History

## Project configuration decisions
- Project: Telugu Smart Investor — Investment Opportunity Intelligence Engine.
- Scope: all seven approved categories (Indian equities/stocks; mutual funds/categories; emerging sectors/industries; long-term themes; macro developments; IPOs/emerging opportunities; global developments affecting Indian markets).
- Primary objective: investment opportunity research and intelligent content-topic discovery.
- Daily discovery target: 16–20 credible candidates, subject to evidence quality; never pad.
- Evaluation: eight permanent simulated voting personas, independent opinions/votes, discussion, transparent scoring and dissent. A separate Long-form Editorial Reviewer overlay assesses long-form suitability but is not a ninth voting persona.
- Selection: one primary short-form topic and one optional YouTube video concept (maximum 8 minutes) are presented for owner consideration. Owner may approve either, both, reject or request changes. No eligible topic is an acceptable outcome.
- Scoring: Investment Opportunity Score (100), Attention & Discovery Score (0–10), Discovery Priority Index (100) and Long-form Content-Depth Score (0–10) remain separate; none overrides eligibility, evidence, risk review or owner approval.
- Analysis: all ten Stage 2 investment research dimensions.
- Formats: Instagram Reels (exactly 30 seconds), YouTube Shorts (30–60 seconds), and optional YouTube video (maximum 8 minutes) only after explicit format-specific owner approval.
- Creative standard: strong first-five-second curiosity hook; engaging natural Telugu-English; every second teaches or engages; clear verdict and beneficiary/non-beneficiary analysis where evidence supports it; original funny cinematic CTA linking Like + Subscribe.
- Quality loop: read IMPROVEMENT_POINTS.md before every run; apply owner feedback and available analytics; complete second-by-second script audit for each approved format.
- History: maintain selected, rejected, covered, deferred and reconsidered topics, with reasons.
- Repository: dhruday/telugu-smart-investor, branch main.
- Target schedule: 5:00 PM IST, pending explicit confirmation and successful automation setup.

## Audit remediation — 11 December 2026
- Added deterministic investment-score aggregation: seven weighted dimensions, named primary/cross-check evaluators, explicit N/A substitution and independent qualitative voting.
- Added reproducible Attention & Discovery Score components, a 7-day default window, N/A rescaling, coverage/confidence and a rule against treating creator views as search volume.
- Made the Long-form Editorial Reviewer overlay mandatory for approved long-form research/scripts before owner Stage 2 approval.
- Added chapter-by-chapter final-render long-form QC and a structured analytics diagnosis-to-next-video test protocol.
- Extended project-history schema for proposed/created/published formats, URLs, publication date, angle, reuse and new catalyst. Existing rows remain unchanged.
- Verified owner-designated channels: Money Purse (@moneypurse) and DAY TRADER తెలుగు (@daytradertelugu); added their canonical URLs to the source registry.

## Follow-up audit remediation — 11 December 2026
- Added a consistent 19-column project-history CSV schema and normalized all existing records to that schema without changing their original 11-field values.
- Added explicit state-transition requirements, exact approval scope and cross-file readback checks.
- Added anchored rating definitions for 0–5 investment dimensions and 0–10 long-form content depth.
- Defined Risk Manager escalation and mandatory-disqualifier adjudication with evidence, cross-check and hold/disqualify outcomes.
- Added short-form final-export QC and a tiered discovery funnel with full panel review for up to five strongest eligible candidates.
- Active run approvals and prior project records remain unchanged.

## Historical configuration note
The original setup deferred long-form content. The owner later requested one optional YouTube topic per daily discovery run, suitable for a maximum 8-minute video. This later decision supersedes the earlier project-wide deferral. Earlier run approvals and artifact scopes remain unchanged.

## Run 001 — BESS
- Date: 11 December 2026.
- Topic: grid-scale BESS paired with utility solar, anchored by NLC India Renewables' 1,000 MW solar + 660 MW / 2,640 MWh award.
- Stage 1 score: 86.15 / 100; simulated panel vote 7 Support, 0 Oppose, 1 Abstain.
- Owner approvals for Stages 1–4 recorded.
- Stage 5 factual/source checks passed; creator-side exact 30-second Reel timing and render QC remain outstanding.
- Final package archived at content/2026-12-11/TSI-2026-12-11-001-final-package.md.
- This run remains preserved and is not changed by later project configuration updates.

## Run 002 — MTAR Technologies
- Date: 11 December 2026.
- Topic: MTAR's proposed ₹1,000 crore Telangana expansion and precision-engineering growth opportunity.
- Owner Stage 1 decision: “Proceed with mtar”.
- Scope: Stage 2 research and draft script preparation only.
- Stage 2 result: research brief, scenario analysis, risks, eight-persona review, draft Instagram Reel and YouTube Short scripts, packaging concepts and fact-check matrix completed.
- Key figures: ₹5,976.5 crore order book at 30 Sep 2026; Q2 FY27 revenue ₹406.8 crore (+200% YoY); proposed ₹1,000 crore five-year Telangana MoU; ₹45 crore SLB first-article orders for data-centre infrastructure components, with qualification in progress.
- Key risks: demanding valuation; MoU is not confirmed orders or revenue; capex funding/phasing not disclosed; customer concentration and qualification risks; execution, working capital and cash conversion; pledged promoter shares.
- Owner Stage 2 approval: pending.
- Full artifact: research/2026-12-11-mtar-stage-2.md.

## Owner approvals
All approval records are stored in state/approval_log.md. No approval is inferred beyond the exact scope recorded.

## Run 003 — Crude oil macro and sector opportunity
- Date: 11 December 2026.
- Owner Stage 1 decision: “Proceed with crude oil topic”. This selects the previously watchlisted C04 topic for a separate run; it supersedes the BESS recommendation for this new run only and does not alter earlier run records.
- Topic: impact of falling crude oil prices on India's import bill, inflation, currency and selected sector margins.
- Stage 2 result: research brief, scenario analysis, risks, eight-persona review, draft Instagram Reel and YouTube Short scripts, packaging concepts and fact-check matrix completed.
- Panel: 7 Support, 0 Oppose, 1 Abstain. Risk Manager abstained due to short-term price volatility and unverified durable downtrend.
- Key caution: Brent intraday snapshots differ; the Indian crude basket and landed cost must be checked separately. Currency, freight, taxes, retail pricing, inventory and product spreads can offset benefits.
- Owner Stage 2 approval: pending.
- Full artifact: research/2026-12-11-crude-oil-stage-2.md.


## Run 004 — Fresh daily opportunity discovery — 11 December 2026
- Research cutoff: 7:14 PM IST, post-market.
- Screened 20 leads; 3 passed eligibility and received full simulated eight-persona review.
- Mandatory Screener.in, StockEdge and Trendlyne scans were attempted. Screener and StockEdge were partially accessible; Trendlyne's accessible momentum screen was stale (last updated 2 Dec 2026). Access limitations are documented in research/2026-12-11-platform-scan-004.md.
- Primary Stage 1 recommendation: India's CBG scale-up under the GOBARdhan scheme, anchored by the 10 Dec Praj Industries / JK India eAgriTech proposed 100 TPD JV. Investment Opportunity Score 81.25/100; simulated panel 7 Support, 1 Oppose. Risk Manager's execution/economics objection is preserved as a material risk, not a mandatory disqualifier.
- Optional long-form concept: same CBG theme, Long-form Content-Depth Score 9.0/10, proposed runtime 7:30–7:50, maximum 8:00.
- Runner-up: value-added dairy manufacturing / Milky Mist, score 73.25/100; panel 5 Support, 3 Oppose. Key concerns: P/E about 133, high capex and borrowing, future capacity not current earnings.
- Third: Gland Pharma injectable site/product approvals, score 70.75/100; panel 5 Support, 2 Oppose, 1 Abstain. Approval does not establish commercial sales contribution.
- Attention & Discovery Score and Discovery Priority Index are N/A/not calculated because Google Trends and YouTube search-interest indicators were unavailable. Creator coverage was scanned separately.
- Duplicate topics preserved rather than repeated: BESS (run 001), MTAR (run 002), crude oil/auto input-cost transmission (run 003).
- Owner topic/format decision: pending. No Stage 2 research or scripts are authorized until exact topic and formats are approved.
- Full discovery artifact: research/2026-12-11-daily-discovery-004.md.


## Archive — Run 004
- Date: 11 December 2026, 7:30 PM IST.
- Owner instruction: “Okay run freshly”.
- Run 004 (CBG scale-up / proposed Praj Industries–JK India eAgriTech JV) was archived, not deleted. Its Stage 1 owner decision remained pending; no approval was inferred.
- Original research and platform-scan artifacts remain unchanged. Archive note: archive/TSI-2026-12-11-004.md.
- New active discovery: TSI-2026-12-11-005.

## Run 005 — Patel Engineering / Dorjilung hydropower
- Date: 11 December 2026; research cutoff 7:30 PM IST, post-market.
- Topic: Patel Engineering's L1 position for three civil and hydro-mechanical packages of Bhutan's 1,125 MW Dorjilung project, disclosed value ₹4,534 crore excluding taxes.
- Important qualification: the NSE filing states that final award and package allocation will be determined by the employer. L1 status is not a confirmed final contract.
- Stage 1 discovery: 20 leads screened; one passed eligibility and received full simulated eight-persona review; two held for verification.
- Investment Opportunity Score: 79.75/100. Simulated panel: 5 Support, 2 Oppose, 1 Abstain. Material risks include promoter shares pledged at 66.82% of promoter holdings in the September 2026 Trendlyne snapshot, award allocation, working capital and multi-year execution.
- Optional long-form editorial score: 8.0/10; proposed 7:20–7:50, subject to owner approval.
- Attention score and Discovery Priority Index: N/A/not calculated because verifiable Google Trends and YouTube search-interest data were unavailable.
- StockEdge High Volume and 52-Week High authenticated scans: not verified because logged-in dashboard access was unavailable. Public proxy scans were clearly labelled as proxies, not StockEdge results.
- Owner topic/format decision: pending. No Stage 2 research or scripts are authorized.


## Run 005 — superseded after seven-bucket rule
- Date: 11 December 2026.
- Patel Engineering / Bhutan Dorjilung L1 recommendation was created before the mandatory seven-bucket opportunity-universe scan was added.
- On creation of run 006, run 005 was superseded for active discovery and preserved at its original research artifacts. This is a process supersession, not a factual rejection or owner decision. No Stage 2 approval was recorded.

## Run 006 — seven-bucket fresh discovery
- Date: 11 December 2026; research cutoff 7:47 PM IST, post-market.
- Completed a seven-bucket opportunity map before ranking: Indian equities, mutual funds, emerging sectors, long-term themes, macro, IPOs and global developments affecting India.
- Recorded 16 candidate ideas; screened and ranked across categories rather than letting a single company announcement determine the agenda.
- Primary proposal: CUMI–Infineon proposed SiC substrate wafer manufacturing facility, supported by CUMI's 10 Dec 2026 exchange filing and Infineon's partner announcement.
- Project facts: USD 141m planned capex over five years; proposed wholly owned CUMI subsidiary; Infineon technology-provider/anchor-customer role; project remains conditional on ISM 2.0 and state support, approvals, incorporation and qualification.
- Preliminary Investment Opportunity Score: 84.0/100; simulated panel vote 5 Support, 2 Oppose, 1 Abstain. Material dissent: valuation, funding, project economics and qualification.
- Attention score and Discovery Priority Index: N/A/not calculated because auditable Google Trends and YouTube search-interest indicators were unavailable.
- Long-form Content-Depth Score: 8.0/10, proposed 7:20–7:50.
- Platform limits: Screener public page partially accessible; StockEdge High Volume and 52-Week High authenticated scans NOT VERIFIED; Trendlyne inaccessible. Third-party high/volume screens are labelled proxies only.
- Owner topic/format decision: pending. No Stage 2 research or scripts authorized.
- Full artifacts: research/2026-12-11-daily-discovery-006.md and research/2026-12-11-platform-scan-006.md.


## Run 006 — owner format approval
- Date/time: 11 December 2026, 8:07 PM IST.
- Owner decision: “Yt Short”, given in response to the explicit format clarification.
- Approved topic: CUMI–Infineon proposed India SiC semiconductor materials opportunity.
- Approved format: YouTube Short only, 30–60 seconds. Instagram Reel and long-form YouTube video are excluded.
- Authorized scope: Stage 2 deep research and draft YouTube Short script, including source mapping and second-by-second retention audit.
- Not authorized: production, creative assets, packaging, publication, scheduling or distribution.
- Active state transitions to RESEARCH; next gate is OWNER_RESEARCH_SCRIPT_APPROVAL.


## Run 006 — Stage 2 research completed
- Date: 11 December 2026; research checked through approximately 8:15 PM IST.
- Approved scope: YouTube Short only, 30–60 seconds.
- Stage 2 deliverables created: research/2026-12-11-cumi-sic-stage-2.md and research/2026-12-11-platform-recheck-006.md.
- Research conclusion: CUMI–Infineon SiC wafer project is strategically credible due signed technology-transfer and qualified-wafer purchase agreements, but project execution remains conditional on ISM 2.0 and state support, approvals, project-company setup and customer qualification. No immediate revenue is guaranteed.
- Refreshed Investment Opportunity Score: 76.75/100, down from Stage 1 preliminary 84.0 due valuation and unreported project economics. Simulated panel 5 Support, 2 Oppose, 1 Abstain; Fundamental Analyst and Risk Manager opposed.
- Key valuation snapshot: Screener consolidated 11 Dec close ₹1,089; market cap ₹20,745cr; P/E 93.0; ROCE 10.5%; ROE 6.92%. These are date-specific aggregator metrics.
- Platform re-check: Screener accessible; StockEdge JavaScript-gated, High Volume and 52-Week High NOT VERIFIED; Trendlyne technically inaccessible.
- Search interest: Google Trends and YouTube search volume N/A; DPI not calculated. No relevant recent owner-designated creator upload verified in the prior 7-day search.
- YouTube Short draft runtime estimate 55 seconds; creator read-aloud/export timing remains unverified.
- State moved to OWNER_RESEARCH_SCRIPT_APPROVAL. No production, packaging or publishing authorization is implied.


## Run 006 — Instagram Reel format added
- Owner instruction: “Insta reel please”.
- Date: 11 December 2026.
- This explicitly adds Instagram Reel (exactly 30 seconds) to the previously approved YouTube Short (30–60 seconds).
- Stage 2 Instagram Reel script and timing/retention plan added to `research/2026-12-11-cumi-sic-stage-2.md`.
- No Stage 3 production, recording, packaging, publishing, scheduling or distribution permission is implied.


## Run 007 — fresh seven-bucket discovery
- Date: 12 December 2026; research cutoff 7:02 AM IST; market closed for Saturday.
- Completed all seven required opportunity buckets before selecting a topic; 12 evidence-backed leads recorded without padding.
- Primary Stage 1 proposal: India's transmission and grid-integration buildout as renewable capacity scales, distinct from the previously covered NLC BESS award in Run 001.
- Evidence: IEA India Renewable Energy Market Report 2026 reports renewable capacity above 300 GW in Q4 2026 and identifies transmission, storage, forecasting and system flexibility as requirements; Business Standard 9 Dec 2026 reports 5–6% annual power-demand growth and cites CEA's ₹7.9 trillion transmission investment estimate.
- Investment Opportunity Score: 74.75/100; simulated panel vote 6 Support, 1 Oppose, 1 Abstain. Score is for the sector-level thesis, not a listed-stock recommendation.
- Optional long-form editorial score: 8.0/10; proposed runtime 7:20–7:50.
- Attention score and Discovery Priority Index: N/A/not calculated because auditable Google Trends and YouTube search-interest metrics were unavailable.
- Platform limits: Screener public user-created Sep 2026 financial screen accessible; StockEdge authenticated High Volume and 52-Week High scans NOT VERIFIED; Trendlyne page retrieval failed and search-indexed 52-week-high screen was stale as of 7 Dec 2026.
- November MF flow divergence retained as a duplicate/follow-up, not selected, because similar topic already appears in Runs 001 and 006. BESS, CUMI–Infineon, MTAR, crude oil, CBG and Patel Engineering prior-run topics were not repeated.
- Owner topic/format decision: pending. No Stage 2 research or scripts authorized.
- Full artifacts: research/2026-12-12-daily-discovery-007.md and research/2026-12-12-platform-scan-007.md.
- Run 006 CUMI–Infineon remains preserved and paused at Stage 2 owner review; not cancelled or rejected.
