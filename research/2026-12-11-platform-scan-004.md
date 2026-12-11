# Platform Scan Record — TSI-2026-12-11-004

## Run metadata
- Date: 11 December 2026
- Run ID: TSI-2026-12-11-004
- Scan completed: 7:14 PM IST onward; post-market
- Market session: Indian cash-market close, Friday
- Candidate universe: Indian investment themes, stocks, sectors, macro and corporate catalysts
- Research cutoff: 11 December 2026, 7:14 PM IST

## Mandatory platform scan

| Platform | Access status | Checked at (IST) | Exact screen / query / filters | Relevant findings | Candidate IDs | Limitations / data period | Primary verification |
|---|---|---|---|---|---|---|---|
| Screener.in | Partially accessible | 7:14–7:20 PM | Public consolidated company pages: PRAJIND, MILKYMIST, GLAND, TVSMOTOR, SWIGGY | Praj: 11 Dec close ₹249, P/E 84.2, ROCE 6.12%, ROE 1.48%. Milky Mist: close ₹304, P/E 132.8, ROCE ~13.7%, ROE ~32.1%, Q2 FY27 sales +42%, PAT ₹78 crore; Sep 2026 borrowings ₹911 crore. Gland: close ₹3,320, P/E 43.7, ROCE 15.1%, ROE 10.7%. TVS: close ₹4,480, P/E 55.2, ROCE 17.4%, ROE 33.6%. Swiggy: latest accessible snapshot was 10 Dec; loss-making return ratios. | C01, C02, C03, C05, C06 | Public company pages accessible; no authenticated custom-universe screener/filter execution was available. Screener itself states BSE data is delayed 5 minutes and NSE data 15 minutes. Ratios are data-provider outputs and need official statement reconciliation before Stage 2 conclusions. | Company filings, quarterly results, NSE/BSE disclosures; Screener is secondary/aggregated. |
| StockEdge | Partially accessible | 7:15–7:18 PM | Public home ticker, daily market snapshot and top-mover strip; attempted Trending Stocks, FII/DII Activity, Scans and Sector Rotation | Public page showed Nifty 50 25,921.80 (+0.8%), Sensex 84,605.19 (+0.9%), Nifty 500 +0.5%, Nifty Bank +1.1%. Movers shown: Swiggy +12.7%, Craftsman Automation +6.8%, Carborundum Universal +5.2%, Crompton +5.0%, Prime Focus +4.9%; Patanjali Foods -15.5%, PI Industries -15.3%, Sterlite Technologies -5.0%, Black Box -4.4%, Trident -4.3%. | C06, C14–C20 | Public homepage strip only. Detailed scan/FII-DII/sector-rotation pages returned JavaScript-required shells, so their underlying scans could not be inspected. Price movement alone is not an investment thesis. | NSE/BSE price/volume data and company announcements required; no primary catalyst inferred from the strip. |
| Trendlyne | Partially accessible; current scan unavailable | 7:18–7:20 PM | Public search-indexed Nifty 50 highest-momentum screen; attempted direct homepage and public market/screener access | Public momentum page last updated 2 Dec 2026. It listed a technical ranking based on SMA, RSI, MFI, MACD, ROC, ATR and ADX. Not used as a 11 Dec signal. | No candidate advanced from this screen | Direct homepage request was inaccessible. Search-indexed screen was nine days old at run time and therefore stale for today's momentum ranking. No authenticated/custom current screen was accessible. | Any future lead must be checked against current exchange/company data. |

## Signal ledger

