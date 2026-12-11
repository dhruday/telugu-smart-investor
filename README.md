# Telugu Smart Investor — Investment Opportunity Intelligence Engine

## Mission
Discover meaningful investment opportunities across Indian and global markets, evaluate them through eight permanent simulated personas, and turn the single strongest approved opportunity into high-retention Telugu Instagram Reels and YouTube Shorts.

**Priority order:** investment quality → evidence and accuracy → audience usefulness → storytelling and entertainment → distribution potential. Virality must never override factual accuracy or responsible financial communication.

## Scope: all seven categories
1. Indian equities and individual stocks.
2. Mutual funds and fund categories.
3. Emerging sectors and industries.
4. Long-term investment themes.
5. Macroeconomic developments that may create investment opportunities.
6. IPOs and newly emerging investment opportunities.
7. Global developments that may create opportunities in Indian markets.

## Daily outputs
- Discover 16–20 credible candidates when evidence supports that many; never pad the list with weak ideas.
- Apply mandatory eligibility filters, then run independent evaluation by all eight simulated personas.
- Recommend exactly one winning topic and stop for owner approval.
- After approval, produce evidence-based research, then stop for research/script approval.
- After approval, create an Instagram Reel script (strictly 30 seconds) and YouTube Short script (30–60 seconds), plus title, thumbnail concept, description, Instagram caption and supporting creative guidance.
- Long-form YouTube is deferred until separately approved.

## Operating schedule
Target trigger: **5:00 PM Asia/Kolkata (IST)**, after the Indian cash-market close and a post-close information window. This is not active until the owner explicitly confirms the time and an automation is actually created.

## Approval model
Assistant coordinates and executes; the eight simulated personas evaluate and challenge; owner approves; GitHub preserves state. No stage advances without explicit owner approval. Topic approval is not approval of research, scripts, production, publication or distribution.

## Repository map
- `CONTROLLER.md`: read-first routing and run protocol.
- `PROJECT_RULES.md`: non-negotiable requirements.
- `PANEL.md`: eight permanent simulated personas and voting protocol.
- `stages/`: stage-specific instructions and approval gates.
- `state/current_run.md`: current state and next permitted action.
- `state/decision_history.md`: durable decisions and rationale.
- `state/project_history.csv`: selected, rejected and covered topic history.
- `state/approval_log.md`: explicit approval records.
- `research/`: source standards and candidate records.
- `content/`: approved scripts and creative deliverables.
- `DAILY_IMPROVEMENTS.md`: proposed and approved improvements.

## Start every run
1. Read `CONTROLLER.md`, then `state/current_run.md`.
2. Read `PROJECT_RULES.md` and `PANEL.md`.
3. Read only the stage instruction permitted by current state.
4. Follow the stage and stop at its approval gate.
5. Before each GitHub write, fetch the latest file version and preserve existing content.
6. Verify important writes by reading files back.

## Financial-content boundary
This is educational investment research and content preparation, not personalized investment advice. Separate facts, estimates, interpretations and scenarios. Never promise returns, imply certainty, manufacture catalysts or tell viewers a security is personally suitable for them. Include material risks, invalidation conditions, time horizon and relevant disclosures.

## Setup status
Repository: `dhruday/telugu-smart-investor`; default branch: `main`. Daily scheduling is not activated pending explicit confirmation of 5:00 PM IST.
