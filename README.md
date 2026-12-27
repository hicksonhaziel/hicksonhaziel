# Hickson Haziel

**Software developer · Frontend, developer tools, and the APIs behind them**

I build interfaces for systems that are hard to see from the outside. That could mean a dashboard that tells you when a transaction estimate is too uncertain, or a testing tool that explains how a successful-looking export can quietly lose data. I’m comfortable tracing those problems from the browser down to the API, storage, or tests.

[Find me on X · @hicksonbuilds](https://x.com/hicksonbuilds)

## Featured projects

### 200ish · RPC failure testing

**[Try the playground](https://200ish.vercel.app/playground)** · [Source](https://github.com/hicksonhaziel/200ish)

[![200ish Playground showing a simulated page-three RPC failure and an export with 8,000 unique accounts out of 10,000 rows](https://raw.githubusercontent.com/hicksonhaziel/200ish/7e2ff4678404536cca592c9c6484aad9b14a06d7/docs/images/playground.png)](https://200ish.vercel.app/playground)

I built 200ish so developers can reproduce an interrupted Solami RPC scan without an API key, inspect where retry logic went wrong, and take a runnable regression test back to their own code. The demo shows why checking a row count alone can miss 2,000 omitted accounts.

**Built with:** React, TypeScript, Tailwind CSS, Node.js, Playwright

### Alight · Solana transaction-landing workbench

**1st place, Solami × Superteam live-data track** · [Source](https://github.com/hicksonhaziel/Alight) · [Video demo](https://youtu.be/-jXC9uEXAwE)

[![Alight Workbench showing the Solana network overview, landing curves, and live evidence status](https://raw.githubusercontent.com/hicksonhaziel/Alight/main/docs/images/workbench-live.png)](https://youtu.be/-jXC9uEXAwE)

Alight uses Solami Beam, RPC, and live observations to estimate whether a transaction will land within a chosen number of slots. The workbench surfaces sample size, freshness, and uncertainty so an estimate never looks more reliable than the data behind it.

**Built with:** React, TypeScript, Rust, SQLite, Solami

## More work

| Project | What I built |
| :--- | :--- |
| **[Xandria](https://github.com/hicksonhaziel/xandria)** · [Live dashboard](https://xandria-eight.vercel.app/) | A Next.js dashboard for Xandeum operators with filterable node tables, historical charts, and an interactive 3D topology. **3rd place, Xandeum pNode Analytics bounty.** |
| **[Hasp](https://github.com/hicksonhaziel/Hasp)** · [Video demo](https://youtu.be/6YDOnkwzcDA) | On a two-person team, I built the application and Nervos Fiber integration for workshop booking, waitlists, optional seat deposits, and mobile QR check-in. |

## Languages & tools

| Area | What I use |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript, Rust, SQL |
| **Frontend** | React, Next.js, Tailwind CSS, Recharts, Three.js |
| **Backend & data** | Node.js, REST APIs, WebSockets, PostgreSQL, SQLite, Redis |
| **Testing & delivery** | Playwright, Node.js test runner, Docker, GitHub Actions, Vercel |
