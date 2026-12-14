---
name: portfolio-start
description: "Menu of what you can do with your Financial Portfolios AI model portfolios, and which extra connectors each needs. Use when the user asks what Financial Portfolios AI can do or how to get started."
---

<!-- Generated from automations/templates.yaml by scripts/build.py. Do not edit. -->

# Start here

Requires the Financial Portfolios AI connector.

Use the `start_here` prompt's approach:
1. Call `list_portfolios`; note which are subscribed and which are delayed.
2. Check whether a market-data or news connector is available in this conversation. Do not
   call it.
3. Offer the journeys below in one short table, marking any whose connector is missing:
   access, show a portfolio, performance, holdings news, what the portfolios share, and
   scheduled digests.
4. Ask which one they want and offer to start it.

## Always

- Financial Portfolios AI data is informational and educational only: never a recommendation,
  advice or a suitability assessment.
- A portfolio with `delayed: true` is the public book, about 45 days old: give its `as_of` date
  and never present it as current.
- Performance comes from `get_portfolio_performance` / `get_portfolio_metrics`; include their
  `disclaimer` in full and unaltered. If the user supplies their own prices and asks for a
  recalculation, you may work it out from the `get_portfolio_history` weights, held forward between
  snapshots, but label it as the user's own hypothetical calculation from their data - never the
  publisher's figure - and say it may differ from the website.
- Attribute anything taken from another connector (news, prices) to that connector.
- Never ask for, read or compare the user's own holdings or brokerage account, and never work out
  buy or sell amounts, order tickets or orders.
