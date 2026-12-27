# Hickson Haziel

**Software developer · Frontend, developer tools, and the APIs behind them**

I build interfaces that make infrastructure easier to understand and use. My favorite problems sit between the UI and the system underneath it: a dashboard that needs to explain an uncertain estimate, an export that looks complete but isn’t, or a payment status that needs real evidence before it says “paid.”

I’ve taken projects from the first prototype through the API, data model, tests, and deployment. I care about what someone can do with the result: try it themselves, reproduce a failure, and understand what the software knows.

[Follow my builds on X](https://x.com/hicksonbuilds) · [Superteam Earn profile](https://superteam.fun/earn/t/hickson)

## Languages & tools

**Languages**  
![TypeScript](https://img.shields.io/badge/TypeScript-263248?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-263248?style=flat-square&logo=javascript&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-263248?style=flat-square&logo=rust&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-263248?style=flat-square&logo=postgresql&logoColor=white)

**Frontend**  
![React](https://img.shields.io/badge/React-263248?style=flat-square&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-263248?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-263248?style=flat-square&logo=tailwindcss&logoColor=white)

**Backend & data**  
![Node.js](https://img.shields.io/badge/Node.js-263248?style=flat-square&logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-263248?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-263248?style=flat-square&logo=redis&logoColor=white)

**Testing & delivery**  
![Playwright](https://img.shields.io/badge/Playwright-263248?style=flat-square&logo=playwright&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-263248?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-263248?style=flat-square&logo=githubactions&logoColor=white)

## Featured work

### [200ish](https://github.com/hicksonhaziel/200ish) · RPC failure testing

I built 200ish to reproduce failures that are easy to miss when pulling paginated data. The browser playground simulates a Solami RPC rate limit midway through a scan, then lets you inspect how different retry strategies change the export. In one example, the file has 10,000 rows but only 8,000 unique account IDs.

The web demo requires no API key. There’s also an npm package and a downloadable Node.js regression test you can adapt to verify the IDs your exporter actually wrote to disk.

[Try the playground](https://200ish.vercel.app/playground) · [Read the source](https://github.com/hicksonhaziel/200ish)

### [Alight](https://github.com/hicksonhaziel/Alight) · Solana transaction landing

**1st place, Solami × Superteam live-data track**

Alight compares how often test transactions sent through Solami Beam and RPC land within a deadline. I built a React workbench that shows the estimate alongside sample size, data freshness, and uncertainty. When the data is too sparse or stale, it tells you that instead of presenting a confident number.

Alight also lets you save a forecast before testing it against fresh transactions, so the outcome can be checked against what the system actually predicted.

[Watch the demo](https://youtu.be/-jXC9uEXAwE) · [Read the source](https://github.com/hicksonhaziel/Alight)

### [Xandria](https://github.com/hicksonhaziel/xandria) · Network analytics

**3rd place, Xandeum pNode Analytics bounty**

Xandria is a dashboard for monitoring Xandeum storage nodes. I built searchable, sortable node tables, historical charts, and a 3D topology view so operators can start with the network overview and drill into an individual node. Behind the UI, scheduled updates and cached data keep the dashboard from having to fetch everything from scratch on every visit.

[Open the dashboard](https://xandria-eight.vercel.app/) · [Read the source](https://github.com/hicksonhaziel/xandria)

## Other things I’ve shipped

- **[Hasp](https://github.com/hicksonhaziel/Hasp)** · Workshop registration, waitlists, and mobile QR check-in. On a two-person team, I built the application and integrated Nervos Fiber for optional seat deposits. [See the testnet walkthrough](https://youtu.be/6YDOnkwzcDA).
- **[Recebi](https://github.com/hicksonhaziel/Recebi)** · A Rust-based Solana payment verifier that watches invoices and checks finalized transfer evidence before marking them paid. It does not hold signing keys or move funds.

## How I build

- **Make the state obvious.** Loading, stale data, and unverified results should look different from success.
- **Test the failure path.** A demo shows the flow; a repeatable test shows what happens when it breaks.
- **Give people a way to check the work.** I try to ship a working demo, a reproducible example, or documentation that explains the tradeoffs.
