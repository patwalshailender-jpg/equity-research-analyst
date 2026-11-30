# Equity Research Analyst

A Claude plugin that drafts an **evidence-based research note on a listed company** from documents you provide.

## What it does
It works through six areas:
1. Fundamentals
2. Management DNA
3. Valuation Reality
4. Technical Structure
5. Risk Factors
6. Final Verdict (Buy / Hold / Avoid, conviction score and attractive price)

Useful inputs include an annual report, earnings call transcripts, a Screener.in or similar data export, and a chart screenshot. Missing documents are listed as gaps.

## Example prompts
> Analyse this company using the attached annual report and financial data export.

> Compare management guidance in these two earnings call transcripts with actual results.

> Write a research note on [company] and list which documents are missing.

## What it runs and connects to
This plugin contains one skill (instructions and a Markdown checklist). It includes no scripts, hooks, MCP servers or external dependencies. The skill asks Claude to:
- run calculations in Python, where code execution is available
- search the web for current prices, news and peer data
- create a Word report, where document tools are available

## Disclaimer
Outputs are **AI-generated drafts for research support and education only**. They are not investment advice, a research report issued by a registered research analyst, or a solicitation to buy or sell any security. Verify all data and consult a licensed adviser before making investment decisions. Users are responsible for complying with the securities laws that apply to them.

Not affiliated with or endorsed by Screener.in or Anthropic.

## Troubleshooting
- If the skill does not start, ask Claude to use it by name.
- If files cannot be produced, check that code execution and document tools are available.
- If a result lists gaps, attach the missing documents and run it again.

## Privacy
See the [Privacy](PRIVACY.md) notice.

## Support
Open an issue in this GitHub repository.

## License
MIT. See LICENSE.
