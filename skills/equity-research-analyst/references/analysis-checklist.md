# Analysis checklist and formulas

Read this before drafting Sections 1 (Fundamentals), 2 (Management DNA), and 4 (Technical Structure). This is the detailed backing for the six-section report — pull only what's relevant to the company at hand; don't force every line item into the report if it doesn't apply.

## 1. Fundamentals — formulas

Run all of these in Python against the actual extracted numbers. Don't estimate.

- **Revenue CAGR (n years)** = (Revenue_end / Revenue_start)^(1/n) − 1
- **Gross margin** = (Revenue − COGS) / Revenue
- **EBITDA margin** = EBITDA / Revenue
- **PAT margin** = PAT / Revenue
- **OCF/PAT ratio** = Operating Cash Flow / PAT, computed per year. A ratio consistently well below 1.0 across multiple years is a red flag — profit isn't converting to cash.
- **Debt/Equity** = Total Debt / Shareholders' Equity
- **Interest Coverage** = EBIT / Interest Expense
- **Net Debt/EBITDA** = (Total Debt − Cash & Equivalents) / EBITDA
- **ROE** = PAT / Average Shareholders' Equity
- **DuPont decomposition**: ROE = Net Margin × Asset Turnover × Equity Multiplier, where Net Margin = PAT/Revenue, Asset Turnover = Revenue/Average Total Assets, Equity Multiplier = Average Total Assets/Average Equity. Show all three components — if ROE is high mainly because of a high equity multiplier (leverage) rather than margin or turnover, say so explicitly.
- **Receivables days** = (Average Trade Receivables / Revenue) × 365
- **Inventory days** = (Average Inventory / COGS) × 365
- Compare receivables/inventory day growth rate to revenue growth rate — receivables or inventory growing meaningfully faster than revenue over 2+ years is a working-capital/earnings-quality red flag worth naming explicitly.

### Accounting red-flag checklist (list only the ones that actually apply)

- Receivables or inventory growing faster than revenue for 2+ consecutive years
- Capital work-in-progress (CWIP) stagnant or growing without corresponding capacity/output increase
- Large or growing related-party transactions (loans, sales, purchases) relative to revenue or profit
- Auditor qualification, emphasis of matter, or auditor resignation/change in the audit report
- Contingent liabilities growing as a % of net worth
- Frequent or unusual "exceptional items" / "other income" propping up reported PAT
- Goodwill or intangible assets that are large relative to net worth with no impairment testing disclosure
- Off-balance-sheet commitments or guarantees given on behalf of group entities
- Sharp, unexplained change in accounting policy or estimate (depreciation method/useful life, revenue recognition) between years

## 2. Management DNA — what to extract

- **Guidance tracking**: for each concall or annual report where management gave forward guidance (revenue growth %, margin target, capex plan, capacity addition), note the number stated and the quarter/year it was for. Then check the subsequent actual result against it. Build this as a simple table: Guidance given → Period → Actual delivered → Hit/Miss/Partial.
- **Tone shift**: if 2+ transcripts are available, compare language on the same topics call-over-call — e.g., did commentary on demand environment, margin outlook, or a specific segment become more hedged/cautious or more confident? Quote sparingly and paraphrase; don't reproduce transcript text at length.
- **Promoter pledge and selling — always check and flag automatically**:
  - Promoter shareholding % trend over available years (rising, flat, falling)
  - Pledged shares as a % of promoter holding, and its trend
  - Any promoter/insider sale disclosed in the annual report's shareholding pattern, exchange filings, or turned up via web search
  - If pledge exists or promoter stake is falling, this must appear prominently in Section 2, not buried — it's one of the most reliable governance red flags.

## 4. Technical Structure — phase definitions

Only produce this section if a chart screenshot was provided. If not, state plainly that no chart was supplied and skip the section rather than inventing a technical view.

- **Accumulation / base-building**: price moving sideways in a range after a decline, often with volume drying up on down-moves and picking up on up-moves within the range.
- **Markup / rising**: price making higher highs and higher lows, generally trading above rising moving averages, with volume expanding on up-moves.
- **Distribution / topping**: price stalling after a sustained rise, wide sideways range near highs, often with volume rising on down-days — a sign of supply overcoming demand.
- **Markdown / falling**: price making lower highs and lower lows, trading below falling moving averages, volume expanding on down-moves.
- **Volume-price confirmation check**: a price move up on falling/weak volume is a warning sign (weak participation); a price move up on rising volume is confirmed. Same logic in reverse for declines.
- Always label any specific price level (support, resistance, breakout point) read from the screenshot as approximate — e.g., "~₹850 resistance (visual read from chart)" — never present a chart-derived level with false precision (e.g., "₹847.32").

## Valuation — sourcing notes

- Pull the company's own historical P/E and EV/EBITDA band from the Screener export if it includes historical valuation data; otherwise compute EV/EBITDA yourself (EV = Market Cap + Total Debt − Cash; EBITDA from the extracted P&L) and get historical price data via web search if needed.
- For peer comparison, web search for 2–4 direct listed peers in the same sub-sector and their current P/E/EV-EBITDA — cite the source. If no clean peer set exists (e.g., a unique business model), say so rather than forcing an artificial peer comparison.
