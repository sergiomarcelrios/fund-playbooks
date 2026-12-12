# fund-playbooks

**One page per specialist biotech fund: what it says it does, what it actually founded, led and entered since 2018, who sits on boards, and what it holds. Every number links to the filing or page it came from.**

![Fund page](docs/fund-page.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> The underlying data is public (SEC filings, archived fund websites, regulatory brochures, press releases), but every
> fund, company and person name in the screenshots is replaced with a synthetic one, quotes are placeholder
> sentences, and links point to example.com.

## The problem

About 30 specialist funds decide which biotech companies get built and which get financed. If you're raising money
or creating a company, you want to know how each of them really works: do they found companies or join rounds? Lead
or follow? At what stage, what size, with what kind of asset? Their websites tell one story. Their filings tell
another. Nobody had put the two side by side, with sources, for all of them.

## What it does

- **In its own words.** Every sentence where a fund says what it does or stays away from, copied exactly from its
  website (including archived versions back to 2018), its regulatory brochure, interviews and press, tagged by topic.
- **What it did.** A *creation event* per company where the fund was founder, seed investor, lead or entry
  investor, dated from SEC filings and press releases: the round, its size, the lead asset at entry (modality,
  stage, where it was licensed from) and the outcome.
- **People.** Who signs the fund's filings, who the fund names on its team, and which board seats show up in SEC
  biographies and Form D filings.
- **Positions.** 13F holdings, the fund's own portfolio page over time, and which other funds in the universe
  keep showing up on the same companies.
- **Coverage and gaps, stated.** Each page says what share of events have each field filled, and "not filled"
  is shown as its own row rather than hidden. A missing quote means the fund didn't say it, not that it doesn't do it.

## How it works

```mermaid
flowchart TD
    subgraph S[Public sources]
      direction LR
      E[SEC EDGAR<br/>Form D · S-1 · 13F · proxy bios] ~~~ W[Fund websites<br/>live + Wayback archive] ~~~ A[Regulatory brochures<br/>Form ADV] ~~~ P[Press releases · interviews]
    end

    S --> R[(Raw store<br/>every page and filing kept once)]
    R --> X[Extraction<br/>parsers for filings,<br/>LLM for quotes and event fields]
    X --> V{Verify<br/>quote found in the stored text?}
    V -->|yes| D[(CSV tables in git<br/>one row per fact, with source)]
    V -->|no| H[Held for review]
    D --> Q[DuckDB queries<br/>every page number is a query]
    Q --> F[(playbook_fact.csv<br/>value + the query that made it)]
    F --> SITE[Static site<br/>one page per fund, no runtime code]
```

**Every number is a fact row.** The build writes each figure on a page as a row in one table, with the SQL that
produced it and the source rows behind it. The site reads only that table: it never adds, divides or ranks, so a
number on screen can always be traced back with one click.

**Quotes are copied, never paraphrased.** The model finds candidate sentences; code checks each one appears
verbatim in the stored page before it can be listed. Dates say whether they're the day a page was archived or the
day it was written.

**The build checks itself.** A verifier fails the build if a fund has no page, a fact is missing or shown twice, a
source link points anywhere but its source row, or a page loads anything external.

**Parallel sessions, one rule book.** New funds were added by several Claude Code sessions at once, each in its own
worktree and branch, with written rules on what each branch may touch and a shared rate limit for SEC requests.

## Screenshots

| | |
|---|---|
| ![Index](docs/fund-index.png) | ![In its own words](docs/in-its-own-words.png) |
| All funds by tier, with how much evidence each page has | In its own words: quotes by topic, each with speaker, source kind, date and link |
| ![The round](docs/the-round.png) | ![Boards](docs/boards-and-team.png) |
| The round it entered in: size range, role, round name, and how much is not filled | Who sits on boards: event seats, SEC biographies and Form D, kept in separate tables |
| ![Holdings](docs/holdings.png) | ![Same-company funds](docs/co-investors.png) |
| Holdings: latest 13F and the fund's own portfolio page, each position linked to its filing | Same-company funds: which other funds keep showing up on the same companies |
| ![Method](docs/method.png) | |
| Method: how every number is made, the window, and what counts as an upper-bound date | |

## Stack

| Layer | Tools |
|---|---|
| Pipeline | Python, httpx, lxml, pypdf, DuckDB over CSV files kept in git |
| Sources | SEC EDGAR (Form D, S-1, 13F, proxy statements), Wayback Machine, Form ADV, press releases |
| LLM | Claude for quote and field extraction, versioned prompts, model and input hash stored per row |
| Site | Next.js 16 static export, stripped to plain HTML + one small script, served from Cloudflare Workers behind SSO |
| Ops | GitHub Actions for scheduled refreshes and deploys, pytest for the pipeline and the site checks |

## What I learned

- **Say what you didn't find.** Showing "not filled" as a row, and the share of events each field covers, made the
  pages more useful than a cleaner page that quietly dropped the gaps.
- **Words and deeds disagree, and that's the point.** Putting a fund's stated thesis next to what its filings show
  it did is where the interesting findings were.
- **Make the page dumb.** Moving every calculation into the build and letting the site only display stored facts
  made it trivial to check, cheap to host and impossible to drift from the data.

*Research and sourcing signals, not investment recommendations.*