| Signal ID | Source family | Query / metric | Observation | Period | Duplicate group / treatment |
|---|---|---|---|---|---|
| SE-001 | Screener.in | PRAJIND consolidated | 11 Dec close ₹249; P/E 84.2; ROCE 6.12%; ROE 1.48% | 11 Dec close / latest available financials | Fundamental screen lead for C01; verify statements in Stage 2 |
| SE-002 | Screener.in | MILKYMIST consolidated | 11 Dec close ₹304; P/E 132.8; latest quarter sales ₹1,089 crore (+42% YoY), PAT ₹78 crore; Sep 2026 borrowings ₹911 crore | 11 Dec close / Sep 2026 quarter | C02; valuation/capex risk highlighted |
| SE-003 | Screener.in | GLAND consolidated | 11 Dec close ₹3,320; P/E 43.7; ROCE 15.1%; ROE 10.7%; Sep 2026 sales +23% YoY | 11 Dec close / Sep 2026 quarter | C03; company metrics only, not evidence of incremental PAS revenue |
| SE-004 | Screener.in | TVSMOTOR consolidated | 11 Dec close ₹4,480; P/E 55.2; ROCE 17.4%; ROE 33.6% | 11 Dec close / latest available financials | C05; strategic acquisition must be assessed for materiality |
| SE-005 | StockEdge | Public market ticker | Nifty 50 +0.8%; Sensex +0.9%; Nifty Bank +1.1% | 11 Dec close | Cross-check with Reuters; not scored as separate independent attention evidence |
| SE-006 | StockEdge | Public top movers | Swiggy +12.7%, Craftsman +6.8%, Carborundum +5.2%, Crompton +5.0%, Prime Focus +4.9%; Patanjali Foods -15.5%, PI Industries -15.3%, Sterlite Tech -5.0%, Black Box -4.4%, Trident -4.3% | 11 Dec close strip | Price-move leads only; no points for investment merit without catalysts |
| TL-001 | Trendlyne | Nifty 50 highest-momentum screen | Technical screen last updated 2 Dec 2026 | Stale at 11 Dec run | Excluded from today's ranking; no double-counting with StockEdge |
| CR-001 | Money Purse | Public channel scan | 9 Dec video covered Fed/market outlook, battery chemicals, Swiggy/Zomato and other stocks; no CBG theme found in the indexed video description | 7-day creator scan | Creator-attention evidence only; views are not search volume |
| CR-002 | DAY TRADER తెలుగు | Public channel scan | Canonical channel verified; no relevant recent CBG/CBG investment video found in indexed recent results | 7-day creator scan | No relevant creator discussion found; no inference about private analytics |

## Cross-platform synthesis
- Screener supplied company fundamentals and corporate-announcement leads, but custom universe screens were not accessible.
- StockEdge supplied the strongest current public market snapshot and top-mover strip, but detailed scans were blocked by JavaScript.
- Trendlyne supplied a public momentum-screen methodology, but its accessible Nifty 50 screen was last updated 2 Dec and was excluded from 11 Dec scoring.
- No signal was counted three times merely because it appeared across platforms. Company financial/market metrics are treated as the same underlying data where applicable.
- No passwords, OTPs, cookies or session tokens were requested or stored.

## Search-interest and creator coverage
- Google Trends India: no verifiable 7-day index/export available in this run; mark unavailable.
- YouTube search/discovery-interest indicator: no verifiable search-interest data available; do not infer it from creator views.
- Money Purse: canonical channel verified. The 9 Dec video discusses battery chemicals, Fed, Swiggy/Zomato and other market topics; no relevant CBG coverage surfaced.
- DAY TRADER తెలుగు: canonical channel verified. No recent relevant CBG investment discussion surfaced in indexed recent results.
- Because both Google Trends and YouTube search/discovery indicators were unavailable, the overall Attention & Discovery Score is N/A and the Discovery Priority Index is not calculated. Creator coverage is not a search-volume substitute.

## Integrity checklist
- [x] Screener.in, StockEdge and Trendlyne all attempted.
- [x] Access limitations and timestamps recorded honestly.
- [x] No restricted/private data or credentials accessed.
- [x] Underlying-source duplication avoided.
- [x] Price moves not treated as investment theses.
- [x] Material claims in the shortlisted topics traced to primary disclosures or official policy sources.
- [x] Search-interest metrics unavailable are marked N/A, not zero.
