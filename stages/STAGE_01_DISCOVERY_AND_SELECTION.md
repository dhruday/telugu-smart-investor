# Stage 1 — Opportunity Discovery and Selection

## Objective
Discover 16–20 potential investment opportunities across the approved categories when available, apply mandatory filters, collect attention signals, run the eight-persona evaluation and present (1) one primary short-form recommendation and (2) one optional YouTube video concept of no more than 8 minutes.

## Discovery
Search current market, policy, corporate, fund, IPO and global developments relevant to Indian investors. State research cutoff time and market session/holiday context. For each candidate capture:
- Candidate ID, title and category.
- Central investment thesis and why it matters.
- Why now / why today: dated catalyst, what changed and whether the news is genuinely new.
- Potential beneficiaries and causal value-transmission route.
- Potential non-beneficiaries or groups facing headwinds, where evidence supports it.
- Potential impact and time horizon.
- Feasibility for a 30-second Reel and 30–60-second Short.
- Evidence, source links, dates, risks and thesis invalidation.
- Duplicate/history check.

## Search-interest and creator-discussion scan
Before panel evaluation, consolidate available Google Trends India interest, related/rising queries, YouTube search-interest indicators, other credible search/platform signals, and current relevant public videos from Money Pars and Day Trader.

For every signal record exact query/channel, URL, geography, time window, metric or relative index, direction, date/time checked and limitations. Verify canonical channel identity before attributing videos. If identity cannot be confirmed, state that and ask the owner for the correct channel link; do not guess. Summarize creator discussion and independently verify claims. Mark unavailable signals N/A.

## Eligibility filters (pass/fail)
Reject or hold for verification if the central claim lacks credible evidence, relies on rumor, has a stale/misrepresented catalyst, is materially misleading/promotional/conflicted, relies on stale critical data, duplicates prior coverage without a material new catalyst, has material unresolved governance/legal/liquidity issues, or cannot be explained with meaningful risks and uncertainty. Record rejected candidates and reasons.

## Scoring
Retain the Investment Opportunity Score (100 points):
- Investment thesis quality and evidence: 25
- Investor usefulness and relevance: 20
- Catalyst significance and timeliness: 15
- Risk/reward clarity and downside transparency: 15
- Long-term significance/durability: 10
- Short-form explainability/storytelling: 10
- Distinctiveness versus recent coverage: 5

Also calculate:
- Attention & Discovery Score: 0–10 from available search and creator-discussion signals. Show components and confidence; N/A is not zero.
- Discovery Priority Index: 0.85 × Investment Opportunity Score + 0.15 × (Attention & Discovery Score × 10). This only orders discovery attention; it does not override eligibility, investment quality, risk review or owner approval.
- Long-form Content-Depth Score: 0–10, assessed separately by the Long-form Editorial Reviewer overlay. Score thesis depth, number of distinct insights, evidence availability, explanatory potential, useful examples/comparisons, risks/counterarguments and ability to sustain a coherent narrative without padding. A high score does not imply investment merit and does not alter the 100-point Investment Opportunity Score.

Do not combine the three scores into one opaque number. Keep investment merit, audience attention and long-form suitability separately visible.

### Investment score calculation
Apply the deterministic rubric and evaluator assignments in PANEL.md. Each dimension is rated 0–5 by its primary evaluator and cross-checker; average the two ratings and convert to the dimension's weight. Sum the seven weighted dimensions for the 100-point Investment Opportunity Score. Show dimension-level ratings, evaluator names, evidence and any score cap/substitution. The eight persona votes are reported separately and never mathematically alter the score.

### Attention score calculation
Apply the component rubric, time window, missing-data rescaling and confidence rules in PANEL.md. Show the four components, raw earned points, available maximum, normalized score (or N/A), evidence and confidence. Calculate Discovery Priority Index only when the Attention score is valid: 0.85 × Investment Opportunity Score + 0.15 × (Attention score × 10). Do not present a precise priority index when Google Trends and YouTube discovery are both unavailable.

## Panel evaluation
Each of the eight simulated personas independently records interest, dimension scores, rationale and final Support / Oppose / Abstain vote. Out-of-scope expertise is N/A. Present strongest support, strongest dissent, unresolved questions and changed votes with reasons. Do not imply statistical validity or real-world survey evidence.

Run the Long-form Editorial Reviewer overlay separately for the proposed long-form candidate. Require a score / 10, 3–5 distinct learning points, evidence sufficiency, chapter outline, proposed runtime and risks of repetition. If it cannot support a useful video within 8 minutes, do not force a long-form recommendation; state that no suitable long-form topic was found.

## Daily owner presentation
Present:
1. One primary short-form topic recommendation, with thesis, why now, beneficiaries, risks, Investment Opportunity Score, Attention & Discovery Score, Discovery Priority Index, panel results and evidence.
2. One optional YouTube video topic (maximum 8 minutes), which may be the same or a different candidate. Include Long-form Content-Depth Score, why it merits a dedicated video, target viewer learning, why now, evidence, beneficiaries/non-beneficiaries, risks, title angle and timed chapter outline.
3. Clearly identify which topic and format(s) are being proposed for approval. The owner may approve the short-form topic, long-form topic, both, reject or request revision.

Set state to OWNER_TOPIC_APPROVAL and stop. Do not begin deep research or script drafting until the owner explicitly approves the topic and format.
