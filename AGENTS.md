<!-- Generated from automations/templates.yaml by scripts/build.py. Do not edit. -->

# Financial Portfolios AI: agent guidance

For Codex, Cursor, Copilot and other agents that read `AGENTS.md`. Connect the Financial Portfolios
AI MCP server first (see README.md); the server's own instructions carry the same rules.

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
- A scheduled or unattended run is text only and read-only; it never prepares or places orders.

## Journeys

### start: Start here

Menu of what you can do with your Financial Portfolios AI model portfolios, and which extra connectors each needs. Use when the user asks what Financial Portfolios AI can do or how to get started.

Use the `start_here` prompt's approach:
1. Call `list_portfolios`; note which are subscribed and which are delayed.
2. Check whether a market-data or news connector is available in this conversation. Do not
   call it.
3. Offer the journeys below in one short table, marking any whose connector is missing:
   access, show a portfolio, performance, holdings news, what the portfolios share, and
   scheduled digests.
4. Ask which one they want and offer to start it.

### portfolio: Show me a portfolio

Show a Financial Portfolios AI model portfolio: holdings, sector mix, concentration and what changed recently. Use when the user asks to see a model portfolio.

1. If no portfolio is named, `list_portfolios` and use the subscribed ones.
2. Prefer `open_portfolio_explorer` so the user can browse it. If panels are not shown,
   answer in text instead.
3. In text: `get_portfolio_allocation` (top holdings and cash), `get_portfolio_concentration`
   (sector mix, effective N), `get_portfolio_changes` for the last 90 days.
4. Offer the next step: performance, holdings news, or what it shares with the other books.

### performance: How has it done

How a Financial Portfolios AI model portfolio has performed against its benchmark, with risk statistics and best and worst holdings. Hypothetical and simulated.

1. `get_portfolio_performance`, then `get_portfolio_metrics` for best and worst holdings.
2. If `available` is false, report its `reason`; it is not an error and not zero.
3. Show the figures as returned, and then the `disclaimer` in full.

### holdings-news: News on what it holds

Recent news and context for the largest holdings of a Financial Portfolios AI model portfolio, using a connected news or market-data connector.

1. `get_portfolio_allocation`; take the ten largest holdings.
2. If no news or market-data connector is available, say that one is needed and stop.
3. For each holding, resolve the ticker to a company with that connector, then fetch news
   from the last seven days. Skip holdings with nothing new.
4. One or two lines per holding, each attributed to its source. Keep the portfolio's data and
   the outside news visibly separate. Draw no buy or sell conclusion.

### breadth: What the portfolios agree on

What Financial Portfolios AI model portfolios hold in common: most widely held stocks, overlap between books, and each one's dominant sector.

Prefer `open_breadth_board`. In text, report the most widely held names, the overlap between
each pair by name and by weight, and each book's dominant sector and effective N.

### report: Portfolio report

Build a report on a Financial Portfolios AI model portfolio as a slide deck, PDF, Word document, spreadsheet or CSV: holdings, sectors, changes and published performance. Use when the user asks for a report, deck, PDF, export or spreadsheet of a portfolio.

1. Ask which portfolio (or `list_portfolios`) and which format: slides (.pptx), PDF, Word
   (.docx), spreadsheet (.xlsx) or CSV. Default to PDF.
2. Gather, from Financial Portfolios AI only: `get_portfolio_allocation`,
   `get_portfolio_concentration`, `get_portfolio_changes` (90 days) and
   `get_portfolio_performance` with `get_portfolio_metrics`.
3. Build these sections, in order:
   - Cover: portfolio name, `as_of` date, and "Delayed public book" if `delayed` is true.
   - Allocation: top holdings table and an allocation chart; cash.
   - Sectors and concentration: sector chart, top 5 / top 10, effective N.
   - What changed: opened, closed, raised, cut, turnover.
   - Performance: the published figures against the benchmark, then the `disclaimer` in
     full. If `available` is false, give the `reason` instead.
   - Only if the user asks: holdings news from their news connector, in its own section,
     each item attributed to its source.
   - Notice: informational and educational only; not investment advice; no suitability
     assessment.
4. For a spreadsheet or CSV, write one sheet (or file) per section as plain tables: holdings,
   sectors, changes, performance statistics, with the `as_of` date and the disclaimer on
   each sheet.
5. Create the file with the client's own document tools (for example the built-in
   PowerPoint, Word, Excel or PDF skills). If the client cannot create files, give the
   report as Markdown and say so.
6. Put the `as_of` date and "Not investment advice" in the footer of every page or slide.
   Chart only figures returned by the tools; keep one colour per sector throughout.

### keep-me-posted: Keep me posted

Offer the Financial Portfolios automation templates. Every one is read-only: a scheduled run never
prepares, stages or places an order.

- `weekly-digest`: Weekly portfolio digest, Every Monday at 08:00 (Financial Portfolios AI only)
- `publication-alert`: New publication alert, Every weekday at 07:00 (Financial Portfolios AI only)
- `holdings-news`: Holdings news, Every weekday at 07:30 (Financial Portfolios AI + a news or market-data connector)
- `earnings-week`: Earnings this week, Every Sunday at 18:00 (Financial Portfolios AI + a market-data connector with an earnings calendar)
- `monthly-performance`: Monthly performance note, First day of each month at 09:00 (Financial Portfolios AI only)
- `research-digest`: Research digest, Every Thursday at 12:00 (Financial Portfolios AI only)
- `monthly-report`: Monthly portfolio report, First business day of each month at 09:00 (Financial Portfolios AI only)

1. If the user named a template, use it; otherwise list these and ask which one.
2. If it needs a portfolio, `list_portfolios` and ask which subscribed one.
3. If it needs a connector that is not available, say which kind to add and stop.
4. Run it once now so the user sees the output, then explain how to schedule it in their client.
   The prompts are in automations/README.md.
