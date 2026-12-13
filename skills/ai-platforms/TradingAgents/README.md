# TradingAgents

Skills from [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) at commit [`1441337`](https://github.com/TauricResearch/TradingAgents/tree/1441337941cfca71085719daa1997cb3a4335694), copied into SOYL Hub on 2026-12-12. Licence: Apache-2.0.

> TradingAgents: Towards Agentic Finance Research

All credit goes to the authors of TauricResearch/TradingAgents. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [company-snapshot](company-snapshot/) | A quick picture of one stock: what the company is, its price and recent move, valuation, the analysts' view, the next earnings date and the latest news. Use it when the… | Apache-2.0 |
| [dcf-valuation](dcf-valuation/) | An intrinsic value for a company from a discounted cash flow, with every assumption stated and a sensitivity grid. Use it when the user asks what a company is worth… | Apache-2.0 |
| [earnings-preview](earnings-preview/) | What a company's next earnings report needs to show: the date, the consensus for EPS and revenue, the recent trend of results, how the stock has moved into the report… | Apache-2.0 |
| [earnings-review](earnings-review/) | What a company's latest filed quarter showed: results against the year before, margins and cash flow, and what management said drove them. Use it when the user asks how… | Apache-2.0 |
| [filing-review](filing-review/) | What a company's latest 10-K or 10-Q says in its risk factors and management discussion, and what changed from the filing a year before. Use it when the user asks about… | Apache-2.0 |
| [full-analysis](full-analysis/) | A full research analysis of one company: its business and results, valuation, how its stock has traded, the macro backdrop, the risks and the range of outcomes, weighed… | Apache-2.0 |
| [macro-outlook](macro-outlook/) | The state of the US economy and the markets' macro picture: growth, labor, inflation, policy rates and expectations, the yield curve, credit and volatility. Use it when… | Apache-2.0 |
| [market-brief](market-brief/) | What moved markets in the latest session and why: indices, sectors, the biggest movers, rates, commodities and crypto, with the news behind the moves. Use it when the… | Apache-2.0 |
| [performance-comparison](performance-comparison/) | Two to five instruments side by side: returns over several windows, volatility, drawdowns, risk-adjusted return, beta against the market, and, for companies… | Apache-2.0 |
| [portfolio-review](portfolio-review/) | How a set of holdings behaves together: weights and concentration, correlation, combined volatility, drawdown and tail risk, each holding's share of the risk, and beta… | Apache-2.0 |
| [relative-valuation](relative-valuation/) | How a company is valued against its peers on multiples (P/E, forward P/E, PEG, price to book, price to sales), and what its value would be at the peers' median. Use it… | Apache-2.0 |
| [risk-assessment](risk-assessment/) | The risks of holding one stock or other instrument: price risk (volatility, drawdowns, VaR, risk-adjusted return, beta against the market), balance-sheet health, and the… | Apache-2.0 |
| [scenario-analysis](scenario-analysis/) | Bull, base and bear cases for a company or a position, each with the drivers that make it, the value or move it implies, and what would show it is unfolding. Use it when… | Apache-2.0 |
| [sector-review](sector-review/) | One sector over a window: its performance against the market, where it stands in the sector rotation, its leading and lagging companies on fundamentals, and the spread… | Apache-2.0 |
| [technical-analysis](technical-analysis/) | One instrument's trend, momentum, volatility and price levels from its technical indicators and price history, read as evidence about price behavior rather than as… | Apache-2.0 |
| [thesis-review](thesis-review/) | A structured challenge to a view before it is acted on: a devil's advocate case against it, a pre-mortem, a check of how the view differs from consensus, and the risks… | Apache-2.0 |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/ai-platforms/TradingAgents/company-snapshot -g -a claude-code
```

Back to [AI platforms](../../../catalog/ai-platforms.md)
